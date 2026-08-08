# C# Foundations and the Build Loop

> **Start with solid ground**: Before you write a single web endpoint, understand what C# code actually *is* and how the SDK turns it into something your machine can run.

**Tier:** Beginner · **Lesson handle:** Scaffold a console app with `dotnet new`, add a class library it references, and produce a build that compiles and runs from the CLI — explaining out loud what the `.csproj`, the target framework, and the resulting assembly each are.

---

## Intuition

Think of a skyscraper construction site. Before a single floor goes up, the crew pours a foundation — concrete, rebar, utility conduits — invisible once the building is finished but load-bearing for everything above it.

This lesson is the foundation pour.

Most tutorials hand you an ASP.NET template and say "here, run this." You get a working server. You also get zero intuition for *why* it works, so the first time something goes wrong — a missing package, a confusing build error, a DI exception — you have nowhere to stand. You're debugging on sand.

The approach here is different: we start with the smallest possible program, build it by hand, and expand it deliberately. By the end of this lesson you will have a **solution** containing two **projects** — a console app and a class library — and you will be able to explain, in plain English, every file the SDK generated and what happens when you type `dotnet run`.

The mental model to carry: **C# source code is just text. The SDK is a program that reads that text and produces a different kind of file — a compiled assembly — that the .NET runtime can execute.** Everything else (web frameworks, ORMs, NuGet packages) is layered on top of this basic loop: write source → compile → run.

---

## What's Actually Happening

### The .NET SDK vs. the Runtime

Two things are installed on your machine when you install .NET, and it helps to keep them distinct.

The **.NET SDK** (Software Development Kit) is the toolchain for *building* code. It includes the C# compiler (`Roslyn`), the `dotnet` CLI, and a set of build targets. You use it while developing.

The **.NET Runtime** is what actually *runs* compiled code. It includes the Common Language Runtime (CLR), the garbage collector, and the base class libraries. A production server only needs the runtime; it doesn't need the full SDK.

When you type `dotnet run`, the SDK compiles your source, then immediately hands the result to the runtime to execute. On a deploy server, a CI job typically compiles with the SDK, ships the output, and the target machine runs it with only the runtime installed.

### From Source to Running Process

Here is the pipeline that executes every time you build:

```
.cs files  →  [Roslyn C# compiler]  →  .dll (IL assembly)  →  [CLR / JIT]  →  native machine code
```

1. **Roslyn** reads your `.cs` files and emits **Intermediate Language (IL)** — a platform-neutral bytecode, not machine code yet.
2. That IL lives inside a `.dll` file (the **assembly**). Even executable console apps compile to a `.dll` on modern .NET.
3. At runtime the **CLR** loads the `.dll`, and the **JIT (Just-In-Time) compiler** translates IL to native machine code on demand, the first time each method is called. Subsequent calls hit the compiled native code directly.

This two-phase design is why .NET code is portable across operating systems — the IL is the same on Windows, Mac, and Linux; the JIT handles the final translation per-platform.

```mermaid
flowchart LR
    A[".cs source files"] --> B["Roslyn compiler"]
    B --> C["IL bytecode<br/>(.dll assembly)"]
    C --> D["CLR loads assembly"]
    D --> E["JIT compiles method<br/>on first call"]
    E --> F["Native machine code"]
```

*Two phases: Roslyn compiles once to portable IL, the JIT compiles that IL to native code per-platform, per-method, on demand.*

### The Project File (.csproj)

Every C# project is described by a `.csproj` file. In the modern **SDK-style format** (the default since .NET Core), this file is intentionally minimal:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

