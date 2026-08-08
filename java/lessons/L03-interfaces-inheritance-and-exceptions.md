# Interfaces, Inheritance, and Exceptions
> **Program to abstractions, fail deliberately**: Model behavior with interfaces, share structure with inheritance only when warranted, and treat exceptions as a part of your API — not an afterthought.

**Tier:** Novice  ·  **Lesson handle:** A `PaymentMethod` interface with `Card` and `Cash` implementations, called polymorphically, wired with `try-with-resources` and a custom checked `PaymentException`.

---

## Intuition

Imagine you are running a coffee shop. When a customer reaches the counter, you do not care *how* they are going to pay — card, cash, phone tap — you care only that payment *happens* and that you receive a receipt. Your cashier operates the same way regardless of which method the customer chooses. The customer hands over their payment method; the cashier calls "charge"; the result comes back.

That is the core idea behind programming to an interface. Your `Cashier` class does not need to know the difference between `Card` and `Cash`. It knows only that whatever it receives can `charge(Amount amount)`. The concrete type is decided at runtime — the customer's choice — and the cashier's code stays clean and unchanging.

Now imagine two failure scenarios. The first: the card is declined. That is a domain-meaningful failure — the caller absolutely must handle it; you cannot just ignore it and print a receipt as though nothing happened. The second: the card reader's USB cable falls out of the machine mid-transaction. That is a programming environment failure, unexpected and usually unrecoverable at the call site.

Java's exception model was designed with this distinction in mind: checked exceptions for deliberate, recoverable failure paths that callers must acknowledge; unchecked exceptions for bugs or infrastructure failure that callers usually cannot do anything about.

Put those two ideas together — polymorphic abstraction and deliberate failure — and you have the whole lesson in a sentence: **write code that does not care which implementation it holds, and write code that cannot ignore the ways that implementation can fail.**

---

## What's actually happening

### Interfaces: contracts without implementation

An interface in Java declares a *contract* — a set of method signatures that any implementing class promises to fulfill. Before Java 8, interfaces could contain only abstract method declarations and constants. Modern Java enriched them with:

- **`default` methods**: a method body provided by the interface itself, which implementing classes inherit but can override. Useful for adding new behavior to an existing interface without breaking every implementation in the codebase.
- **`static` methods**: utility methods scoped to the interface type, called on the interface name directly (e.g., `PaymentMethod.nullMethod()`). Not inherited by implementing classes.
- **`private` methods** (since Java 9): helpers shared among `default` and `static` methods inside the interface, invisible to the outside world.

When you write `class Card implements PaymentMethod`, you are making a compile-time promise: "Every abstract method declared in `PaymentMethod` will have an implementation in `Card`." If you break that promise, the compiler refuses to build.

An interface does not carry any instance state. It cannot have instance fields (only `public static final` constants). This is why interfaces model *behavior*, not *data*.

### Inheritance: shared structure, not shared everything

`extends` lets one class inherit the fields and methods of another. This is the right tool when two things share not just a *behavior contract* but a *common implementation* — when you find yourself duplicating real code. The canonical example: `InputStream` and its family of subclasses all need a `read(byte[] buf)` that delegates to `read()`. That delegation logic lives once in the abstract base class.

The rule of thumb: **prefer composition over inheritance**. If you want class A to have capability B, the first question is whether A *is-a* B in a meaningful semantic sense, or whether A merely *uses* B. If it merely uses B, give A a field of type B and delegate. Inheritance creates the strongest coupling Java has — subclass internals are exposed to superclass internals, and changing the superclass can silently break subclasses in ways that are hard to detect.

Use `abstract class` when you want to:
- Share *state* (fields) across implementations
- Provide some methods complete and some as abstract stubs
- Enforce that a class cannot be instantiated directly

Use an `interface` when you want to:
- Define a contract that unrelated classes can satisfy (a `Printable` might be implemented by both a `Document` and a `Photo`)
- Let a class participate in multiple contracts (Java has single inheritance but unlimited interface implementation)
- Keep the abstraction as thin as possible, with no forced coupling on state

