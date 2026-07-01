# Control Flow, Methods, and Clean Classes
> **Shape your code, not just your logic**: Turn isolated syntax into well-structured programs where every method does one thing, every class hides its state, and enums replace raw constants.

**Tier:** Beginner  ·  **Lesson handle:** A multi-package CLI unit converter using an enum for conversion modes, overloaded conversion methods, private fields, and a deliberate demonstration of pass-by-value.

---

## Intuition

Think of a well-run restaurant kitchen. The chef doesn't walk out to greet guests, take orders, and also mop the floor. There's a strict division: the front-of-house manages interaction, the kitchen manages food, the dishwasher manages cleanup. Each person has a single responsibility and talks to the others only through agreed-upon channels — you don't reach into the kitchen and stir someone else's pot.

That's what this lesson is about. In rung 1 you learned how Java's type system works and what a class looks like on the inside. Now you learn how to shape classes into well-behaved citizens:

- **Methods** that do exactly one thing and don't surprise you.
- **Access modifiers** that act as the kitchen door — the public interface is narrow and intentional; the implementation is hidden.
- **Enums** that replace "magic numbers" and `String` constants with first-class types the compiler can reason about.
- **Control flow** that's legible rather than clever.
- **Pass-by-value** semantics that work the same everywhere — once you understand it, you stop fighting it.

The handle for this rung is a small command-line unit converter. It's intentionally boring, because boring problems let you focus on structure rather than domain logic.

---

## What's actually happening

### Control flow: the full picture

Java's control structures are nearly identical to C and C#, but a few details matter.

**`if` / `else if` / `else`** — the workhorse. The condition must be a `boolean` (not an `int` — Java refuses `if (x)` when `x` is an `int`).

```java
if (celsius < -273.15) {
    throw new IllegalArgumentException("Below absolute zero: " + celsius);
} else if (celsius == 0.0) {
    System.out.println("Freezing point");
} else {
    System.out.println("Temperature: " + celsius + " °C");
}
```

**`switch` statements** come in the classic fall-through form and the modern expression form. Prefer the expression form (introduced in modern Java) when each branch produces a value:

```java
// Classic — requires break to prevent fall-through (a notorious footgun)
switch (mode) {
    case CELSIUS_TO_FAHRENHEIT:
        result = c * 9.0 / 5.0 + 32;
        break;
    case FAHRENHEIT_TO_CELSIUS:
        result = (f - 32) * 5.0 / 9.0;
        break;
    default:
        throw new IllegalArgumentException("Unknown mode");
}

// Modern switch expression — exhaustive, no fall-through, each arm is a ->
double result = switch (mode) {
    case CELSIUS_TO_FAHRENHEIT -> celsius * 9.0 / 5.0 + 32;
    case FAHRENHEIT_TO_CELSIUS -> (fahrenheit - 32) * 5.0 / 9.0;
};
```

The modern form is safer and more expressive. When every enum constant is covered, the compiler does not require a `default` — if you later add a new enum constant and forget to handle it, the compiler tells you.

**Loops** — `for`, `while`, `do-while`, and the enhanced for-each:

```java
// Classic for — use when you need the index
for (int i = 0; i < args.length; i++) {
    System.out.println(args[i]);
}

// Enhanced for — use when you don't need the index
for (String arg : args) {
    System.out.println(arg);
}

// While — use when the termination condition isn't count-based
while (scanner.hasNextLine()) {
    process(scanner.nextLine());
}
```

The `break` and `continue` keywords work as in most languages. Use them sparingly; nested loops with breaks are a readability hazard.

---

### Methods: signatures, overloading, and varargs

A method signature in Java is the method's name plus the types of its parameters (not the return type). Two methods with the same name but different parameter types are **overloaded** — the compiler picks the right one at compile time based on the argument types.

```java
// Three overloads — same name, different signatures
public double convert(double value, ConversionMode mode) { ... }
public double convert(int value, ConversionMode mode) { ... }        // int version
public double convert(double value, ConversionMode mode, int decimals) { ... }
```

Overloading is useful when you're doing conceptually the same operation on different input shapes. Misuse it when you're doing different things — that's a different method name, not an overload.

