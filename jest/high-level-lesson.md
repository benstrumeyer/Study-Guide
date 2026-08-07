# Jest: The Complete Mini-Course, Beginner to Test-Strategy Owner

Jest is Meta's batteries-included JavaScript testing framework: one package that bundles a test runner, an assertion library (`expect` + matchers), a mocking system, fake timers, snapshot testing, and a coverage reporter. You don't assemble separate tools — you install one dependency and you can go from zero to a trustworthy suite.

This is a single self-contained mini-course covering the entire climb: from writing your very first `test()` block to authoring a team-wide test strategy and knowing when Jest itself is the wrong tool. By the end you will be able to: write and debug tests with matchers that produce readable failures; structure large suites so tests never interfere with each other; test async code without the classic silent-false-pass bug; control mocks, spies, whole modules, and time itself; use snapshots without falling into the "rubber stamp" trap; configure Jest for TypeScript projects from scratch; reason about coverage, parallelism, and CI performance; and make principled calls about test boundaries, flake policy, and Jest vs. Vitest.

The ten levels build directly on each other. Levels 1-2 are the mechanical basics (write an assertion, pick the right matcher). Levels 3-4 are about structure and correctness under asynchrony. Levels 5-6 hand you control over collaborators and time. Level 7 is a trap lesson — snapshots look easy and become dangerous without discipline. Level 8 is configuration ownership. Level 9 is performance and CI-scale operation. Level 10 is the "architect" layer: strategy, conventions, and knowing when to leave.

**How to use this lesson**: Read it top to bottom once for the full arc, then treat each level's "Teaching" section as a reference to revisit. Ask me to quiz you, walk through any code example verbally, or go deeper on any concept — everything you need is in this file, nothing else to load.

Every code snippet, API name, and config field below comes directly from the source material. Where the source hedges ("check the current docs"), that hedge is preserved — API surfaces evolve across Jest versions.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Write, run, and read a first `test()` with `expect().toBe()`; understand the red-green loop |
| 2 | Beginner | Choose the matcher that produces the clearest failure message, across every matcher family |
| 3 | Novice | Structure suites with `describe`/lifecycle hooks so tests are order-independent; table-driven tests |
| 4 | Novice | Test async code correctly; never let a forgotten `await`/`return` produce a silent false pass |
| 5 | Intermediate | Control collaborators with `jest.fn()` and `jest.spyOn()`; assert behavior without over-specifying |
| 6 | Intermediate | Mock whole modules (`jest.mock()`, hoisting, manual mocks) and fake the clock for deterministic time-based tests |
| 7 | Advanced | Use snapshot testing for real value without falling into the reviewer-rubber-stamp failure mode |
| 8 | Advanced | Own the `jest.config` surface: transforms, TypeScript, test environments, path aliases, monorepo presets |
| 9 | Expert | Interpret coverage honestly, tune worker parallelism and CI sharding, hunt down open handles |
| 10 | Master | Set team-wide test strategy: pyramid budget, mocking conventions, flake policy, and the Jest-vs-Vitest call |

---

## Level 1 — [Beginner] Your First Test and the expect() Loop

**Capability:** Install Jest, write a `test()`/`it()` block, assert with `expect(actual).toBe(expected)`, run the suite, and correctly read pass/fail output.

**Cluster:** what a test runner is and does; installing/running Jest; the `test()`/`it()` function; the `expect(actual).matcher(expected)` shape; reading pass/fail output; `toBe` vs `toEqual` for primitives; the red-green feedback loop.

### Teaching

A test is not magic — it's ordinary JavaScript that calls your function, captures the return value, and uses `expect()` to compare it against what you said the answer should be. If the comparison is true, nothing happens and the test passes silently. If false, the matcher throws an error, Jest catches it, and marks the test failed.

When you run `jest`, it does five things in sequence: (1) **finds test files** by pattern (`**/*.test.js`, `**/*.spec.js`, or files under `__tests__/`) — no config needed for simple projects; (2) **requires each file** in its own isolated Node worker, so a crash or mutated global in one file never bleeds into another; (3) **registers test blocks** — calling `test()`/`it()` just records the description and callback, nothing runs yet; (4) **runs the callbacks** and lets `expect()` throw on mismatch; (5) **reports** a summary with a diff for every failure.

Every assertion follows the grammar `expect(actual).matcher(expected)`. `actual` is what your code produced; `matcher` is the comparison rule; `expected` is what you claimed the answer should be. `test()` and `it()` are literally the same function — `it` just reads more like English ("it returns 5").

For this level, the one matcher that matters is `toBe`, which uses `===` under the hood: correct for numbers, strings, booleans, `null`/`undefined`. It is *wrong* for objects/arrays — `expect({a:1}).toBe({a:1})` fails because two object literals are never the same reference even with identical contents. Use `toEqual` for those (full matcher menu is Level 2).

The discipline that makes this whole system trustworthy is the **red-green cycle**: write a test, watch it fail (red), make minimal code changes to pass it (green), repeat. The critical, most-often-skipped step: **deliberately break your code once to prove the test can actually fail.** A test that always passes regardless of the code isn't a test — it's theater. The classic silent bug: `expect(result)` with no chained matcher does nothing; Jest won't warn you, it just passes.

A failing `toBe` prints exactly the gap: `Expected: 5 / Received: 4`. That diff *is* the diagnosis — no `console.log`, no mental tracing required. This is why matcher choice matters even at the beginner stage: a well-chosen matcher produces a self-explanatory failure.

Common beginner traps: forgetting `module.exports`, so `require()` returns `{}` instead of your function (`TypeError: sum is not a function`); running `node file.test.js` directly instead of through Jest — `test`/`expect` are globals Jest injects, so plain Node throws `ReferenceError`; vague test descriptions like `'test 1'` that give you zero information when they fail at 2am — describe the *behavior*, not the test's existence.

**Prove it:** Write a `sum.test.js` that imports a real function, asserts its output with `expect().toBe()`, runs `jest`, makes it fail on purpose, then makes it pass — and can explain every line of the terminal output.

---

## Level 2 — [Beginner] Matchers and Readable Assertions

**Capability:** Reach for the right matcher from each family without looking things up, and understand why the matcher choice *is* the failure-message design decision.

**Cluster:** equality (`toBe`/`toEqual`/`toStrictEqual`), truthiness (`toBeTruthy`/`toBeNull`/`toBeDefined`), numbers (`toBeGreaterThan`/`toBeCloseTo`), strings/regex (`toMatch`), collections (`toContain`/`toHaveLength`/`toHaveProperty`), exceptions (`toThrow`); `.not`; choosing matchers for clear failure messages.

### Teaching

The core insight of this level: **a matcher is a bet on how clearly Jest will explain a breakage.** `expect(check).toBe(true)` produces "Expected: true / Received: false" — zero diagnostic information. A specific matcher produces a diff shaped like the thing you're checking.