### Dynamic dispatch

When the JVM calls a method through a reference typed to an interface or superclass, it determines at runtime which actual class's method to invoke. This is called *dynamic dispatch* (or virtual dispatch). The reference type tells the compiler which methods are *legal* to call; the runtime type of the object determines *which implementation* runs.

```java
PaymentMethod method = new Card("4111-1111-1111-1111");
method.charge(new Amount(9_99)); // dispatches to Card.charge(), not some abstract version
```

The JVM uses a structure called a *vtable* (virtual method table) per class to make this fast — it is a direct function-pointer lookup, not a slow search.

### The checked/unchecked split

Java exceptions form a hierarchy rooted at `Throwable`:
- `Error` — JVM-level catastrophes (stack overflow, out of memory). Do not catch these in normal code.
- `Exception` — the main branch.
  - `RuntimeException` and its subclasses: **unchecked**. The compiler does not require callers to declare or handle them. Used for programming errors (`NullPointerException`, `IllegalArgumentException`) and situations where recovery at the call site is impractical.
  - Everything else under `Exception`: **checked**. The compiler requires that callers either catch the exception or declare it with `throws`. Used for expected failure modes that the caller can and should handle — file not found, network timeout, payment declined.

```mermaid
classDiagram
    class Throwable
    class Error
    class Exception
    class RuntimeException
    class IllegalArgumentException
    class NullPointerException
    class PaymentException
    Throwable <|-- Error
    Throwable <|-- Exception
    Exception <|-- RuntimeException
    RuntimeException <|-- IllegalArgumentException
    RuntimeException <|-- NullPointerException
    Exception <|-- PaymentException
    note for Error "JVM catastrophe, do not catch"
    note for RuntimeException "Unchecked: no throws required"
    note for PaymentException "Checked: caller must catch or declare"
```
*The checked/unchecked line runs through `RuntimeException`, not through `Exception` itself — anything below `RuntimeException` is unchecked, everything else under `Exception` is checked.*

The checked/unchecked debate is real in the Java community. The modern tendency is to use checked exceptions sparingly, only when the caller genuinely has a meaningful recovery path. Overuse of checked exceptions creates "exception pollution," where every method in a call stack declares `throws SomeException` and no one actually handles it.

**Design your own exception types** when:
1. The failure has a specific meaning in your domain (not just "something went wrong")
2. Callers might want to catch that specific failure and react differently than to any other failure
3. You want to attach domain-specific data to the failure (e.g., the attempted amount, the decline code)

Extend `Exception` for checked; extend `RuntimeException` for unchecked.

### try-with-resources and AutoCloseable

Any class that manages an external resource — a file, a network connection, a database cursor — should implement `AutoCloseable` (or its subinterface `Closeable`). `AutoCloseable` requires exactly one method: `void close() throws Exception`.

The `try-with-resources` statement guarantees that `close()` is called when the block exits, regardless of whether it exits normally or by throwing an exception:

```java
try (SomeResource r = new SomeResource()) {
    r.doWork();
} // r.close() is called here, always
```

This is syntactic sugar for a `try/finally` block, but it handles the tricky case where both `doWork()` *and* `close()` throw — the try-with-resources suppresses the close exception and attaches it to the primary exception as a *suppressed exception*, retrievable via `Throwable.getSuppressed()`. Writing this correctly by hand in a `finally` block is surprisingly error-prone, which is why `try-with-resources` exists.

You can open multiple resources in one statement, separated by semicolons. They are closed in the reverse order of declaration (last opened, first closed), mirroring how you would close a stack of open files.

### Exception chaining

When you catch a low-level exception and re-throw a higher-level, domain-specific one, always pass the original as the *cause*:

```java
catch (IOException e) {
    throw new PaymentException("Gateway unreachable", e);
}
```

This preserves the full stack trace and root cause, which is invaluable when debugging. Without it, the original failure is silently swallowed, and you get a bug report that says "payment failed" with no clue why.

---

## The workflow (copy this)

