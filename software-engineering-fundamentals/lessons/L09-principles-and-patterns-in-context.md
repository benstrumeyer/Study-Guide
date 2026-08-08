# Principles and Patterns in Context

> **The core mental move**: every design principle and pattern exists to resist a specific *force*. Apply it only when that force is actually present — a pattern without its motivating force is accidental complexity wearing a respectable name.

**Tier:** Expert  ·  **Lesson handle:** Pick one SOLID principle and one design pattern. For each, write the specific force it resists and a situation where applying it is *wrong* (the force is absent). Then find a place in real code where the force genuinely is present and show how the principle/pattern improves it.

---

## Intuition

Design principles and patterns are compressed experience. Someone hit the same structural problem enough times to name the recurring shape of a good solution — "strategy," "adapter," "dependency inversion" — so that the next person doesn't have to rediscover it from scratch. Used well, they're a shared vocabulary that lets a team say "let's make that a strategy" and instantly agree on a structure. That's genuine value: faster communication and access to battle-tested shapes.

But there's a failure mode that's epidemic in our field. Patterns get taught as a catalog of Good Things, and engineers — especially mid-career ones eager to demonstrate sophistication — start applying them because they're "best practice," not because the situation calls for them. A factory for an object that has exactly one implementation. A strategy interface with a single strategy. Five layers of inheritance to model two cases. This is **cargo cult** engineering: imitating the form of good design without its substance, and the result is pure accidental complexity (Rung 4) — except now it's harder to criticize because it has a name from a famous book.

The expert move — and the reason this is a high rung — is to invert the relationship. Don't start from the pattern and look for a place to use it. Start from the *force* in your situation — the specific pressure, usually "this part is likely to change and I don't want that change to ripple" — and reach for a principle or pattern *only if* that force is present and strong enough to justify the cost. The principle is the answer to a question; if you don't have the question, you don't need the answer.

---

## What's Actually Happening

### Every principle resists a named force

The principles aren't arbitrary rules; each one is a defense against a specific kind of pain. Read them as "if you're feeling *this* pressure, *this* helps":

- **Single Responsibility** (the S in SOLID): a unit should have one reason to change. *Force it resists:* a module that several different stakeholders/concerns all need to edit, so their changes collide and each risks breaking the others. If only one concern ever touches a module, splitting it buys nothing.
- **Open/Closed**: open to extension, closed to modification — you can add behavior without editing existing, tested code. *Force it resists:* having to repeatedly crack open stable, working code to bolt on new variants, risking regressions each time. If variants aren't being added, there's nothing to be open to.
- **Liskov Substitution**: subtypes must be usable anywhere their base type is, without surprises. *Force it resists:* inheritance hierarchies where a "child" violates the parent's contract (the classic square-is-not-a-rectangle), so polymorphic code breaks. Relevant only where you're actually substituting.
- **Interface Segregation**: clients shouldn't depend on methods they don't use. *Force it resists:* fat interfaces that force a class to implement (and break on changes to) operations irrelevant to it.
- **Dependency Inversion**: high-level policy shouldn't depend on low-level details; both depend on an abstraction. *Force it resists:* business logic welded to a specific database/vendor/framework, so swapping or testing it is impossible. If you'll never swap or test it in isolation, the indirection is unpaid-for.

And the cross-cutting ones:
- **DRY** resists *knowledge* being duplicated so that a single change must be made in many places (and one gets missed). Crucially it's about duplicated *knowledge/decisions*, not duplicated *text* — two functions that happen to look alike but encode different decisions are not a DRY violation, and merging them couples things that should change independently.
- **Composition over inheritance** resists the rigidity of deep class hierarchies, where behavior is locked at compile time and a change to a base class ripples through every descendant.
- **YAGNI** (from Rung 4) resists *all of the above being applied speculatively* — it's the counterweight that says the force must be *present*, not *imagined*.

### Patterns are reusable answers to recurring force-configurations

Design patterns (from the "Gang of Four" and beyond) are larger, named structures — strategy, adapter, observer, decorator, factory, facade, and the rest. Each is the canonical shape that resolves a particular configuration of forces:

- **Strategy** — *force:* you have several interchangeable algorithms for one job and need to select/swap them (including at runtime). Resolves it by putting each behind a common interface. *Absent force:* there's one algorithm and no prospect of another — then a strategy interface is just indirection.
- **Adapter** — *force:* you must use a component whose interface doesn't match what your code expects (a third-party library, a legacy module). Resolves it by wrapping it in the interface you want. *Absent force:* the interfaces already match.
- **Observer** — *force:* several parts must react to an event without the source knowing who they are (decoupling producer from consumers). *Absent force:* one known consumer — just call it.
- **Facade** — *force:* a subsystem is complex and most callers need only a simple slice. Resolves it with a simplified front door. *Absent force:* the subsystem is already simple.

The pattern's value is entirely contingent on its force. Strip the force and you're left with the structure's *cost* — more types, more indirection, more to understand — and none of its benefit.

### The cost side of the ledger

Why not apply patterns liberally "just in case"? Because each one is a trade (Rung 4, Rung 5): it buys flexibility/decoupling and it costs indirection, more moving parts, and a higher barrier to understanding. A reader now has to traverse the strategy interface to find the one implementation, or chase the observer wiring to learn who actually handles the event. That cost is paid *continuously, by every reader* (Rung 1), while the benefit (easy extension/swapping) is only realized *if and when* the change you anticipated actually arrives. Speculative patterns are a bet, paid upfront in readability, that often never pays out. This is why "prefer the boring, direct solution until a force demands otherwise" is not anti-intellectualism — it's correct cost accounting.

### Maturity is subtraction

There's a recognizable arc: the beginner writes tangled direct code; the intermediate engineer discovers patterns and applies them everywhere (the over-abstraction phase); the senior engineer applies them sparingly, where forces demand; and the expert often *removes* patterns that aren't earning their keep, collapsing speculative abstractions back to direct code. Knowing the patterns is table stakes. Knowing when *not* to use them — and being willing to delete an abstraction a respected predecessor added — is the actual signal of mastery.

---

## The Workflow (copy this)

When you're tempted to reach for a principle or pattern:

**Step 1: Name the force.** What specific pressure are you responding to? Usually it's "this part will change along axis X, and I don't want that change to ripple / force edits to stable code / be impossible to test." Write it in one sentence.

**Step 2: Check the force is real, not imagined.** Is the change actually anticipated (you have a concrete second case, a known requirement), or are you guessing it might happen someday? Imagined forces are YAGNI territory — stop here and write the direct code.

**Step 3: Identify the matching response.** Given a real force, which principle/pattern resolves *that specific* pressure? Match the force to the answer, not the answer to a place to use it.

**Step 4: Price it.** State what the pattern costs (extra types, indirection, reader effort) and confirm the force is strong enough to justify it. A weak force + an expensive pattern = don't.

**Step 5: Apply minimally.** Use the smallest version that resolves the force. One strategy interface for two real strategies, not a plugin framework for an imagined ten.

**Step 6: Be willing to remove it later.** If the anticipated change never came, or requirements moved, collapse the abstraction back to direct code. Patterns are reversible decisions; treat unused ones as debt (Rung 8).

---

## Produce the Artifact

The artifact is a **force analysis** for one principle and one pattern: the force, a wrong application, and a right one.

**Principle: Dependency Inversion**

- *Force it resists:* high-level business logic being welded to a low-level detail (a specific database, vendor SDK, or the system clock), making the logic impossible to test in isolation and expensive to change when the detail changes.
- *Where applying it is WRONG:* A small script that reads one config file and prints a report. Introducing a `FileReaderInterface` with injected implementations so the script "doesn't depend on the filesystem" adds three types and an indirection to resist a change (swapping the filesystem) that will *never happen*. The force is absent; the indirection is pure cost. Just call `readFile`.
- *Where the force is genuinely present:* An `InvoiceCalculator` that computes totals but currently calls `Stripe.getExchangeRate()` directly. The force is real: (1) we want to unit-test the calculation logic without network calls (Rung 7), and (2) we're likely to add a second payment provider. *Applying it:* the calculator depends on an `ExchangeRateProvider` interface; `StripeRateProvider` implements it; tests inject a fake returning fixed rates. The calculation logic is now testable in milliseconds and provider-agnostic. The indirection is paid for by two present forces.

**Pattern: Strategy**