Mechanically: `expect(value)` wraps `value` in an "expectation" object. Chaining a matcher calls a function that receives both actual and expected, evaluates a boolean `pass`, and returns a `message` function used only if the assertion fails. Every matcher author had to write that message explicitly — which is exactly why `toBe(true)` is uninformative (the only truthful message is "expected true, got false") while `toHaveLength(5)` can print the actual length.

**The three equality matchers, precisely:**
- `toBe` uses `Object.is()` — like `===` but `Object.is(NaN,NaN)` is `true` and `Object.is(-0,+0)` is `false`. Compares references for objects/arrays.
- `toEqual` does deep structural comparison, *ignoring* `undefined` properties and sparse-array holes: `expect({a:1,b:undefined}).toEqual({a:1})` passes.
- `toStrictEqual` does the same deep walk but does NOT ignore `undefined`, and also checks prototype/constructor — so a plain object and a class instance with identical fields are not equal. **Practical rule: `toBe` for primitives, `toStrictEqual` as the safer default for objects/arrays, `toEqual` only when you deliberately want undefined-leniency.**

**`.not`** inverts any matcher by flipping the `pass` boolean and swapping which message function fires — every built-in matcher supports it, and it's often the clearest way to express "this guard/validation worked."

**Truthiness matchers** exist because JS has six falsy values (`false, 0, '', null, undefined, NaN`) and treating them interchangeably is usually a bug: `toBeTruthy`, `toBeFalsy`, `toBeNull` (exactly `null`), `toBeUndefined`, `toBeDefined` (anything but `undefined`). `toBeNull()` failing shows you the actual non-null value; `toBeFalsy()` failing just says "was truthy" — specificity wins.

**Numbers**: `toBeGreaterThan`/`toBeGreaterThanOrEqual`/`toBeLessThan`/`toBeLessThanOrEqual`, and critically `toBeCloseTo(n, digits?)` for floating point — `expect(0.1+0.2).toBe(0.3)` fails due to float representation; `toBeCloseTo(0.3, 5)` checks within `10^(-digits)/2` (default digits is 2 — verify current docs).

**Strings/regex**: `toMatch(string)` for substring, `toMatch(regex)` for pattern — the failure prints both the actual string and the pattern.

**Collections**: `toContain(item)` checks array/iterable membership via `Object.is` (reference equality — use only for primitives); `toContainEqual(item)` does deep equality (use for objects in arrays — `toContain` will always fail on a fresh object literal); `toHaveLength(n)` for anything with `.length`.

**Objects**: `toHaveProperty(keyPath, value?)` — keyPath can be dot-string (`'body.user.name'`) or array-of-keys for nesting; the failure names the full path and shows the actual value or absence.

**Exceptions**: `toThrow()` family requires wrapping the call in an arrow function — `expect(() => divide(1,0)).toThrow()` — because Jest must call the function itself to catch what's thrown. Forgetting the wrapper (`expect(divide(1,0)).toThrow()`) evaluates the call immediately and produces an uncaught error, not a test failure. Accepts no-arg (throws anything), a string (message substring), a regex, or an Error class; combine class+message for maximum specificity.

The workflow for upgrading a weak suite: find every `toBe(true)`/`toBe(false)`, ask what *kind* of value is being checked, walk a decision tree (array membership → `toContain`/`toContainEqual`; length → `toHaveLength`; property → `toHaveProperty`; string → `toMatch`; null/undefined → the specific matcher; number comparison → the specific comparator; full equality → `toStrictEqual`), then **deliberately break the code and confirm the new failure message reads like a sentence a teammate could debug from.**

**Prove it:** Take a suite full of `toBe(true)` assertions and rewrite each to the most specific matcher, then deliberately break the code to confirm every failure message now reads like a sentence a teammate could debug from.

---

## Level 3 — [Novice] Structuring Suites and Lifecycle Hooks

**Capability:** Organize tests into `describe` blocks with correctly-scoped hooks so any test can run alone, in any order, and still tell the truth.

**Cluster:** `describe` blocks and nesting; naming for clear failures; `beforeEach`/`afterEach` vs `beforeAll`/`afterAll` and execution order; shared state vs fresh fixtures; `test.only`/`test.skip`/`test.todo` and `.each` for table-driven cases; the AAA shape.

### Teaching

The organizing idea: **a test is a closed story** — it builds its own world, performs one action, asserts the outcome, and assumes nothing about state left by any sibling test.

`describe(label, fn)` does two things: labels tests hierarchically in the report (`Cart > addItem > throws when quantity is negative`), and — more importantly — **scopes lifecycle hooks**. A `beforeEach` inside a `describe` only runs for tests in that block. Nesting is valid; outer hooks run before inner ones, and critically, **outer `beforeEach`/`afterEach` still fire for tests inside nested `describe` blocks** — scoping is additive, not exclusive. The exact interleaving for nested blocks: outer `beforeAll` → (for each test: outer `beforeEach` → inner `beforeAll` when entering inner block → inner `beforeEach` → test → inner `afterEach` → outer `afterEach`) → inner `afterAll` → outer `afterAll`.

The four hooks: `beforeAll`/`afterAll` run once per scope — use for genuinely expensive, read-only setup (seeding a DB, compiling a schema). `beforeEach`/`afterEach` run before/after every test — the default choice for fresh fixtures and mock hygiene. The heuristic for choosing `beforeAll` over `beforeEach`: you must be able to answer "yes" to *both* "is this setup slow?" and "will no test mutate this?" — if any test can mutate the shared object, use `beforeEach` or you'll get order-dependent failures (a test earlier in the file mutates a shared object, a later test that assumed pristine state fails only when run after it).

`test.only`/`fit` runs only marked tests in the file (silently skipping the rest — dangerous if committed to CI; many teams lint for it with `jest/no-focused-tests`). `test.skip`/`xit` marks as pending, body never runs. `test.todo` registers a planned-but-unwritten test name with *no* callback — passing a function is an error.

`test.each(table)(name, fn)` generates one test per row from an array of arrays or objects; array rows interpolate into the name via `%s`/`%i`/`%d`; object rows use `$key` interpolation, which is more grep-friendly in CI logs than positional formatting. `describe.each` repeats an entire group of tests across a set of configurations (e.g., multiple DB adapters).

**AAA (Arrange-Act-Assert)**: build the world, perform the one action under test, verify the outcome. A test with two Acts or unrelated Assert groups is testing too much — split it, because when it fails you won't know which part broke.

The core failure mode this level exists to prevent: assigning a shared mutable object in `beforeAll` and then having one test mutate it (e.g., `user.role = 'guest'`), which silently corrupts a later test that assumed the original state — and whether it manifests at all depends on *test run order*, which is exactly what makes it insidious. The fix is always `beforeEach` rebuilding fresh state, or `Object.freeze` on deliberately-immutable fixtures so mutation throws immediately instead of leaking.

