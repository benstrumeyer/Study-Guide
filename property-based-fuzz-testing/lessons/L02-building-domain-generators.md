# L02 — Building Generators for Your Domain

## Intuition

L01 sold you on the paradigm: stop writing `input → expected output` pairs, start writing claims that must hold for *any* valid input. That claim is only as good as the "any valid input." If you leave it to `fc.anything()` or `st.integers()`, the tool will happily spend its whole run hammering on inputs that could never occur in production — and it will just as happily *never* generate the one shape that actually breaks your code, because that shape is a needle in a haystack of uniformly random noise.

A hand-composed generator is a model of your domain. It's the same discipline as writing a schema or a set of validation rules, except instead of *rejecting* bad values it *manufactures* good ones — deliberately including the ugly, boundary-hugging, "nobody would ever really send that" good ones. Built-in arbitraries (`fc.integer()`, `st.text()`) are your alphabet. This lesson is about writing the grammar: composing, transforming, and biasing that alphabet until it produces things that look like your `Order`, your `DateRange`, your `UserProfile` — including the `Order` with a $0.01 item, the `DateRange` that's zero-width, the `UserProfile` with a name that's four emoji and a null byte.

Skipping this step is the single most common reason teams try property-based testing once, get a wall of meaningless "found a bug" reports on inputs their domain layer would have rejected in five milliseconds, and conclude the whole paradigm is noise. It isn't noise. It's an unaimed generator.

## What's actually happening

An arbitrary (fast-check's term) or strategy (Hypothesis's term) is not "a random value." It's a *recipe* paired with a *shrink strategy* — a small program that, given a size/entropy budget, produces a value, and that also knows how to produce smaller/simpler candidates from any value it already produced. Every combinator you reach for has to preserve both halves.

