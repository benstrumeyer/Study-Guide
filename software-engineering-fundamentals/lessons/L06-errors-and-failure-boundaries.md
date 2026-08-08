# Errors and Failure Boundaries

> **The core mental move**: design the unhappy path on purpose. For every failure, decide where it's handled, how it's represented, and what the caller can do about it — and never let one vanish silently.

**Tier:** Intermediate  ·  **Lesson handle:** Take a function that can fail three different ways. For each failure, classify it as recoverable or not, decide where it should be handled, and choose a representation (throw, return error, result type). Rewrite the function so no failure is silently swallowed and the caller can tell what happened.

---

## Intuition

Most code is written as a story about success: get the input, transform it, return the result. The failures are treated as interruptions to the story — a `try/catch` bolted around the edges, a `?` to shrug off a null, an empty `catch {}` to make the red squiggle go away. But the failures are not interruptions to the story. In a real system, *they are the story*. The network times out, the disk fills, the input is malformed, the third party returns nonsense, two requests race. A system's quality is mostly determined by how it behaves when things go wrong, because things go wrong constantly.

The instinct to treat errors as an afterthought is natural — the happy path is what you're trying to build, and it's more fun. But it produces systems that work in the demo and fall over in production, that lose data in ways no one can reproduce, that show users a spinner forever because a failure was swallowed three layers down.

This lesson is about flipping that instinct: treating failure as a primary design concern, with the same care you give the happy path. Three questions organize it: *where* should each failure be handled, *how* should it be represented in code, and *what* can the caller actually do about it?

---

## What's Actually Happening

### Recoverable vs unrecoverable

The first split is whether anyone can sensibly do something about the failure.

- A **recoverable** error is a condition the caller can reasonably respond to: a file not found (try a default), a payment declined (ask for another card), a network blip (retry). These are *expected* parts of operation — they're not bugs, they're conditions. They belong in the contract (Rung 5).
- An **unrecoverable** error means the program reached a state that should be impossible if the code were correct: a null where an invariant guaranteed a value, an array index that can't happen, a "this should never occur" branch. There's nothing sensible to do but fail loudly and let a human investigate. Trying to "handle" a programming bug by continuing usually corrupts state further.

The distinction matters because it dictates representation. Recoverable conditions should be in the normal control flow the caller is forced to consider. Unrecoverable ones should crash fast and visibly (an assertion, an unhandled exception, a panic) rather than being caught and papered over.

### Where to handle: fail fast vs degrade gracefully

*Fail fast* means surfacing a problem as close to its cause as possible rather than letting a bad value travel. If a function receives invalid input, the best time to complain is immediately — at the boundary — not three calls later when the bad value finally causes a crash far from its origin, where it's impossible to diagnose. Validating at the edge and failing fast keeps the distance between cause and symptom short, which is the single biggest factor in how debuggable a system is (Rung 10).

*Graceful degradation* means a higher level deciding to continue with reduced function rather than failing entirely — showing cached data when the live fetch fails, hiding a non-critical widget when its service is down. Degradation is a *deliberate, high-level* decision about user experience, not a default applied everywhere by swallowing errors. The art is choosing the right altitude: fail fast at the low levels where you can't make a good UX decision, and degrade at the high levels where you can.

```mermaid
flowchart TD
    A["Failure occurs"] --> B{"Recoverable by caller?"}
    B -->|"No, impossible state"| C["Fail loudly<br/>(assert/throw, let it crash)"]
    B -->|"Yes"| D{"Can this level make<br/>a good UX decision?"}
    D -->|"No, too low-level"| E["Fail fast at the boundary<br/>(reject invalid input immediately)"]
    D -->|"Yes, high-level caller"| F["Degrade gracefully<br/>(cached data, hide widget)"]
```
*Where to handle a failure: recoverability decides fail-fast versus degrade, and altitude decides who gets to make that call.*

### Trust boundaries: validate at the edge, trust within

A **trust boundary** is the line where untrusted data becomes trusted. Outside the boundary — user input, network responses, file contents, anything from another system — you assume nothing and validate everything. Inside the boundary, you've already validated, so you can write code that *assumes* validity and doesn't re-check at every level. This is what keeps validation from metastasizing into defensive checks scattered through every function.

