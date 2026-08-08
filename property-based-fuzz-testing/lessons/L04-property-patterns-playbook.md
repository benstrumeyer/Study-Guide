# L04 — The Property Patterns Playbook

*Catalogs the reusable property shapes — invariant, round-trip, oracle/differential, metamorphic, idempotence/commutativity — and applies several of them to one real function.*

By L01-L03 you can spot a property, build a generator for it, and read a shrunk failure. What's still missing is the thing that makes property-based testing fast in practice: a small, reusable library of *shapes* a property can take, so that when you sit down in front of unfamiliar code you're not starting from a blank page — you're pattern-matching. This lesson is that library, applied end to end to one real module.

## Intuition

Think of property patterns the way a carpenter thinks about joints. A dovetail joint, a mortise-and-tenon, a butt joint — each one is a reusable *shape* for connecting two pieces of wood, and an experienced carpenter doesn't invent a new joint for every project. They look at the pieces in front of them and recognize "this is a dovetail situation." Property patterns work the same way. You don't invent a fresh testing strategy for every function. You look at the function's *shape* — does it have a natural inverse? A trusted second implementation lying around? A predictable reaction to a related input? — and that shape tells you which pattern to reach for.

This matters because most engineers who try property-based testing and bounce off it get stuck on the same wrong question: "what's the correct output for this input?" That question is exactly what you *don't* have to answer for most of these patterns. Round-trip doesn't require knowing the correct decoded value — it only requires that decode undoes encode. Oracle testing doesn't require you to compute the answer by hand — it requires a second, independently-trusted way to compute it. Metamorphic testing doesn't require an oracle at all — it requires a *relationship* between two related inputs' outputs. The pattern library is what turns "I don't know what the right answer is" from a blocker into a non-issue.

## What's actually happening

Six shapes cover the overwhelming majority of properties you'll write. They're not mutually exclusive — a single function often supports several at once, and stacking patterns on the same function gives you a much stronger net than picking just one.

**Invariant / structural property.** The weakest and cheapest pattern: assert something that must hold about the output, checked directly, with no second implementation and no inverse operation required. "The output list is always sorted." "The total balance is never negative." "The parsed array has the same length as the input array." Invariants are often the first property you can write for a function before you've figured out anything stronger — and they're a good warm-up because they catch a surprising fraction of bugs for almost no design effort.

**Round-trip property.** `∀x. decode(encode(x)) == x`. Applies whenever a function has a natural inverse: serializers/deserializers, encoders/decoders, compressors, parsers paired with formatters. This is usually the single highest-value property you can write for any format-handling code, because it forces every character class, delimiter, and escape rule through both directions at once.

**Oracle / differential property.** `∀x. yourImpl(x) == trustedImpl(x)`. Applies whenever a second, *independently derived* source of truth exists: a reference library, a slower-but-obviously-correct brute-force version, an older release you're refactoring away from. The key word is independent — see Pitfalls for what happens when it isn't.

**Metamorphic property.** `∀x. relation(f(x), f(transform(x)))`. Applies when no oracle exists at all — the classic hard cases are ML models, search ranking, compilers, anything where "the correct output" isn't independently computable. Instead of checking absolute correctness, you check that a *known transformation of the input* produces a *predictable transformation of the output*. Sorting a list and sorting its reverse should produce the same result. Translating a sentence and translating the same sentence in ALL CAPS should produce translations that only differ in case. Searching with an added filter should return a subset of searching without it.

**Idempotence property.** `∀x. f(f(x)) == f(x)`. Applies to normalizers, formatters, sanitizers, dedupers, "ensure X exists" setup functions — anything that's conceptually supposed to converge to a stable state. A famous real example: Prettier's own test suite property-checks that formatting already-formatted code is a no-op.

**Commutativity / associativity property.** Commutativity: `f(a, b) == f(b, a)`. Associativity: `f(f(a, b), c) == f(a, f(b, c))`, or more practically, "grouping/chunking the work differently produces the same result." These apply to combiners, mergers, reducers, and — critically — anything you want to safely parallelize, batch, or stream, because associativity is exactly the property that makes chunked processing safe.