Follow these steps when designing a new polymorphic domain with exception handling:

1. **Identify the behavior contract.** What is the one thing all implementations must do? Name it as a verb-noun pair (e.g., `charge(Amount)`). Write it as an interface.

2. **Identify the failure modes.** For each method in the interface, ask: what can go wrong that the *caller* must acknowledge? Those are candidates for checked exceptions. What can go wrong due to programmer error or unrecoverable environment failure? Those are candidates for unchecked exceptions or to be left to propagate naturally.

3. **Design the exception type before the implementation.** The exception is part of the API surface. Give it the fields callers will need (amount attempted, error code, etc.) and a constructor that accepts a cause.

4. **Write the interface** with `throws YourException` on the appropriate methods.

5. **Write two concrete implementations.** Make them as simple as possible — you are testing the design, not building production code.

6. **Write the consuming code** — the class that holds a `PaymentMethod` reference and calls `charge()` — before you think about the implementations. If the call site is awkward, the design is wrong.

7. **Identify any resource that needs cleanup.** Implement `AutoCloseable` on it, and consume it with `try-with-resources` at the call site.

8. **Write a `main` that exercises both implementations** and forces the exception path.

---

## Produce the artifact

Below is the complete skeleton. Read every `// TODO` comment, fill it in, and run the program. You are done when it prints a success receipt for cash, a decline message for a card you deliberately mark as declined, and a gateway-error message for a card you mark as "gateway down" — all without any unhandled exception.

```
src/
  payment/
    Amount.java
    PaymentException.java
    PaymentMethod.java
    PaymentReceipt.java
    PaymentGateway.java      // AutoCloseable resource
    Card.java
    Cash.java
    Cashier.java
    Main.java
```

### `Amount.java`

```java
package payment;

/**
 * A simple value type representing a monetary amount in minor units (e.g., cents).
 * Revisit equals/hashCode from L01 — this is a value class.
 */
public final class Amount {
    private final long cents;

    public Amount(long cents) {
        if (cents < 0) throw new IllegalArgumentException("Amount cannot be negative");
        this.cents = cents;
    }

    public long cents() { return cents; }

    @Override
    public String toString() {
        return String.format("$%d.%02d", cents / 100, cents % 100);
    }
}
```

### `PaymentException.java`

```java
package payment;

/**
 * Thrown when a payment cannot be completed for a domain-meaningful reason
 * (insufficient funds, gateway error, etc.).
 *
 * Checked — callers MUST handle or re-declare.
 */
public class PaymentException extends Exception {

    private final Amount attempted;

    public PaymentException(String message, Amount attempted) {
        super(message);
        this.attempted = attempted;
    }

    /** Use this constructor when wrapping a lower-level cause. */
    public PaymentException(String message, Amount attempted, Throwable cause) {
        super(message, cause);   // <-- exception chaining: never drop the cause
        this.attempted = attempted;
    }

    public Amount attempted() { return attempted; }
}
```

### `PaymentReceipt.java`

```java
package payment;

public record PaymentReceipt(String methodDescription, Amount charged) {
    @Override
    public String toString() {
        return "Receipt: " + methodDescription + " charged " + charged;
    }
}
```

### `PaymentGateway.java`

```java
package payment;

import java.io.Closeable;

/**
 * Simulates a connection to an external payment processor.
 * Implements Closeable so it can be used with try-with-resources.
 *
 * In real life this would hold a network socket or HTTP client.
 */
public class PaymentGateway implements Closeable {

    private boolean open = true;

    public PaymentGateway() {
        System.out.println("[Gateway] Connection opened");
    }

    /**
     * Simulates sending a charge request to the processor.
     *
     * @param cardNumber the card number to charge
     * @param amount     the amount to charge
     * @throws IllegalStateException if the gateway has been closed
     * @throws RuntimeException      if the gateway is "down" (simulated)
     */
    public void submitCharge(String cardNumber, Amount amount) {
        if (!open) throw new IllegalStateException("Gateway is closed");
        if (cardNumber.startsWith("ERR")) {
            // Simulate a network-level failure — not a domain error, an environmental one.
            // TODO: throw a RuntimeException here with a descriptive message
            throw new RuntimeException("Gateway unreachable for card: " + cardNumber);
        }
        System.out.printf("[Gateway] Charged %s to card ending %s%n",
                amount, cardNumber.substring(cardNumber.length() - 4));
    }

    @Override
    public void close() {
        open = false;
        System.out.println("[Gateway] Connection closed");
    }
}
```