**Prove it:** Refactor a flat file of repetitive tests into `describe` blocks with hooks and a `test.each` table, then prove isolation by reordering tests and confirming none depend on a sibling's leftover state.

---

## Level 4 — [Novice] Async Testing Done Right

**Capability:** Test async code so that a forgotten `await`/`return` can never make a broken assertion silently pass.

**Cluster:** testing promises and `async`/`await`; returning vs awaiting the assertion; `resolves`/`rejects` matchers; `expect.assertions(n)` and `expect.hasAssertions()`; the classic false-pass from a forgotten `return`; testing that a promise rejects.

### Teaching

Jest decides a test is "done" by inspecting the test function's return value: if it returns `undefined` (or anything non-thenable), Jest scores it complete immediately — any promise you kicked off inside is now floating unwatched. If it returns something with a `.then` method, Jest attaches its own handlers and waits for it to settle before scoring.

That single mechanism is the entire source of the "silent green lie": `test('fetches a user', () => { fetchUser(1).then(user => { expect(user.name).toBe('Alice'); }); })` returns `undefined` — Jest scores it passed immediately, and the `.then` callback (including its `expect` call) runs later, in the void, after the test is already green. If the assertion inside would have thrown, it becomes an unhandled promise rejection that may print a scary warning, surface as a failure in a *different* test, or simply vanish, depending on Node/Jest version.

**Three correct patterns**, pick one per test:
1. **Return the promise** (non-async test function): `return expect(fetchUser(1)).resolves.toMatchObject({name:'Alice'})`, or `return fetchUser(1).then(user => { expect(...).toBe(...) })`.
2. **`async`/`await`**: mark the test `async`, `await` the call, then assert normally — usually the most readable.
3. **Testing rejection**: use `.rejects` (`await expect(fetchUser(999)).rejects.toThrow('User not found')`) or manual `try/catch` with the assertion inside the `catch`.

**`expect.assertions(n)`** is the safety rail: declares up front that exactly `n` assertions must run before the test completes; if the actual count differs, the test fails loudly even if no explicit `expect()` inside ever threw. This catches cases an ordinary assertion can't — e.g., a conditional branch that never executes its `expect()` because of unexpected data, silently passing with zero assertions. `expect.hasAssertions()` is the looser "at least one" variant, useful when the exact count is unpredictable (e.g., inside a `forEach`). Neither *fixes* anything on its own — they are alarms, not solutions; the real fix is always one of the three patterns above. Put these calls in the test body itself, never in `beforeEach` — they apply per-test.

Note the double-edged nature: with `.resolves`/`.rejects`, the entire `expect(...).resolves.matcher(...)` expression is itself a promise, so it must also be `await`ed or `return`ed — forgetting *that* await produces the exact same silent-pass bug one layer deeper.

A subtler pitfall: forgetting `await` on a plain (non-`.resolves`) call inside an `async` test — `const user = fetchUser(1); expect(user.name).toBe('Alice')` — actually *does* fail (because `user` is a Promise object, `user.name` is `undefined`), but for a confusing reason with a misleading error message. This is less dangerous than the fully-silent version but still worth recognizing.

Always test the rejection/error path explicitly, not just the happy path — error paths are where real bugs live, and it's easy to write only the success-case test.

**Prove it:** Write a test for an async function that fetches data, first reproduce the silent-false-pass bug by dropping the `await`, then fix it and add `expect.assertions()` so the bug can never recur unnoticed.

---

## Level 5 — [Intermediate] Mocks, Spies, and the mockReturn Family

**Capability:** Replace or wrap collaborators with controlled stand-ins, verify how they were called, and restore them afterward — without over-specifying implementation detail.

**Cluster:** `jest.fn()` as the building block; `jest.spyOn` and restoring; `mockReturnValue`/`mockResolvedValue`/`mockImplementation`; inspecting `mock.calls`/`mock.results`; `toHaveBeenCalledWith` and call-count matchers; `clearMocks`/`resetMocks`/`restoreMocks`; the line between verifying interactions and over-asserting implementation.

### Teaching

Mental model: the unit under test is real code; its **collaborators** — functions/services it doesn't own — get replaced with controlled stand-ins you can interrogate. The core discipline: assert on the *observable contract* between collaborators (did the teller call the vault with the right amount?) — not on internal mechanics irrelevant to behavior.

**`jest.fn()`** is the primitive underneath every mock in Jest: does nothing by default (`undefined`), records every call — args, `this`, return value — on its `.mock` property. Three key arrays: `mock.calls` (one entry per call, each an args array), `mock.results` (`{type: 'return'|'throw'|'incomplete', value}` per call), `mock.instances` (the `this` for each call, relevant for constructors).

**The mockReturn family** controls behavior: `mockReturnValue(v)` returns `v` every time; `mockReturnValueOnce(v)` returns it once then falls through to the next configured value or `undefined` — use when a collaborator is called multiple times in one execution path with different needed results; `mockResolvedValue(v)` = `mockReturnValue(Promise.resolve(v))` for async collaborators; `mockRejectedValue(err)` for testing async error branches; `mockImplementation(fn)` replaces the whole body — use when return value depends on arguments; `*Once` variants exist for `mockImplementation` too, pairing with a default fallback.

**`jest.spyOn(object, methodName)`** wraps an *existing* method rather than replacing it wholesale: reads the original off the object, replaces it with a `jest.fn()` that delegates to the original by default (so calling it still runs real behavior), and returns that mock so you can configure/inspect it. Chain `.mockReturnValue(x)` onto the spy if you also want to override behavior — then the original does NOT run. **Restoring is the key discipline**: `spy.mockRestore()` puts the original back; forgetting it leaks the spy into subsequent tests.

**Mock-specific matchers**: `toHaveBeenCalled()`, `toHaveBeenCalledTimes(n)`, `toHaveBeenCalledWith(...args)` (deep equality per arg, supports asymmetric matchers like `expect.any(Number)` inside), `toHaveBeenLastCalledWith`, `toHaveBeenNthCalledWith(n, ...)`.

**Clearing vs resetting vs restoring — commonly confused, precisely distinct:**
| Operation | Clears call history | Removes return-value config | Restores original impl |
|---|---|---|---|
| `mockClear()` | Yes | No | No |
| `mockReset()` | Yes | Yes | No |
| `mockRestore()` | Yes | Yes | Yes (spies only) |

