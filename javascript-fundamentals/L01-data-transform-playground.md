# Data-transform playground

> JavaScript has two kinds of values — primitives you copy and objects you point at — and three array methods that together cover almost every data-transformation problem you'll ever write.

## Intuition

Think of your data as a queue of order tickets on a restaurant counter.

- **`filter()`** is the expediter who tosses tickets that don't meet the evening's criteria (dietary restrictions, out-of-stock items). The remaining tickets are still exactly the same tickets.
- **`map()`** is the printer that runs every surviving ticket through and stamps extra info on a *copy* — the original is untouched.
- **`reduce()`** is the accountant at the end of the night who reads every stamped ticket and adds up a single final total.

Now, where it gets interesting: when you hand a ticket to a co-worker, do you hand them **the actual slip** (a reference) or **a photocopy** (a value copy)? Numbers and strings are photocopies — your copy is independent. Objects are the actual slip — two people holding the same object *see each other's changes*.

## What's actually happening

### Primitives vs references

JavaScript has two value categories:

- **Primitives** — `number`, `string`, `boolean`, `null`, `undefined`, `symbol`, `bigint`. Assigned by **value**: `let b = a` gives `b` its own copy. Changing `b` never affects `a`.
- **Objects** (including arrays, functions) — assigned by **reference**: `let b = a` makes `b` point at the *same object in memory*. Mutating `b.x` also changes `a.x` because they share one object.

This is why the array methods return *new* arrays instead of mutating — they respect the principle that a transform should not quietly change the data everyone else is pointing at.

### Coercion and truthiness

JavaScript implicitly converts values to `boolean` in conditional contexts (`if`, `&&`, `||`, a filter predicate that returns a value directly). The falsy set is small and fixed:

```
false  0  0n  ""  null  undefined  NaN
```

Everything else — including `[]`, `{}`, `"0"`, `-1` — is **truthy**. So `filter(item => item.score)` keeps every row whose score is non-zero, without an explicit `=== 0` check. This is convenient but worth naming explicitly when you use it.

### `map`, `filter`, `reduce`

All three are **pure transforms**: they do not mutate the source array and they each return a new value.

```js
const filtered = items.filter(item => item.active);      // boolean predicate
const mapped   = filtered.map(item => ({ ...item,        // spread = value copy
                                          score: item.score * 2 }));
const total    = mapped.reduce((acc, item) => acc + item.score, 0); // accumulator
```

The **spread** inside `map` is the standard way to create a new object that inherits all fields of the old one while overriding specific fields — the original object is untouched.

`reduce` takes two arguments: a **reducer function** `(accumulator, currentItem) => nextAccumulator` and an **initial value**. Without the initial value, it uses the first element — fine for arrays you know are non-empty, dangerous otherwise.

## Walkthrough

The playground has three interactive sections that teach the concepts in the order you'd encounter them in real code.

**Primitives vs References.** Two buttons show the contrast side-by-side. "b = a (reference)" does a plain object assignment: both `a` and `b` point at the same object, so incrementing `b.x` also increments `a.x` — both boxes show the new number. "b = {...a} (copy)" spreads `a` into a fresh object: only `b.x` changes. Watch the displayed values diverge or converge.

**Raw data table.** Five rows, each with an editable score (a number primitive) and a checkbox (a boolean). Changing a score immediately ripples through all three pipeline stages — this shows how the *pipeline is a derivation*, not a stored copy. The "Truthy?" column evaluates JavaScript's own boolean coercion on the score in real time, so you can see `0` flip to "falsy" the moment you type it.

**filter() controls.** Three modes:
- *All rows* — no filtering, baseline.
- *item.active === true* — explicit boolean equality, unambiguous.
- *item.score (truthy check)* — passes the raw number as the predicate return value; rows with `score === 0` are dropped because `0` is falsy. Notice rows with active checked but score `0` still disappear — the filter cares only about score.

**map() controls.** Three modes:
- *identity* — `map(x => x)` returns all the same values; count unchanged.
- *score × 2* — demonstrates that `map` returns *new objects*; the raw table above stays unchanged.
- *name + status label* — transforms a string field, showing string concatenation as a transform.

**reduce() output.** Always sums the scores of whatever `map` produced. Switch map to "score × 2" and watch the total double. Set filter to "truthy-score" and remove all zero-score rows; the total drops by the amount those rows contributed.

The animated columns show items entering and leaving as you change modes, making the "subset of the original" mental model concrete.

## Tools

- **React `useState`** — holds the raw data array and pipeline-control selections; every user interaction calls a setter and the pipeline recomputes as a pure derivation in render. Use whenever UI state that drives derived views lives in a single component.
- **`Array.prototype.filter`** — returns a new array containing only elements for which the predicate returns truthy. Use it instead of a manual `for` loop + `push` whenever you want a declarative subset.
- **`Array.prototype.map`** — returns a new array of the same length where each element is the result of the transform function. Use it to project one shape of data into another without mutating.
- **`Array.prototype.reduce`** — collapses an array into a single value by repeatedly applying an accumulator function. Use it for sums, groupings, or any fold that doesn't fit `map`/`filter` alone.
- **Spread syntax `{...obj}`** — creates a *shallow* copy of an object, letting you override specific fields while keeping the rest. The key word is *shallow*: nested objects are still references. Use it inside `map` to produce new objects safely.
- **Chrome DevTools → Console** — `typeof`, `Boolean()`, and `==` vs `===` experiments live here; type `Boolean(0)`, `Boolean([])`, `"5" == 5` to see coercion in action without leaving the browser.
- **DevTools → Sources → Scope panel** — set a breakpoint inside a `map` callback and expand the *Scope* pane to watch `acc`, `item`, and intermediate values evolve step by step; the clearest way to understand reduce's accumulation.
- **`console.table(array)`** — prints an array of objects as a formatted table in the console; indispensable when verifying that `filter`/`map` produce the shape you expect without logging each item separately.