### `PaymentMethod.java`

```java
package payment;

/**
 * Contract that every payment method must satisfy.
 *
 * Notice: the interface says nothing about HOW payment happens —
 * only WHAT the caller can rely on.
 */
public interface PaymentMethod {

    /**
     * Charge the given amount using this payment method.
     *
     * @param amount the amount to charge; must not be null or negative
     * @return a receipt confirming the charge
     * @throws PaymentException if the charge cannot be completed —
     *                          the caller is required to handle this
     */
    PaymentReceipt charge(Amount amount) throws PaymentException;

    /**
     * A human-readable description of this payment method, suitable for receipts.
     */
    String describe();

    /**
     * Default convenience method — logs before charging.
     * Implementing classes inherit this; they may override if needed.
     */
    default PaymentReceipt chargeWithLog(Amount amount) throws PaymentException {
        System.out.println("Attempting charge of " + amount + " via " + describe());
        PaymentReceipt receipt = charge(amount);
        System.out.println("Success: " + receipt);
        return receipt;
    }

    /**
     * Static factory: a no-op payment method useful in tests.
     */
    static PaymentMethod free() {
        return new PaymentMethod() {
            @Override
            public PaymentReceipt charge(Amount amount) {
                return new PaymentReceipt("Free (no charge)", amount);
            }
            @Override
            public String describe() { return "Free"; }
        };
    }
}
```

### `Card.java`

```java
package payment;

/**
 * A credit/debit card payment method.
 *
 * Owns a PaymentGateway for its lifetime — opens it on construction,
 * closes it when done. Because gateway management is internal, the
 * try-with-resources lives INSIDE charge().
 */
public class Card implements PaymentMethod {

    private final String cardNumber;
    private final boolean declined; // simulates a card the bank won't approve

    public Card(String cardNumber) {
        this(cardNumber, false);
    }

    public Card(String cardNumber, boolean declined) {
        this.cardNumber = cardNumber;
        this.declined = declined;
    }

    @Override
    public PaymentReceipt charge(Amount amount) throws PaymentException {
        if (declined) {
            // This is a domain-meaningful failure — throw our checked exception.
            throw new PaymentException("Card declined by issuer", amount);
        }

        // Open a gateway connection; try-with-resources guarantees close().
        try (PaymentGateway gateway = new PaymentGateway()) {
            // TODO: call gateway.submitCharge(cardNumber, amount)
            // If submitCharge throws a RuntimeException (gateway down),
            // catch it here and re-throw as a PaymentException using the
            // three-argument constructor so we preserve the cause.
            try {
                gateway.submitCharge(cardNumber, amount);
            } catch (RuntimeException e) {
                throw new PaymentException("Card gateway error: " + e.getMessage(), amount, e);
            }
            return new PaymentReceipt(describe(), amount);
        }
        // gateway.close() is called here, whether or not an exception was thrown
    }

    @Override
    public String describe() {
        return "Card ending " + cardNumber.substring(cardNumber.length() - 4);
    }
}
```

### `Cash.java`

```java
package payment;

/**
 * Cash payment — always succeeds (the customer already handed over the money).
 * No gateway, no network, no resource to close.
 *
 * Notice: the method still declares throws PaymentException because it is
 * part of the interface contract. Java allows implementations to narrow the
 * exception declaration (not throw it at all), which is fine — callers
 * programming to the interface still have to handle it.
 */
public class Cash implements PaymentMethod {

    @Override
    public PaymentReceipt charge(Amount amount) throws PaymentException {
        // TODO: simply return a new PaymentReceipt — no exception possible here.
        return new PaymentReceipt(describe(), amount);
    }

    @Override
    public String describe() {
        return "Cash";
    }
}
```

