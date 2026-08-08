# Modern Java: Records, Sealed Types, and Pattern Matching
> **The compiler as your co-author**: model your domain as closed, typed, exhaustive — and let the compiler prove you handled every case.

**Tier:** Intermediate  ·  **Lesson handle:** Model a closed domain as a `sealed` interface with `record` implementations, then write an exhaustive `switch` expression with pattern matching that the compiler itself verifies is complete.

---

## Intuition

Imagine you are designing a vending machine that can dispense exactly four things: a drink, a snack, a combo, or nothing (sold out). There is no fifth option. The machine does not accept mystery inputs. If someone writes the code to handle what the machine returns, they must handle all four possibilities — not three, not "three plus a catch-all default" that silently swallows future bugs.

Before modern Java, expressing this guarantee was painful. You would reach for an abstract class hierarchy, write a half-dozen boilerplate methods (`equals`, `hashCode`, `toString`, constructors), and then, in the switch that consumed the hierarchy, you would be forced to add a `default` branch even when you had genuinely covered every case. The compiler could not tell. It just knew there was a class hierarchy, open to the world, and it could not assume someone hadn't subclassed `VendingResult` in another package.

Modern Java gives you three interlocking features that together solve this:

1. **Records** — declare a transparent data carrier in one line; the compiler generates the constructor, accessors, `equals`, `hashCode`, and `toString` for free.
2. **Sealed types** — declare a type hierarchy that is closed: here are the permitted subtypes, no others, ever. The compiler now knows every case.
3. **Pattern matching in switch** — consume a sealed hierarchy with a switch expression that matches on type, deconstructs fields, and is statically verified exhaustive when you cover every permitted subtype.

Together they give Java something close to algebraic data types: the sum type (`sealed` = "one of these shapes") and the product type (`record` = "this shape has these fields"). This is the same idea Haskell calls ADTs, Rust calls enums, and Kotlin calls sealed classes. It is now idiomatic Java.

The payoff: when you add a new permitted subtype to your sealed hierarchy, every exhaustive switch in the entire codebase turns into a compile error until you handle the new case. The compiler enforces completeness. No runtime surprises.

---

## What's actually happening

### Records

A `record` declaration is syntactic sugar, but it is sugar with precise semantics the language specification enforces:

```java
public record Point(int x, int y) {}
```

The compiler emits:
- A `final` class that `extends java.lang.Record`.
- A canonical constructor `Point(int x, int y)` that sets the fields.
- Accessor methods `x()` and `y()` (not `getX()`).
- `equals` that compares all components structurally.
- `hashCode` consistent with `equals`.
- `toString` that prints `Point[x=3, y=4]`.

Because records are `final` by default (they cannot be subclassed), they are perfect building blocks for a sealed hierarchy's leaves.

You can add methods to a record. You cannot add instance fields beyond the declared components. You can add a compact canonical constructor (validation without re-declaring the parameter list) or override the canonical constructor. You cannot make a record mutable (the components are implicitly `private final`).

```java
public record Temperature(double celsius) {
    // Compact canonical constructor — parameter names match components
    Temperature {
        if (celsius < -273.15) throw new IllegalArgumentException("Below absolute zero");
    }

    public double toFahrenheit() {
        return celsius * 9.0 / 5.0 + 32;
    }
}
```

### Sealed types

The `sealed` modifier on a class or interface requires you to list every permitted direct subtype in the same compilation unit (same file, or same package in some configurations — verify current JDK rules):

```java
public sealed interface Shape permits Circle, Rectangle, Triangle {}
```

Every listed type must either be `final`, `sealed` (to continue the closed hierarchy), or `non-sealed` (to deliberately re-open that branch). This gives you three choices at each node:

| Modifier | Meaning |
|---|---|
| `final` | Leaf. No further subtypes. |
| `sealed` | Interior node. Lists its own permitted subtypes. |
| `non-sealed` | Deliberately re-opens this branch to arbitrary extension. |

If you want a `record` as a permitted subtype, records are implicitly `final`, so they satisfy the `final` requirement automatically.

```java
public sealed interface Shape permits Circle, Rectangle, Triangle {}

public record Circle(double radius) implements Shape {}
public record Rectangle(double width, double height) implements Shape {}
public record Triangle(double base, double height) implements Shape {}
```

```mermaid
classDiagram
    class Shape {
        <<sealed interface>>
    }
    class Circle {
        <<record>>
        double radius
    }
    class Rectangle {
        <<record>>
        double width
        double height
    }
    class Triangle {
        <<record>>
        double base
        double height
    }
    Shape <|.. Circle
    Shape <|.. Rectangle
    Shape <|.. Triangle
```
*`permits` closes the hierarchy at compile time — no fourth implementer can exist anywhere in the codebase.*