These have config-level equivalents (`clearMocks`, `resetMocks`, `restoreMocks` booleans in `jest.config.js`) that apply automatically between every test. The lesson recommends `restoreMocks: true` as a defensive project-wide default — it prevents the largest class of "why does this fail in the full suite but not in isolation" bugs. Note `mockRestore()` only works on spies; calling it on a plain `jest.fn()` does nothing useful (there's no "original" to restore) — use `mockReset()` there instead.

The workflow: identify the collaborator → decide spy (existing method) vs. inject-a-`jest.fn()` (parameter/constructor) vs. whole-module mock (next level) → configure the return value *before* calling the unit under test (configuring after is a common mistake — the unit already ran) → execute the unit → **assert on outputs first, interactions second** → restore/clean up.

Pitfalls worth internalizing: hardcoding volatile fields (like a generated timestamp) into a `toHaveBeenCalledWith` assertion breaks every run — use `expect.objectContaining({...,placedAt: expect.any(String)})`; reading `mock.calls[0][0].userId` directly is fragile to argument-order changes — prefer `toHaveBeenCalledWith(expect.objectContaining({userId: 7}))`; and **over-asserting on every call** (call count + full args + specific timestamp presence + specific string content, all in one test) turns your test into a transcript of the implementation rather than a description of the contract — even beneficial refactors then break it. One test, one concern.

**Prove it:** Inject a mock dependency into a unit under test, assert it was called with the right arguments, stub its return value, then restore the original — and articulate why you spied instead of replacing the module wholesale.

---

## Level 6 — [Intermediate] Module Mocks and Fake Timers

**Capability:** Replace an entire module's exports for a test file and replace the clock so time-dependent code runs instantly and deterministically.

**Cluster:** `jest.mock()` for whole modules and hoisting; automock vs. manual mocks (`__mocks__`); partial mocks with `requireActual`; ESM vs. CommonJS mocking differences; fake timers (`useFakeTimers`); `advanceTimersByTime`/`runAllTimers`; testing debounce/throttle/polling deterministically.

### Teaching

Two techniques here eliminate the two biggest sources of slow, flaky tests: real I/O (mock the module) and real time (fake the clock).

**Hoisting**: `jest.mock('./api-client')` is not executed where you wrote it — Jest's Babel (or SWC) transform physically rewrites the compiled file to move the call above all `import`/`require` statements, at compile time, not as a JS runtime feature. Consequence: it works even written below the import it affects. But it also means a `jest.mock()` factory **cannot close over an out-of-scope variable declared later in the file** — `const myFake = jest.fn(); jest.mock('./api', () => ({fetchUser: myFake}))` throws `ReferenceError` because the factory runs before `myFake` is initialized. The fix: Jest makes a hoisting exception for identifiers **prefixed with `mock`** (e.g., `mockFetchUser`), or inline the value directly in the factory.

**The module registry**: Jest keeps a per-test-file module cache. `jest.mock()` registers a replacement in that registry; every subsequent `require`/`import` of the module *in that file* gets the mock. Other test files are unaffected — each runs in its own isolated VM context, so you never need to manually undo `jest.mock()` between files. Within a file, though, mock *call history* persists between tests unless reset (`jest.clearAllMocks()` in `afterEach`).

**automock vs. manual mocks**: automock (`jest.mock('mod')`, no factory) auto-replaces every exported function with a behaviorless `jest.fn()` — fast to write, zero behavior. **Manual mocks** live in a `__mocks__` directory: for a relative import like `./api-client`, place the mock at `src/__mocks__/api-client.js` (sibling of the source file). For a `node_modules` package, the `__mocks__` directory must sit at the **project root**, next to `node_modules` itself — Jest does not walk up the tree looking for it, a very common gotcha.

**Partial mocks via `jest.requireActual`**: spread the real module's exports and override only what you need — `jest.mock('./utils', () => ({...jest.requireActual('./utils'), formatDate: jest.fn(() => '2024-01-01')}))`. Cleanest pattern for utility modules where you want to stub one side-effectful function while keeping pure logic real.

**ESM vs CommonJS**: CommonJS works seamlessly because Jest intercepts the `require()` call in its registry. ESM defines bindings as **live, read-only references**, which Jest cannot simply swap — solutions in order of preference: (1) transform ESM→CJS for the test run via Babel (most common, "path of least resistance"), (2) `jest.unstable_mockModule()` for native-ESM projects (async, must be awaited, explicitly flagged experimental/evolving — check current docs), (3) dependency injection to sidestep the mocking mechanism entirely, often the cleanest long-term design.

**Fake timers**: `jest.useFakeTimers()` replaces `setTimeout`/`setInterval`/`clearTimeout`/`clearInterval`/`setImmediate`/`clearImmediate` and (by default) `Date` with an internally-controlled virtual clock that only advances when told. `jest.advanceTimersByTime(ms)` fires any timer whose deadline falls within that window. `jest.runAllTimers()` fires every pending timer including ones newly scheduled by those callbacks — **dangerous with self-rescheduling timers** (a polling `setInterval` can cause an infinite loop, hanging the runner). `jest.runOnlyPendingTimers()` fires only what's currently queued, safe for recursive/polling code. `jest.advanceTimersByTimeAsync(ms)` handles timer callbacks that themselves contain `await`. Always pair `useFakeTimers()` in `beforeEach` with `jest.useRealTimers()` in `afterEach`. You can pin a starting `Date` via `jest.useFakeTimers({now: new Date(...)})` for deterministic timestamp assertions.

Testing a debounce concretely: call the debounced function, assert the callback hasn't fired (`not.toHaveBeenCalled()`), `advanceTimersByTime(200)` to cross the threshold, assert it fired exactly once with the right args; separately verify the "not yet" case by advancing one millisecond short of the threshold; and verify trailing-edge/reset behavior — calling the debounced function again mid-window resets the timer, so the callback fires only with the *last* call's arguments after the full window elapses from that last call.

**Prove it:** Replace a network module with a manual `__mocks__` implementation, then test a debounced function using fake timers — advancing the clock instead of sleeping — so the test runs instantly and deterministically.

---

## Level 7 — [Advanced] Snapshot Testing and Its Traps

**Capability:** Use `toMatchSnapshot`/`toMatchInlineSnapshot` for real regression-catching value while explicitly avoiding the failure mode where the whole practice degrades into rubber-stamping.

**Cluster:** `toMatchSnapshot` and inline snapshots; what snapshots are good/bad for; the rubber-stamp failure mode; property matchers for non-deterministic fields; obsolete snapshot detection and `-u` risk; keeping snapshots small and reviewable.

### Teaching

The controlling analogy: a proofreader who photographs a page today and tomorrow, flags any diff — great for catching accidental typos. But if every diff (intentional or not) gets a reflexive "yes, update the reference photo," the proofreader has become a rubber stamp: still running, still printing green, but never catching anything again. The `.snap` file is the photograph, Jest is the proofreader, `-u` is the "yes, update it" — and a team culture of blind `-u` is exactly the trap this level exists to prevent.

**Mechanics of `toMatchSnapshot()`**: first run — no stored snapshot exists, so Jest serializes the value with its built-in serializer (handles plain objects/arrays, React elements, Errors, Maps, Sets, and more via `snapshotSerializers` config for custom types) and writes it to `__snapshots__/YourFile.test.js.snap`. The test passes trivially because there's nothing to disagree with yet. Every subsequent run re-serializes and compares character-for-character; any difference — even a stray space — produces a colored diff. **The `.snap` file must be committed to source control** — that's the entire mechanism; if you `.gitignore` it, it's recreated fresh on every checkout and never catches anything.

**`toMatchInlineSnapshot()`** stores the expected string as a template-literal argument *inside the test file itself* rather than a separate `.snap` file. Calling it with no argument the first time causes Jest to rewrite your source file, filling in the argument. The major practical advantage: a code reviewer sees the test and its expected output in the same diff hunk, without opening a separate file most reviewers never actually check.

**Property matchers** solve the non-determinism problem: pass an object as the (first) argument mapping field paths to asymmetric matchers like `expect.any(Date)` or `expect.any(String)`. Jest validates those fields against the matcher (not their literal value) and snapshots everything else — the stored snapshot shows a placeholder like `"createdAt": Any<Date>` instead of a value that would differ every run.

**The `-u`/`--updateSnapshot` flag** replaces every currently-failing-or-missing snapshot with whatever the code produces right now — indispensable for *intentional* output changes, destructive when reflexive. Demonstrated concretely: introduce a real regression (a forgotten `.toUpperCase()`), the snapshot correctly fails with a readable diff; running `-u` without reading it silently accepts the bug into the "truth" file forever — nothing in the pipeline will ever catch it again. This took one command and two seconds.

`--ci` disables snapshot creation/update entirely — any missing or failing snapshot in CI is a hard error, which is exactly the guardrail that prevents a "just update the snapshots" commit from silently replacing assertions in a merged PR. **Obsolete snapshots** are stored keys with no matching `toMatchSnapshot` call anymore (test renamed/deleted); Jest flags them; clean up deliberately with `-u`, reviewing what gets removed — an obsolete snapshot might indicate an accidentally-deleted test rather than an intentional removal.

Pitfalls to internalize as house rules: **snapshot only the slice that matters** — a full API response or deeply nested tree becomes 400 lines nobody reviews and gets blindly updated every sprint; extract the relevant piece first (`expect(apiResponse.user.profile).toMatchSnapshot()` not the whole response). Never snapshot volatile data (`Date.now()`, UUIDs) without property matchers. Don't snapshot pure functions with easily computable output — `expect(add(2,3)).toBe(5)` beats a snapshot storing `5`; snapshots earn their keep on large/structural output, not simple values. Avoid snapshotting user-facing copy that product iterates on frequently — it just trains the team to `-u` reflexively. A useful team convention: any PR that updates a snapshot should state in the commit message *what* changed and *why* — "update snapshots" alone is a red flag.

**Prove it:** Add a snapshot to a component, then introduce a regression and observe how easy it is to mask it with `-u`; rewrite the test using inline snapshots plus property matchers so the diff is small enough to actually review.

---

## Level 8 — [Advanced] Config, Transforms, and TypeScript

**Capability:** Stand up Jest on a TypeScript project from scratch and explain every config field's job.

**Cluster:** `jest.config` structure and key fields (`testEnvironment`, `testMatch`, `moduleNameMapper`, `setupFilesAfterEnv`); how transforms work (`babel-jest`, `ts-jest`, SWC-based); type-checking vs. type-stripping tradeoff; `jsdom` vs. `node`; path aliases and asset stubs; global setup; monorepo/React Native presets.

### Teaching

Frame `jest.config` as answering four questions: which files are tests (`testMatch`), which "lab" develops them (`transform`), what screen do they project onto (`testEnvironment`), and what's hung on the walls before anyone walks in (`setupFilesAfterEnv`). Everything else — `moduleNameMapper`, presets, `moduleFileExtensions` — refines those four concerns.

**The transform pipeline**: when Jest hits a file, it checks `transform` — an ordered regex-to-transformer map. The matched transformer converts raw source into a CommonJS (or ESM) string, which Jest evaluates in an isolated VM context. Critically, this happens **per-file, at runtime**, not as a separate ahead-of-time build — which is why Jest can run files in isolation and `--watch` can re-run only what changed.

**Two philosophically different TypeScript transformers**: **type-checking** (`ts-jest`) invokes the real TypeScript compiler — parses the AST, resolves types, emits diagnostics, and a type error *fails the test run* before your test even executes; the cost is speed, since invoking the full compiler per file is slow at scale. **Type-stripping** (Babel + `@babel/preset-typescript`, or SWC-based `@swc/jest`) treats TS as "JS with annotations we erase" — no inference, no cross-file resolution, just strip and hand off; a type error is *invisible* to the test run, caught only via a separate `tsc --noEmit` step. SWC (Rust-based) can be 10-30x faster than `ts-jest`. Neither is objectively correct — it's a team policy decision. **Most modern projects with good CI pick a fast stripper and run `tsc --noEmit` as a separate CI step**, cleanly separating "does the logic behave correctly" (Jest) from "are the types correct" (compiler).

**`testEnvironment`**: `node` gives pure Node globals only (no `window`/`document`) — correct for backend/CLI/pure-logic code. `jsdom` (a separate package since it's no longer bundled by default) simulates the DOM (`window`, `document`, `localStorage`) — correct for React components and browser code. **Jest 27 flipped the default from `jsdom` to `node`** — if you upgrade and React tests suddenly throw "document is not defined," that's why. You can override per-file with a `@jest-environment jsdom` docblock comment, useful in a monorepo mixing both.

**`moduleNameMapper`** intercepts `require`/`import` calls matching a regex before Node's resolver runs, redirecting to another path or mock. Two canonical uses: **path aliases** (`'^@/(.*)$': '<rootDir>/src/$1'` — must mirror `tsconfig.json`'s `paths`, since `tsc` and Jest are two *independent* systems that don't share config; changing one does not update the other, so drift is a live risk — some teams use `pathsToModuleNameMapper` from `ts-jest` to derive one source of truth); and **asset stubs** (`'\\.(css|svg)$': '<rootDir>/__mocks__/fileMock.js'` — CSS/image imports aren't valid JS and will crash Jest without a stub). Patterns are evaluated top-to-bottom, first match wins.

**`setupFilesAfterEnv`** runs after the test framework installs but before any test file executes — has access to `expect`/`describe`/etc. Use it for `expect.extend()` custom matchers, third-party matcher packages (`@testing-library/jest-dom`), or global lifecycle hooks. Contrast with plain **`setupFiles`** (no "AfterEnv"), which runs *before* the framework installs — `expect` doesn't exist yet — reserved for polyfills and environment prep.

**Presets** are shareable config objects you spread in (`preset: 'ts-jest'`). They reduce boilerplate but hide decisions — know what a preset injects before adopting it, or you can't debug it when it breaks. React Native / Expo presets remap native modules and set the right environment/transform in one shot; monorepo presets (nx/turborepo) configure `roots`/`testMatch`/`cacheDirectory` for multi-package layouts.

Notable pitfalls: an ESM-only `node_modules` package crashes with "Cannot use import statement" because Jest doesn't transform `node_modules` by default — fix by adding an exception to `transformIgnorePatterns` (`'/node_modules/(?!(some-esm-pkg)/)'`, a double-negative meaning "ignore node_modules except these packages"). Using `ts-jest` with `diagnostics: false` gives you neither speed nor safety — pick a side deliberately. Putting `@testing-library/jest-dom`'s import in `setupFiles` instead of `setupFilesAfterEnv` crashes because `expect` isn't defined yet at that stage. `jest.config.ts` itself needs `ts-node` (or similar) to be parsed at Jest startup — many teams simply keep the config in `.js`/CommonJS to sidestep this chicken-and-egg problem entirely, even in an otherwise-TS project. In a monorepo, forgetting `roots`/`projects` means running `jest` from the repo root picks up every package's tests, making `--watch` unusably slow and muddying coverage.

**Prove it:** Stand up Jest on a TypeScript project from scratch — pick and justify a transform, wire `moduleNameMapper` for path aliases, set the right `testEnvironment`, and add a `setupFilesAfterEnv` file — then explain each config field to a teammate.

---

## Level 9 — [Expert] Coverage, Performance, and Parallelism

**Capability:** Interpret coverage as a floor rather than a target, tune worker parallelism and CI sharding with actual measurements, and diagnose slow/hanging suites.

**Cluster:** coverage instrumentation and the four metrics; `coverageThreshold` gates in CI; coverage as a floor not a goal (Goodhart's law); worker-pool parallelism and per-worker isolation; `--runInBand`, `maxWorkers`, CI tuning; the haste/module cache; `--shard`; diagnosing slow suites and flaky parallelism with `--detectOpenHandles`.

### Teaching

Two separate problems live at this level: a **quality-control** problem (does the coverage number mean anything) and a **throughput** problem (is the suite fast and stable at scale).

**How coverage instrumentation works**: `jest --coverage` uses **Istanbul** (via the transform pipeline) to rewrite every source file before execution, inserting invisible counter increments at every statement boundary, branch point, and function entry. After the run, Jest aggregates those counters into four metrics: **statements** (every executable statement hit), **branches** (every side of every `if`/ternary/`&&`/`||`/`??` taken), **functions** (every function called at least once), **lines** (coarser — a multi-statement line counts covered even if part of it never ran). **Branch coverage is the hardest to raise and the most valuable** — an untested `else` is exactly where bugs live; a function can show 100% function coverage while only ever being called with `null` inputs, hiding a broken happy path. Istanbul reads back source maps from the transform pipeline so coverage reports against your original TS/JSX, not the transformed JS that actually ran.

**`coverageThreshold`** in `jest.config` (global and/or per-path) fails the run with a non-zero exit code — which CI treats as a build failure — when any metric drops below the configured percentage. The critical discipline, stated as **Goodhart's Law applied to test metrics** ("when a measure becomes a target, it ceases to be a good measure"): commit thresholds as a floor you already clear, raise them deliberately when you add meaningful tests, never chase a red number by writing trivial "existence" tests (`expect(user.name).toBeDefined()` on a field that can never be undefined) just to hit a percentage.

**The worker pool**: Jest spawns a pool of Node child processes ("workers"), default count `max(1, cpus - 1)`. Each worker gets a list of files, loads them with a fresh module registry per file (this isolation is *why* `jest.resetModules()` and per-file `jest.mock()` don't bleed across files), and reports results over IPC. The default is tuned for dev machines and is **often wrong for CI** — spawning 8 workers on a 2-vCPU CI container means 8 processes fighting over 2 cores, often *slower* than `--runInBand` (forces everything serial in the main process — useful for debugging with a single call stack, or when worker overhead exceeds benefit). The rule: **benchmark, don't guess** — CPU-bound suites benefit from more workers; startup-bound suites (heavy imports, big modules) can get worse. A practical heuristic: start at `maxWorkers: 2` on thin CI machines and raise until timing stops improving; on dev machines `maxWorkers: '50%'` leaves headroom for the OS/editor.

**The haste/module cache** is Jest's on-disk map of module names to file paths, built by crawling the source tree once and reused (only changed files rescanned) on later runs. It can go stale after a big refactor, `node_modules` reinstall, or symlink change, producing confusing "Cannot find module" errors even when the file clearly exists — `jest --clearCache` nukes it and forces a full re-crawl; worth keeping in your "start fresh" runbook.

**`--shard=N/M`** splits a suite across N-of-M CI machines by a consistent hash of file path — the core mechanism for scaling beyond one machine's time budget. Each shard only sees its own files, so its own coverage report shows near-zero for files it didn't run — **you must merge coverage from all shards** (e.g., via `nyc merge`) before evaluating thresholds, or you'll see a wildly wrong aggregate (or a false-green per-shard run hiding an actually-low true total).

**Open handles**: anything keeping Node's event loop alive after tests finish — an unclosed DB connection, an uncleared `setInterval`, a listening HTTP server. Symptom without diagnosis: "Jest did not exit one second after the test run has completed," hanging for seconds before force-exiting. `--detectOpenHandles` prints the allocation stack trace of the culprit. The fix is almost always a missing/failing `afterAll` — close the DB connection, `server.close(done)`, or restore real timers. `--forceExit` masks the symptom by calling `process.exit()` regardless — acceptable as a *temporary* stopgap while you file an upstream issue for a leak you don't control, but a committed, permanent `--forceExit` is a code smell meaning "we have a real leak and gave up," and the underlying leak will eventually cause flakiness or data corruption elsewhere.

Workflow in practice: baseline with `--runInBand` before tuning anything; add `coverageThreshold` as a floor; profile with `--json --outputFile` and sort `perfStats.runtime` per file to find the slowest tests (candidates for mocking out expensive setup, splitting files, or moving to a different pool); tune `maxWorkers` per environment (dev vs. thin CI) using `process.env.CI` to switch; shard + merge for large CI suites; hunt handles with `--detectOpenHandles`; and periodically spot-check coverage by opening the HTML report and asking of *uncovered branches specifically* — not lines — "is this reachable in production, is it a real risk?" That's how you build the habit of reading coverage as a map rather than a score. Mutation testing (tools like Stryker, which deliberately inject bugs and check whether the suite catches them) is named as the more honest answer to "does this coverage number actually mean anything" for your highest-risk modules.

**Prove it:** Add a coverage threshold gate to CI, then profile a slow suite — tune `maxWorkers`/`shard`, hunt down an open handle keeping the process alive, and document why a chased-up coverage number did or didn't improve real confidence.

---

## Level 10 — [Master] Owning Test Strategy and When to Leave Jest

**Capability:** Make and document conscious, team-wide decisions about test layers, mocking conventions, flake handling, and the Jest-vs-Vitest tradeoff.

**Cluster:** unit vs. integration vs. e2e as a budget (the testing pyramid); custom matchers and shared test utilities; flake-elimination policy and quarantine; test boundaries that survive refactors; the Jest-vs-Vitest decision (native ESM/TS, Vite projects, speed, API compatibility) and migration cost; writing down team-wide conventions.

### Teaching

The framing device: a test suite is itself a codebase, and this level is the shift from "does this test pass" to "does this suite protect us." Like a building's security — locks (cheap, instant, catch most things), guards (expensive, reason about ambiguity), cameras (expensive to review, catch things after the fact) — you don't staff every door with a guard; you allocate each test layer at the grain of threat it's built for and write the policy down.

**The testing pyramid as an economic budget, not a style preference**: **unit tests** run in-process, mock all I/O, cost milliseconds, verify one logical unit in isolation — but say nothing about whether units compose or whether your mocks match reality. **Integration tests** run against real subsystems (real DB, real HTTP client, real queue) under controlled inputs, cost seconds, verify composition — and are the layer most teams under-invest in, since they're too slow for the unit slot and not "real" enough for the e2e slot, so they get skipped. **End-to-end tests** drive a real browser/CLI against a real or staging backend, cost tens of seconds, prove a user can accomplish a goal — and are the most fragile (break on CSS changes, timing, environment drift). The common failure pattern: an *inverted* pyramid (many slow e2e tests, few unit tests, almost no integration layer) is simultaneously slow and untrustworthy — it catches UI regressions but misses logic bugs, and takes so long engineers skip running it. A healthy mid-size-codebase budget: thousands of unit tests completing under 2 minutes locally, hundreds of integration tests under 10 minutes in CI, dozens of e2e tests running nightly/on release branches — the exact numbers matter less than the ratio and time budget being deliberate.

**Test boundaries that survive refactors**: a test that breaks when you rename an internal variable is testing implementation, not behavior. Durable tests assert on public contracts (function return for given inputs, HTTP response shape, rendered UI for a state), observable side effects (a record saved, an email enqueued, a metric incremented), and error conditions — never on which private methods ran, how many times an internal helper fired, or the internal shape of data that never leaves the module. Rule of thumb: **if you can change the implementation without changing observable behavior, the test should not break.**

**Mocking conventions** (a workable three-layer discipline): (1) **fake at the boundary, not inside the unit** — mock the HTTP client, not the function that calls it; (2) **prefer fakes over mocks for complex, stateful collaborators** — a fake is a working in-memory implementation (an in-memory DB/queue) that behaves like the real thing rather than whatever you happened to stub, more upfront work but dramatically less brittle; (3) **never mock what you don't own** — mocking `fs.readFile` directly means asserting against Node's own API surface, which lies the moment Node's behavior shifts; wrap it in a thin adapter *you* own and mock that adapter instead.

**Flake elimination policy**, stated as a trust-tax problem — every "probably just flaky, I'll re-run" is compounding interest on debt. Three concrete parts: **quarantine** immediately (move to a `__flaky__` suite that runs in CI but doesn't gate merges — never "fix when we get to it" while it keeps failing the main gate); **a fix-or-delete SLA** (two weeks is a reasonable default — a deleted test is better than a suite that lies); **root-cause taxonomy** when fixed (wall-clock time instead of fake timers, shared global state, non-deterministic async ordering, test-order dependencies) so patterns get addressed at the infrastructure level rather than one-off.

**Custom matchers and shared utilities**: when the same assertion logic repeats across files, extract a matcher via `expect.extend({myMatcher(received, ...args){ return {pass, message} }})` — the `message` function is the *most important part*; a matcher returning a generic "assertion failed" is worse than a raw `toBe` because raw `toBe` at least shows actual/expected. Beyond matchers, shared utilities typically include fixture factory functions with sensible defaults, a `renderWithProviders` helper (React context wrapping), a lightweight test-server spinner for integration tests, and DB seed/teardown helpers — kept in a dedicated directory and code-reviewed with the same rigor as production code, which is what separates a maintained suite from copy-pasted boilerplate.

**The Jest-vs-Vitest decision**, made deliberately rather than defaulted-into in year one and never revisited. Vitest is a Vite-native runner with a Jest-compatible API (`describe`/`it`/`expect`/`vi.fn()` mirrors `jest.fn()`) — low learning curve for Jest teams. **Vitest has a genuine advantage when**: you're already on Vite (avoids maintaining two separate transform pipelines and duplicated path-alias config between `vite.config.ts` and `moduleNameMapper`); your ESM story with Jest is genuinely painful (`--experimental-vm-modules`, `extensionsToTreatAsEsm`, cryptic errors from ESM-only packages) — Vitest is ESM-native; suite startup/watch-mode speed is a real bottleneck (Vite's dependency pre-bundling re-transforms only changed files); or you want in-source tests (test code living beside production code, stripped at build time). **Jest is still the right call when**: you have no Vite dependency (no transform-unification win); you have a large existing Jest suite (API compatibility is high but not perfect — `jest.mock()` vs `vi.mock()` hoisting differs subtly, some matchers/reporters have no equivalent, `@types/jest` typings don't carry over); you depend on Jest-specific ecosystem tooling (CI dashboards/reporters coupled to Jest's exact output format); or your team has deep Jest-specific expertise (timer faking, hoisting mental model, `--runInBand` debugging) that would ship faster than a technically-cleaner-but-unfamiliar tool.

**Migration cost, honestly**: replacing package + config + `jest.fn()`→`vi.fn()`/`jest.mock()`→`vi.mock()`/`jest.spyOn()`→`vi.spyOn()` (mostly mechanical, scriptable via codemod) and updating CI/reporter config is "a few hours" on a large codebase — but **auditing every `jest.mock()` call for hoisting-behavior differences cannot be fully automated** and is where real time goes: budget at minimum a day, possibly a week, depending on how heavily the suite uses module mocking. The recommendation should be written down explicitly in the strategy doc with a stated rationale and, if migrating, a scoped migration plan — and a **partial** migration (some files on Jest, some on Vitest, indefinitely) is explicitly called out as worse than either choice alone; migrate as a single sprint, or migrate one full package/module boundary at a time in a monorepo, never in an open-ended trickle.

The concrete deliverable at this level is a one-page test-strategy doc: pyramid budget table (count target / suite-time target / merge-gate per layer), named boundary seams (the canonical mock points — e.g. `httpClient.ts`, `db.ts`, `queue.ts`, `clock.ts`), what to test / not test, mocking conventions, flake policy with SLA, the custom-matcher inventory, coverage-floor-not-target statement plus diff-coverage-on-new-code enforcement, what explicitly lives outside Jest (Playwright/Chromatic for browser regression, k6/Lighthouse for performance, Pact for contract tests), and the Jest-vs-Vitest recommendation with rationale. Treat it as a living document with an explicit owner and a quarterly review cadence — a strategy doc describing a two-year-old architecture gets ignored because it no longer matches reality.

**Prove it:** Author a one-page test-strategy doc for a real codebase — pyramid budget, mocking conventions, flake policy, custom-matcher library — and include a reasoned Jest-vs-Vitest recommendation with the migration tradeoffs spelled out (verify current capabilities against the docs).

---

## Glossary

**advanceTimersByTime** — Fast-forwards the fake clock by N ms, firing every timer whose delay falls within that window.

**afterAll / afterEach** — Cleanup hooks; `afterAll` runs once after all tests in scope, `afterEach` after every individual test.

**Arrange-Act-Assert (AAA)** — Structuring a test into setup, the one action under test, and verification.

**assertion** — An `expect(value).matcher(...)` statement; a test with none (and no `expect.assertions`) passes silently.

**async test** — A test whose callback is `async`, returns a Promise, or uses `done`; Jest waits for it to settle.

**automock** — Jest auto-replacing every export of a `jest.mock()`'d module with behaviorless `jest.fn()`s.

**babel-jest** — The default Babel-based transform, compiling modern syntax for the Node test environment.

**beforeAll / beforeEach** — Setup hooks; `beforeAll` once per scope (expensive, read-only setup), `beforeEach` before every test (fresh fixtures).

**branch coverage** — Percentage of conditional branches (both sides of every `if`/ternary/etc.) exercised; the hardest and most valuable coverage metric.

**clearMocks / resetMocks / restoreMocks** — Config flags/methods with increasing scope: clear call history only / also clear implementation / also restore spies' originals.

**code coverage** — Measurement (via Istanbul) of how much source is executed by tests, across lines/statements/functions/branches.

**coverageThreshold** — Config option failing the run if any coverage metric falls below a set percentage.

**custom matcher** — A user-defined matcher via `expect.extend({...})` returning `{pass, message}`.

**describe block** — Groups related tests and scopes lifecycle hooks; nestable.

**detectOpenHandles** — CLI flag reporting unresolved timers/promises/sockets keeping the process alive.

**expect / expect.assertions / expect.hasAssertions** — The assertion starter; and the safety rails declaring exactly-N or at-least-one assertions must run.

**fake timers** — Jest's replacement of global timer functions with a controlled virtual clock (`useFakeTimers`/`useRealTimers`).

**fixture** — Shared data/objects set up before a test, ideally fresh per test via `beforeEach`.

**flaky test** — Passes/fails inconsistently with no code change; should be quarantined, not silently re-run.

**inline snapshot** — `toMatchInlineSnapshot()`; the serialized expected value lives in the test file itself.

**jest.config** — The config file/key controlling discovery, transform, environment, and coverage settings.

**jest.mock / jest.spyOn** — Whole-module replacement (hoisted to file top) vs. wrapping a single existing method.

**jsdom** — Simulated browser DOM/Web-API environment, the `testEnvironment` choice for front-end code.

**manual mock (__mocks__)** — A hand-written mock module Jest uses instead of automock when placed in a `__mocks__` directory.

**matcher** — A method chained on `expect(value)` performing a comparison and defining the failure message.

**maxWorkers** — Config/CLI limit on parallel worker processes; accepts an integer or percentage string.

**mock function (jest.fn)** — Records every call (args, `this`, return value); the primitive underlying all Jest mocks.

**mock.calls / mockImplementation / mockResolvedValue / mockReturnValue** — The call-history array; and the methods controlling a mock's return behavior (sync value, async-resolve value, custom function body).

**module hoisting** — Babel's rewrite moving `jest.mock()` calls above imports at compile time.

**moduleNameMapper** — Config option redirecting import paths matching a regex — for path aliases or asset stubs.

**not modifier** — `.not` inverts any matcher.

**obsolete snapshot** — A stored snapshot with no corresponding `toMatchSnapshot` call left in the suite.

**preset** — A shareable base Jest config package.

**property matcher** — An argument to `toMatchSnapshot` specifying expected type/value for volatile fields instead of exact values.

**requireActual** — Bypasses the mock registry to get the real module, for partial mocks.

**resolves / rejects** — Matcher modifiers unwrapping a Promise before applying the chained matcher; must be awaited/returned.

**runInBand** — CLI flag forcing serial execution in the main process.

**setupFilesAfterEnv** — Modules Jest runs after the framework installs but before tests run; for `expect.extend`, global mocks.

**shard** — `--shard=N/M` splits the suite across CI machines; results must be merged afterward.

**snapshot test** — Serializes a value to a string, diffs it against a stored reference on later runs.

**spy (jest.spyOn)** — A mock wrapping an existing method, delegating to the real implementation by default; restorable.

**test / it** — Registers one test case; interchangeable aliases.

**test.each / describe.each** — Table-driven test/group generation from a data array.

**test environment** — Runtime context for test code: `jsdom` (simulated browser) or `node` (plain Node).

**test isolation** — The property that a test's outcome doesn't depend on other tests having run, or their order.

**test.only / test.skip / test.todo** — Focus-only-this-test / mark-as-skipped / register-a-planned-unwritten-test.

**test runner** — The program (Jest) that discovers, executes, and reports on tests via a worker pool.

**testing pyramid** — The unit/integration/e2e distribution model, treating test types as a cost-vs-coverage budget.

**toBe / toEqual / toStrictEqual** — Reference equality (`Object.is`) / lenient deep equality (ignores `undefined`) / strict deep equality (checks `undefined` and prototype).

**toContain / toContainEqual** — Array membership by reference vs. by deep equality.

**toHaveBeenCalledWith / toBeCalledWith** — Asserts a mock was called with specific arguments (deep equality, asymmetric-matcher aware).

**toMatchSnapshot / toMatchInlineSnapshot** — Serialize-and-compare-against-stored-reference matchers, external file vs. inline.

**toThrow** — Asserts a wrapped (arrow-function-wrapped) call throws; accepts class, string, or regex.

**transform** — Config mapping file patterns to transformer modules (`ts-jest`, `@swc/jest`, `babel-jest`) that compile source before execution.

**ts-jest** — TypeScript transformer that runs the real compiler, optionally performing full type-checking during tests.

**Vitest** — A Vite-native, Jest-API-compatible test runner; faster and ESM-native for Vite-based projects, with a real but scriptable-mostly migration cost from Jest.

**watch mode** — `jest --watch`/`--watchAll`, re-running affected tests on save; `--watch` needs git to detect changes.