</Project>
```

That's it for a basic console app. What does each piece mean?

- **`Sdk="Microsoft.NET.Sdk"`** — tells MSBuild which set of build logic to import. This one line pulls in hundreds of default targets and conventions. For web projects you'd use `Microsoft.NET.Sdk.Web`.
- **`OutputType`** — `Exe` means produce a runnable entry point. `Library` (the default when omitted) means produce a `.dll` with no entry point.
- **`TargetFramework`** — which version of .NET to compile against (`net8.0`, `net9.0`, etc.). This controls what APIs are available. Check [learn.microsoft.com](https://learn.microsoft.com/dotnet/standard/frameworks) for the current list of supported TFMs.
- **`Nullable`** — with `enable`, the compiler tracks nullability through your types and warns when you might dereference null. This is foundational to modern C#; leave it on.
- **`ImplicitUsings`** — with `enable`, a set of commonly-needed namespaces (`System`, `System.Collections.Generic`, `System.Linq`, etc.) are automatically in scope so you don't have to type them in every file.

A critical SDK-style convenience: **you don't list source files in the `.csproj`.** The SDK automatically includes every `*.cs` file under the project directory. This is a big change from the old `.csproj` format, where every file had to be hand-registered.

### The Solution File (.sln)

When you have multiple projects that belong together — as you will by the end of this lesson — you collect them in a **solution file** (`.sln`). The solution file is a container understood by both the `dotnet` CLI and Visual Studio / Rider. Running `dotnet build` at the solution level builds all projects in the right order, respecting their dependencies.

The `.sln` format is old and verbose; you rarely edit it by hand. The CLI manages it for you.

### Namespaces and `using` Directives

C# organizes types into **namespaces** — hierarchical names that prevent collisions between types with the same name from different libraries. Think of a namespace as a last name: `System.IO.File` and `Acme.Storage.File` can coexist because their full names differ.

A **`using` directive** brings a namespace into scope so you can refer to its types by their short name:

```csharp
using System.IO;

// now you can write:
File.ReadAllText("foo.txt");
// instead of:
System.IO.File.ReadAllText("foo.txt");
```

With **`ImplicitUsings`** enabled, the SDK generates a hidden file that includes the most common namespaces automatically. You can see what's included by looking in `obj/Debug/<tfm>/` for a file ending in `.GlobalUsings.g.cs`.

### Value Types vs. Reference Types

C# has two fundamental kinds of types, and understanding the difference prevents a class of subtle bugs.

**Value types** (`int`, `double`, `bool`, `struct`, `enum`) live directly where they're declared — on the stack if they're local variables, inline inside a containing object if they're fields. When you assign a value type to a new variable, you get a *copy*:

```csharp
int a = 5;
int b = a;
b = 99;
Console.WriteLine(a); // still 5 — a and b are independent
```

**Reference types** (`class`, `string`, arrays, delegates) live on the managed heap. A variable of a reference type holds a *reference* (essentially a pointer) to the object. When you assign a reference type to a new variable, you copy the reference — both variables now point at the same object:

```csharp
var list1 = new List<int> { 1, 2, 3 };
var list2 = list1;
list2.Add(4);
Console.WriteLine(list1.Count); // 4 — list1 and list2 point at the same object
```

```mermaid
flowchart LR
    subgraph valueTypes ["Value type: int a = 5; int b = a;"]
        a["a = 5"]
        b["b = 5<br/>(independent copy)"]
    end
    subgraph refTypes ["Reference type: list2 = list1"]
        list1["list1"] --> obj["List object<br/>{1,2,3,4}"]
        list2["list2"] --> obj
    end
```

*Assigning a value type copies the data; assigning a reference type copies the pointer, so both variables see the same mutation.*

`string` is a reference type, but it's **immutable** — once created, its content cannot change. Operations that appear to modify a string actually return a new string. This makes strings *behave* like value types in many practical ways, but the underlying mechanics are reference-type mechanics.

`record` types (covered in L02) add value-semantics equality on top of reference-type storage, which is a useful combination.

### Top-Level Statements

Since C# 9, you don't need a `class Program` with a `static void Main` to write a runnable program. You can just write executable statements at the top of a file:

```csharp
Console.WriteLine("Hello from top-level statements!");
```

The compiler synthesizes the boilerplate `Main` method behind the scenes. Only one file per project can use top-level statements — it implicitly becomes the entry point. This is what `dotnet new console` generates by default.

If you find top-level statements confusing and prefer explicit `Main`, you can always write it out:

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Hello from explicit Main!");
    }
}
```

