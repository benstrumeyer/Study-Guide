# L05 — Testing Stateful Systems with Model-Based Properties

## Intuition

Every property you've written so far (L01–L04) has the same shape: call a function once, check a claim about its output, repeat with new random inputs. That works great for pure functions — a parser, a sort, a serializer. It falls apart the moment the thing you're testing has memory.

Take an LRU cache. `cache.set(1, 'a')` followed immediately by `cache.get(1)` is trivially correct — any single-call property test would pass it in a heartbeat. The bug that actually ships to production looks like this instead:

```
set(0, 'a')
set(1, 'b')
set(2, 'c')      // cache is now full, capacity 3
set(0, 'x')      // key 0 already exists — update its value
set(3, 'd')      // cache must evict its least-recently-used key
get(1)           // was "b" evicted, or was it "a"?
```

That's a sequence of six calls where each individual call, examined in isolation, looks fine. The bug is in the *relationship between calls* — specifically, whether `set` on an already-present key correctly marks that key as most-recently-used before the next eviction decision gets made. No single-call property will ever generate this shape of failure, because no single call is wrong. You need to generate whole *sequences* of operations, and after each one, check that the cache's actual behavior still agrees with what it's supposed to do.

That's stateful (model-based) testing. Instead of asserting a claim about one function call, you build a deliberately simple, obviously-correct reference implementation — the **model** — run the same random sequence of operations against both the model and the real system under test, and assert after every single step that they agree. When they diverge, the shrinker doesn't just shrink a value — it shrinks the *sequence*, throwing away commands one at a time until it finds the shortest sequence that still exposes the mismatch. The six-line reproduction above is exactly the kind of thing a shrunk command sequence looks like: small, ordered, and impossible to write as a single example test because you wouldn't have thought to write that exact interleaving by hand.

## What's actually happening

**The two moving parts: system under test (SUT) and reference model.** You keep two objects alive for the duration of one test run: the real component (`LRUCache`, a job queue, a Redux-style reducer) and a model that implements the same observable behavior in the most straightforward, hardest-to-get-wrong way you can write. The model does not need to be fast, does not need to be the "right" data structure, and often deliberately isn't — an O(n) array-based model standing in for an O(1) hashmap-plus-linked-list cache is normal and correct. Its only job is to be a source of truth you trust by inspection, because if the model itself has the bug, the test proves nothing.

**The command pattern.** Every operation the SUT supports (`set`, `get`, `evict`, `enqueue`, `dispatch`) becomes a **command** object with three parts:

- `check(model)` — a **precondition**: given the model's current state, is this command even legal to run right now? (Don't generate a `dequeue` command against a queue you know is empty, unless testing the empty-queue error path is the point.)
- `run(model, real)` — apply the command to *both* the model and the real system, then assert a **postcondition**: after this one command, do the model and the real system still agree on whatever this command can observe (a return value, a size, an ordering)?
- `toString()` — a human-readable label, used when the framework prints the failing sequence.

```mermaid
sequenceDiagram
    participant Runner as Property runner
    participant Model as Reference model
    participant SUT as Real system

    Runner->>Model: check(command) - precondition legal?
    Runner->>Model: run(command)
    Runner->>SUT: run(command)
    Model-->>Runner: model's observable state
    SUT-->>Runner: real observable state
    Runner->>Runner: compare postcondition + global invariant
    Note over Runner: mismatch found -> shrink the command sequence
```
*Each generated command runs against both the reference model and the real system; the runner compares them after every step, not just at the end.*

The test framework (fast-check's `commands()`/`modelRun()`, Hypothesis's `RuleBasedStateMachine`) then generates a random sequence of these command objects, replays them against a freshly-constructed model and SUT pair, and stops at the first command whose postcondition fails. Then it shrinks — not by shrinking individual command arguments the way L03 shrinks a single value, but by trying to *delete commands from the sequence* and *re-run the shorter sequence*, keeping any deletion that still reproduces the failure. That's why a shrunk stateful failure reads like "here are the 4 calls, in order, that break it" instead of "here's one weird input."

**Preconditions vs. postconditions vs. invariants — three different checks, don't conflate them.**

| Check | When it runs | What it verifies | Example |
|---|---|---|---|
| Precondition (`check`) | Before a command is allowed into the sequence | Is this command legal given current model state? | Don't generate `pop()` when the model says the queue is empty |
| Postcondition | Immediately after running one command | Did *this* command's direct effect match between model and real? | `get(k)` returned the same value from both |
| Global invariant | After every command, regardless of which one | Does a property that should hold at *all times* still hold? | `real.size() <= capacity`, `model.order.length === real.order.length` |