That is a complete, closed type hierarchy in four lines. In pre-records Java this would have been fifty lines of boilerplate.

### Switch expressions and exhaustiveness

Java has had `switch` statements for decades. Modern Java adds `switch` expressions — a `switch` that produces a value — and arrow-case syntax that eliminates fall-through:

```java
// switch expression with arrow cases (no fall-through, no break needed)
String label = switch (day) {
    case MONDAY, TUESDAY -> "Early week";
    case WEDNESDAY       -> "Midpoint";
    case THURSDAY, FRIDAY -> "Late week";
    case SATURDAY, SUNDAY -> "Weekend";
};
```

When you switch on a sealed type and cover every permitted subtype with a type pattern, the compiler knows the switch is exhaustive and does not require a `default` branch:

```java
double area = switch (shape) {
    case Circle c        -> Math.PI * c.radius() * c.radius();
    case Rectangle r     -> r.width() * r.height();
    case Triangle t      -> 0.5 * t.base() * t.height();
    // No default needed — compiler proves this is exhaustive
};
```

This is the key guarantee: if you later add `Hexagon` to the permitted list, every exhaustive switch that does not cover `Hexagon` becomes a compile error. Your IDE and CI catch it before runtime.

### Pattern matching for instanceof

Before this feature, you wrote:

```java
if (obj instanceof String) {
    String s = (String) obj;
    System.out.println(s.length());
}
```

With pattern matching for `instanceof`, the cast and binding are folded into the test:

```java
if (obj instanceof String s) {
    System.out.println(s.length()); // s is already String here
}
```

The binding variable `s` is only in scope where the compiler can prove the pattern matched. This is "flow-typed" binding — the scope is shaped by control flow.

### Record deconstruction patterns

When the switch target is a record, you can deconstruct its components directly in the pattern:

```java
double area = switch (shape) {
    case Circle(var r)          -> Math.PI * r * r;
    case Rectangle(var w, var h) -> w * h;
    case Triangle(var b, var h)  -> 0.5 * b * h;
};
```

This pulls the component values out of the record without you having to call the accessor methods. The names are local to the branch; they do not need to match the component names.

### Guarded patterns

A `when` clause (the "guard") adds a boolean condition to a pattern arm:

```java
String description = switch (shape) {
    case Circle c when c.radius() > 100 -> "Large circle";
    case Circle c                        -> "Circle";
    case Rectangle r when r.width() == r.height() -> "Square";
    case Rectangle r                     -> "Rectangle";
    case Triangle t                      -> "Triangle";
};
```

Arms are tested top-to-bottom. A more specific guarded arm must come before the unguarded catch-all arm for the same type (the compiler will warn or error if the order is wrong).

### `var` for local type inference

`var` infers the type of a local variable from its initializer. It is not dynamic typing — the type is fixed at compile time, you just don't have to write it when the compiler can see it:

```java
var shapes = new ArrayList<Shape>();  // type is ArrayList<Shape>
var area   = switch (shape) { ... };  // type is double (if all arms return double)
```

Use `var` when the type is obvious from context (the right-hand side says exactly what it is) and when it reduces noise without losing clarity. Do not use it when the inferred type would be surprising or when the variable type is the thing a reader needs to understand.

### Text blocks

Text blocks are multi-line string literals delimited by `"""`. The compiler strips common leading whitespace and handles line endings:

```java
String json = """
        {
            "type": "circle",
            "radius": 5.0
        }
        """;
```

The content starts after the newline following the opening `"""`. The closing `"""` determines the indentation baseline: content is stripped of as many leading spaces as the closing delimiter has. Text blocks are useful for embedded JSON, SQL, HTML, or multi-line error messages in tests.

---

## The workflow (copy this)

**Goal:** build a sealed expression-tree domain and an exhaustive evaluator that the compiler verifies is complete.

1. **Sketch the closed domain.** Write down every variant. Ask: "Is this list finite and under my control?" If yes, a `sealed` hierarchy is appropriate. For this lesson: a simple arithmetic expression tree with `Num` (a literal), `Add`, `Mul`, and `Neg`.

2. **Declare the sealed interface.** Write `sealed interface Expr permits ...` listing exactly the variants you identified.

3. **Implement each variant as a record.** Each record holds the fields that variant needs (a `Num` holds a `double`; an `Add` holds two `Expr` children).

4. **Compile at this point.** Verify the sealed hierarchy compiles before writing the switch.

