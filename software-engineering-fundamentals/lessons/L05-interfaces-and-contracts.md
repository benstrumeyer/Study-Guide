# Interfaces and Contracts

> **The core mental move**: the interface is the part of your design that everyone else builds on and that is most expensive to change later. Design it first, from the caller's side, and make the promises explicit — the surface *is* the design.

**Tier:** Intermediate  ·  **Lesson handle:** Design the interface for a small component (a rate limiter, a cache, a money type) *before* writing any implementation. Write its operations, and for each, state preconditions, postconditions, and what happens on misuse. Then check: can a caller use it wrong without the type system or a clear error stopping them?

---

## Intuition

When you buy a power drill, you don't read its internal schematics. You look at the trigger, the chuck, the battery slot — the *interface*. That surface is a promise: pull the trigger and it spins; this slot takes this battery. You depend entirely on those promises and never on the motor's wiring. The manufacturer can redesign the motor freely, but the moment they move the battery slot, every accessory you own breaks.

Software interfaces work the same way, and the same asymmetry holds: the *inside* of a component is cheap to change because only you depend on it, but the *interface* is expensive to change because everyone who calls it depends on it. Once five teams are calling your function, its signature and behavior are nearly frozen — changing them means coordinating five migrations.

This asymmetry is why interface design is where the leverage is. A good interface lets the implementation evolve freely behind it for years. A bad one — one that exposes the wrong things, or makes misuse easy — becomes a permanent tax paid by everyone who touches it. And the deepest version of this skill is that designing the interface first, from the *caller's* point of view, tends to produce better implementations than designing the implementation and exposing whatever leaks out.

---

## What's Actually Happening

### The interface is the contract, and the contract is more than types

A type signature — `charge(amount: Money): Receipt` — tells you the shapes that go in and come out. But the real contract includes things the types don't say:

- **Preconditions**: what the caller must guarantee before calling. "`amount` must be positive." "You must have called `connect()` first."
- **Postconditions**: what the callee promises in return, assuming preconditions held. "Returns a receipt whose `total` equals `amount`." "On success, the account balance is reduced by exactly `amount`."
- **Invariants**: what stays true throughout. "The balance never goes negative."
- **Error behavior**: what happens when the promise can't be kept. "Throws `InsufficientFunds` if the balance is too low; the balance is unchanged."
- **Side effects and their visibility**: does it mutate inputs, write to disk, make a network call?

Bertrand Meyer called this "design by contract": every operation is an agreement where the caller meets the preconditions and the callee, in return, guarantees the postconditions. Stating the contract explicitly — even just in a doc comment — is what lets caller and callee evolve independently without a meeting.

### Design from the caller's side

The most common interface mistake is designing inside-out: build the implementation, then expose whatever methods fell out of it. This produces interfaces shaped like the *mechanism* instead of the *need*. The caller ends up doing awkward dances — calling three methods in a specific order, passing flags that only make sense if you know the internals.

The fix is to write the *calling code first*, before the implementation exists. Write the code you *wish* you could write to solve the caller's problem, then make the interface match that. This is the kernel of test-driven design (Rung 7): the test is the first caller, and writing it first forces a caller-shaped interface. Interfaces designed this way tend to be smaller and more natural, because they're shaped by need rather than by implementation accident.

### Make the right thing easy and the wrong thing hard

A great interface guides callers into correct use and resists incorrect use — ideally making invalid states unrepresentable. Examples:
- A function that needs a non-empty list can take a type that *can't be empty* (a `NonEmptyList`), so the precondition is enforced by the compiler rather than a runtime check.
- A connection object that returns a *different type* once connected, so you can't call `query()` on an unconnected handle — the type system won't let you.
- A `Money` type instead of a bare `number`, so you can't accidentally add dollars to cents, or pass a quantity where a price was expected.

This is "making illegal states unrepresentable." The further you push correctness into the *types*, the fewer contracts have to be enforced (and documented, and remembered) at runtime. What the type system guarantees, no one has to test or comment.

### Information hiding: the interface should reveal intent, not mechanism

Going back to abstraction depth (Rung 2): a good interface is *narrow* (few operations, simple signatures) relative to the *functionality* it provides. It hides decisions that might change — the storage format, the algorithm, the wire protocol — so those can change without breaking callers. The classic test: if a likely future change to the implementation would force a change to the interface, the interface is leaking an implementation decision it should have hidden.

---

## The Workflow (copy this)

To design an interface:

**Step 1: Write the calling code first.** Before any implementation, write the code that *uses* the component to solve the real problem. Make it as clean as you'd want. This is your target interface.

**Step 2: Name the operations from intent.** Each operation should read as something the caller wants to *do* (`reserve(seat)`), not something the implementation *is* (`setStatusFlag(2)`).

**Step 3: Write the contract for each operation.** Preconditions (what the caller guarantees), postconditions (what you guarantee back), invariants, and error behavior. Even one line each.

**Step 4: Push correctness into types.** For each precondition, ask: can a type enforce this instead of a runtime check? Replace primitive parameters with domain types where it removes a class of misuse.

**Step 5: Misuse test.** Try to use your own interface incorrectly — wrong order, invalid value, skipped setup. If you *can*, and nothing stops you early and clearly, tighten it (better types, clearer errors, fewer ordering requirements).