Both compile to the same IL. Top-level statements are cleaner for small programs and teaching; explicit `Main` is sometimes preferred in large codebases where discoverability matters.

### The `dotnet` CLI Build/Run/Test Loop

Every day as a .NET developer, you'll cycle through a handful of CLI commands. These are the ones that matter at this level:

| Command | What it does |
|---|---|
| `dotnet new <template>` | Scaffold a new project from a template |
| `dotnet build` | Compile the project (or solution) |
| `dotnet run` | Build (if needed) and run the entry-point project |
| `dotnet run --project <path>` | Run a specific project when you're at the solution level |
| `dotnet test` | Build and run test projects |
| `dotnet add reference <path>` | Add a project-to-project reference |
| `dotnet add package <name>` | Add a NuGet package |
| `dotnet sln add <path>` | Add a project to the solution |
| `dotnet publish` | Produce deployment-ready output |

The `obj/` folder holds intermediate build artifacts (IL, generated code). The `bin/` folder holds the final output — the `.dll` and any supporting files. Both are generated and can always be deleted and rebuilt; never commit them to source control.

---

## The Workflow (Copy This)

Work through these steps yourself. Don't skip ahead; the point is to build intuition by doing each step and observing the output.

### Step 1 — Verify your SDK install

```bash
dotnet --version
dotnet --list-sdks
```