5. **Write an exhaustive switch expression.** Cover every permitted subtype. Leave out `default`. If the compiler accepts it, you are exhaustive.

6. **Try adding a new variant** (e.g., `Sub`). Observe the compile error on your switch. Add the missing arm. Appreciate the guarantee.

7. **Add a guarded arm** to demonstrate `when` (e.g., special-case a `Mul` where one factor is `1.0`).

8. **Try `var` and text blocks.** Use `var` for at least one local and a text block for the test-output display.

9. **Write at least three unit tests** covering evaluation of nested expressions.

---

## Produce the artifact

Here is a complete, runnable worked example. Study the structure, then produce your own domain (the instructions after the code block describe what to build).

### The sealed hierarchy

```java
// File: Expr.java
public sealed interface Expr permits Num, Add, Mul, Neg {}
```

```java
// File: Num.java
public record Num(double value) implements Expr {}
```

```java
// File: Add.java
public record Add(Expr left, Expr right) implements Expr {}
```

```java
// File: Mul.java
public record Mul(Expr left, Expr right) implements Expr {}
```

```java
// File: Neg.java
public record Neg(Expr operand) implements Expr {}
```

### The exhaustive evaluator

```java
// File: Evaluator.java
public final class Evaluator {

    private Evaluator() {}

    public static double eval(Expr expr) {
        return switch (expr) {
            case Num(var v)              -> v;
            case Add(var l, var r)       -> eval(l) + eval(r);
            case Mul(var l, var r) when isOne(l) -> eval(r);   // guarded: 1 * x == x
            case Mul(var l, var r) when isOne(r) -> eval(l);   // guarded: x * 1 == x
            case Mul(var l, var r)       -> eval(l) * eval(r);
            case Neg(var o)              -> -eval(o);
        };
        // No default — the compiler knows Expr is sealed over exactly these four types.
    }

    private static boolean isOne(Expr e) {
        return e instanceof Num(var v) && v == 1.0;
    }
}
```

### A pretty-printer (same pattern, different output)

```java
// File: Printer.java
public final class Printer {

    private Printer() {}

    public static String print(Expr expr) {
        return switch (expr) {
            case Num(var v)        -> String.valueOf(v);
            case Add(var l, var r) -> "(" + print(l) + " + " + print(r) + ")";
            case Mul(var l, var r) -> "(" + print(l) + " * " + print(r) + ")";
            case Neg(var o)        -> "(-" + print(o) + ")";
        };
    }
}
```

### A main that ties it together with a text block

```java
// File: Main.java
public class Main {
    public static void main(String[] args) {
        // (2 + 3) * -(1 * 4)
        Expr expression = new Mul(
            new Add(new Num(2), new Num(3)),
            new Neg(new Mul(new Num(1), new Num(4)))
        );

        var result = Evaluator.eval(expression);
        var pretty = Printer.print(expression);

        System.out.println("""
                Expression : %s
                Result     : %s
                """.formatted(pretty, result));
    }
}
```

Expected output:
```
Expression : ((2.0 + 3.0) * (-(1.0 * 4.0)))
Result     : -20.0
```

### Unit tests

```java
// File: EvaluatorTest.java (JUnit 5)
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class EvaluatorTest {

    @Test
    void literal() {
        assertEquals(7.0, Evaluator.eval(new Num(7)));
    }

    @Test
    void addTwoLiterals() {
        assertEquals(5.0, Evaluator.eval(new Add(new Num(2), new Num(3))));
    }

    @Test
    void multiplyByOneIsOptimized() {
        // 1 * 5 should short-circuit via the guarded arm
        assertEquals(5.0, Evaluator.eval(new Mul(new Num(1), new Num(5))));
        assertEquals(5.0, Evaluator.eval(new Mul(new Num(5), new Num(1))));
    }

    @Test
    void nestedExpression() {
        // (2 + 3) * -(1 * 4) = 5 * -4 = -20
        Expr expr = new Mul(
            new Add(new Num(2), new Num(3)),
            new Neg(new Mul(new Num(1), new Num(4)))
        );
        assertEquals(-20.0, Evaluator.eval(expr));
    }
}
```

### Your task

Build a different closed domain — do not just copy the expression tree. Good choices:

- An HTTP-response type: `sealed interface ApiResult permits Ok, NotFound, Unauthorized, ServerError` where each record carries the relevant payload (body string, error code, message).
- A payment-event type: `sealed interface PaymentEvent permits Charged, Refunded, Disputed, Settled` where each record carries amount, timestamp, reference.
- A shape type as used in the intuition section: `Circle`, `Rectangle`, `Triangle`.

