---
tags: [jest, javascript, testing, dictionary]
---

# Jest — JavaScript Testing Framework: Dictionary

Exhaustive, alphabetically sorted glossary of Jest terms of art. Every entry is defined plainly in 1–3 sentences with a brief example where it helps. Verify exact API signatures and option names against the current Jest docs, as APIs evolve across major versions.

---

## A

**advanceTimersByTime**
A fake-timer method (`jest.advanceTimersByTime(ms)`) that fast-forwards the fake clock by a specified number of milliseconds, firing every timer callback (setTimeout, setInterval, etc.) whose delay falls within that window. Use it to test time-dependent logic without actually waiting. See also: fake timers.

**afterAll**
A lifecycle hook that runs a single cleanup function once after all tests in the current `describe` block (or file) have finished. Use it to tear down resources that were set up in `beforeAll`, such as closing a database connection.

**afterEach**
A lifecycle hook that runs a cleanup function after every individual test in its scope. Commonly used to reset state, clear mocks, or undo side effects so that tests stay isolated from one another.

**Arrange-Act-Assert (AAA)**
A widely used pattern for structuring individual tests into three phases: set up preconditions (Arrange), execute the code under test (Act), then verify the outcome (Assert). Following AAA makes tests easier to read and reason about.

**assertion**
A statement inside a test that checks whether a specific condition is true, throwing an error if it is not. In Jest every assertion is written as `expect(value).matcher(...)`. A test with no assertions (and no `expect.assertions` call) will pass silently, which can hide bugs.

**async test**
A test whose callback is an `async` function, returns a Promise, or uses the `done` callback. Jest waits for the returned Promise to settle before marking the test as passed or failed. Example: `test('fetches data', async () => { const data = await fetchData(); expect(data).toBeDefined(); });`.

**automock**
A Jest feature (enabled via `automock: true` in config or `jest.enableAutomock()`) that automatically replaces every `require`d module with an auto-generated mock. Auto-mocks preserve the module's shape but replace all function implementations with `jest.fn()`. Usually opt-in because it can mask missing manual mocks.

---

## B

**babel-jest**
The default transform that Jest ships with for projects using Babel. It compiles JavaScript files through Babel before running them, enabling modern syntax (ES modules, JSX, decorators) in a Node.js test environment. Configuration is picked up from the project's Babel config automatically.

**beforeAll**
A lifecycle hook that runs a setup function once before any test in its `describe` block (or file) executes. Use it for expensive one-time setup such as seeding a test database or starting a server.

**beforeEach**
A lifecycle hook that runs a setup function before every individual test in its scope. It is the primary tool for resetting shared state so that each test starts from a known baseline.

**branch coverage**
A code-coverage metric that measures the percentage of conditional branches (the `true` and `false` paths of every `if`, ternary, `switch` case, etc.) exercised by the test suite. Full branch coverage is stronger than line coverage because it catches untested logical paths inside a line. Configure thresholds via `coverageThreshold`.

---

## C

**clearMocks**
A Jest config option (`clearMocks: true`) or method (`jest.clearAllMocks()`) that resets `mock.calls`, `mock.instances`, and `mock.results` on every mock between tests without removing the mock implementation itself. Keeps call-history clean without undoing `mockReturnValue` or `mockImplementation` setup.

**code coverage**
A measurement of how much of the production source code is executed by the test suite, reported across lines, statements, functions, and branches. Run with `jest --coverage`. Jest uses Istanbul under the hood. Coverage data helps identify untested code paths but does not guarantee the tests are meaningful.

**coverageThreshold**
A Jest config option that causes the test run to fail if any coverage metric (global or per-file) falls below the specified percentage. Example: `{ global: { lines: 80 } }` fails the run if fewer than 80 % of lines are covered. Thresholds enforce a coverage floor in CI.

**custom matcher**
A user-defined matcher added via `expect.extend({ myMatcher(received, ...args) { ... } })`. Custom matchers return `{ pass, message }` and integrate with `.not`, error messages, and type definitions just like built-in matchers. Useful for domain-specific assertions that would otherwise require verbose boilerplate.

---

## D

**describe block**
A function (`describe(name, fn)`) that groups related tests and lifecycle hooks under a shared label. Describes can be nested to create a hierarchy. They scope `beforeEach`/`afterEach` hooks so those hooks only run for tests inside that block.

**detectOpenHandles**
A CLI flag (`--detectOpenHandles`) that makes Jest report any open handles (unresolved Promises, timers, server sockets, etc.) that are preventing the process from exiting cleanly. Helpful when Jest hangs after tests finish, though it adds runtime overhead.

---

## E