### `Cashier.java`

```java
package payment;

/**
 * Processes a payment without caring which PaymentMethod it receives.
 *
 * This is the call site that proves the design: Cashier knows nothing
 * about Card, Cash, or any future implementation.
 */
public class Cashier {

    private final String name;

    public Cashier(String name) {
        this.name = name;
    }

    /**
     * Attempt to collect payment.
     *
     * @param method the payment method the customer is using
     * @param amount the amount owed
     * @return a receipt on success
     * @throws PaymentException if the payment cannot be collected
     */
    public PaymentReceipt collect(PaymentMethod method, Amount amount) throws PaymentException {
        System.out.printf("%nCashier %s processing %s...%n", name, amount);
        // Delegates entirely to the polymorphic method — no instanceof, no casting.
        return method.chargeWithLog(amount);
    }
}
```

### `Main.java`

```java
package payment;

public class Main {

    public static void main(String[] args) {
        Cashier cashier = new Cashier("Alex");
        Amount coffee = new Amount(4_75); // $4.75

        // --- Scenario 1: Cash payment (always succeeds) ---
        PaymentMethod cash = new Cash();
        try {
            PaymentReceipt receipt = cashier.collect(cash, coffee);
            System.out.println("Collected: " + receipt);
        } catch (PaymentException e) {
            System.out.println("Payment failed: " + e.getMessage());
        }

        // --- Scenario 2: Valid card (succeeds) ---
        PaymentMethod validCard = new Card("4111-1111-1111-1234");
        try {
            PaymentReceipt receipt = cashier.collect(validCard, coffee);
            System.out.println("Collected: " + receipt);
        } catch (PaymentException e) {
            System.out.println("Payment failed: " + e.getMessage());
        }

        // --- Scenario 3: Declined card ---
        PaymentMethod declinedCard = new Card("4111-1111-1111-9999", true);
        try {
            PaymentReceipt receipt = cashier.collect(declinedCard, coffee);
            System.out.println("Collected: " + receipt);
        } catch (PaymentException e) {
            // We can inspect the attempted amount because we designed the exception well.
            System.out.printf("Declined: %s (tried to charge %s)%n",
                    e.getMessage(), e.attempted());
        }

        // --- Scenario 4: Gateway error (card number starting with ERR triggers it) ---
        PaymentMethod brokenCard = new Card("ERR-0000-0000-0001");
        try {
            PaymentReceipt receipt = cashier.collect(brokenCard, coffee);
            System.out.println("Collected: " + receipt);
        } catch (PaymentException e) {
            System.out.printf("Gateway problem: %s%n", e.getMessage());
            // Suppressed causes are accessible:
            if (e.getCause() != null) {
                System.out.println("  Root cause: " + e.getCause().getMessage());
            }
        }

        // --- Scenario 5: The static factory no-op, for completeness ---
        PaymentMethod free = PaymentMethod.free();
        try {
            System.out.println(cashier.collect(free, new Amount(0)));
        } catch (PaymentException e) {
            System.out.println("Unexpected: " + e.getMessage());
        }
    }
}
```

### Expected output (approximately)

```
Cashier Alex processing $4.75...
Attempting charge of $4.75 via Cash
Success: Receipt: Cash charged $4.75
Collected: Receipt: Cash charged $4.75

Cashier Alex processing $4.75...
Attempting charge of $4.75 via Card ending 1234
[Gateway] Connection opened
[Gateway] Charged $4.75 to card ending 1234
[Gateway] Connection closed
Success: Receipt: Card ending 1234 charged $4.75
Collected: Receipt: Card ending 1234 charged $4.75

Cashier Alex processing $4.75...
Attempting charge of $4.75 via Card ending 9999
Declined: Card declined by issuer (tried to charge $4.75)

Cashier Alex processing $4.75...
Attempting charge of $4.75 via Card ending 0001
[Gateway] Connection opened
[Gateway] Connection closed
Gateway problem: Card gateway error: Gateway unreachable for card: ERR-0000-0000-0001
  Root cause: Gateway unreachable for card: ERR-0000-0000-0001

Cashier Alex processing $0.00...
Attempting charge of $0.00 via Free
Success: Receipt: Free (no charge) charged $0.00
Receipt: Free (no charge) charged $0.00
```