**Step 6: Hide what changes.** Check each exposed detail: if the implementation changed plausibly, would this leak? If so, hide it behind the interface.

---

## Produce the Artifact

The artifact is an **interface spec written before implementation**. Worked example: a token-bucket rate limiter.

**Calling code I wish I could write:**
```js
const limiter = new RateLimiter({ capacity: 10, refillPerSecond: 2 });
if (limiter.tryAcquire(userId)) {
  handleRequest();
} else {
  reject(429);
}
```

**Operations and contracts:**

`new RateLimiter({ capacity, refillPerSecond })`
- *Preconditions:* `capacity > 0`, `refillPerSecond > 0`. Enforced at construction — throws `RangeError` on violation (fail fast, Rung 6), because a misconfigured limiter is a programming bug, not a runtime condition.
- *Postconditions:* returns a limiter where every key starts with a full bucket.
- *Invariant:* a key's token count is always between 0 and `capacity`.

`tryAcquire(key): boolean`
- *Preconditions:* `key` is a non-empty string. (Could be enforced by a `NonEmptyString` type.)
- *Postconditions:* returns `true` and decrements the key's bucket by one if a token was available; returns `false` and leaves the bucket unchanged otherwise. Refill based on elapsed time happens before the check.
- *Error behavior:* never throws for normal operation; a `false` return is *not* an error, it's the expected "rate exceeded" signal. (Deliberate choice: rate limiting is a hot path, and exceptions for the common "denied" case would be both slow and semantically wrong.)

**Misuse test:** Can a caller use this wrong?
- Passing `capacity: 0`? — caught at construction. Good.
- Forgetting to check the return value of `tryAcquire` and proceeding anyway? — *possible.* The boolean return doesn't force handling. Mitigation: document prominently; in a stricter language, return a `Permit | Denied` type the caller must pattern-match. Note this as a known soft spot.
- Calling with a non-string key? — caught by types.

**What's hidden (and can change freely):** that it's a token bucket at all. The interface promises "rate limiting," not "token bucket" — so swapping to a sliding-window algorithm later breaks no caller. That's the interface hiding a decision likely to change.

Notice this spec exists with *no implementation written yet*. The contract is the design; the implementation is a detail that must satisfy it.

---

## Pitfalls

### Pitfall 1: Designing inside-out

Exposing methods shaped by the implementation rather than the caller's need produces awkward, leaky interfaces. The fix: write the calling code first.

### Pitfall 2: Contracts that live only in your head

Unstated preconditions ("obviously you call `init()` first") become bugs the moment someone doesn't know them. The fix: write the contract down, at least as a doc comment; better, enforce it in types or assertions.

### Pitfall 3: Primitive obsession

Using bare `string`/`number` everywhere lets callers pass the wrong thing (an email where an id was wanted, cents where dollars were). The fix: introduce domain types for concepts that shouldn't be interchangeable.

### Pitfall 4: Leaking implementation in the interface

Exposing a method like `getInternalCacheMap()` welds callers to a decision you'll want to change. The fix: hide anything a plausible future implementation would alter.

### Pitfall 5: Over-wide interfaces

Exposing twenty methods "for flexibility" forces callers to learn a large surface and forces you to keep all twenty stable forever. The fix: expose the minimum that satisfies real needs (interface segregation); add operations when a real caller needs them.

### Pitfall 6: Errors as an afterthought in the contract

If the contract only describes the happy path, every caller invents its own guess about failures. The fix: make error behavior an explicit, equal part of the contract (the subject of the next rung).

---

## Terms Used

- **Interface** — the operations and promises a unit exposes; what callers depend on.
- **Contract** — the full agreement: preconditions, postconditions, invariants, and error behavior, beyond just types.
- **Precondition / postcondition** — what the caller must guarantee before / what the callee guarantees after.
- **Invariant** — a condition that always holds throughout an operation or object lifetime.
- **Design by contract** — Meyer's framing of operations as caller/callee agreements with explicit obligations.
- **Making illegal states unrepresentable** — using types so invalid inputs/states can't even be expressed.
- **Information hiding** — keeping likely-to-change decisions behind the interface so they can change freely.
- **Primitive obsession** — overusing built-in types instead of domain types, enabling misuse.

---

## Going Deeper

**What to read next:**

- *A Philosophy of Software Design* (Ousterhout) — "deep modules," "information hiding," and "define errors out of existence" are this rung in book form.
- Scott Wlaschin, "Designing with Types" (fsharpforfunandprofit.com) — the clearest practical tour of making illegal states unrepresentable, language-agnostic in spirit.
- Bertrand Meyer's "Design by Contract" — the original framing of preconditions/postconditions/invariants.

**Practice:**

Next time you build a component, write its full interface and contracts in a comment block *before* the implementation. Then implement to satisfy the contract. Notice how often the act of writing the contract changes the interface for the better.

**Bridge to Rung 6:**

The contract's "error behavior" clause is where most designs are vaguest — and where systems actually break. The next rung makes the unhappy path a first-class design concern: where to handle failure, how to represent it, and how to draw boundaries you can trust.