**expect**
The global function that begins every assertion chain: `expect(received)`. It wraps the value under test and exposes all matchers as methods. Without a matcher attached, `expect` itself does nothing — you must chain a matcher call for the assertion to execute.

**expect.assertions**
A call (`expect.assertions(n)`) placed at the top of an async test to declare that exactly `n` assertions must run before the test passes. Without it, a test whose async code path is never reached will silently pass. `expect.hasAssertions()` is a looser variant that just requires at least one.

---

## F

**fake timers**
A Jest feature (`jest.useFakeTimers()`) that replaces the global timer functions (`setTimeout`, `setInterval`, `Date`, etc.) with controlled equivalents. Tests can then advance time programmatically with `advanceTimersByTime` or `runAllTimers` instead of waiting in real time. Restore originals with `jest.useRealTimers()`.

**fixture**
Shared data or objects set up before a test and torn down after it, providing a consistent starting environment. In Jest, fixtures are typically created in `beforeEach` or `beforeAll` blocks and sometimes stored in a `__fixtures__` directory for reuse.

**flaky test**
A test that produces different results (passes sometimes, fails other times) without any change to the code. Common causes include timing dependencies, shared global state, network calls, or order-dependent test suites. Flaky tests erode trust in the test suite and should be fixed or quarantined.

---

## I

**inline snapshot**
A variant of snapshot testing (`toMatchInlineSnapshot()`) where the serialized snapshot string is written directly into the test file as a template literal rather than in a separate `.snap` file. Useful for small values that benefit from being visible alongside the assertion.

---

## J

**jest.config**
The configuration file for a Jest project, commonly `jest.config.js`, `jest.config.ts`, or `jest.config.json` (or a `jest` key in `package.json`). It controls every aspect of how Jest discovers, transforms, and runs tests — from `testEnvironment` to `moduleNameMapper` to coverage settings.

**jest.fn**
See: mock function.

**jest.mock**
A function (`jest.mock('modulePath', factory?)`) that replaces a module with a mock version for the duration of the test file. When called without a factory, Jest auto-generates the mock; with a factory, you supply the replacement. Because of module hoisting, `jest.mock` calls are moved to the top of the file at compile time.

**jest.spyOn**
See: spy.

**jsdom**
A JavaScript implementation of the browser's DOM and Web APIs, used as Jest's default `testEnvironment` for front-end code. It lets Node.js-based tests query and manipulate a simulated document without a real browser. Set `testEnvironment: 'node'` to opt out for pure Node.js projects.

---

## M

**manual mock (\_\_mocks\_\_)**
A hand-written mock module placed in a `__mocks__` directory adjacent to the real module (or at the root for node_modules). When `jest.mock('moduleName')` is called, Jest uses the manual mock instead of the auto-generated one, giving full control over the fake implementation.

**matcher**
A method chained onto `expect(value)` that performs the actual comparison and throws an assertion error on failure. Examples: `toBe`, `toEqual`, `toContain`. Matchers can be inverted with `.not` and are the primary building blocks of Jest assertions.

**maxWorkers**
A Jest config or CLI option that limits how many worker processes run tests in parallel. Accepts a number or a percentage string (e.g., `"50%"`). Reducing `maxWorkers` can stabilize flaky suites or lower memory pressure; use `--runInBand` to disable parallelism entirely.

**mock function (jest.fn)**
A function created with `jest.fn(implementation?)` that records every call made to it, including arguments, return values, and `this` context, accessible via `mock.calls`, `mock.results`, etc. Use it to replace real dependencies with controlled stand-ins, then assert on how they were called.

**mock.calls**
An array property on a mock function where each element is itself an array of arguments from one call. Example: after `mockFn('a', 1)` is called twice, `mockFn.mock.calls` is `[['a', 1], ['a', 1]]`. Used with matchers like `toHaveBeenCalledWith`.

**mockImplementation**
A method on a mock function (`mockFn.mockImplementation(fn)`) that sets the function body the mock executes when called. Replaces any previously set implementation. Use `mockImplementationOnce` to override for a single call only.

**mockResolvedValue**
A shorthand on a mock function (`mockFn.mockResolvedValue(value)`) that makes the mock return `Promise.resolve(value)` every time it is called. The `Once` variant applies only to the next call. Commonly used to mock async API clients in tests.

**mockReturnValue**
A method on a mock function (`mockFn.mockReturnValue(value)`) that makes the mock synchronously return `value` on every call. Use `mockReturnValueOnce` when you need different return values for successive calls.

**module hoisting**
The behavior where Babel (via `babel-plugin-jest-hoist`) rewrites `jest.mock(...)` calls to appear before any `import` statements at the top of the compiled file. This ensures the mock is installed before any module that depends on it is evaluated. It is why you cannot reference out-of-scope variables inside a `jest.mock` factory without a `__` prefix trick.