Notice that in Scenario 4, `[Gateway] Connection closed` appears even though an exception was thrown inside `submitCharge`. That is `try-with-resources` guaranteeing cleanup. Without it, a network exception would leak the connection.

---

## Pitfalls

### 1. Catching `Exception` (or `Throwable`) to silence the compiler

```java
// WRONG
try {
    method.charge(amount);
} catch (Exception e) {
    // swallowed — caller has no idea the payment failed
}
```

This is the Java equivalent of lying. The checked exception exists because the compiler wants to force you to think about what to do when payment fails. If you catch it and do nothing, you have told the compiler "I handled it" when you have not. Always either log-and-rethrow, translate to a domain exception, or genuinely recover.

### 2. Dropping the cause on re-throw

```java
// WRONG
} catch (RuntimeException e) {
    throw new PaymentException("Gateway error", amount); // cause lost!
}

// RIGHT
} catch (RuntimeException e) {
    throw new PaymentException("Gateway error", amount, e); // cause preserved
}
```

The root cause stack trace is your only clue in production. Dropping it is almost always a mistake.

### 3. Implementing `close()` that throws unchecked exceptions

```java
// DANGEROUS in try-with-resources
@Override
public void close() {
    if (somethingBadHappened) throw new RuntimeException("close failed");
}
```

If `close()` throws *and* the try body also threw, the try-with-resources machinery suppresses the close exception and attaches it to the primary. This is correct behavior. But if `close()` throws a *checked* exception, callers of `try-with-resources` must now declare or catch it, which is annoying. Prefer `close()` that logs and swallows errors when cleanup failure is non-fatal, and documents the failure clearly.

### 4. Using inheritance where composition fits better

```java
// WRONG: Card "is-a" ArrayList? No. Card merely uses a list.
public class Card extends ArrayList<Transaction> { ... }

// RIGHT: Card has a list of transactions
public class Card implements PaymentMethod {
    private final List<Transaction> history = new ArrayList<>();
}
```

The inheritance version exposes every `ArrayList` method (`add`, `remove`, `sort`, ...) on `Card`, which is almost certainly not what you want.

### 5. Making every exception checked

The test is: **can the caller do anything meaningful when this happens?**

- Card declined? Yes — caller can ask for another payment method. Checked.
- `NullPointerException` in your own code? No — the caller cannot recover; this is a bug. Unchecked.
- File not found? Yes — caller can fall back to a default. Checked.
- Array index out of bounds? No — this is a programmer error. Unchecked.

If you make everything checked, callers add `throws Exception` everywhere, which defeats the purpose.

### 6. Forgetting that `default` methods are inherited, not injected

If you add a `default` method to an interface and a class already has a method with the same signature from a parent class, the class wins. If a class implements two interfaces that both provide a `default` with the same signature, the class is required to override it and choose one explicitly. The compiler will tell you; do not be surprised by it.

### 7. Closing a resource in `finally` instead of `try-with-resources`

```java
// FRAGILE: if both doWork() and gateway.close() throw, the close exception
// silently replaces the work exception, losing the real error.
PaymentGateway gateway = new PaymentGateway();
try {
    gateway.doWork();
} finally {
    gateway.close(); // swallows the original exception if this also throws
}

// CORRECT: use try-with-resources; suppressed exception is preserved
try (PaymentGateway gateway = new PaymentGateway()) {
    gateway.doWork();
}
```

### 8. Widening access in overrides — but not narrowing exception declarations

An overriding method *can* declare fewer checked exceptions than the interface (or declare none), but it *cannot* declare new checked exceptions. `Cash.charge()` does not throw anything, which is fine — callers programming to `PaymentMethod` still see `throws PaymentException` and must handle it. This is correct and deliberate: the interface contract says "this might fail"; a specific implementation saying "mine never does" is a compatible promise.