| Pattern | Shape | Reach for it when... | Needs an oracle? |
|---|---|---|---|
| Invariant | `holds(f(x))` | You can state a condition on the output but nothing stronger yet | No |
| Round-trip | `decode(encode(x)) == x` | A natural inverse operation exists | No |
| Oracle/differential | `mine(x) == trusted(x)` | An independent trusted implementation exists | Yes (independent one) |
| Metamorphic | `rel(f(x), f(t(x)))` | No oracle exists; only relationships between related inputs are checkable | No |
| Idempotence | `f(f(x)) == f(x)` | The function is supposed to converge / stabilize | No |
| Commutativity/associativity | `f(a,b)==f(b,a)` or grouping-independence | Order or chunking of a combine operation shouldn't matter | No |

A useful discipline: start with the invariant, because it's nearly free, then ask whether you can strengthen it into round-trip, oracle, or idempotence. "The parsed array has the same length as the input" (invariant) is a weaker but immediate stepping stone toward "the parsed array *equals* the input" (round-trip) — write the cheap one first, confirm the generator and harness work, then tighten the assertion.

The shapes transfer to functions with nothing to do with serialization. Take a pricing calculator, `calculateTotal(cart, discounts) -> total`:

- **Invariant** — the total is never negative, and never exceeds the pre-discount subtotal.
- **Round-trip** — weaker fit here since pricing isn't naturally invertible, but if the calculator produces a receipt for storage, `parseReceipt(formatReceipt(result)) == result` is a legitimate round-trip on the *output* side.
- **Oracle/differential** — run the fast, optimized production calculator against a deliberately slow, obviously-correct brute-force version (loop over every line item, apply every discount one at a time, no batching or shortcuts) and assert they agree.
- **Metamorphic** — doubling every line item's quantity should double the pre-discount subtotal; adding a line item should only ever increase the total, never decrease it.
- **Idempotence** — "finalize" or "lock" the total twice and it shouldn't change on the second call.
- **Commutativity** — this is where the pattern earns its keep as a bug-finder rather than a formality: two independent *flat-amount* discounts commute (`applyFlat(applyFlat(x, 5), 10) == applyFlat(applyFlat(x, 10), 5)`), but a percentage discount and a flat discount usually do **not** commute (10% off then $5 off a $100 cart gives a different result than $5 off then 10% off). Writing the commutativity property and watching it correctly fail for the percentage/flat pair is often how a stacking-order bug gets caught before it reaches production — the property isn't wrong, it's telling you the discount engine's order of operations is a real design decision, not an implementation detail.

## The workflow

1. **Look at the function's shape, not its implementation.** Does it have a natural inverse (encode/decode, compress/decompress)? Is there a second implementation you trust more (a library, an old version, a brute-force reference)? Does a known input transformation produce a predictable output transformation? Is it supposed to stabilize under repetition? Does it combine or merge things where order shouldn't matter?
2. **Pick every pattern that applies — don't stop at one.** Patterns aren't exclusive. A serializer usually supports invariant + round-trip + idempotence simultaneously; each one catches bugs the others miss, because each stresses a different code path.
3. **Write the property as a relation, not a fixed expectation.** The whole point is you're asserting a relationship (`decode(encode(x)) == x`, `f(f(x)) == f(x)`) rather than a hand-computed expected value.
4. **Reuse or build the generator (L02).** The pattern tells you *what* to assert; the generator still has to produce realistic, edge-case-rich inputs, or the property will pass for the wrong reason (see Pitfalls).
5. **Run it, read the shrink (L03), fix, repeat.** A failing pattern-based property still shrinks the same way any other property does — the pattern just changed what you're asserting, not how failures get minimized.
6. **Treat the pattern library as a code-review heuristic too**, not just a testing tool. "Does this new serializer have a round-trip test? Does this new merge function need to be associative for the batching code that calls it? Is this normalizer actually idempotent, or did we just assume it was?" are questions worth asking on every PR that touches this kind of code.

## Produce the artifact

