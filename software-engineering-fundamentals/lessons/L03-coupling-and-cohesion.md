# Coupling and Cohesion

> **The core mental move**: judge every boundary by two questions — how much do the parts on each side have to know about each other (coupling), and how well do the things inside one part belong together (cohesion)? Aim for low coupling, high cohesion.

**Tier:** Novice  ·  **Lesson handle:** Take a real module or file. List everything it depends on (its coupling) and everything it does (its cohesion). Mark one dependency that shouldn't cross the boundary and one responsibility that belongs elsewhere. Sketch the boundary you'd redraw.

---

## Intuition

Imagine a kitchen where the salt lives in the garage, the knives are in the bedroom, and every time you reach for a pan you accidentally knock over the spice rack. Cooking anything means running around the house, and moving one thing breaks three others. Now imagine a kitchen where everything for one task is in arm's reach, and the baking supplies are in their own cabinet that you can rearrange without touching the cookware.

The second kitchen has *high cohesion* (related things grouped together) and *low coupling* (the baking cabinet doesn't depend on the cookware drawer). The first has the opposite. This is, almost exactly, the difference between a codebase that's pleasant to change and one that fights you.

Every system gets divided into parts — functions, classes, modules, services. The hard part isn't dividing; it's dividing *well*. Coupling and cohesion are the two measures that tell you whether you divided well, and the remarkable thing is that nearly every complaint about a codebase ("it's a spaghetti mess," "you can't change anything without breaking everything," "this class does too much") is really a complaint about one of these two.

---

## What's Actually Happening

### Coupling: how much crosses the boundary

Coupling is the degree to which one unit depends on another. Two units are tightly coupled when one must know a lot about the other's internals, types, or assumptions to work — so a change on one side tends to force a change on the other. They're loosely coupled when they interact through a small, stable interface and neither cares how the other is built inside.

Coupling comes in degrees, from loose to tight:
- **Message/interface coupling** (loosest): units talk only through a defined interface, passing data. Change the internals freely.
- **Data coupling**: one passes the other exactly the data it needs.
- **Control coupling**: one passes a flag that tells the other *how* to behave, so it must know the other's internal modes.
- **Shared-state coupling**: units communicate through shared mutable global state — now order of operations matters and changes ripple invisibly.
- **Content coupling** (tightest): one reaches directly into another's internals. The worst case; almost any change breaks something.

The practical signal of tight coupling: "I changed X and Y broke, and I didn't expect Y to care about X."

### Cohesion: how well the insides belong together

Cohesion is the degree to which the elements inside a single unit belong together and serve one purpose. A highly cohesive module does one well-defined job; everything in it relates to that job. A low-cohesion module is a junk drawer — a `utils` file with date formatting, a database helper, and a string parser thrown together because nobody had a better home for them.

The practical signal of low cohesion: "this file changes for completely unrelated reasons" — a date-format change and a database change both touch the same module because both happen to live there.

### Why the goal is low coupling, high cohesion

These two together determine *changeability*, which is what most code spends its life undergoing. High cohesion means a change to one concern is localized to one place — you know where to look and what you'll affect. Low coupling means that localized change doesn't ripple outward into things that shouldn't have cared. Together they give you the property you actually want: **the blast radius of a change matches its conceptual size.** A small idea changes a small amount of code.

They're related but distinct. You can have high cohesion *and* tight coupling (well-organized modules that nonetheless depend heavily on each other's internals), or low coupling *and* low cohesion (independent junk drawers). You want both knobs turned the right way.

### Connascence: a sharper lens

For a more precise vocabulary, *connascence* names the specific ways two pieces of code are coupled — connascence of name (both must agree on a name), of position (both must agree on argument order), of meaning (both must agree that `1` means "active"), and so on. Stronger forms (meaning, position) are worse than weaker forms (name), and the refactoring goal is to convert strong connascence into weak, and keep any strong connascence local. You don't need the full taxonomy to start, but it turns "this feels coupled" into "these two agree on argument *position*, which I can convert to agreement on *name* by using a parameter object."

---

## The Workflow (copy this)

To evaluate or improve a boundary:

**Step 1: Inventory the coupling.** List what the unit depends on — imports, globals, parameters, other modules it reaches into. For each, ask: does it talk to that thing through a small interface, or does it know its internals?

**Step 2: Inventory the cohesion.** List what the unit *does* — its responsibilities. Ask: do these all serve one purpose, or is this a junk drawer of unrelated jobs?

**Step 3: Find the worst coupling.** Look for shared mutable state, control flags, and reaching into internals. These are the tight forms. Pick the one most likely to cause a surprising break.

**Step 4: Find the misplaced responsibility.** Look for the thing in this unit that changes for a different reason than everything else around it. That's a cohesion violation — it wants to live elsewhere.

**Step 5: Redraw the boundary.** Propose the move: extract the misplaced responsibility into a cohesive home; replace the tight coupling with a thinner interface (pass data instead of flags, inject a dependency instead of reaching for a global).

---