---

## Terms used

**interface** — A named type that declares method signatures (and optionally `default`/`static` implementations) without instance state. Classes `implement` interfaces.

**abstract class** — A class that cannot be instantiated and may contain both implemented and abstract (stub) methods. Used when implementations share state or partial logic.

**`default` method** — A method with a body declared in an interface. Implementing classes inherit it but may override it.

**`static` interface method** — A method with a body declared in an interface, called on the interface name. Not inherited by implementing classes.

**dynamic dispatch** (virtual dispatch) — The JVM's mechanism of determining at runtime which method implementation to call, based on the actual type of the object rather than the declared reference type.

**polymorphism** — The ability to call the same method on different objects and get different behavior based on each object's actual type.

**composition over inheritance** — The design principle that says: if A merely *uses* B rather than truly *being* B, give A a field of type B rather than extending B.

**checked exception** — A subclass of `Exception` that is not a `RuntimeException`. The compiler requires callers to either catch it or declare `throws`.

**unchecked exception** — A subclass of `RuntimeException` (or `Error`). The compiler does not require callers to handle it. Used for bugs or unrecoverable situations.

**`AutoCloseable`** — A single-method interface (`close() throws Exception`) that makes an object eligible for `try-with-resources`.

**`Closeable`** — Like `AutoCloseable` but narrows `close()` to throw only `IOException`. Both work with `try-with-resources`.

**`try-with-resources`** — A `try` statement with a resource declaration. Guarantees `close()` is called on the resource when the block exits, whether normally or by exception.

**suppressed exception** — When both the try body and `close()` throw, `try-with-resources` attaches the close exception as a suppressed exception on the primary exception. Accessible via `Throwable.getSuppressed()`.

**exception chaining** — Passing the original exception as the `cause` when constructing a new exception. Preserves the root-cause stack trace.

**`throws` clause** — Declared on a method signature to indicate which checked exceptions the method may throw. Callers are required to handle or re-declare them.

**vtable** (virtual method table) — A per-class data structure the JVM uses to implement dynamic dispatch efficiently; a lookup table mapping method signatures to implementing code addresses.

---

## Going deeper

**Sealed types and pattern matching (L06):** Once you are comfortable with interfaces and inheritance, the next evolution is *sealed* hierarchies — interfaces or abstract classes that enumerate exactly which implementations are allowed. Combined with Java's `switch` expressions and pattern matching, the compiler can verify that you have handled every variant. This is the modern Java answer to "how do I model a closed set of types without relying on convention?" L06 covers exactly this.

**What to study now:**

- Read the official Java tutorial sections on interfaces and on exceptions. The sections on `default` methods and `try-with-resources` are worth reading word for word.
- Add a third `PaymentMethod` implementation — e.g., a `DigitalWallet` that has a balance and throws `PaymentException` when the balance is insufficient. Note how `Cashier` requires zero changes.
- Experiment with `getSuppressed()`: force both `submitCharge` and `close()` to throw, catch the `PaymentException` in `Main`, and print the suppressed exceptions. Understand exactly what you would lose if you had used a `finally` block instead.
- Look at `java.io.Closeable` vs `java.lang.AutoCloseable` — understand why `Closeable` narrows the exception type and when that matters.
- Read about the Liskov Substitution Principle (LSP). Every design decision in this lesson — why `Cash.charge()` can omit `throws PaymentException`, why you program to the interface, why you should not add arbitrary methods to subclasses — flows from LSP. It is the theoretical backbone of good polymorphic design.

**Bridge to L04:** You now have a typed, polymorphic domain, but all the collections that hold `PaymentMethod` objects are raw. L04 introduces generics and the collections framework, giving you the vocabulary to say precisely: "this is a `List<PaymentMethod>`, not a raw `List`," and the judgment to choose between a `List`, a `Set`, and a `Map` when you build the next feature.