The artifact has two parts: a cheat sheet you can drop into any repo, and a worked test file applying four of the patterns (plus the associativity variant) to one real module — a small CSV row/table serializer, the kind of hand-rolled format code that shows up in real codebases far more often than people admit.

### Part 1 — `property-patterns-cheatsheet.md`

```markdown
# Property Patterns Cheat Sheet

| Pattern | Assertion shape | Use when | Example |
|---|---|---|---|
| Invariant | `holds(f(x))` | You can state a condition on output, no oracle/inverse needed yet | Parsed array length == input array length |
| Round-trip | `decode(encode(x)) == x` | A natural inverse exists (serialize/parse, compress/decompress) | `parseCsvRow(toCsvRow(fields)) == fields` |
| Oracle/differential | `mine(x) == trusted(x)` | An independently-derived trusted implementation exists | Compare hand-rolled CSV parser vs. Papa Parse |
| Metamorphic | `rel(f(x), f(transform(x)))` | No oracle exists; only input/output relationships are checkable | Prepending a field shifts parsed output by one slot |
| Idempotence | `f(f(x)) == f(x)` | Function should converge/stabilize (normalize, format, dedupe) | Re-serializing a round-tripped row is a no-op |
| Commutativity/associativity | `f(a,b)==f(b,a)` / grouping-independent | Order or chunking of a combine op shouldn't matter | Serializing a table in two chunks == serializing it whole |

Rule of thumb: write the invariant first (cheapest), then stack round-trip
and/or idempotence on the same function before reaching for an external
oracle, and only reach for metamorphic when no oracle can exist at all.
```

### Part 2 — the function under test

```ts
// csv.ts — a small hand-rolled CSV module (RFC4180-ish quoting)
export function escapeField(raw: string): string {
  const needsQuoting = /[",\r\n]/.test(raw);
  if (!needsQuoting) return raw;
  return `"${raw.replace(/"/g, '""')}"`;
}

export function toCsvRow(fields: string[]): string {
  return fields.map(escapeField).join(',');
}

export function parseCsvRow(text: string): string[] {
  const fields: string[] = [];
  let cur = '';
  let inQuotes = false;
  for (let i = 0; i < text.length; i++) {
    const ch = text[i];
    if (inQuotes) {
      if (ch === '"' && text[i + 1] === '"') { cur += '"'; i++; }
      else if (ch === '"') { inQuotes = false; }
      else { cur += ch; }
    } else {
      if (ch === '"') inQuotes = true;
      else if (ch === ',') { fields.push(cur); cur = ''; }
      else cur += ch;
    }
  }
  fields.push(cur);
  return fields;
}

export function stringifyTable(rows: string[][]): string {
  return rows.map(toCsvRow).join('\r\n');
}
```

### Part 3 — the property tests (fast-check + Vitest)

```ts
// csv.properties.test.ts
import { describe, it, expect } from 'vitest';
import fc from 'fast-check';
import Papa from 'papaparse'; // devDependency, used only as an independent oracle
import { toCsvRow, parseCsvRow, stringifyTable } from './csv';

const fieldArb = fc.string();
const rowArb = fc.array(fieldArb, { minLength: 1, maxLength: 12 });

// 1. ROUND-TRIP: decode undoes encode for any list of fields.
describe('round-trip', () => {
  it('parseCsvRow undoes toCsvRow', () => {
    fc.assert(
      fc.property(rowArb, (fields) => {
        expect(parseCsvRow(toCsvRow(fields))).toEqual(fields);
      })
    );
  });
});

// 2. ORACLE/DIFFERENTIAL: our parser agrees with an independent, trusted
// library on output we ourselves produced. This is only meaningful because
// Papa Parse was NOT copy-pasted from our implementation.
describe('oracle vs. Papa Parse', () => {
  it('agrees with a trusted CSV library on our own serialized output', () => {
    fc.assert(
      fc.property(rowArb, (fields) => {
        const line = toCsvRow(fields);
        const oracleResult = Papa.parse<string[]>(line).data[0];
        expect(parseCsvRow(line)).toEqual(oracleResult);
      })
    );
  });
});