**moduleNameMapper**
A Jest config option that maps module paths matching a regex to alternative paths or mock files. Commonly used to alias CSS/asset imports (`{ '\\.(css|svg)$': '<rootDir>/__mocks__/fileMock.js' }`) or to resolve path aliases that match a bundler config.

---

## N

**not modifier**
A property on the `expect` chain (`.not`) that inverts the matcher that follows it. Example: `expect(value).not.toBe(null)` passes when `value` is anything other than `null`. Every built-in matcher supports `.not`.

---

## O

**obsolete snapshot**
A stored snapshot in a `.snap` file that no longer corresponds to any `toMatchSnapshot` call in the test suite, typically because a test was deleted or renamed. Jest flags obsolete snapshots at the end of a run; remove them with `jest --updateSnapshot` or the interactive `u` key in watch mode.

---

## P

**preset**
A shareable Jest configuration package that provides a base config object. Reference it with `preset: 'ts-jest'` (for example) in `jest.config.js`. Presets typically bundle a `transform`, `testEnvironment`, and other defaults suited for a particular ecosystem (TypeScript, React Native, etc.).

**property matcher**
An argument to `toMatchSnapshot` or `toMatchInlineSnapshot` that specifies expected types or values for selected properties instead of exact values, letting non-deterministic fields (like timestamps or UUIDs) still be covered by snapshot tests. Example: `expect(obj).toMatchSnapshot({ createdAt: expect.any(Date) })`.

---

## R

**requireActual**
A helper (`jest.requireActual('modulePath')`) that bypasses Jest's mock registry and returns the real module implementation. Useful inside a `jest.mock` factory when you want to mock only part of a module while keeping the rest real.

**resetMocks**
A Jest config option (`resetMocks: true`) or method (`jest.resetAllMocks()`) that resets mock implementations, return values, and call history between tests — a superset of `clearMocks`. The mock still exists; it just behaves like a freshly created `jest.fn()` with no implementation.

**resolves / rejects**
Matcher modifiers that unwrap a Promise before applying the chained matcher. `expect(promise).resolves.toBe(value)` passes when the Promise resolves to `value`; `expect(promise).rejects.toThrow()` passes when it rejects. The test must `return` or `await` the expectation so Jest waits for resolution.

**restoreMocks**
A Jest config option (`restoreMocks: true`) or method (`jest.restoreAllMocks()`) that restores spies created with `jest.spyOn` back to their original implementations. Only meaningful for spies; plain `jest.fn()` mocks have no original to restore.

**runInBand**
A CLI flag (`--runInBand`) that forces Jest to run all test files serially in the main process instead of spawning worker processes. Useful for debugging (preserves a single call stack) or for environments where forking is expensive or broken.

---

## S

**setupFilesAfterEnv**
A Jest config option listing modules that Jest executes after the test framework is installed in the environment but before any test file runs. The standard place to call `expect.extend`, configure third-party matchers (e.g., `@testing-library/jest-dom`), or set global lifecycle hooks.

**shard**
A mechanism (`--shard=1/3`, `--shard=2/3`, etc.) for splitting the test suite across multiple CI machines by dividing the file list into equal buckets. Each shard runs its slice independently, cutting total wall-clock time. Results must be merged (e.g., via a coverage report step) afterward.

**snapshot test**
A test style where Jest serializes a value (React component output, plain object, string, etc.) to a human-readable string and saves it to a `.snap` file on first run. Subsequent runs diff the current output against the saved snapshot and fail if they differ, catching unexpected regressions. Update snapshots intentionally with `--updateSnapshot`.

**spy (jest.spyOn)**
A mock created by `jest.spyOn(object, 'methodName')` that wraps an existing method so calls are tracked while (by default) still invoking the real implementation. You can then override the implementation with `mockReturnValue` etc., and restore the original later with `mockRestore`. Spies are particularly useful for testing side effects on real objects.

---

## T

**test / it**
The function that defines a single test case (`test(name, fn, timeout?)` or its alias `it`). The callback receives an optional `done` argument for callback-style async tests; alternatively it can be `async`. `it` and `test` are interchangeable — `it` often reads more naturally ("it should return zero").

**test.each**
A table-driven test helper (`test.each(table)(name, fn)`) that runs the same test function multiple times with different input rows. The name string supports `printf`-style or template-literal interpolation of column values. Eliminates repetitive copy-paste for data-driven scenarios.

**test environment**
The runtime context in which test code executes, configured via `testEnvironment` in `jest.config`. The two built-in options are `jsdom` (simulated browser DOM, the historical default for front-end projects) and `node` (plain Node.js, default in recent Jest versions for non-browser code).