A command's postcondition alone can pass while the system has already silently drifted from the model — the *observable return value* of `set()` is usually `void`, so a `set` command's postcondition might have nothing interesting to check on its own. The bug only becomes visible as a global invariant violation (order mismatch) or a later command's postcondition (a `get` that returns the wrong value because an earlier `set` evicted the wrong key). This is why you check structural state — not just return values — after every command, not only at the end of the sequence.

**Why the model has to be independently correct, not just "different code."** A tempting shortcut is to write the model as a simplified copy of the real implementation's logic. Don't — if both share the same reasoning, they'll share the same bug, and the test will pass while production breaks. The model earns its trust by being *so simple you can verify it by reading it*, using a completely different mechanism than the real system (an array scan instead of a linked list, a plain dict instead of a custom hashmap), so that the two implementations are extremely unlikely to be wrong in the same way at the same time.

## The workflow

1. **Pick the stateful component and its observable surface.** What are the public operations, and what state can a caller observe (return values, size, iteration order, emitted events)? Anything a caller can't observe isn't worth modeling.
2. **Write the reference model first, deliberately naively.** Simplest possible correct implementation of the same observable behavior — usually a plain array/dict/list, not the real data structure. Read it twice; this is the thing every future test result trusts.
3. **Enumerate commands covering the full API, including edges.** Every mutating operation, every read operation, and the boundary cases (empty state, at-capacity state, capacity of 1). If you only generate "normal" commands you'll only find "normal" bugs.
4. **Write preconditions.** Decide, per command, whether it's always legal or only legal in certain model states. Keep this minimal — over-restrictive preconditions quietly shrink your search space and hide bugs.
5. **Write postconditions per command and at least one global invariant.** The invariant check runs after *every* command, not just the one that "should" affect it — that's what catches drift that a narrow postcondition would miss.
6. **Run it, read the shrunk sequence, fix the root cause** — not the specific sequence, the underlying rule that's wrong (per L03's shrink-reading discipline, now applied to a sequence instead of a value).
7. **Re-run with a higher command count once it's green**, to build confidence the fix holds over longer, more varied sequences, not just the minimal failing one.

## Produce the artifact

The component: an LRU cache backed by a JS `Map`, a real and common implementation strategy — because a `Map`'s iteration order is insertion order, "delete a key and re-`set` it" is how you move a key to the most-recently-used end. That's also exactly where the bug hides.

**The system under test, with a real, easy-to-miss bug:**

```ts
// lru-cache.ts
export class LRUCache<K, V> {
  private map = new Map<K, V>(); // insertion order == recency, oldest first

  constructor(private capacity: number) {}

  set(key: K, value: V): void {
    if (this.map.has(key)) {
      // BUG: updates the value in place but never re-inserts the key,
      // so its position in the Map's insertion order doesn't move.
      // A plain Map.set() on an existing key updates the value only —
      // it does NOT move the key to the end.
      this.map.set(key, value);
      return;
    }
    if (this.map.size >= this.capacity) {
      const oldestKey = this.map.keys().next().value as K;
      this.map.delete(oldestKey);
    }
    this.map.set(key, value);
  }

  get(key: K): V | undefined {
    if (!this.map.has(key)) return undefined;
    const value = this.map.get(key)!;
    this.map.delete(key);
    this.map.set(key, value); // touch: move to MRU end
    return value;
  }

  keysMRUFirst(): K[] {
    return [...this.map.keys()].reverse();
  }
}
```

**The reference model — deliberately naive, obviously correct:**

```ts
// lru-model.ts
export class ModelCache<K, V> {
  private order: K[] = []; // index 0 = most recently used
  private values = new Map<K, V>();
  constructor(private capacity: number) {}

  set(key: K, value: V): void {
    this.values.set(key, value);
    this.order = this.order.filter(k => k !== key);
    this.order.unshift(key);
    if (this.order.length > this.capacity) {
      const evicted = this.order.pop()!;
      this.values.delete(evicted);
    }
  }

  get(key: K): V | undefined {
    if (!this.values.has(key)) return undefined;
    this.order = this.order.filter(k => k !== key);
    this.order.unshift(key);
    return this.values.get(key);
  }

  keysMRUFirst(): K[] {
    return [...this.order];
  }
}
```

**The commands, wired up with fast-check:**