- **`.map(fn)`** — transform a generated value into another shape, purely, with no dependency on anything else. `fc.integer().map(n => n * 2)` is still "an even number," and it still shrinks toward zero because the shrinker shrinks the *input* integer and reapplies `fn`. This is the same functor intuition as `Array.map` or `Promise.then` — you're pushing a pure function through a container, and the container (the shrink tree) comes along for free.
- **`.chain(fn)` (fast-check) / `@composite` + `strategy.flatmap` (Hypothesis)** — generate a value, then use *that value* to decide what to generate next. This is what you reach for the moment one field's shape or valid range depends on another field's generated value: "pick a country, then generate a postal code whose format depends on the country," or "pick a start date, then generate an end date that's guaranteed to be after it." This is the monadic bind — you cannot express "later depends on earlier" with `map` alone, because `map`'s function only gets to transform, never to branch into a whole new sub-generator.
- **`.filter(pred)`** — throw away generated values that don't satisfy `pred` and retry. It is the easiest combinator to reach for and the easiest to abuse (see Pitfalls). Every framework caps how many consecutive discards it will tolerate before giving up the run with an error like fast-check's "Arbitrary discarded too much" or Hypothesis's `FailedHealthCheck: filter_too_much`.
- **`fc.letrec(tie => ({...}))`** — the tool for *recursive* domain shapes: JSON values, expression trees, nested comment threads, gift bundles that contain gift bundles. JavaScript/TypeScript can't let a `const` reference itself inside its own initializer, so `letrec` hands you a `tie('name')` function that lazily resolves the self-reference once the whole object of arbitraries has been assembled. Hypothesis's equivalent is `st.recursive(base, extend)`.
- **Size / weighting** — property-testing frameworks scale an internal "size" parameter as a run progresses (fast-check) or use a byte budget the shrinker consumes (Hypothesis's newer engine), so *early* generated values skew small and *later* ones skew large. That's good for catching scaling bugs, but it means uniform random sampling will visit the interesting boundary values (0, 1, -1, max-int, empty string, exactly-the-limit) only rarely, proportional to how much of the total space they occupy — which for a boundary is measure-zero-ish. If you want the shrinker's favorite failure-magnets to actually get *hit* every run, not eventually, you weight them in explicitly. That's "edge-case biasing," and it's the single highest-leverage thing a hand-written generator buys you over a built-in one.

## The workflow

1. **Write the invariants down first.** Before typing a single `fc.record`, list what makes a value a *valid* member of the domain (this is the artifact of L01 — reuse it). For an `Order`: at least one line item, positive quantities, `promisedDeliveryDate` on or after `createdAt`, discount codes only apply above a subtotal threshold.
2. **Inventory the primitive fields and their natural bounds.** SKU format, price range, quantity range, allowed country codes. Each one maps to a built-in arbitrary as a starting point — don't hand-roll a string generator when `fc.integer({ min, max })` already does the job.
3. **Compose independent fields with `record`/`tuple`/`dict`.** Most of an object's fields don't depend on each other. Get those working first with plain `fc.record({...})`.
4. **Reach for `chain` only where a real dependency exists.** If field B's valid range depends on field A's generated value, that's a `chain`. If it doesn't, resist the urge — `chain` makes shrinking measurably worse (see Pitfalls), so it's a targeted tool, not a default.
5. **Reach for `letrec` only for genuinely recursive shapes**, and always give the base case a much higher selection weight than the recursive case, so generation and shrinking both terminate quickly instead of building unbounded trees.
6. **Derive, don't duplicate.** Any field whose value is a pure function of other fields (a total, a count, a computed hash) should be produced with `.map` from the already-generated fields — never generated independently and hoped to agree.
7. **Get the "boring middle" working before you touch edge cases.** Sample it (`fc.sample(arb, 10)` / Hypothesis's `@given(...)` on a throwaway test), eyeball the output, confirm it looks like real domain data.
8. **Now deliberately reinject the values the boring middle will basically never produce**: zero, one, the exact max, one past the max, empty collections, single-element collections, duplicate keys, unicode/RTL/emoji/zero-width characters, exact threshold boundaries, same-instant timestamps, leap days. Blend them in with `fc.oneof` at a low-but-nonzero weight (roughly 10–20%) so every run has a real chance of hitting them without them dominating the "normal" case.
9. **Avoid `filter` for anything that rejects more than a small slice of the space.** If a predicate would reject most generated values, that's a sign you should be *constructing* valid values directly (steps 3–5), not generating-then-discarding.
10. **Put the generator in a shared module.** Every property that needs "a valid `Order`" should import the same one. When the domain's validation rules change, you update one file, and every property downstream gets the update — this is the same "single source of truth" argument you'd make for a schema.

## Produce the artifact

The domain type: an e-commerce `Order` — line items (possibly nested gift bundles), a shipping address whose format depends on country, a delivery promise date that must follow the creation date, and a discount code that's only legal above a subtotal threshold. This is deliberately the kind of object real codebases have dozens of: several independent fields, one recursive substructure, two cross-field dependencies, and a derived value.

```typescript
// generators/order.ts
import fc, { Arbitrary } from 'fast-check';

// ---------------------------------------------------------------------------
// A curated pool of adversarial strings, blended into every free-text field.
// This is the cheapest, highest-yield edge-case bias in the whole module:
// real bug reports (mis-encoded names, injection payloads, RTL rendering,
// truncation) cluster around exactly these shapes far more than uniform
// random Unicode does.
// ---------------------------------------------------------------------------
const NASTY_STRINGS = [
  '',
  ' ',
  "O'Brien",
  'İstanbul',
  '  leading and trailing whitespace  ',
  '🎉🎉🎉 gift for you 🎉🎉🎉',
  'a'.repeat(500),
  'null',
  'undefined',
  '<script>alert(1)</script>',
  '日本語のテスト住所',
  '​​', // zero-width spaces — renders empty, isn't empty
];

const freeText = (maxLength = 60): Arbitrary<string> =>
  fc.oneof(
    { weight: 8, arbitrary: fc.string({ minLength: 1, maxLength }) },
    { weight: 2, arbitrary: fc.constantFrom(...NASTY_STRINGS) },
  );

// ---------------------------------------------------------------------------
// Country-dependent address. `chain` is required here: the postal code's
// *format* depends on which country was picked, so it can't be a sibling
// field in a plain fc.record — it has to be generated from the country.
// ---------------------------------------------------------------------------
type Country = 'US' | 'CA' | 'GB' | 'JP';

interface Address {
  country: Country;
  line1: string;
  postalCode: string;
}

const postalCodeFor = (country: Country): Arbitrary<string> => {
  const digits = fc.stringOf(fc.constantFrom(...'0123456789'.split('')), { minLength: 5, maxLength: 5 });
  switch (country) {
    case 'US':
      return digits;
    case 'CA':
      return fc
        .tuple(fc.constantFrom(...'ABCEGHJKLMNPRSTVXY'.split('')), fc.integer({ min: 0, max: 9 }))
        .map(([letter, digit]) => `${letter}${digit}A ${digit}${letter}${digit}`);
    case 'GB':
      return fc.constantFrom('SW1A 1AA', 'EC1A 1BB', 'M1 1AE', 'B33 8TH');
    case 'JP':
      return fc
        .tuple(fc.integer({ min: 100, max: 999 }), fc.integer({ min: 0, max: 9999 }))
        .map(([a, b]) => `${a}-${String(b).padStart(4, '0')}`);
  }
};

const addressArb: Arbitrary<Address> = fc
  .constantFrom<Country>('US', 'CA', 'GB', 'JP')
  .chain((country) =>
    fc.record({
      country: fc.constant(country),
      line1: freeText(80),
      postalCode: postalCodeFor(country),
    }),
  );

// ---------------------------------------------------------------------------
// Recursive cart node: a leaf line item, or a gift bundle containing more
// cart nodes (possibly other bundles). `letrec` ties the self-reference.
// Weight 5:1 toward the leaf case is the load-bearing bias here — without
// it, letrec will happily build deep, slow-to-shrink trees.
// ---------------------------------------------------------------------------
interface LineItem {
  kind: 'item';
  sku: string;
  quantity: number;
  unitPriceCents: number;
  giftWrap: boolean;
}

interface Bundle {
  kind: 'bundle';
  label: string;
  items: CartNode[];
}

type CartNode = LineItem | Bundle;

const skuArb: Arbitrary<string> = fc.stringOf(
  fc.constantFrom(...'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789'.split('')),
  { minLength: 6, maxLength: 6 },
);

// Biased quantities: mostly a plausible cart quantity, but with deliberate
// weight on the two ends the UI actually enforces (1 and the max of 99),
// since off-by-one bugs live at boundaries, not in the middle of a range.
const quantityArb: Arbitrary<number> = fc.oneof(
  { weight: 6, arbitrary: fc.integer({ min: 1, max: 20 }) },
  { weight: 2, arbitrary: fc.constant(1) },
  { weight: 1, arbitrary: fc.constant(99) },
);

// Biased prices: mostly a realistic dollar range, but with deliberate
// weight on the cent-rounding edge and on the exact free-shipping
// threshold (currently $50.00) and one cent below it — that boundary is
// exactly where off-by-one comparison bugs (`>` vs `>=`) hide.
const unitPriceCentsArb: Arbitrary<number> = fc.oneof(
  { weight: 6, arbitrary: fc.integer({ min: 100, max: 50_000 }) },
  { weight: 1, arbitrary: fc.constant(1) },
  { weight: 1, arbitrary: fc.constant(4_999) },
  { weight: 1, arbitrary: fc.constant(5_000) },
);

const lineItemArb: Arbitrary<LineItem> = fc.record({
  kind: fc.constant('item' as const),
  sku: skuArb,
  quantity: quantityArb,
  unitPriceCents: unitPriceCentsArb,
  giftWrap: fc.boolean(),
});

const { cartNode } = fc.letrec<{ cartNode: CartNode }>((tie) => ({
  cartNode: fc.oneof(
    { weight: 5, arbitrary: lineItemArb },
    {
      weight: 1, // low weight keeps bundle nesting shallow and runs fast
      arbitrary: fc.record({
        kind: fc.constant('bundle' as const),
        label: freeText(40),
        items: fc.array(tie('cartNode') as Arbitrary<CartNode>, { minLength: 1, maxLength: 3 }),
      }),
    },
  ),
}));

// ---------------------------------------------------------------------------
// Order: composes everything above, and adds the two cross-field
// dependencies that `chain` exists for.
// ---------------------------------------------------------------------------
interface Order {
  orderId: string;
  customerEmail: string;
  address: Address;
  items: CartNode[];
  createdAt: Date;
  promisedDeliveryDate: Date;
  discountCode: string | null;
}

const emailArb: Arbitrary<string> = fc.oneof(
  { weight: 6, arbitrary: fc.emailAddress() },
  {
    weight: 1,
    arbitrary: fc.constantFrom(
      'a@b.co',
      'first.last+promo@sub.example.co.uk',
      'ünïcödé@example.com',
    ),
  },
);

const subtotalCents = (items: CartNode[]): number =>
  items.reduce(
    (sum, node) =>
      sum +
      (node.kind === 'item'
        ? node.unitPriceCents * node.quantity
        : subtotalCents(node.items)),
    0,
  );

const addDays = (date: Date, days: number): Date =>
  new Date(date.getTime() + days * 24 * 60 * 60 * 1000);

const orderArb: Arbitrary<Order> = fc
  .record({
    orderId: fc.uuid(),
    customerEmail: emailArb,
    address: addressArb,
    // minLength: 1 — an empty cart is not a valid Order, so it's excluded
    // by construction rather than generated-then-filtered (see Pitfalls).
    items: fc.array(cartNode, { minLength: 1, maxLength: 8 }),
    createdAt: fc.date({ min: new Date('2020-01-01T00:00:00Z'), max: new Date('2027-01-01T00:00:00Z') }),
  })
  .chain((base) =>
    fc.record({
      orderId: fc.constant(base.orderId),
      customerEmail: fc.constant(base.customerEmail),
      address: fc.constant(base.address),
      items: fc.constant(base.items),
      createdAt: fc.constant(base.createdAt),
      // Generate the *offset*, not an independent date — this is what
      // guarantees promisedDeliveryDate >= createdAt by construction.
      // 0 is deliberately in range: same-day delivery is a real case.
      promisedDeliveryDate: fc.integer({ min: 0, max: 30 }).map((daysOut) => addDays(base.createdAt, daysOut)),
      // Discount codes are only legal above the $50 subtotal threshold —
      // generating one unconditionally would produce Orders that violate
      // a real business rule, not "interesting invalid input."
      discountCode:
        subtotalCents(base.items) >= 5_000
          ? fc.oneof(fc.constant(null), fc.constantFrom('WELCOME10', 'SUMMER20'))
          : fc.constant(null),
    }),
  );

export { orderArb, addressArb, cartNode as cartNodeArb };
export type { Order, Address, CartNode, LineItem, Bundle };
```

**Edge cases deliberately biased in, and why:**

| Field | Bias | Real bug this targets |
|---|---|---|
| `items.length` | never 0 (by construction, not filter) | "empty cart checkout" crash class |
| `quantity` | weighted toward exactly `1` and exactly `99` | off-by-one in min/max quantity validation |
| `unitPriceCents` | weighted toward `1`, `4_999`, `5_000` | rounding bugs and `>` vs `>=` at the free-shipping threshold |
| bundle nesting | 5:1 leaf-to-bundle weight in `letrec` | keeps trees shallow (fast, shrinkable) while still exercising recursion at all |
| free-text fields | 20% drawn from `NASTY_STRINGS` | unicode/whitespace/injection rendering bugs in names and labels |
| `promisedDeliveryDate` offset | includes `0` | same-day delivery, a real and easily-mishandled case |
| `discountCode` | only generated when `subtotalCents >= 5_000` | prevents manufacturing "impossible" fixtures that don't correspond to any real business state |

A Python/Hypothesis reader would recognize the same shape via `@composite`:

```python
from hypothesis import strategies as st

NASTY_STRINGS = ["", " ", "O'Brien", "İstanbul", "🎉" * 3, "a" * 500, "null"]

def free_text(max_length=60):
    return st.one_of(
        st.text(min_size=1, max_size=max_length),
        st.sampled_from(NASTY_STRINGS),
    )

@st.composite
def orders(draw):
    created_at = draw(st.datetimes(min_value=..., max_value=...))
    items = draw(st.lists(cart_nodes(), min_size=1, max_size=8))  # never empty
    days_out = draw(st.integers(min_value=0, max_value=30))       # offset, not independent date
    subtotal = subtotal_cents(items)
    discount = draw(st.none() if subtotal < 5_000 else st.one_of(st.none(), st.sampled_from(["WELCOME10", "SUMMER20"])))
    return Order(
        created_at=created_at,
        promised_delivery_date=created_at + timedelta(days=days_out),
        items=items,
        discount_code=discount,
    )
```

Same three moves, different syntax: `draw()` inside `@composite` *is* `chain`, `st.lists(min_size=1)` *is* construct-valid-not-filter, and the dependent `promised_delivery_date` computation *is* deriving instead of generating independently.

## Pitfalls

- **Generate-then-filter starvation.** Writing `fc.array(cartNode).filter(items => items.length > 0)` instead of `fc.array(cartNode, { minLength: 1 })` looks equivalent but isn't: if the predicate rejects a large fraction of the space, the framework burns its retry budget and aborts the run ("Arbitrary discarded too much" / `filter_too_much`). Whenever the invalid region is more than a sliver, restructure the generator to make invalid values unrepresentable instead of filtering them out.
- **Independently generated derived fields.** Generating `totalCents` with its own `fc.integer()` instead of `.map`-ing it from `items` produces `Order` fixtures where the total doesn't match the line items — "bugs" your property finds that aren't bugs, they're bad fixtures. If a field is a function of other fields in production, make it a function of other fields in the generator too.
- **Unbounded recursion in `letrec`.** Equal weighting between the base case and the recursive case in a `letrec` (or forgetting to weight at all) produces occasional very deep trees — slow to generate, slow to shrink, and prone to stack overflows in the code under test for reasons that have nothing to do with the bug you're hunting. Always bias sharply toward the base case.
- **Generators that only produce "nice" data.** A generator that only ever emits ASCII names, round dollar amounts, and mid-range quantities defeats the purpose — it's a fancier example-based test with extra steps. If you're not deliberately blending in the ugly values (Step 8 of the workflow), you're not doing property-based testing, you're doing randomized example testing.
- **`chain`-heavy generators degrade shrinking.** Because the second arbitrary in a `chain` is *computed from* the first generated value, some shrinker implementations can't always shrink the first value and recompute the second cleanly — you can end up with a failing case that shrinks less than a pure `record`/`map` composition would. Use `chain` only for genuine dependencies (this lesson uses it exactly twice, for postal code format and for date ordering), not as a default composition tool. L03 covers how to read a shrink that got stuck.
- **Reusing generator-internal domain logic as the property's oracle.** `subtotalCents` above is fine to use *inside the generator* to decide discount eligibility. It would be a bug to import that same function into the property and assert `order.total === subtotalCents(order.items)` if the code under test computes the total the same way — you'd be testing that a function agrees with itself. The oracle for a property must be independent of the generator's internal wiring (more on oracle design in L04).
- **Ignoring the runtime budget.** A `letrec`-based tree generator with high branching factor and no depth cap can make a single property run take seconds instead of milliseconds; multiplied by hundreds of runs and dozens of properties, that's the difference between a CI job that fits in a coffee break and one that gets skipped under time pressure (L08).

## Terms used

- **Arbitrary / strategy / generator** — the recipe-plus-shrink-tree object that produces values of a given type (fast-check: `Arbitrary<T>`; Hypothesis: `SearchStrategy[T]`).
- **Combinator** — a function that builds a new arbitrary out of existing ones (`map`, `chain`, `filter`, `oneof`, `record`, `array`, `tuple`).
- **`map`** — pure transformation of a generated value; preserves shrinking automatically.
- **`chain` / `flatMap` / `@composite` + `draw`** — generate a value, then use it to pick or construct the next arbitrary; the tool for cross-field dependencies.
- **`filter`** — reject generated values that fail a predicate and retry; expensive and shrink-hostile if overused.
- **`letrec` / `st.recursive`** — ties a self-referential knot for recursive/tree-shaped domain types.
- **Bias / weighting** — skewing a generator (via `oneof` weights, a curated constant pool, or narrowed ranges) so specific values — usually boundaries — appear far more often than uniform randomness would produce.
- **Construct-valid vs. generate-and-filter** — building the generator so invalid values are structurally impossible, versus generating from a wider space and discarding invalid results; prefer the former whenever the invalid region isn't a sliver.
- **Oracle** — the independent way a property decides whether an output is correct; must not share implementation with the generator's internal helper logic.
- **Derived field** — a field whose value is a pure function of other already-generated fields; should be produced with `map`, never generated independently.
- **Nasty strings** — a curated pool of adversarial text (unicode, whitespace, injection payloads, control characters) blended into free-text generators at low weight.
- **Size context** — the internal budget (fast-check's `size`, Hypothesis's byte buffer) that scales how large/complex generated values tend to be over the course of a run.

## Going deeper

- L01, [Why Your Example Tests Keep Missing Bugs](./L01-why-examples-miss-bugs.md) — the invariant-finding step this lesson assumes you've already done.
- L03, [Reading the Shrink: From Failure to Minimal Counterexample](./L03-reading-the-shrink.md) — what happens when one of these generators finds a real failure, and why `chain`-heavy generators can shrink worse.
- L04, [The Property Patterns Playbook](./L04-property-patterns-playbook.md) — now that you can generate a realistic `Order`, this is what to *assert* about it.
- L09, [Finding the High-Value Boundary: APIs, Concurrency, and Security](./L09-high-value-fuzzing-targets.md) — where domain generators like this one pay for themselves fastest.
- [../testing-strategy/_index.md](../../testing-strategy/_index.md) — where generative tests fit relative to unit/integration/e2e investment.
- [../domain-driven-design/_index.md](../../domain-driven-design/_index.md) — the invariant-and-validation vocabulary this lesson borrows for "what makes a value valid."
- [../api-design/_index.md](../../api-design/_index.md) — request/response schemas are one of the most common generator targets in practice.
- [../typescript/_index.md](../../typescript/_index.md) and [../python/_index.md](../../python/_index.md) — language-specific idioms for fast-check and Hypothesis respectively.