The pattern: parse and validate once, at the edge, into a type that *guarantees* validity (Rung 5's "illegal states unrepresentable"). "Parse, don't validate" — transform untrusted input into a trusted type at the boundary, so the rest of the code receives a `ValidEmail`, not a `string` it has to keep re-checking. Now the trust boundary is visible in the types, and the interior is clean.

### How to represent: exceptions vs error values vs result types

Three common representations, each with tradeoffs:

- **Exceptions / throwing**: failure unwinds the stack until something catches it. Good for truly exceptional, often-unrecoverable cases and for letting many layers ignore an error they can't handle. Risk: the control flow is invisible in signatures — you can't tell from a type that a function throws, so callers forget to handle it.
- **Error return values** (the Go style): the function returns both a result and an error; the caller must look at both. Makes failure explicit and visible at every call site. Risk: verbose, and easy to ignore the error if the language doesn't force the check.
- **Result / Option types** (`Result<T, E>`, `Either`, `Option<T>`): failure is encoded *in the return type*, so the type system forces the caller to deal with both cases before extracting the value. Strongest guarantee that errors aren't dropped. Risk: ergonomic friction without language support; can be noisy.

There's no universal best — it depends on the language's idioms and whether the error is recoverable. The non-negotiable rule across all three: **a failure must be either handled deliberately or propagated visibly.** The cardinal sin is the third option — silently swallowing it.

### The swallowed error

An empty `catch {}`, a discarded error return, a `.catch(() => {})` on a promise — these convert a failure into a *lie*. The system continues as if nothing happened, in a state it was never designed for. The bug then surfaces somewhere else entirely, with no trace back to the real cause. Swallowed errors are among the most expensive bugs precisely because they destroy the information needed to diagnose them. If you genuinely intend to ignore an error, that intent must be explicit and commented ("ignoring — cache write failure is non-fatal, logged by the cache layer"), not silent.

---

## The Workflow (copy this)

For a piece of code that can fail:

**Step 1: Enumerate the failures.** List every way it can go wrong — bad input, failed dependency, violated invariant, concurrent modification. Don't let any stay implicit.

**Step 2: Classify each.** Recoverable (a caller can respond) or unrecoverable (a bug / impossible state)? This decides representation.

**Step 3: Choose the altitude.** For each failure, where should it be handled? Fail fast at the boundary for invalid input and bugs; bubble recoverable conditions up to the level that can make a UX or retry decision.

**Step 4: Choose the representation.** Per your language's idioms: throw for unrecoverable/exceptional, return an error value or result type for recoverable conditions the caller must consider. Put recoverable failures in the contract (Rung 5).

**Step 5: Establish the trust boundary.** Validate untrusted input once, at the edge, into a type that guarantees validity. Don't re-validate in the trusted interior.

**Step 6: Verify nothing is swallowed.** Walk every failure path. Each one must end in deliberate handling or visible propagation — never an empty catch.

---

## Produce the Artifact

The artifact is a **failure redesign** of one function. Worked example: `chargeForOrder(orderId)`.

**Original (everything swallowed):**
```js
async function chargeForOrder(orderId) {
  try {
    const order = await db.getOrder(orderId);
    const result = await paymentGateway.charge(order.total, order.card);
    await db.markPaid(orderId);
    return result;
  } catch (e) {
    return null; // <- the lie
  }
}
```
A `null` return collapses *four distinct failures* into one meaningless value. The caller can't tell "order not found" from "card declined" from "the database is down after we already charged the card" — the last of which is a money-losing data-integrity bug.

**Enumerate & classify:**
1. Order not found → *recoverable* (likely a bad id; tell the caller).
2. Card declined → *recoverable* (expected; the user retries with another card).
3. Payment gateway unreachable → *recoverable* (retry / try later).
4. `markPaid` fails *after* a successful charge → *critical*; the worst case, because the customer was charged but the order isn't marked paid. Must never be silent.

**Redesigned (explicit, nothing swallowed):**
```js
async function chargeForOrder(orderId) {
  const order = await db.getOrder(orderId);
  if (!order) return Result.err('ORDER_NOT_FOUND');

  let charge;
  try {
    charge = await paymentGateway.charge(order.total, order.card);
  } catch (e) {
    if (e instanceof CardDeclined)  return Result.err('CARD_DECLINED');
    if (e instanceof GatewayDown)   return Result.err('GATEWAY_UNAVAILABLE');
    throw e; // unknown gateway error: unrecoverable here, propagate loudly
  }

  try {
    await db.markPaid(orderId, charge.id);
  } catch (e) {
    // CRITICAL: money taken but state not recorded. Never swallow.
    await alerting.critical('charged-but-not-marked', { orderId, chargeId: charge.id });
    throw new ReconciliationRequired(orderId, charge.id);
  }

  return Result.ok(charge);
}
```

**What changed:** each recoverable failure is a distinct, named result the caller can branch on; the unknown gateway error propagates instead of being flattened; and the critical post-charge failure is *loud* — alerted and thrown with the data needed to reconcile — rather than hidden behind `null`. The caller now receives information, not a guess.

---

## Pitfalls

### Pitfall 1: The empty catch

`catch {}` / `.catch(() => {})` turns a failure into a silent lie. The fix: handle deliberately or propagate; if truly ignoring, comment why, explicitly.

### Pitfall 2: Collapsing distinct failures into one value

Returning `null`/`-1`/`false` for several different failures destroys the caller's ability to respond correctly. The fix: distinct, named errors per distinct failure.

### Pitfall 3: Catching too high

A giant `try` around a whole function catches errors so far from their cause that you can't tell what failed. The fix: catch narrowly, near the operation that can fail, where you still have context.

### Pitfall 4: Catching what you can't handle

Catching an exception only to log and continue (when you can't actually recover) hides a bug and corrupts state. The fix: only catch where you can do something meaningful; otherwise let it propagate.

### Pitfall 5: Re-validating everywhere

Defensive null-checks in every function (because you don't trust the inputs) bloat code and signal a missing trust boundary. The fix: validate once at the edge into a guaranteed-valid type; trust the interior.

### Pitfall 6: Using exceptions for normal control flow

Throwing for an expected, common condition (like "item not in cache") is slow and obscures intent. The fix: model expected conditions as ordinary return values (`Option`/`null`/`false`), reserve exceptions for the exceptional.

---

## Terms Used

- **Recoverable error** — a condition a caller can sensibly respond to; part of normal operation and the contract.
- **Unrecoverable error** — an impossible/bug state where the only safe response is to fail loudly.
- **Fail fast** — surface a problem as close to its cause as possible, keeping cause and symptom near each other.
- **Graceful degradation** — a deliberate high-level choice to continue with reduced function instead of failing entirely.
- **Trust boundary** — the line where untrusted input is validated; inside it, code may assume validity.
- **Parse, don't validate** — convert untrusted input into a type that guarantees validity at the edge, rather than re-checking everywhere.
- **Result / Option type** — a return type encoding success-or-failure, forcing the caller to handle both.
- **Swallowed error** — a failure silently discarded, destroying the information needed to diagnose it.

---

## Going Deeper

**What to read next:**

- Alexis King, "Parse, Don't Validate" — the definitive short piece on trust boundaries via types.
- The Go blog's "Error handling and Go" and Rust's `Result` docs — two contrasting, well-reasoned error philosophies; reading both clarifies the tradeoffs better than either alone.
- Ousterhout, *A Philosophy of Software Design*, "Define Errors Out of Existence" — the underrated move of designing interfaces so certain errors simply can't occur.

**Practice:**

Grep your codebase for empty catch blocks and discarded error returns. Each one is a latent silent failure. Pick three and make them explicit — you'll often find a real bug hiding behind one.

**Bridge to Rung 7:**

You now design contracts and their failure modes — but how do you *know* the implementation honors them? Tests are how you verify a contract holds, and, as the next rung shows, the difficulty of writing those tests is itself the sharpest feedback you get on whether your design (coupling, boundaries, interfaces) is any good.