You should see a version number (8.x or higher is ideal). If not, install the SDK from [dot.net](https://dot.net) before continuing.

### Step 2 — Create the solution

```bash
mkdir LearnDotnet
cd LearnDotnet
dotnet new sln --name LearnDotnet
```

This creates `LearnDotnet.sln`. Open it in a text editor if you're curious — it's a text file with GUIDs. You won't edit it directly.

### Step 3 — Scaffold the console app

```bash
dotnet new console --name ConsoleApp --output src/ConsoleApp
dotnet sln add src/ConsoleApp/ConsoleApp.csproj
```

Explore what was created:

```
src/ConsoleApp/
  ConsoleApp.csproj
  Program.cs
```

Open `ConsoleApp.csproj`. It should look like the minimal file shown in the previous section. Open `Program.cs` — it will be a single `Console.WriteLine` statement.

Run it:

```bash
dotnet run --project src/ConsoleApp
```

You should see output in your terminal. Congratulations — you've completed the full build loop once.

### Step 4 — Understand the output

After the build, look at `src/ConsoleApp/bin/Debug/net8.0/` (the exact subfolder name reflects your target framework). You'll find:

- `ConsoleApp.dll` — the compiled IL assembly
- `ConsoleApp.runtimeconfig.json` — tells the runtime which version of .NET to use
- On Windows, `ConsoleApp.exe` — a thin native launcher that loads the runtime and calls into the `.dll`

The `.exe` is a convenience wrapper. The real code lives in the `.dll`.

### Step 5 — Create the class library

```bash
dotnet new classlib --name MathLib --output src/MathLib
dotnet sln add src/MathLib/MathLib.csproj
```

The template generates a `Class1.cs`. Rename it or replace its contents entirely — we'll write our own type.

### Step 6 — Write something in the library

Open `src/MathLib/Class1.cs` (or rename the file to `Calculator.cs` and update the class name accordingly). Replace its contents with:

```csharp
namespace MathLib;

public static class Calculator
{
    public static int Add(int a, int b) => a + b;

    public static int Multiply(int a, int b) => a * b;

    public static double CircleArea(double radius)
    {
        if (radius < 0)
            throw new ArgumentOutOfRangeException(nameof(radius), "Radius cannot be negative.");

        return Math.PI * radius * radius;
    }
}
```

Key things to notice:
- **File-scoped namespace** (`namespace MathLib;`) — the semicolon form, new since C# 10, avoids an extra level of indentation. It applies to the entire file.
- `public static class` — `static` means you can't instantiate it, only call its methods directly.
- The `=>` expression-bodied methods for `Add` and `Multiply` — single-expression methods don't need braces.
- `nameof(radius)` — produces the string `"radius"` at compile time. If you rename the parameter, `nameof` updates automatically. This is preferred over string literals.

### Step 7 — Add a project reference

The console app needs to know about the library:

```bash
dotnet add src/ConsoleApp/ConsoleApp.csproj reference src/MathLib/MathLib.csproj
```

Open `ConsoleApp.csproj` — you'll now see an `<ItemGroup>` containing a `<ProjectReference>`. This is how MSBuild knows to build `MathLib` first and make its output available to `ConsoleApp`.

### Step 8 — Use the library from the console app

Open `src/ConsoleApp/Program.cs` and replace its contents:

```csharp
using MathLib;

Console.WriteLine("=== Calculator Demo ===");

int sum = Calculator.Add(3, 7);
Console.WriteLine($"3 + 7 = {sum}");

int product = Calculator.Multiply(4, 6);
Console.WriteLine($"4 × 6 = {product}");

double area = Calculator.CircleArea(5.0);
Console.WriteLine($"Circle area (r=5): {area:F4}");

// Demonstrate value vs. reference semantics
int x = 10;
int y = x;
y = 99;
Console.WriteLine($"x={x}, y={y}"); // x is still 10

var numbers = new List<int> { 1, 2, 3 };
var alias = numbers;
alias.Add(4);
Console.WriteLine($"numbers.Count={numbers.Count}"); // 4 — same list
```

Run from the solution root:

```bash
dotnet run --project src/ConsoleApp
```

### Step 9 — Build the whole solution at once

```bash
dotnet build
```

Run this from the solution root (where `LearnDotnet.sln` lives). MSBuild resolves the dependency graph: `MathLib` compiles first, its output is copied into the right place, then `ConsoleApp` compiles referencing it. You never have to manage this order manually.

```mermaid
flowchart LR
    Sln["dotnet build<br/>(reads LearnDotnet.sln)"] --> MathLib["Compile MathLib<br/>(ProjectReference target)"]
    MathLib -->|"output copied in"| ConsoleApp["Compile ConsoleApp<br/>(references MathLib)"]
```

*MSBuild walks the `ProjectReference` graph and orders the build accordingly — you never declare the order yourself.*

### Step 10 — Add a test project (optional but recommended)

```bash
dotnet new xunit --name MathLib.Tests --output tests/MathLib.Tests
dotnet sln add tests/MathLib.Tests/MathLib.Tests.csproj
dotnet add tests/MathLib.Tests/MathLib.Tests.csproj reference src/MathLib/MathLib.csproj
```

Open `tests/MathLib.Tests/UnitTest1.cs` and replace it:

```csharp
using MathLib;

namespace MathLib.Tests;

public class CalculatorTests
{
    [Fact]
    public void Add_ReturnsSumOfTwoIntegers()
    {
        int result = Calculator.Add(3, 7);
        Assert.Equal(10, result);
    }

    [Fact]
    public void Multiply_ReturnsProduct()
    {
        int result = Calculator.Multiply(4, 6);
        Assert.Equal(24, result);
    }

    [Fact]
    public void CircleArea_NegativeRadius_Throws()
    {
        Assert.Throws<ArgumentOutOfRangeException>(() => Calculator.CircleArea(-1));
    }

    [Theory]
    [InlineData(0, 0)]
    [InlineData(1, Math.PI)]
    public void CircleArea_KnownValues_AreCorrect(double radius, double expected)
    {
        double result = Calculator.CircleArea(radius);
        Assert.Equal(expected, result, precision: 10);
    }
}
```

Run:

```bash
dotnet test
```

All tests should pass. xUnit's `[Fact]` marks a single test; `[Theory]` + `[InlineData]` runs the same test with different inputs. This pattern — parameterized tests — is something you'll use constantly.

---

## Produce the Artifact

By the end of this lesson your file tree should look like this:

```
LearnDotnet/
├── LearnDotnet.sln
├── src/
│   ├── ConsoleApp/
│   │   ├── ConsoleApp.csproj
│   │   └── Program.cs
│   └── MathLib/
│       ├── MathLib.csproj
│       └── Calculator.cs
└── tests/
    └── MathLib.Tests/
        ├── MathLib.Tests.csproj
        └── CalculatorTests.cs
```

The deliverable is a running build. You should be able to:

1. `dotnet build` from the root with zero errors
2. `dotnet run --project src/ConsoleApp` and see the calculator output
3. `dotnet test` with all tests passing
4. Answer these questions out loud (or in writing):
   - What is `ConsoleApp.dll` and why does it exist alongside `ConsoleApp.exe`?
   - What would happen if you changed `OutputType` from `Exe` to `Library` in `ConsoleApp.csproj`?
   - Why did MathLib compile before ConsoleApp, and how does MSBuild know that?
   - What is the difference between the `obj/` and `bin/` directories?

If you can answer all four, you've got the foundation.

---

## Pitfalls

### Pitfall 1: Editing the wrong file

**Symptom:** You change code and `dotnet run` doesn't reflect the change.

**Cause:** You opened a file in `obj/` or `bin/` by accident, or you're running the wrong project.

**Fix:** Always edit files under `src/` or `tests/`. The `obj/` and `bin/` directories are generated. If in doubt, `dotnet clean` removes generated output and forces a full rebuild on the next `dotnet build`.

---

### Pitfall 2: `dotnet run` at the solution level without `--project`

**Symptom:** Error along the lines of "Specify which project to run" or it picks the wrong one.

**Cause:** When multiple projects exist in the solution, `dotnet run` doesn't know which one to use if you don't tell it.

**Fix:** Always use `dotnet run --project src/ConsoleApp` when running from the solution root. Alternatively, `cd` into the project directory first — `dotnet run` without `--project` works fine from inside a single project directory.

---

### Pitfall 3: Forgetting to add the project to the solution

**Symptom:** You create a project with `dotnet new` but `dotnet build` at the solution level doesn't include it, or `dotnet test` doesn't find it.

**Cause:** `dotnet new` creates the project but doesn't register it in the `.sln`.

**Fix:** Always follow `dotnet new` with `dotnet sln add <path-to-csproj>`. Make it a habit.

---

### Pitfall 4: Mutating through an alias without realizing it

**Symptom:** A list or object changes in a place you didn't expect; debugging reveals two variables both pointing at the same instance.

**Cause:** Reference semantics. Assigning a reference type doesn't copy the object.

**Fix:** If you need an independent copy of a list, use `.ToList()` or the collection's copy constructor. For your own classes, explicitly implement a copy or use `record` types with `with` expressions (covered in L02).

---

### Pitfall 5: Target framework mismatch

**Symptom:** A NuGet package installs but APIs are missing; or a `ProjectReference` fails to build because the two projects target incompatible frameworks.

**Cause:** You have `net6.0` in one project and `net8.0` in another, or you're using an API that was introduced in a later framework version.

**Fix:** In a new solution, use the same target framework moniker (TFM) across all projects. Check the current supported TFMs at [learn.microsoft.com](https://learn.microsoft.com/dotnet/standard/frameworks). When a library targets a *lower* version than a consuming app, that's fine (backward-compatible). The reverse is the problem.

---

### Pitfall 6: `Nullable` warnings treated as noise

**Symptom:** The compiler flags nullable warnings on every other line; you suppress them all with `!` (the null-forgiving operator) to make it stop.

**Cause:** The nullable reference type system is unfamiliar, and suppressing warnings feels like the easy path.

**Fix:** Don't suppress. Pay attention. Nullable warnings in C# are telling you that a code path exists where you dereference something that might be null. That's a real bug waiting to happen. When you're uncertain, ask "could this actually be null at runtime?" If yes, handle it. If no, and you're certain, *then* use `!` — but with intent, not habit. We revisit this deeply in L02.

---

### Pitfall 7: Committing `bin/` and `obj/`

**Symptom:** Your repository becomes enormous; teammates get confusing merge conflicts in generated files.

**Cause:** No `.gitignore` set up.

**Fix:** Run `dotnet new gitignore` in the solution root (or use the standard Visual Studio `.gitignore` from GitHub's template repo). This generates a `.gitignore` that excludes `bin/`, `obj/`, and other generated artifacts. Do this before your first commit.

---

## Terms Used

**Assembly** — A `.dll` (or `.exe` on Windows) file containing compiled IL code plus metadata about the types it defines. The unit of deployment and versioning in .NET.

**CLR (Common Language Runtime)** — The virtual machine that hosts .NET programs. Responsible for memory management (garbage collection), type safety, JIT compilation, and exception handling.

**csproj** — The XML project file that describes a C# project to MSBuild. In SDK-style format, it's minimal — a few properties plus any explicit package and project references.

**File-scoped namespace** — The `namespace Foo.Bar;` syntax (with a semicolon, no braces) that applies a namespace to an entire file. Introduced in C# 10.

**IL (Intermediate Language)** — The platform-neutral bytecode that Roslyn compiles C# into. Also called CIL (Common Intermediate Language) or MSIL.

**ImplicitUsings** — A project property that causes the SDK to auto-generate global `using` directives for the most common namespaces, reducing boilerplate in every file.

**JIT (Just-In-Time compiler)** — The component of the CLR that translates IL into native machine code at runtime, on first call per method.

**MSBuild** — Microsoft's build engine. The `dotnet build` command drives MSBuild, which reads `.csproj` and `.sln` files, resolves the dependency graph, and invokes the compiler.

**Namespace** — A hierarchical grouping for type names, preventing collisions between libraries. `System.IO.File` and `Acme.Storage.File` can both exist.

**Nullable reference types** — A compiler feature (enabled by `<Nullable>enable</Nullable>`) that tracks which reference types can be null and warns when you might dereference null unsafely.

**NuGet** — The .NET package manager. Packages are downloaded from nuget.org and referenced in `.csproj` files via `<PackageReference>`.

**ProjectReference** — A `<ProjectReference>` element in a `.csproj` that declares a dependency on another project within the same solution. MSBuild uses these to determine build order.

**Reference type** — A type (`class`, `string`, arrays) whose variable holds a reference to a heap-allocated object. Assignment copies the reference, not the object.

**Roslyn** — The open-source C# (and VB.NET) compiler used by the .NET SDK. It produces IL from your source files.

**SDK-style project** — The modern `.csproj` format introduced with .NET Core. Includes all `.cs` files by default; properties are minimal; everything else is convention-driven.

**Solution (.sln)** — A container file that groups multiple `.csproj` projects. `dotnet build` at the solution level builds all of them in dependency order.

**Target Framework Moniker (TFM)** — A string like `net8.0` that identifies which version of .NET and its APIs your project compiles against.

**Top-level statements** — A C# 9+ feature allowing executable statements directly at the file level, without wrapping them in a `class` and `Main` method. Only one file per project may use them.

**Value type** — A type (`int`, `struct`, `enum`) whose variable holds its data directly. Assignment copies the data.

**`using` directive** — Brings a namespace into scope so its types can be referenced by short name. Can also be used for aliases (`using Alias = Some.Long.Type`) and `using static` for importing static members.

---

## Going Deeper

You now have a mental model of the build loop and C#'s fundamental type system. The natural next question is: how do you write C# that reads the way experienced .NET teams actually write it today?

**What to study next:**

- **Records** — value-object types that give you immutability and structural equality with very little code. The syntax is `record Person(string Name, int Age);` and they pair well with the nullable system you just turned on.
- **Pattern matching and switch expressions** — the modern replacement for cascading `if/else if` chains. A switch expression is an expression (has a value, can be assigned), not a statement.
- **`string` interpolation vs. `StringBuilder`** — when `$"Hello {name}"` is fine and when repeated concatenation in a loop silently allocates megabytes.
- **Nullable analysis in practice** — the `?` annotation on types, the `??` and `?.` operators, and how to design APIs that make null implicit in the type signature rather than in documentation comments.

**Bridge to L02:** L02 (Modern C# Idioms) takes the code you just wrote and reshapes it — same behavior, but using records, switch expressions, and a clean nullable-enabled build where every remaining warning is a deliberate decision. The goal is to move from "C# that compiles" to "C# that current .NET teams would recognize as idiomatic."