// 3. METAMORPHIC: no oracle needed — just a relationship between the output
// for `fields` and the output for a known transformation of `fields`.
describe('metamorphic: prepend a field', () => {
  it('shifts the parsed output by exactly one position', () => {
    fc.assert(
      fc.property(fieldArb, rowArb, (newField, fields) => {
        const original = parseCsvRow(toCsvRow(fields));
        const withPrefix = parseCsvRow(toCsvRow([newField, ...fields]));
        expect(withPrefix[0]).toBe(newField);
        expect(withPrefix.slice(1)).toEqual(original);
      })
    );
  });
});

// 4. IDEMPOTENCE: a row that's already been round-tripped re-serializes to
// exactly the same string — canonicalization has converged.
describe('idempotence', () => {
  it('re-serializing an already round-tripped row is a no-op', () => {
    fc.assert(
      fc.property(rowArb, (fields) => {
        const once = toCsvRow(fields);
        const twice = toCsvRow(parseCsvRow(once));
        expect(twice).toBe(once);
      })
    );
  });
});

// 5. ASSOCIATIVITY (commutativity family): splitting a table into two
// chunks and serializing each half separately gives the same string as
// serializing the whole table — the property that makes chunked/streamed
// CSV writing safe.
describe('associativity of chunked serialization', () => {
  it('stringifying in two chunks matches stringifying the whole table', () => {
    fc.assert(
      fc.property(
        fc.array(rowArb, { minLength: 0, maxLength: 20 }),
        fc.nat(),
        (rows, splitSeed) => {
          const k = rows.length === 0 ? 0 : splitSeed % rows.length;
          const whole = stringifyTable(rows);
          const chunked = [stringifyTable(rows.slice(0, k)), stringifyTable(rows.slice(k))]
            .filter((s) => s.length > 0)
            .join('\r\n');
          expect(chunked).toBe(whole);
        }
      )
    );
  });
});
```

Notice what one small module bought you: five distinct pattern types, each exercising a different part of the escaping/quoting logic, none of them requiring you to hand-compute a single "expected value" beyond the relationships themselves. (Python/Hypothesis equivalents: `@given(st.text())`, `assume`/`note` for oracle comparisons, and the same relational assertions — the patterns are language-agnostic even though the harness syntax differs.)

## Pitfalls

- **The false oracle.** If your "trusted" reference implementation was copy-pasted from, or derived from, the same logic as the code under test, an oracle test proves nothing — both sides share the same bug. Oracle testing only works when the second implementation was built independently (a real third-party library, a genuinely different algorithm, a spec-derived brute-force version).
- **Metamorphic relations that are too loose.** `rel()` that's too permissive (e.g., "outputs are the same length" when they should be character-for-character related) will pass even when the function is broken. Write the tightest relation you can actually justify, not the easiest one to express.
- **Metamorphic relations that are too strict.** The opposite failure: asserting exact equality when the domain has legitimate non-determinism (floating-point rounding, hash-map iteration order, timestamp jitter) produces constant false failures that train the team to ignore red property tests. Use tolerance/epsilon comparisons or order-insensitive equality where the domain calls for it.
- **Idempotence asserted on a function that was never meant to be idempotent.** Append-style operations, counters, anything with side effects that accumulate — forcing an idempotence property onto these either fails correctly (good, it caught a real design question) or gets "fixed" by changing the function to swallow duplicate calls, which may not be the right fix. Idempotence is a design claim, not just a test — verify the function is *supposed* to converge before you assert it does.
- **Round-trip with a generator too tame to reach the escaping logic.** If your field generator never produces a comma, a quote character, or a raw newline, the round-trip property will pass while the actual escaping code — the part most likely to have bugs — never runs. This is the L02 lesson biting you here: generator design determines what the pattern can actually find.
- **Commutativity/associativity assumed in a domain with floating-point or overflow effects.** `(a + b) + c` and `a + (b + c)` are not guaranteed equal for floats, and integer sums can overflow differently depending on grouping. A property that "passes" on small shrunk examples can still be subtly wrong for the full input space; be explicit about tolerance or use exact/decimal types when the property depends on associativity holding exactly.
- **Forcing a pattern where the domain's shape doesn't support it.** CSV rows are a good example: field *order* is semantically meaningful, so there's no honest commutativity property at the row level ("does reordering fields give the same row" is false by design, and should be). Recognizing "this function just doesn't have that shape" is itself part of the skill — don't burn a cycle writing a property that's testing the wrong thing.
- **A pattern passing for the wrong reason.** A round-trip property can technically pass if `encode` and `decode` are both broken in exactly complementary ways (e.g., both silently drop the same character class). Patterns are necessary, not sufficient — pair round-trip with at least one invariant or oracle check so a "matched pair of bugs" can't hide.

## Terms used

- **Property pattern library** — the reusable set of relational shapes (invariant, round-trip, oracle/differential, metamorphic, idempotence, commutativity/associativity) a property can take, letting you match an unfamiliar function to a known testing strategy instead of inventing one from scratch.
- **Invariant** — a condition that must hold on the output of a function, checked directly, without needing a second implementation or an inverse operation.
- **Round-trip property** — `decode(encode(x)) == x`; asserts that an operation and its inverse fully cancel out.
- **Oracle / differential testing** — checking a function's output against a second, independently-derived source of truth (a trusted library, an older version, a brute-force reference) rather than a hand-written expected value.
- **Metamorphic testing** — checking a relationship between the outputs of two *related* inputs when no independent oracle exists to check absolute correctness.
- **Idempotence** — `f(f(x)) == f(x)`; applying an operation twice has the same effect as applying it once.
- **Commutativity / associativity property** — order-independence (`f(a,b)==f(b,a)`) or grouping-independence (`f(f(a,b),c)==f(a,f(b,c))`) of a combining operation; the property that makes an operation safe to parallelize, reorder, or chunk.
- **Arbitrary / generator** — the composable value factory (from L02) that supplies the random inputs each of these patterns is checked against.
- **Shrinking** — the automatic minimization (from L03) that still applies identically no matter which pattern the failing property used.

## Going deeper

- L01 laid the groundwork this lesson assumes: [Why Your Example Tests Keep Missing Bugs](./L01-why-examples-miss-bugs.md)
- L02's generator-composition skills are what keep these patterns from passing for the wrong reason: [Building Generators for Your Domain](./L02-building-domain-generators.md)
- L03's shrink-reading applies unchanged to every pattern here: [Reading the Shrink: From Failure to Minimal Counterexample](./L03-reading-the-shrink.md)
- Next, the command pattern in L05 is really the stateful generalization of "invariant" and "idempotence" applied across a sequence of operations instead of a single call: [Testing Stateful Systems with Model-Based Properties](./L05-stateful-model-based-testing.md)
- Coverage-guided fuzzing (L06) drops the pattern library's relational assertions in favor of crash-only oracles (does it segfault, does the sanitizer fire) — worth contrasting once you've internalized how much a good relation buys you here: [From Random Inputs to Coverage-Guided Fuzzing](./L06-coverage-guided-fuzzing.md)
- Triage (L07), CI integration (L08), high-value targets (L09), and the org-wide rollout (L10) all assume you can write these five pattern shapes fluently — this lesson is the prerequisite for all of them.
- Round-trip and oracle patterns are exactly the tools you reach for on serialization boundaries in general — see [api-design](../../api-design/_index.md) for contract-shaped versions of the same idea, and [database-internals](../../database-internals/_index.md) for round-tripping schema/migration state.
- Commutativity/associativity resurfaces hard in [concurrency](../../concurrency/_index.md) and [distributed-systems](../../distributed-systems/_index.md), where "does operation order matter" is often the whole ballgame.
- For the deeper theory behind this pattern library, John Hughes' "How to Specify It!" is the canonical reference — it's where most of these named shapes (round-trip, oracle/model, metamorphic) were first cataloged for QuickCheck-style testing.
- For the general discipline of what makes a test worth writing at all, see [writing-good-tests](../../writing-good-tests/_index.md) and [testing-strategy](../../testing-strategy/_index.md).