- *Force it resists:* multiple interchangeable algorithms for one task, where the choice varies (by config, by context, at runtime) and you don't want a growing `switch` welded into the caller.
- *Where applying it is WRONG:* A `SortStrategy` interface with a single `QuickSortStrategy` implementation, "in case we need other sorts." One implementation, no concrete second case — the interface is indirection resisting an imagined force. The reader chases an interface to find there's exactly one option. Delete it; call `sort()`.
- *Where the force is genuinely present:* A shipping-cost calculator that must apply different rules per carrier (USPS, UPS, freight), the set of carriers grows, and the active carrier is chosen per order at runtime. The force is real and recurring. *Applying it:* a `ShippingRateStrategy` interface with one implementation per carrier, selected by a registry keyed on carrier. Adding a carrier now means adding one class, not editing a sprawling conditional in checkout (and it satisfies Open/Closed — because *here* the open/closed force is also present). The pattern earns its cost.

```ts
interface ShippingRateStrategy {
  quote(order: Order): Money;
}

class UspsRateStrategy implements ShippingRateStrategy {
  quote(order: Order): Money { /* USPS-specific rate lookup */ }
}
class FreightRateStrategy implements ShippingRateStrategy {
  quote(order: Order): Money { /* freight-specific rate lookup */ }
}

const strategy = shippingStrategies[order.carrier]; // registry keyed on carrier
return strategy.quote(order);
```

**The throughline:** identical principle, opposite verdicts — decided entirely by whether the force is present. That judgment, not the catalog knowledge, is the rung.

---

## Pitfalls

### Pitfall 1: Pattern-first thinking

Starting from "where can I use this pattern?" guarantees misapplication. The fix: start from the force in your situation; let it summon the pattern, never the reverse.

### Pitfall 2: Cargo-cult "best practices"

Applying something because it's labeled best practice, without its motivating force, adds complexity and resists criticism by authority. The fix: demand the force be named and present for every abstraction in review.

### Pitfall 3: DRY-ing things that only look alike

Merging two code fragments that are textually similar but encode *different* decisions couples things that should change independently — a worse outcome than the duplication. The fix: DRY *knowledge*, not *text*; ask whether the two will always change together.

### Pitfall 4: Speculative generality

Building the flexible, configurable, extensible version for needs that don't exist (the imagined force). The fix: YAGNI — build for present forces; keep it changeable so you can add flexibility when a real force arrives.

### Pitfall 5: Deep inheritance for code reuse

Reaching for inheritance to share code creates rigid hierarchies and Liskov violations. The fix: prefer composition; inherit only for genuine "is-a" substitutability.

### Pitfall 6: Refusing to remove patterns

Leaving a speculative abstraction in place out of deference to whoever added it, long after it's clear the force never materialized. The fix: treat unused abstractions as debt; collapse them.

---

## Terms Used

- **Force** — the specific pressure in a situation (likely change, need for variation/substitution/decoupling) that a principle or pattern is designed to resist.
- **SOLID** — Single responsibility, Open/closed, Liskov substitution, Interface segregation, Dependency inversion.
- **DRY** — each piece of *knowledge* has one authoritative home (about decisions, not duplicated text).
- **Composition over inheritance** — build behavior by combining parts rather than via deep class hierarchies.
- **Design pattern** — a named, reusable structure resolving a recurring configuration of forces (strategy, adapter, observer, …).
- **Cargo cult** — imitating the form of good design without the substance (the force).
- **Speculative generality** — abstraction built for imagined future needs; an absent force.
- **YAGNI** — the counterweight: require forces to be present, not hypothetical.

---

## Going Deeper

**What to read next:**

- The original *Design Patterns* (Gang of Four) for the catalog — but read it for the "when to use / consequences" sections, which name the forces, not just the structures.
- Sandi Metz, *Practical Object-Oriented Design in Ruby* (POODR) and her talk "All the Little Things" — the best modern teaching of *when* abstraction helps vs hurts, including the famous "duplication is far cheaper than the wrong abstraction."
- Search "The Wrong Abstraction" (Sandi Metz) — a short essay that's the perfect companion to this rung.

**Practice:**

Find an interface in your codebase with exactly one implementation. Ask: what force justifies it? If you can name a real, present one (testing seam, imminent second implementation), keep it. If you can't, you've found speculative complexity — consider collapsing it and feel how much the code simplifies.

**Bridge to Rung 10:**

Every rung so far has been about *building* well. The final rung is about what you do when well-built systems misbehave anyway — reasoning under uncertainty, debugging by hypothesis, and the senior judgment of knowing when good enough is genuinely enough.