For your chosen domain:

1. Declare the `sealed` interface and all `record` implementations.
2. Write at least two exhaustive `switch` expressions that consume the hierarchy — one that computes a value (like `eval`), one that formats a string (like `print`).
3. Include at least one guarded `when` arm.
4. Use `var` in at least two local variable declarations.
5. Use a text block for the final output display.
6. Write four unit tests.

Verify: remove one arm from your switch. The code must fail to compile. Restore it. Add a new permitted subtype. Every switch must fail to compile until you add the missing arm.

---

## Pitfalls

### Pitfall 1: Forgetting `permits` exhausts the compile-time check — `default` defeats it

If you add a `default` arm to a switch over a sealed type, the compiler no longer requires you to cover every variant. A future addition to the sealed hierarchy will silently fall through to `default` at runtime instead of failing at compile time. This is the most common mistake.

**Fix:** Omit `default` from switches over sealed types. If you genuinely need a fallback (e.g., you are switching on a `non-sealed` branch), acknowledge it explicitly in a comment so a future reader knows it is intentional.

### Pitfall 2: Arm ordering with guarded patterns

Guarded arms (`case Foo f when condition`) must appear before unguarded arms for the same type. If the unguarded arm appears first, it matches every `Foo` and the guarded arm is unreachable — the compiler will warn or error.

```java
// WRONG — unguarded arm shadows the guarded one
case Mul(var l, var r)              -> eval(l) * eval(r);  // matches ALL Mul
case Mul(var l, var r) when isOne(l) -> eval(r);           // UNREACHABLE

// CORRECT — specific guards first
case Mul(var l, var r) when isOne(l) -> eval(r);
case Mul(var l, var r) when isOne(r) -> eval(l);
case Mul(var l, var r)              -> eval(l) * eval(r);
```

### Pitfall 3: Mutating a record via reflection

Records look immutable, and their components are `private final`, but Java reflection can bypass access controls. Do not rely on a record being truly immutable in adversarial contexts; for normal application code, treat them as immutable and enjoy the simplicity.

### Pitfall 4: Using `var` where it harms clarity

`var` is a tool for reducing clutter when the type is obvious. It is not a shorthand for "I do not want to think about types." Avoid it when the inferred type is an interface (the reader cannot see which implementation), when the initializer is a method call with a non-obvious return type, or when you are declaring a field (fields cannot use `var` — it is local-variable-only).

```java
// Good — ArrayList<Shape> is obvious from the right-hand side
var shapes = new ArrayList<Shape>();

// Bad — what does parse() return? The reader has to check the method signature.
var result = Parser.parse(input);
```

### Pitfall 5: Nesting sealed hierarchies and forgetting inner permits

If a permitted subtype is itself `sealed`, it must list its own `permits`. A `sealed` class that lists no `permits` is a compile error. Think of sealed hierarchies as trees: every interior node must be explicitly labeled.

### Pitfall 6: Text block indentation surprises

The indentation of the closing `"""` determines how much leading whitespace is stripped from the content. If the closing `"""` is at column 0, no whitespace is stripped. If it is indented 8 spaces, 8 spaces are stripped from every line. Align the closing `"""` with the content to get predictable output.

```java
// The closing """ is indented 8 spaces — 8 spaces are stripped from content lines.
String json = """
        {
            "key": "value"
        }
        """;
// json is exactly:
// {\n    "key": "value"\n}\n
```

### Pitfall 7: Record components vs. fields

Records have components (declared in the header) and no other instance fields. If you try to add an instance field:

```java
public record Point(int x, int y) {
    private int cache; // COMPILE ERROR — instance fields not allowed in records
}
```

The fix is to use a `static` field (shared across all instances, fine for caches) or to rethink whether this data really belongs in the record. If you need mutable state, a record is the wrong tool — use a regular class.

### Pitfall 8: Confusing switch expressions and switch statements

Switch expressions produce a value and must be exhaustive (the compiler enforces it). Switch statements do not produce a value and do not need to be exhaustive (but that also means they offer no exhaustiveness guarantee). Prefer switch expressions when you want the compiler's help. Use switch statements only when you deliberately want fall-through behavior or when you are executing side effects and do not need a value — and even then, prefer arrow cases to avoid accidental fall-through.

---

## Terms used

**Record** — A `final` class declared with a compact syntax that defines a set of named, typed components. The compiler automatically generates the canonical constructor, accessor methods, `equals`, `hashCode`, and `toString` based on those components. Records are intended for transparent data carriers.

**Component (of a record)** — One of the declared fields in the record header. Each component gets a `private final` field and a public accessor method of the same name. `record Point(int x, int y)` has two components: `x` and `y`.