```ts
// lru-cache.stateful.test.ts
import fc from 'fast-check';
import { LRUCache } from './lru-cache';
import { ModelCache } from './lru-model';

const CAPACITY = 3;

class SetCommand implements fc.Command<ModelCache<number, string>, LRUCache<number, string>> {
  constructor(private key: number, private value: string) {}
  check(): boolean { return true; } // always legal
  run(model: ModelCache<number, string>, real: LRUCache<number, string>): void {
    model.set(this.key, this.value);
    real.set(this.key, this.value);
    // Global invariant, re-checked after every command:
    expect(real.keysMRUFirst()).toEqual(model.keysMRUFirst());
  }
  toString(): string { return `set(${this.key}, ${JSON.stringify(this.value)})`; }
}

class GetCommand implements fc.Command<ModelCache<number, string>, LRUCache<number, string>> {
  constructor(private key: number) {}
  check(): boolean { return true; }
  run(model: ModelCache<number, string>, real: LRUCache<number, string>): void {
    const expected = model.get(this.key);
    const actual = real.get(this.key);
    expect(actual).toEqual(expected);              // postcondition on this command
    expect(real.keysMRUFirst()).toEqual(model.keysMRUFirst()); // global invariant
  }
  toString(): string { return `get(${this.key})`; }
}

const keyArb = fc.integer({ min: 0, max: 4 });
const valueArb = fc.string({ maxLength: 5 });

const commandArbs = [
  fc.tuple(keyArb, valueArb).map(([k, v]) => new SetCommand(k, v)),
  keyArb.map(k => new GetCommand(k)),
];

test('LRU cache agrees with the reference model under any command sequence', () => {
  fc.assert(
    fc.property(fc.commands(commandArbs, { maxCommands: 30 }), (cmds) => {
      const setup = () => ({
        model: new ModelCache<number, string>(CAPACITY),
        real: new LRUCache<number, string>(CAPACITY),
      });
      fc.modelRun(setup, cmds);
    }),
  );
});
```

**What fast-check reports** after shrinking is close to the six-line sequence from the Intuition section:

```
Property failed after 1 tests
{ seed: 1847213908, path: "12:3:5:...", endOnFailure: true }
Counterexample: [set(0, "a"), set(1, "b"), set(2, "c"), set(0, "x"), set(3, "d"), get(1)]
Shrunk 1 time(s)
Got error: expect(received).toEqual(expected)
Expected: [3, 0, 2]     // model: 0 was touched by set(0,"x"), so it survived; 1 was LRU, evicted
Received: [3, 1, 2]     // real: 0's position never moved, so 1 wasn't LRU by the model's logic —
                        //        real evicted 0 instead
```

The fix is a one-line change to the buggy branch — force re-insertion for the existing-key case too, so the `Map`'s order actually moves:

```ts
set(key: K, value: V): void {
  if (this.map.has(key)) {
    this.map.delete(key); // force re-insertion so the key moves to MRU position
  } else if (this.map.size >= this.capacity) {
    const oldestKey = this.map.keys().next().value as K;
    this.map.delete(oldestKey);
  }
  this.map.set(key, value);
}
```

**The same test in Hypothesis (`RuleBasedStateMachine`), for the Python-first stacks:**

```python
from hypothesis import strategies as st
from hypothesis.stateful import RuleBasedStateMachine, rule, invariant

class LRUStateMachine(RuleBasedStateMachine):
    def __init__(self):
        super().__init__()
        self.capacity = 3
        self.real = LRUCache(self.capacity)
        self.order = []     # model, MRU first
        self.values = {}    # model

    @rule(key=st.integers(0, 4), value=st.text(max_size=5))
    def set(self, key, value):
        self.values[key] = value
        if key in self.order:
            self.order.remove(key)
        self.order.insert(0, key)
        if len(self.order) > self.capacity:
            evicted = self.order.pop()
            del self.values[evicted]
        self.real.set(key, value)

    @rule(key=st.integers(0, 4))
    def get(self, key):
        expected = self.values.get(key)
        actual = self.real.get(key)
        assert actual == expected
        if key in self.order:
            self.order.remove(key)
            self.order.insert(0, key)

    @invariant()
    def within_capacity_and_order_matches(self):
        assert len(self.order) <= self.capacity
        assert self.real.keys_mru_first() == self.order

TestLRU = LRUStateMachine.TestCase
```

Hypothesis's `@invariant()` is the direct equivalent of the `expect(...).toEqual(...)` calls repeated inside every fast-check command's `run()` — it runs the check after every rule, automatically, so you write it once instead of pasting it into each command.

## Pitfalls