**test isolation**
The principle that each test should be fully independent — starting from a clean state and not affecting any other test. Jest supports isolation through per-test `beforeEach`/`afterEach` hooks, `clearMocks`/`resetMocks`, and (at a coarser level) by running each test file in its own worker with a fresh module registry.

**test.only**
A modifier (`test.only(name, fn)`) that tells Jest to run only the marked tests within that file, skipping all others. Useful during development to focus on one failing test without commenting out others. Equivalent aliases: `it.only`, `fit`. Should never be committed to the main branch.

**test.skip**
A modifier (`test.skip(name, fn)`) that marks a test as skipped; Jest reports it as pending rather than failed. Use it to temporarily disable a test while keeping it visible in the suite. The test body is not executed. Equivalent aliases: `it.skip`, `xit`.

**test.todo**
A marker (`test.todo(name)`) that registers a test name with no implementation, signaling a planned but unwritten test. Jest counts todos in the summary. Unlike `skip`, the callback must be omitted entirely — passing a function is an error.

**test runner**
The program that discovers test files, executes them, and reports results. Jest is itself a test runner. Internally it uses a worker pool to run files in parallel, manages lifecycle hooks, and aggregates pass/fail/skip counts into a final report.

**testing pyramid**
A conceptual model (attributed to Mike Cohn) that describes the ideal distribution of test types: a large base of fast unit tests, a smaller layer of integration tests, and a thin top of slow end-to-end tests. Jest primarily targets the unit and integration layers; tools like Playwright or Cypress handle the E2E layer.

**toBeCalledWith**
An alias for `toHaveBeenCalledWith`. See that entry.

**toBe**
A strict equality matcher that uses `Object.is` semantics — equivalent to `===` for primitives but distinguishing `+0` from `-0` and treating `NaN === NaN` as true. Use `toBe` for primitives and object reference equality. For deep structural equality, use `toEqual` instead.

**toContain**
A matcher that checks whether an array includes an item (by `===` equality) or a string includes a substring. Example: `expect([1, 2, 3]).toContain(2)` passes. For deep object containment in an array, use `toContainEqual`.

**toEqual**
A deep equality matcher that recursively checks that two values have the same structure and values, ignoring `undefined` properties in objects. Unlike `toBe`, it creates new-object copies that compare equal. For stricter behavior that also checks `undefined` properties and object types, use `toStrictEqual`.

**toHaveBeenCalledWith**
A matcher that asserts a mock or spy was called at least once with the specified arguments. Example: `expect(mockFn).toHaveBeenCalledWith('hello', 42)`. Pairs with `.not` to assert the opposite.

**toMatchSnapshot**
A matcher that serializes `received` and compares it against a stored snapshot, creating the snapshot file on first run. A snapshot mismatch fails the test and prompts the developer to confirm whether the change is intentional. See also: inline snapshot, property matcher, obsolete snapshot.

**toStrictEqual**
A deep equality matcher stricter than `toEqual`: it checks that objects have the same type (constructor), treats `undefined` object properties as significant, and distinguishes sparse from dense arrays. Prefer `toStrictEqual` when class instances or explicit `undefined` values matter.

**toThrow**
A matcher that asserts the function passed to `expect` throws when called. Example: `expect(() => parseJSON('bad')).toThrow(SyntaxError)`. The argument can be an error class, a string substring of the message, or a regex. The value under test must be wrapped in an arrow function, not pre-called.

**transform**
A Jest config option that maps file extensions to transformer modules responsible for compiling source files before execution. Example: `{ '^.+\\.tsx?$': 'ts-jest' }` routes TypeScript files through ts-jest. Without a matching transform, non-standard syntax causes a parse error.

**ts-jest**
A Jest transformer that compiles TypeScript source files using the TypeScript compiler (`tsc`) before Jest runs them. Unlike `babel-jest`, it performs full type checking (optionally), making it suitable for projects that want compile-time type errors to surface in the test run.

---

## V

**Vitest**
A Vite-native testing framework with a Jest-compatible API. It is not part of Jest but is often compared to it; most Jest matchers, mocking utilities, and lifecycle hooks work identically in Vitest. Vitest uses native ES modules and Vite's transform pipeline, making it significantly faster for Vite-based projects. Consult the Vitest docs for differences in configuration and fake-timer behavior.

---

## W

**watch mode**
An interactive Jest mode (`jest --watch` or `jest --watchAll`) that re-runs affected tests on every file save. In watch mode, interactive key bindings let you filter by file name, test name, or update snapshots. `--watch` requires git to detect changed files; `--watchAll` reruns everything regardless.