## Produce the Artifact

The artifact is a **boundary analysis**. Worked example: an `OrderService.checkout()` method.

**Coupling inventory:**
- Imports `Database` directly and writes SQL inline — *content/tight coupling to the persistence mechanism.*
- Reads a global `currentUser` — *shared-state coupling; behavior depends on hidden global state.*
- Calls `EmailSender.send(type, flag)` where `flag` toggles HTML vs text — *control coupling; checkout must know EmailSender's internal modes.*
- Takes an `Order` object and reads its fields — *data coupling; acceptable.*

**Cohesion inventory — what checkout does:**
- Validates the cart.
- Charges the payment.
- Writes the order to the database.
- Formats and sends a confirmation email.
- Logs analytics events.

That's five responsibilities spanning validation, payments, persistence, messaging, and analytics. **Low cohesion**: this method changes whenever *any* of those five concerns changes.

**The dependency that shouldn't cross the boundary:** the global `currentUser`. Checkout's behavior silently depends on global state, which makes it untestable and order-dependent. *Redraw:* pass the user in as a parameter (convert shared-state coupling to data coupling).

**The responsibility that belongs elsewhere:** email formatting and sending. *Redraw:* checkout should emit an `OrderPlaced` event or call a narrow `notifications.orderConfirmed(order)` interface; it shouldn't know about HTML-vs-text. This raises cohesion (checkout is about placing orders) and loosens coupling (no control flag).

**Sketch of the redrawn boundary:** `checkout(order, user)` orchestrates `payments.charge()`, `orders.save()`, and emits `OrderPlaced`; separate cohesive modules own payments, persistence, and notification, each behind a thin interface. Checkout now changes only when the *checkout flow* changes.

```mermaid
flowchart TD
    Checkout["checkout(order, user)"]
    Checkout --> Payments["payments.charge()"]
    Checkout --> Orders["orders.save()"]
    Checkout -->|"emits"| Event["OrderPlaced event"]
    Event --> Notifications["notifications.orderConfirmed()"]
```
*The redrawn boundary: checkout orchestrates three cohesive modules through thin interfaces instead of reaching into their internals.*

---

## Pitfalls

### Pitfall 1: Chasing zero coupling

Parts of a system *must* interact; coupling can't be zero, and trying to eliminate it produces absurd indirection. The fix: aim for *loose* coupling through good interfaces, not *no* coupling.

### Pitfall 2: The `utils` junk drawer

A file named `utils`, `helpers`, `common`, or `misc` is almost always a cohesion failure waiting to grow. The fix: name modules after the concept they own; if something doesn't fit, that's a signal it needs its own home, not a dumping ground.

### Pitfall 3: Hidden coupling through shared state

Global variables, singletons, and shared mutable objects couple everything that touches them, invisibly. The fix: prefer passing dependencies explicitly (parameters, injection) so the coupling is visible in the signature.

### Pitfall 4: Splitting by layer instead of by concern

Forcing every feature's code into `controllers/`, `services/`, `models/` can scatter one cohesive feature across the codebase — high coupling between layers, low cohesion within them. The fix: consider organizing by feature/domain so related things stay together.

### Pitfall 5: Confusing "few files" with "low coupling"

Merging everything into one big module *hides* coupling rather than reducing it. The fix: judge coupling by how much knowledge crosses conceptual boundaries, not by file count.

---

## Terms Used

- **Coupling** — how much one unit depends on another's internals or assumptions; lower means changes don't ripple.
- **Cohesion** — how well the elements inside a unit belong together and serve one purpose; higher is better.
- **Blast radius** — how much of the system a change affects; good boundaries keep it proportional to the change's size.
- **Shared-state coupling** — units communicating through shared mutable state; a tight, invisible form.
- **Control coupling** — passing a flag that dictates another unit's internal behavior, forcing knowledge of its modes.
- **Content coupling** — one unit reaching directly into another's internals; the tightest, worst form.
- **Connascence** — a taxonomy of the specific ways two pieces of code must change together (name, position, meaning, …).
- **Separation of concerns** — organizing so each distinct responsibility lives in one place.

---

## Going Deeper

**What to read next:**

- *Structured Design* (Constantine & Yourdon) is the origin of coupling/cohesion; you don't need the book, but knowing the terms are 50 years old underscores how fundamental they are.
- Search "connascence" (Jim Weirich's talk "The Building Blocks of Modularity") for the sharper vocabulary.
- *A Philosophy of Software Design*, Ousterhout — "deep modules" is cohesion and information-hiding restated for a modern audience.

**Practice:**

Open the largest file in a codebase you know and list its responsibilities. If you write more than three unrelated ones, you've found a cohesion problem. Then grep for any global it touches — that's your hidden coupling.

**Bridge to Rung 4:**

You can now judge whether a boundary is well placed. But some of the complexity inside those boundaries is unavoidable — it comes from the problem itself — while some is self-inflicted. The next rung gives you the distinction that tells you which complexity to fight and which to accept: essential versus accidental.