- **Modeling the bug into the model.** If the reference model shares implementation logic (or a copied mental model) with the real system, they can be wrong together and the test proves nothing. Keep the model dumb and structurally unrelated to the real implementation.
- **Only checking return values, not structural state, per command.** A `set()` command usually returns `void` — if that's the only thing you check, drift accumulates silently until a much later `get()` happens to expose it, and now your shrunk failure is longer and harder to read than it needed to be. Assert an observable-structure invariant after every command, not just the commands with an interesting return value.
- **Over-restrictive preconditions.** Writing `check()` to only allow "sensible" sequences (never `get` a key you haven't `set`, never operate near capacity) shrinks your search space to exactly the sequences a human would have written by hand — which defeats the purpose. Preconditions should rule out *illegal* states (e.g., a command that would throw by contract), not *inconvenient* ones.
- **Treating a stateful pass as proof of concurrency-safety.** Command-sequence testing as shown here is single-threaded and sequential — one command finishes before the next starts. It says nothing about what happens when two callers hit the cache concurrently; that requires a different technique (linearizability checking against all valid interleavings), which is out of scope here and belongs with the concurrency corpus guide.
- **Forgetting to reset state between generated test cases.** If `setup()` reuses a shared model/real pair instead of constructing fresh ones per generated command sequence, failures become irreproducible — the framework replays the *commands* deterministically, but not whatever leftover state a prior run left behind.
- **Narrow key/value domains that never stress capacity.** If `keyArb` ranges over 1,000 distinct values against a capacity-3 cache, most generated sequences never even fill the cache, let alone force an eviction — the exact scenario where this bug class lives. Bias generators toward *small* domains relative to capacity so collisions and evictions actually happen (the same edge-case-biasing discipline from L02, now applied to keeping state small enough to collide).
- **Shrinking to a sequence that's minimal in length but confusing in content.** Command-sequence shrinking removes commands, but doesn't rename or renumber the keys/values used — a shrunk failure with keys `[17, 3, 41]` is technically minimal but harder to read than one that shrinks its key domain too. Keep key/value arbitraries small (see the pitfall above) partly *for this reason*, not just for eviction pressure.

## Terms used

- **System under test (SUT)**: the real, production implementation being verified — here, `LRUCache`.
- **Reference model**: a deliberately simple, independently-correct implementation of the same observable behavior, used as the source of truth a stateful test checks the SUT against.
- **Command pattern (fast-check `Command` / Hypothesis `@rule`)**: the structure for stateful tests — each command declares a precondition (`check`), an effect on both model and SUT plus a postcondition (`run`), and a display form (`toString`).
- **Precondition**: the guard deciding whether a command is legal to generate given the model's current state.
- **Postcondition**: the check performed immediately after one command runs, comparing that command's direct effect between model and SUT.
- **Global invariant**: a condition re-checked after every command regardless of which one just ran (e.g., size never exceeds capacity, ordering always matches) — catches drift a narrow postcondition would miss.
- **Command sequence**: the randomly-generated, ordered list of commands a stateful property replays against a fresh model/SUT pair in one test run.
- **Command-sequence shrinking**: reducing a failing command sequence by removing commands (not just shrinking their arguments) until the shortest sequence that still reproduces the failure is found.
- **State machine testing**: the general term for testing a system by modeling it as states and legal transitions (commands) between them, of which fast-check's `commands()`/Hypothesis's `RuleBasedStateMachine` are library implementations.
- **Linearizability**: the correctness condition for *concurrent* stateful systems — that concurrent operations behave as if they occurred in some valid sequential order — checked with different tooling than the sequential model-based testing shown here.

## Going deeper

- L02 *Building Generators for Your Domain* — the same edge-case-biasing discipline used here to keep key/value arbitraries small enough to force evictions.
- L03 *Reading the Shrink: From Failure to Minimal Counterexample* — value shrinking; this lesson extends the same "read the minimal case as a debugger" habit to shrunk *command sequences*.
- L04 *The Property Patterns Playbook* — round-trip/oracle/idempotence patterns you'll still use *inside* individual command postconditions (a `get` after a `set` is a small round-trip check).
- L06 *From Random Inputs to Coverage-Guided Fuzzing* — moves from black-box command sequences to coverage-feedback-driven mutation; useful once a stateful model exists and you want the fuzzer to find sequences a uniform generator wouldn't.
- L07 *Triaging Failures Into a Permanent Regression Suite* — turning a shrunk failing command sequence into a permanent regression test, same as any other property failure.
- L09 *Finding the High-Value Boundary: APIs, Concurrency, and Security* — where stateful/model-based testing pays off most: caches, queues, reducers, session state machines, protocol handlers.
- L10 *The Architect: Building a Continuous Fuzzing Program* — where model-based testing fits in an org-wide generative-testing rollout, alongside pure-function properties and coverage-guided fuzzing.
- ../concurrency/_index.md — linearizability and interleaving-based correctness for when sequential model-based testing isn't enough.
- ../distributed-systems/_index.md — model-based techniques applied to replicated/distributed state instead of a single in-process component.
- ../database-internals/_index.md — reducers, caches, and buffer-pool-like components inside a database are a natural home for this exact technique.