**Canonical constructor** — The constructor generated (or declared) that takes exactly the record's components as parameters, in order. You can override it or write a compact form (omitting the parameter list) to add validation.

**Sealed type** — A class or interface that restricts which other types may directly extend or implement it. The permitted subtypes are listed in the `permits` clause. This closes the type hierarchy to the compiler's knowledge.

**`permits` clause** — The part of a `sealed` declaration that lists allowed direct subtypes: `sealed interface Foo permits Bar, Baz`.

**`non-sealed`** — A modifier applied to a permitted subtype to re-open that branch to arbitrary further extension, opting that subtree out of the closed-hierarchy guarantee.

**Pattern matching** — A language feature that tests whether a value fits a shape (a type, a structure, a condition), and if so, binds sub-parts to named variables in scope.

**Type pattern** — The simplest pattern: `case Circle c` matches any value that is a `Circle` and binds it to `c`.

**Record deconstruction pattern** — A pattern that matches a record type and simultaneously extracts its components: `case Circle(var r)` matches a `Circle` and binds its `radius` component to `r`.

**Guarded pattern** — A pattern with an additional boolean condition: `case Circle c when c.radius() > 0`. Both the type match and the condition must be true for the arm to match.

**Switch expression** — A `switch` that produces a value. Uses arrow cases (`->`) or traditional colon cases with `yield`. Must be exhaustive when the compiler can verify it (sealed types, enums).

**Arrow case** — A `case Pattern ->` syntax in a switch that does not fall through and does not require `break`.

**`yield`** — The keyword used inside a block arm of a switch expression to produce the expression's value. Analogous to `return` but for switch expressions only.

**Exhaustiveness** — The property of a switch that every possible input value is handled by some arm. When switching on a sealed type and covering all permitted subtypes, the compiler verifies exhaustiveness and you can omit `default`.

**`var`** — A reserved type name for local type inference. The compiler infers the concrete type from the initializer. Applies only to local variables (including `for`-loop variables and lambda parameters in some positions). The variable is still statically typed — `var` is not `Object` or dynamic.

**Text block** — A multi-line string literal delimited by `"""`. The compiler normalizes line endings and strips common leading whitespace based on the indentation of the closing delimiter.

**Algebraic data type (ADT)** — A type theory concept: a "sum type" is a type that is exactly one of a fixed set of variants (modeled in Java by `sealed`); a "product type" is a type whose values are tuples of component values (modeled by `record`). Modern Java allows composing these to represent closed, typed domains.

**Sum type** — A type whose values are exactly one of a finite set of named shapes. `sealed interface Expr permits Num, Add, Mul, Neg` is a sum type: every `Expr` is exactly one of those four.

**Product type** — A type whose values are a fixed collection of named, typed fields. `record Add(Expr left, Expr right)` is a product type: every `Add` is exactly one `left` and one `right`.

---

## Going deeper

### Extend the expression tree

Add a `Div` variant and observe every switch fail to compile. Add a `Sub` variant. Notice that adding variants is additive — each switch must grow but nothing existing breaks silently. Now try making `Mul` non-sealed and see what the compiler says about exhaustiveness.

### Nested sealed hierarchies

Real domains often need interior nodes. Try modeling an API response where the top level is `sealed interface ApiResult permits Success, Failure` and `Failure` is itself `sealed interface Failure permits NotFound, Unauthorized, RateLimited`. The switch can nest: `case NotFound nf -> ...` at the top level (Java collapses across the hierarchy for pattern purposes — verify this behavior against current JDK documentation).

### Pattern matching depth

Deconstruction patterns can nest: `case Add(Num(var a), Num(var b))` matches an `Add` whose both children are literals and binds their values directly. This keeps the switch arms flat even for deeply structured data.

### When records are wrong

Records are for data. If your type needs complex invariants (components that are valid only in combination with each other), mutable state, or inheritance from a non-record class, a regular class is still the right tool. Records shine for DTOs, value objects, and the leaves of a sealed hierarchy — they are not a universal replacement for classes.

### The next rung: Concurrency

You now know how to model data correctly and how the compiler proves structural completeness. Rung 7 shifts focus from data modeling to execution: how Java runs work in parallel, how threads coordinate without corrupting shared state, and how `CompletableFuture` and executors let you compose async results into the fan-out/fan-in pattern that dominates real concurrent code. The sealed-and-records toolkit from this rung will appear there too — a `sealed interface TaskResult permits Success, Failure, Timeout` is a natural way to model partial-failure in a concurrent fan-out.