**Varargs** (`...`) let a method accept a variable number of arguments of the same type. Under the hood, Java wraps them in an array:

```java
public static double average(double... values) {
    if (values.length == 0) return 0.0;
    double sum = 0;
    for (double v : values) sum += v;
    return sum / values.length;
}

// Callers can pass any number of doubles:
average(1.0, 2.0, 3.0);
average(98.6);
average();           // empty — values.length == 0
```

Rules: varargs must be the last parameter; a method can have at most one varargs parameter.

---

### Pass-by-value: the one rule that breaks beginners

Java has exactly one argument-passing mechanism: **pass-by-value**. Always. No exceptions.

The confusion arises because "the value" of an object variable is a *reference* (think: a card with the object's address on it), not the object itself.

```java
// Example 1: primitive — value is copied, caller's variable unchanged
void doubleIt(int x) {
    x = x * 2;   // modifies local copy only
}
int n = 5;
doubleIt(n);
System.out.println(n);  // still 5

// Example 2: object — the reference is copied, but both copies point at the same object
void appendBang(StringBuilder sb) {
    sb.append("!");   // mutates the object — visible to caller
}
StringBuilder s = new StringBuilder("Hello");
appendBang(s);
System.out.println(s);  // "Hello!" — the object was mutated

// Example 3: reassigning the parameter doesn't affect the caller
void replaceRef(StringBuilder sb) {
    sb = new StringBuilder("brand new");  // only rebinds local copy of reference
}
StringBuilder s2 = new StringBuilder("original");
replaceRef(s2);
System.out.println(s2);  // "original" — caller's reference still points at the original object
```

The mental model: imagine the caller writes the address on a sticky note and gives you a *copy* of that note. You can go to that address and rearrange the furniture (mutate the object), and the caller sees the rearrangement. But if you throw away your sticky note and write a new address on it, you haven't changed the caller's note at all.

This rule never changes in Java. Internalize examples 2 and 3 — the confusion always lives at the boundary between "I mutated the object" vs. "I rebound the reference."

---

### Access modifiers and encapsulation

Java has four access levels. You'll use two constantly and touch the others occasionally:

| Modifier | Accessible from |
|---|---|
| `private` | This class only |
| *(package-private, no keyword)* | Any class in the same package |
| `protected` | Same package + subclasses |
| `public` | Anywhere |

**Encapsulation** means making fields `private` and exposing only the behavior that genuinely belongs in the public contract. The goal isn't ceremony — it's changeability. When a field is `private`, you can rename it, change its type, or compute it on the fly without breaking any caller. When it's `public`, every caller is a hostage to your current implementation.

```java
// Bad — field is public; callers depend on it directly
public class Temperature {
    public double celsius;  // callers can set -500_000.0 and nobody stops them
}

// Good — field is private; behavior is enforced
public class Temperature {
    private double celsius;

    public Temperature(double celsius) {
        if (celsius < -273.15) {
            throw new IllegalArgumentException("Below absolute zero");
        }
        this.celsius = celsius;
    }

    public double getCelsius() { return celsius; }

    public double toFahrenheit() { return celsius * 9.0 / 5.0 + 32; }
}
```

The second version lets you add validation, change the storage format (store as Kelvin internally, expose Celsius), or add caching — all without touching a single caller.

**Getters vs. behavior**: notice `toFahrenheit()` above is a *behavior* method, not a "getFahrenheit" getter that returns a raw field. Prefer behavior methods when possible. Getters are fine but they're a yellow flag that you might be leaking implementation details.

---

### Packages and visibility

A **package** is a namespace — a folder-based grouping of related classes. The convention is reverse-domain-name: `com.example.converter`. The declaration goes at the very top of the file, before imports:

```java
package com.example.converter.model;

public class ConversionRequest { ... }
```

Packages serve two purposes:
1. **Namespacing** — `com.example.model.User` and `com.thirdparty.model.User` can coexist.
2. **Package-private visibility** — classes and members with no access modifier are visible within the package but hidden outside. This is a useful middle ground between `private` (too tight) and `public` (too loose).

For a small CLI project, two packages are enough: one for the model/logic (`model`) and one for the entry point and CLI parsing (`cli`). The model package should not know the CLI package exists.

---

### Enums as full classes

In C or older Java, you'd use integer constants to represent modes:

```java
public static final int MODE_C_TO_F = 0;
public static final int MODE_F_TO_C = 1;
public static final int MODE_KG_TO_LBS = 2;
// caller can pass 42 and you have no compile-time protection
```

Java enums fix this completely. An enum is a class whose instances are fixed and known at compile time:

```java
public enum ConversionMode {
    CELSIUS_TO_FAHRENHEIT,
    FAHRENHEIT_TO_CELSIUS,
    KILOGRAMS_TO_POUNDS,
    POUNDS_TO_KILOGRAMS;
}
```

But enums in Java are real classes. They can have fields, constructors, and methods:

```java
public enum ConversionMode {
    CELSIUS_TO_FAHRENHEIT("°C → °F"),
    FAHRENHEIT_TO_CELSIUS("°F → °C"),
    KILOGRAMS_TO_POUNDS("kg → lbs"),
    POUNDS_TO_KILOGRAMS("lbs → kg");

    private final String label;

    // Constructor is always private (even without the keyword)
    ConversionMode(String label) {
        this.label = label;
    }

    public String getLabel() { return label; }
}
```

Enums give you:
- **Type safety**: a `ConversionMode` parameter can't receive a stray integer.
- **Exhaustive switching**: the compiler warns when you add a constant but forget a switch arm.
- **Built-in utilities**: `ConversionMode.values()` returns all constants; `ConversionMode.valueOf("CELSIUS_TO_FAHRENHEIT")` parses a string.
- **Identity**: `mode == ConversionMode.CELSIUS_TO_FAHRENHEIT` works correctly (enum constants are singletons).

This is the rung where enums stop feeling like a minor convenience and start feeling like the obvious right tool.

---

### Basic I/O with the standard library

For a CLI, you'll read from `System.in` and write to `System.out`. The standard idiom for line-based input is `Scanner`:

```java
import java.util.Scanner;

Scanner scanner = new Scanner(System.in);
while (scanner.hasNextLine()) {
    String line = scanner.nextLine().trim();
    // parse and process
}
scanner.close();  // or use try-with-resources (covered in rung 3)
```

For output, `System.out.println` for a full line, `System.out.printf` for formatted output:

```java
System.out.printf("%.2f %s = %.2f %s%n", inputValue, fromUnit, result, toUnit);
// %.2f — floating point, 2 decimal places
// %s   — string
// %n   — platform-appropriate newline
```

`System.err` is for error messages — it's a separate stream from `System.out`, so errors don't mix with normal output when the program is piped.

---

## The workflow (copy this)

Follow these steps in order to build the artifact from scratch.

**1. Lay out the package structure before writing a line of code.**

Decide what belongs where. For this project:
- `com.example.converter.model` — `ConversionMode` enum, `Converter` class
- `com.example.converter.cli` — `Main` class, `CliParser` class

Write each source file in the matching directory path. The directory path must mirror the package name: `src/com/example/converter/model/ConversionMode.java`.

**2. Define the enum first.**

The enum is the vocabulary the rest of the program speaks. Defining it first forces you to name the modes precisely before you implement anything.

Add a `label` field and a static `fromArg` method that maps a CLI string to a constant. This keeps CLI parsing logic out of your model classes.

**3. Write the `Converter` class with private state and public behavior.**

The converter's job is arithmetic — it knows nothing about the CLI. Its fields (if any) are `private`. Its methods take inputs and return outputs; they do not print to the console.

Write at least two overloads of the conversion method: one that takes a `double`, and one that takes a formatted `String` (and parses it internally). This gives you a concrete reason to use overloading rather than inventing one artificially.

**4. Write the `CliParser` class.**

This class reads arguments from `String[] args` or from `Scanner`. It knows about the CLI but delegates all arithmetic to `Converter`. It should not contain any conversion formulas.

**5. Write `Main`.**

`Main.main()` should be short: create a parser, parse the input, call the converter, print the result. It orchestrates; it does not calculate.

**6. Write a deliberate pass-by-value demonstration.**

Add a small static method in `Main` or a dedicated `Demo` class that shows all three cases: primitive copy, object mutation through a copied reference, and failed rebind. Print before and after. Run it. The output will be more convincing than any explanation.

**7. Compile and run from the command line (not just your IDE).**

```
javac -d out src/com/example/converter/model/*.java \
             src/com/example/converter/cli/*.java
java -cp out com.example.converter.cli.Main 100 c-to-f
```

Compiling by hand at least once forces you to understand what the classpath and the `-d` flag actually do.

---

## Produce the artifact

Below is the full skeleton. Fill in the blanks marked `// TODO`.

### `src/com/example/converter/model/ConversionMode.java`

```java
package com.example.converter.model;

public enum ConversionMode {
    CELSIUS_TO_FAHRENHEIT("°C", "°F"),
    FAHRENHEIT_TO_CELSIUS("°F", "°C"),
    KILOGRAMS_TO_POUNDS("kg", "lbs"),
    POUNDS_TO_KILOGRAMS("lbs", "kg");

    private final String fromUnit;
    private final String toUnit;

    ConversionMode(String fromUnit, String toUnit) {
        this.fromUnit = fromUnit;
        this.toUnit = toUnit;
    }

    public String getFromUnit() { return fromUnit; }
    public String getToUnit()   { return toUnit; }

    /**
     * Maps a CLI argument string to a mode.
     * Accepted forms: "c-to-f", "f-to-c", "kg-to-lbs", "lbs-to-kg"
     * (case-insensitive).
     */
    public static ConversionMode fromArg(String arg) {
        return switch (arg.toLowerCase()) {
            case "c-to-f"    -> CELSIUS_TO_FAHRENHEIT;
            case "f-to-c"    -> FAHRENHEIT_TO_CELSIUS;
            case "kg-to-lbs" -> KILOGRAMS_TO_POUNDS;
            case "lbs-to-kg" -> POUNDS_TO_KILOGRAMS;
            default -> throw new IllegalArgumentException(
                "Unknown conversion: '" + arg + "'. "
                + "Use: c-to-f, f-to-c, kg-to-lbs, lbs-to-kg"
            );
        };
    }

    @Override
    public String toString() {
        return fromUnit + " → " + toUnit;
    }
}
```

### `src/com/example/converter/model/Converter.java`

```java
package com.example.converter.model;

/**
 * Pure conversion logic. No I/O, no state — just math.
 */
public class Converter {

    // Private constructor: this class is a collection of stateless operations.
    // No instance is needed. (You'll learn a cleaner way in rung 5 with static utility
    // classes or in later rungs with interfaces.)
    private Converter() {}

    /**
     * Overload 1: accepts a parsed double.
     */
    public static double convert(double value, ConversionMode mode) {
        return switch (mode) {
            case CELSIUS_TO_FAHRENHEIT -> value * 9.0 / 5.0 + 32;
            case FAHRENHEIT_TO_CELSIUS -> (value - 32) * 5.0 / 9.0;
            case KILOGRAMS_TO_POUNDS   -> value * 2.20462;
            case POUNDS_TO_KILOGRAMS   -> value / 2.20462;
        };
        // Note: no default needed — the switch is exhaustive over the enum.
        // If you add a new ConversionMode constant later, the compiler will
        // flag this switch as incomplete.
    }

    /**
     * Overload 2: accepts a String, parses it, then delegates to overload 1.
     * Illustrates overloading as "same operation, different input shape."
     */
    public static double convert(String valueStr, ConversionMode mode) {
        double value;
        try {
            value = Double.parseDouble(valueStr);
        } catch (NumberFormatException e) {
            throw new IllegalArgumentException(
                "Not a valid number: '" + valueStr + "'", e
            );
        }
        return convert(value, mode);  // delegates to the double overload
    }

    /**
     * Overload 3: accepts multiple values and returns their converted averages.
     * Demonstrates varargs.
     */
    public static double convertAverage(ConversionMode mode, double... values) {
        if (values.length == 0) {
            throw new IllegalArgumentException("At least one value required");
        }
        double sum = 0;
        for (double v : values) {
            sum += convert(v, mode);
        }
        return sum / values.length;
    }

    /**
     * Pass-by-value demonstration. Call this from main and observe the output.
     */
    public static void demonstratePassByValue() {
        System.out.println("=== Pass-by-value demonstration ===");

        // Case 1: primitive — the value is copied; caller unchanged
        int original = 10;
        tryToDoubleIt(original);
        System.out.println("After tryToDoubleIt: " + original);  // still 10

        // Case 2: object mutation — the reference is copied, but both
        //         copies point at the same StringBuilder object
        StringBuilder sb = new StringBuilder("hello");
        appendBang(sb);
        System.out.println("After appendBang: " + sb);  // "hello!"

        // Case 3: rebinding the parameter — caller's reference is unaffected
        StringBuilder sb2 = new StringBuilder("original");
        tryToReplace(sb2);
        System.out.println("After tryToReplace: " + sb2);  // "original"

        System.out.println("===================================");
    }

    private static void tryToDoubleIt(int x) {
        x = x * 2;  // only the local copy changes
    }

    private static void appendBang(StringBuilder sb) {
        sb.append("!");  // mutates the object both caller and callee see
    }

    private static void tryToReplace(StringBuilder sb) {
        sb = new StringBuilder("brand new");  // rebinds only the local copy
    }
}
```

### `src/com/example/converter/cli/CliParser.java`

```java
package com.example.converter.cli;

import com.example.converter.model.ConversionMode;

/**
 * Parses and validates command-line arguments.
 * Knows about the CLI; knows nothing about conversion arithmetic.
 */
public class CliParser {

    private final String[] args;

    public CliParser(String[] args) {
        this.args = args;
    }

    /**
     * Returns true if the invocation looks like a demo request.
     */
    public boolean isDemoRequest() {
        return args.length == 1 && args[0].equalsIgnoreCase("--demo");
    }

    /**
     * Returns true if the user asked for help.
     */
    public boolean isHelpRequest() {
        return args.length == 0
            || args[0].equalsIgnoreCase("--help")
            || args[0].equalsIgnoreCase("-h");
    }

    /**
     * Parses the value argument (args[0]) as a double.
     * @throws IllegalArgumentException if the argument is malformed.
     */
    public double parseValue() {
        if (args.length < 2) {
            throw new IllegalArgumentException("Usage: converter <value> <mode>");
        }
        try {
            return Double.parseDouble(args[0]);
        } catch (NumberFormatException e) {
            throw new IllegalArgumentException(
                "Expected a number, got: '" + args[0] + "'"
            );
        }
    }

    /**
     * Parses the mode argument (args[1]) as a ConversionMode.
     * @throws IllegalArgumentException if the mode is unrecognized.
     */
    public ConversionMode parseMode() {
        if (args.length < 2) {
            throw new IllegalArgumentException("Usage: converter <value> <mode>");
        }
        return ConversionMode.fromArg(args[1]);
    }
}
```

### `src/com/example/converter/cli/Main.java`

```java
package com.example.converter.cli;

import com.example.converter.model.Converter;
import com.example.converter.model.ConversionMode;

public class Main {

    public static void main(String[] args) {
        CliParser parser = new CliParser(args);

        if (parser.isHelpRequest()) {
            printHelp();
            return;
        }

        if (parser.isDemoRequest()) {
            Converter.demonstratePassByValue();
            return;
        }

        try {
            double value  = parser.parseValue();
            ConversionMode mode = parser.parseMode();
            double result = Converter.convert(value, mode);

            System.out.printf("%.4f %s = %.4f %s%n",
                value,  mode.getFromUnit(),
                result, mode.getToUnit());

        } catch (IllegalArgumentException e) {
            System.err.println("Error: " + e.getMessage());
            printHelp();
            System.exit(1);
        }
    }

    private static void printHelp() {
        System.out.println("Usage: converter <value> <mode>");
        System.out.println("       converter --demo");
        System.out.println();
        System.out.println("Modes:");
        for (ConversionMode mode : ConversionMode.values()) {
            System.out.printf("  %-12s  %s%n",
                mode.name().toLowerCase().replace('_', '-'),
                mode);
        }
        System.out.println();
        System.out.println("Examples:");
        System.out.println("  converter 100 c-to-f    →  100.0000 °C = 212.0000 °F");
        System.out.println("  converter 70  f-to-c    →  70.0000 °F = 21.1111 °C");
        System.out.println("  converter 80  kg-to-lbs →  80.0000 kg = 176.3696 lbs");
    }
}
```

### Compile and run

```bash
# From the project root
mkdir -p out

javac -d out \
  src/com/example/converter/model/ConversionMode.java \
  src/com/example/converter/model/Converter.java \
  src/com/example/converter/cli/CliParser.java \
  src/com/example/converter/cli/Main.java

# Convert 100 degrees Celsius to Fahrenheit
java -cp out com.example.converter.cli.Main 100 c-to-f

# See the pass-by-value demonstration
java -cp out com.example.converter.cli.Main --demo

# Print help (modes list is generated from the enum, not hardcoded)
java -cp out com.example.converter.cli.Main --help
```

Expected output for `--demo`:

```
=== Pass-by-value demonstration ===
After tryToDoubleIt: 10
After appendBang: hello!
After tryToReplace: original
===================================
```

Read each line and make sure you can explain it without looking at the code.

### Extend it yourself

Once the base program compiles and runs, try these extensions before moving on:

1. Add a `MILES_TO_KILOMETERS` / `KILOMETERS_TO_MILES` pair to `ConversionMode`. Notice that the `switch` in `Converter.convert()` immediately flags as incomplete until you add the new arms. This is the exhaustiveness guarantee in action.

2. Add a `convertAverage` command that accepts multiple values:
   ```
   java -cp out com.example.converter.cli.Main avg c-to-f 0 100 37
   ```
   Wire it to `Converter.convertAverage()`.

3. Add a `--precision N` flag that controls how many decimal places to print. Put the parsing logic in `CliParser` and the formatting in `Main`. Notice that `Converter` doesn't change at all — it never should, because it's not responsible for display.

---

## Pitfalls

### Pitfall 1: Switch fall-through in the classic form

```java
// WRONG — missing break; FAHRENHEIT_TO_CELSIUS falls into default
switch (mode) {
    case CELSIUS_TO_FAHRENHEIT:
        result = celsius * 9.0 / 5.0 + 32;
        // forgot break!
    case FAHRENHEIT_TO_CELSIUS:
        result = (fahrenheit - 32) * 5.0 / 9.0;
        break;
    default:
        throw new RuntimeException("unknown");
}
```

Fix: use the modern switch expression with `->` arrows. Fall-through is impossible in the arrow form.

---

### Pitfall 2: Thinking reassigning a parameter changes the caller's variable

```java
void replaceString(String s) {
    s = "new value";  // does NOT change the caller's variable
}
String x = "old";
replaceString(x);
System.out.println(x);  // "old"
```

This trips people up because `String` is an object. But Java still passes the reference by value. `s = "new value"` rebinds the local copy of the reference; it doesn't affect what `x` points to. If you need a method to "return" a modified value, use a `return` statement.

---

### Pitfall 3: Public fields

```java
// BAD
public class Request {
    public double value;        // nothing stops a caller setting this to NaN
    public ConversionMode mode; // nothing stops this being null
}
```

Make fields `private`. Expose them via constructor parameters (validated) or behavior methods. The extra keystrokes pay off the first time you need to add validation without changing every call site.

---

### Pitfall 4: Enums parsed with string constants instead of `valueOf` or a custom method

```java
// FRAGILE — typos at call sites compile fine
if (modeStr.equals("CELSIUS_TO_FAHRENHEIT")) { ... }

// BETTER — but throws a non-descriptive IllegalArgumentException on bad input
ConversionMode mode = ConversionMode.valueOf(modeStr.toUpperCase());

// BEST — custom method with clear error message and accepts user-facing strings
ConversionMode mode = ConversionMode.fromArg(modeStr);
```

Write a `fromArg` (or `fromString`) factory method on your enum. It centralizes parsing and lets you accept human-friendly input (`"c-to-f"`) rather than forcing callers to know Java's internal constant names.

---

### Pitfall 5: Logic in `Main`

```java
// BAD — main does arithmetic
public static void main(String[] args) {
    double celsius = Double.parseDouble(args[0]);
    double fahrenheit = celsius * 9.0 / 5.0 + 32;  // conversion formula in main!
    System.out.println(fahrenheit);
}
```

`Main` should orchestrate: parse, delegate, output. Any formula in `Main` is a sign that some logic belongs in a model class. The payoff: if you add a GUI or a REST API later, you import the model classes and ignore `Main` entirely.

---

### Pitfall 6: Catching `Exception` too broadly

```java
// BAD — catches everything, hides real bugs
try {
    double result = Converter.convert(value, mode);
    System.out.println(result);
} catch (Exception e) {
    System.err.println("Something went wrong");
}
```

Catch the narrowest exception type that makes sense. `IllegalArgumentException` is for bad input; `NumberFormatException` is for unparseable numbers. Catching `Exception` swallows null pointer bugs, logic errors, and out-of-memory errors with the same "something went wrong" message. Rung 3 covers exception design in depth.

---

### Pitfall 7: Overloading on return type

Java does not support overloading on return type alone:

```java
// DOES NOT COMPILE — same name and parameter types, different return type only
public double convert(double value, ConversionMode mode) { ... }
public int    convert(double value, ConversionMode mode) { ... }  // compile error
```

Overloads must differ in their parameter types or count. If you need both a `double` and an `int` result, use different method names (`convertToInt`) or let the caller cast.

---

## Terms used

**Access modifier** — A keyword (`public`, `protected`, `private`, or absent) that controls which code can see a class, method, or field. The absent case is called *package-private*.

**Encapsulation** — The practice of hiding implementation details behind a narrow, intentional public interface, typically by making fields `private` and exposing behavior through methods.

**Enum** — A Java type whose complete set of instances is defined at compile time as named constants. Enums in Java are full classes with fields, constructors, and methods.

**Exhaustive switch** — A switch expression (or, in rung 6, a pattern-matching switch) where every possible input value is covered. When switching over an enum with `->` arrows and no `default`, the compiler enforces exhaustiveness.

**Fall-through** — The behavior in a classic `switch` statement where execution continues into the next case's body when `break` is absent. The arrow-form switch expression eliminates fall-through.

**Method overloading** — Defining multiple methods with the same name but different parameter types or counts. The compiler selects the correct overload at compile time.

**Method signature** — The combination of a method's name and its parameter types (not the return type). Signatures must be unique within a class.

**Package** — A named namespace grouping related classes. Declared with `package` at the top of a source file; maps to a directory path on disk.

**Package-private** — The default visibility when no access modifier is written. The member is visible to all classes in the same package and invisible outside it.

**Pass-by-value** — Java's single argument-passing mechanism. The value of the argument expression is copied into the parameter. For primitives, the primitive value is copied. For objects, the *reference* (address of the object) is copied — not the object itself.

**Varargs** — A special parameter syntax (`Type... name`) that lets a method accept zero or more arguments of the same type. The compiler collects them into an array. Varargs must be the last parameter.

**`System.out` / `System.err`** — The standard output and standard error streams, respectively. Write normal output to `System.out`; write error messages to `System.err` so that piping and redirection work correctly.

---

## Going deeper

**To solidify this rung:**
- Read *Effective Java* (Bloch) items on overloading (item 52), minimizing accessibility (item 15), and using enums (items 34–38). These are the canonical treatment of the topics in this lesson.
- Experiment with package-private classes: write a class without any access modifier and verify that classes outside the package genuinely cannot see it.
- Add a `--interactive` mode that uses `Scanner` to read conversions in a loop until the user types `quit`. This gives you real practice with `while` loops and `Scanner`.

**Bridge to rung 3:** Your converter's `fromArg` throws `IllegalArgumentException` when it receives an unknown mode. That's appropriate for programming errors, but what about user errors versus internal errors? How should the program distinguish between "the user typed `c-to-z` by accident" and "the converter encountered a null mode because of a bug"? Rung 3 — *Interfaces, Inheritance, and Exceptions* — introduces the exception hierarchy, checked vs. unchecked exceptions, and the `try-with-resources` pattern that keeps resource cleanup from being accidentally skipped. It also shows you how to program to abstractions (`interface`) rather than implementations, so that your converter could swap in a different engine without the CLI knowing.
