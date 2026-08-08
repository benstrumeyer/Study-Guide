Playwright. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/playwright/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/playwright/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/playwright/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/playwright/high-level-lesson.md)
5. [First Test And The Runner](https://github.com/benstrumeyer/Study-Guide/blob/main/playwright/lessons/L01-first-test-and-the-runner.md)
6. [Architecture And Auto Waiting](https://github.com/benstrumeyer/Study-Guide/blob/main/playwright/lessons/L02-architecture-and-auto-waiting.md)
7. [Locators And Web First Assertions](https://github.com/benstrumeyer/Study-Guide/blob/main/playwright/lessons/L03-locators-and-web-first-assertions.md)
8. [Fixtures And Test Isolation](https://github.com/benstrumeyer/Study-Guide/blob/main/playwright/lessons/L04-fixtures-and-test-isolation.md)
9. [Page Object Model And Structure](https://github.com/benstrumeyer/Study-Guide/blob/main/playwright/lessons/L05-page-object-model-and-structure.md)
10. [Network Interception And Mocking](https://github.com/benstrumeyer/Study-Guide/blob/main/playwright/lessons/L06-network-interception-and-mocking.md)
11. [Auth And Session Reuse](https://github.com/benstrumeyer/Study-Guide/blob/main/playwright/lessons/L07-auth-and-session-reuse.md)
12. [Parallelism Sharding And Ci](https://github.com/benstrumeyer/Study-Guide/blob/main/playwright/lessons/L08-parallelism-sharding-and-ci.md)
13. [Traces Debugging And Flake Elimination](https://github.com/benstrumeyer/Study-Guide/blob/main/playwright/lessons/L09-traces-debugging-and-flake-elimination.md)
14. [Visual Accessibility And Suite Ownership](https://github.com/benstrumeyer/Study-Guide/blob/main/playwright/lessons/L10-visual-accessibility-and-suite-ownership.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/playwright/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/playwright/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/playwright/dictionary.md)


Part 1. Index.

Playwright, End to End Testing.
From "I recorded a test" to "I own a reliable, fast E2E suite in CI."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: first test and the runner
L02: architecture and auto waiting
L03: locators and web first assertions
L04: fixtures and test isolation
L05: page object model and structure
L06: network interception and mocking
L07: auth and session reuse
L08: parallelism sharding and ci
L09: traces debugging and flake elimination
L10: visual accessibility and suite ownership


Part 2. Rubric.

Playwright, End to End Testing: 1, 10 Self Assessment Rubric.

Playwright moves fast. This rubric was grounded against the official docs at playwright.dev and verified against current (2026) community references. Exact behaviour details, especially around experimental features like component testing, should be cross checked against current docs before you rely on them in production.

Be honest. The point of a rubric is to find the gap between where you think you are and where you actually are. A 6 who names every API but still reaches for waitForTimeout when something is flaky is a 4.

Self Assessment Table.

How to Use This Rubric.
Read each level from 1 upward and stop at the first one where you cannot honestly say "yes, I do this reliably."
That level minus one is roughly where you are. The level you stopped at is your next growth target.
Re assess after completing a guide at your current level before moving to the next.

Sources verified June 2026: playwright.dev/docs/actionability, playwright.dev/docs/locators, playwright.dev/docs/auth, playwright.dev/docs/test sharding, playwright.dev/docs/trace viewer intro. Always check current docs for exact defaults and experimental feature status.


Part 3. Concepts.

Playwright, End to End Testing: Concepts Ladder.

Playwright is Microsoft's open source, cross browser end to end testing framework. It ships its own test runner, bundled browser binaries for Chromium, Firefox, and WebKit, and a rich toolset, Trace Viewer, UI mode, code generator, all in one install. The design premise is that E2E tests should be stable by default: auto waiting, isolated contexts, and deterministic tooling replace the sleep and retry patterns that made Selenium era suites fragile. This ladder starts at scaffold and run and climbs to owning a production grade suite.

Rung 1, Beginner Your First Test and the Runner Mental Model.

Cluster: Install and project scaffold, the test / describe / expect API, running with, headed vs headless mode, the HTML report, and for recording interactions. Understanding that is a full test runner, not just a browser control library, with its own process model, parallelism, and reporters built in.

Record a real flow with codegen, then hand edit it into a clean named test with a descriptive title and explicit assertions; confirm it passes both headed and headless, and open the HTML report to read the per action timeline.

Rung 2, Beginner Architecture and Auto Waiting.

Cluster: How Playwright drives browsers, out of process via the CDP/WebSocket protocol with bundled browser binaries, the BrowserContext as an isolated incognito like session, and the five actionability checks Playwright enforces before every action: attached to the DOM, visible, stable (not animating), enabled, and receives pointer/keyboard events. Why auto waiting replaces manual sleeps. The cardinal sin of and why it is a smell, not a solution.

Take a test littered with waitForTimeout calls and rewrite it to rely entirely on Playwright's auto waiting; add a comment on each action naming which actionability checks it silently enforces, and verify the rewritten test is faster and more stable than the original.

Rung 3, Novice Locators and Web First Assertions.

Cluster: The Locator object as a lazy, re evaluated query, not a captured element handle, so it always reflects the current DOM. The user facing locator priority Playwright recommends: getByRole, getByLabel, getByText, getByPlaceholder, getByAltText, getByTitle, then getByTestId as the deliberate escape hatch. Strictness: a locator that matches multiple elements throws by default. Filtering and chaining locators to narrow matches. Retrying web first assertions, toHaveText, toHaveValue, toBeChecked, which poll until the condition is true or the timeout expires, versus non retrying assertions that check once and fail immediately.

Convert a suite of CSS/XPath selectors and non retrying assertions into role based locators with web first assertions; resolve every strict mode violation without resorting to, and document why each locator choice survives a future DOM refactor.

Rung 4, Novice Fixtures and Test Isolation.

Cluster: Built in fixtures: page (fresh page per test), context (fresh BrowserContext per test), browser (shared browser process per worker), and request (an APIRequestContext for HTTP calls). Per test context isolation as the default guarantee. Custom fixtures via, fixture scopes ( vs ), automatic dependency resolution and teardown ordering, and the use callback pattern for setup/cleanup. Why fixtures beat beforeEach blobs and shared mutable globals, they compose, they're typed, and teardown is guaranteed even on test failure.

Replace a beforeEach blob and shared global state with typed custom fixtures, a logged in page and a seeded entity, and prove each test still runs in full isolation by running them in random order with no shared side effects.

Rung 5, Intermediate Page Object Model and Suite Structure.

Cluster: Page Object Model (POM) classes that wrap locators and actions, exposing intent revealing methods  instead of raw selectors in spec files. Component objects for reusable widgets like nav bars or modals. The debate on keeping assertions out of POMs versus including them for shared flows; avoiding leaky abstractions and god objects. Combining POMs with fixtures so objects arrive pre wired and typed. The tradeoff between POM indirection and readable inline locators, knowing when POM adds clarity and when it adds friction.

Refactor a sprawling multi step spec into Page Objects delivered through fixtures so the test body reads as business intent with zero raw selectors visible; the spec file should read like a user story, not a CSS selector hunt.

Rung 6, Intermediate Network Interception and Mocking.

Cluster: Intercepting requests with, fulfilling with mock JSON responses, aborting, and modifying in flight requests ( with overrides). Waiting for and asserting on responses with and. Recording and replaying full page traffic with HAR files via, capture once, replay deterministically. Deciding when to mock the backend (flaky third party APIs, billing endpoints, rate limited services) versus testing against a real one (critical integration paths).

Make one flaky test deterministic by intercepting its backend calls: mock a fragile third party endpoint with and replay a captured HAR for the rest of the page's network traffic; measure before/after flake rate.

Rung 7, Advanced Auth and Session Reuse.

Cluster: storageState as a serialized snapshot of cookies, localStorage, and sessionStorage written to a JSON file. Authenticating once in a dedicated setup project (via project.dependencies) and reusing the saved session across all test projects, so no test ever touches the login UI. Project dependencies to express setup becomes test ordering; teardown projects for post suite cleanup (e.g., deleting seeded data). Per role storage states for multi user flows. Handling token expiry with a pre test freshness check. Why the project dependency model beats the legacy globalSetup function: setup runs as a real test project, so it appears in the HTML report, can be retried on failure, and is observable in the Trace Viewer.

Build a setup project that logs in once and writes storageState to a file; wire the main test projects to declare it as a dependency; prove the suite never performs a browser login per test, even when running fully parallel.

Rung 8, Advanced Parallelism, Sharding, and CI Integration.

Cluster: Worker processes as isolated Node.js processes; file level parallelism by default; to parallelize within files; to opt a block back to sequential. Choosing worker counts relative to CI runner core counts. Horizontal sharding across machines with flags; the blob reporter  writing binary shard artifacts; to recombine shards into one HTML report. Retries  and the process.env.CI flag. Caching browser binaries in CI. Uploading trace/report artifacts for post failure inspection.

Stand up a GitHub Actions matrix that shards the suite across multiple machines, each running parallel workers, and merges the blob reports into a single HTML report uploaded as a workflow artifact, verifiable by downloading the artifact after a failure.

Rung 9, Expert Traces, Debugging, and Flake Elimination.

Cluster: The Trace Viewer, DOM snapshots at every action step, the action timeline, network waterfall, console logs, and source location, accessible offline via. Capture policies: (recommended for CI). Video and screenshot capture policies alongside trace. UI mode  for watch and debug with live re run. The Playwright Inspector launched via, headed mode, zero timeout, step through, live locator editing, and actionability log. A systematic flake elimination method: reproduce the failure in isolation (often with ), identify the cause (actionability timing, state leak between tests, ordering dependency, environment specific rendering), fix the root, and gate on stability under load. Distinguishing a test bug from an actual app bug.

Given a test that fails only in CI, download its trace artifact, root cause the flake using the Trace Viewer's DOM snapshots and network timeline, fix the underlying timing or isolation defect, then prove stability by running the test repeatedly with both locally and in CI.

Rung 10, Master Visual, Accessibility, and Suite Ownership.

Cluster: Visual regression with, pixel level baseline images committed to git, masking dynamic regions with the mask option, disabling CSS animations via the stylePath/style option or a global stylesheet, and the CI rendering trap (baselines must match the CI renderer, so baselines are typically generated in CI and committed from there). toMatchAriaSnapshot for locking down the accessible element tree structure. Accessibility scans integrating, running AxeBuilder against a page and asserting violations is empty for WCAG compliance. The architect's view: where E2E sits in the test pyramid and its cost per test, suite speed budgets, ownership and triage culture (who investigates a red build), a quarantine process for known flaky tests, and a stable vs coverage strategy. Component testing's availability as a first class but separately positioned Playwright offering.

Add masked, animation disabled visual baselines and an accessibility gate to a critical user flow; then write a one page suite ownership policy covering speed budget, flake quarantine workflow, and baseline update procedure, something a new team member could act on without asking.


Part 4. High Level Lesson.

Playwright: End to End Testing, Zero to Suite Owner.

Playwright is Microsoft's open source, cross browser end to end testing framework. It ships its own test runner, bundled browser binaries for Chromium, Firefox, and WebKit, and a full toolset, Trace Viewer, UI mode, code generator, in one install. Its founding premise: E2E tests should be stable by default. Auto waiting, isolated browser contexts, and deterministic tooling replace the sleep and retry patterns that made Selenium era suites fragile.

By the end of this lesson you will be able to: scaffold and run a Playwright suite; understand why it doesn't need sleeps; write locators and assertions the way a screen reader "sees" a page; share setup through typed fixtures instead of brittle hooks; structure a growing suite with Page Objects; make network dependent tests deterministic; reuse authenticated sessions across a whole suite; scale a suite across CI workers and machines; diagnose and eliminate flake using recorded evidence; and finally, own a production suite, visual regression, accessibility gating, and the policy that keeps a fast suite trustworthy for years.

The ten levels build directly on each other: 1, 2 give you the runner and its waiting model: the physics of the tool. 3, 4 give you the vocabulary (locators, assertions) and the isolation primitive (fixtures) every later pattern depends on. 5, 6 are about structuring growing suites and taming the network. 7, 8 are about running at scale, real auth, real CI. 9, 10 are the "own it" tier: turning failures into evidence, and turning a working suite into durable infrastructure.

How to use this lesson.

Read top to bottom once for the full arc, then use it as a reference, ask to go deeper on any concept, or ask "quiz me on level N" to test retention. Every command, API name, and default mentioned here comes from the source guide; where the source explicitly says "verify against current docs" (defaults, experimental features), that hedge is preserved rather than treated as fact.

The 10 Level Map.

Level 1, Beginner: Your First Test and the Runner Mental Model.

Capability: Scaffold a project with, write a test block with a basic expect, run it with, and open the HTML report. Understand as a full runner, not a browser library. Know headed vs headless and have used codegen. Navigate playwright.config.ts without panic.

Cluster: install/scaffold, test/describe/expect, headed vs headless, the HTML report.

Teaching.

The core mental shift: is not "a library for controlling browsers", it is a test runner, structurally comparable to Jest or Vitest, except built so deeply into the browser layer that it knows whether a button is actually clickable before it tries. There's a lower level playwright package for scripting/scraping where you manage browser lifecycle yourself, but in a test suite you import from, never playwright directly, mixing them up is a classic first mistake (you get missing test/expect errors, or tests that silently produce no reporter output).

Running prompts for TypeScript/JS, a tests folder, GitHub Actions, and browser downloads, then produces playwright.config.ts (the single source of truth for browsers/projects, timeouts, base URL, retries, reporters), an example spec, and downloads Chromium/Firefox/WebKit binaries into a local cache (not node modules), Playwright tuned builds, not whatever's on your system.

declares a test; the name shows up in reports, and the callback receives injected fixtures (the full subject of Level 4, for now, just page). groups tests under a heading for the report, purely organizational, it does not share state between tests (every test still gets a fresh context). expect is the assertion entry point: against Locator/Page subjects, most matchers are web first, they retry until true or timeout, rather than checking once. Against plain values, expect behaves like a normal one shot Jest style assertion. This retrying vs one shot distinction is introduced here and becomes central in Level 3.

Headless (default, no rendered pixels, faster, what CI uses) vs headed (, visible window, for watching tests run locally) are two configurations of the same test, not different test types, a test that only passes headed is hiding a real bug behind the UI.

The CLI surface worth knowing cold: (run everything), a specific file path, (grep filter by test name), (one browser), (interactive UI mode with a built in trace viewer), and (open the last HTML report manually, it does not auto open on a fully green run, only on failures, which surprises people into thinking no report was generated).

codegen  opens a live browser plus the Playwright Inspector, and emits Playwright code as you click and type, favoring role based locators over brittle CSS where it can. Its output is a first draft, not a finished test: it captures what you did, not what you meant to assert. The job afterward is to name the test meaningfully, add real expect assertions, strip noise the recorder added defensively, and clean up any CSS selector fallbacks.

Prove it.

Scaffold a project, record a real flow with codegen, hand edit it into a named test with real assertions (a URL assertion plus a content assertion, not just navigation), confirm it passes both and headless, and open the HTML report to inspect its per action timeline.

Level 2, Beginner: Architecture and Auto Waiting.

Capability: Explain how Playwright drives browsers out of process (CDP/WebSocket, bundled binaries), what a BrowserContext is and why each test gets its own, and the actionability checklist Playwright enforces before every action. Treat waitForTimeout as a code smell you can articulate the cost of.

Cluster: out of process architecture (CDP/WebSocket), bundled browser binaries, BrowserContext isolation, the five actionability checks (attached, visible, stable, enabled, receives events), why auto waiting replaces sleeps, waitForTimeout as anti pattern.

Teaching.

Three processes are alive during a test run: your test process (Node, running your code), the Playwright server (a thin lifecycle manager, usually embedded), and the actual bundled browser binary running as its own OS process. Your code never touches the browser directly, it talks over a persistent WebSocket using the Chrome DevTools Protocol (CDP) for Chromium (equivalent vendor protocols for Firefox/WebKit). This is fundamentally different from Selenium WebDriver Classic's one HTTP request per action model: the persistent channel means Playwright can inject JS, watch DOM mutations, and get precise animation frame callbacks, all without polling on a timer. That's the substrate auto waiting is built on.

The object hierarchy: Browser becomes BrowserContext becomes Page becomes Frame. A BrowserContext is an incognito window taken to an extreme: fully isolated cookies, cache, localStorage, sessionStorage, service workers, permissions, nothing leaks between contexts even inside the same browser process, and creating one is cheap (milliseconds, no new process). This is why each Playwright test gets a fresh context by default, and it's structural isolation, not procedural (no logout page navigation or storage clearing hooks needed). A newcomer mistake: assuming tests in the same file share a session the way older tools might, they don't; test B never inherits test A's login.

Actionability checks are the pre conditions Playwright verifies before firing any action, evaluated in a polling loop driven by the browser's own requestAnimationFrame cycle (not sleep then recheck):
Attached, in the DOM, not detached by a re render.
Visible, non empty bounding box, not //zero size.
Stable, bounding box unchanged across consecutive animation frames (done animating).
Enabled, not disabled.
Receives events, a hit test at the element's center confirms it (not something overlapping it) would get the pointer event.
Editable, (for fill/clear) not readonly/disabled.

Which checks apply depends on the action (click needs stability + receives events; fill needs editable). Default action timeout is 30 seconds (verify current docs, it's configurable and can shift between versions); if checks never pass, Playwright throws a TimeoutError naming which check failed.

Why waitForTimeout is the cardinal sin, concretely: it's wrong on slow machines (too short becomes flaky CI), wrong on fast machines (too long becomes wastes minutes across hundreds of tests), and it hides the real problem, if you think you need a sleep, something is either animating (stability check already handles it), loading over network (use waitForResponse or a web first assertion), or your test is coupled to implementation timing rather than observable state. The sleep suppresses the symptom; the underlying flaky assumption survives. Note also that is Playwright's own fixed duration pause, switching from raw sleep to page.waitForTimeout fixes nothing, it's the identical anti pattern with a Playwright flavored name. A related but subtler trap: resolving (load event fired) does not mean the app has hydrated, a button can be visible and technically clickable in the DOM before its JS event listener attaches. The fix there is waiting for a signal that hydration completed (a specific element rendering), not more sleep.

Prove it.

Take a test littered with waitForTimeout calls, rewrite it to rely entirely on auto waiting, and comment each remaining action with which actionability checks it now silently relies on. Run it three times to confirm the removed sleep wasn't masking a real race.

Level 3, Novice: Locators and Web First Assertions.

Capability: Reach for user facing locators first (getByRole, getByLabel, getByText, getByPlaceholder), treat getByTestId as a deliberate escape hatch. Understand Locator as a lazy re evaluated query, locator strictness, and web first vs one shot assertions.

Cluster: Locator as lazy query, the locator priority ladder (getByRole becomes getByLabel becomes getByText becomes getByPlaceholder becomes getByAltText becomes getByTitle becomes getByTestId), strict mode, filtering/chaining locators, web first vs non retrying assertions.

Teaching.

A Locator is a recipe, not a captured reference. returns immediately without touching the DOM; only when you call, or pass it to expect does Playwright evaluate the recipe against the live DOM, and it re evaluates on every retry during auto waiting and every polling cycle during assertion retrying. This is exactly why locators survive re renders and navigation where a captured element handle would go stale: you're describing "the person in the red coat," not photographing the room once.

Playwright enforces strict mode: if a locator's recipe matches more than one element at action time, it throws a strict mode violation error rather than silently acting on the first match. This is a feature, not friction, an ambiguous locator usually means the test is targeting the wrong concept.

The locator priority ladder, in order: (queries the ARIA accessibility tree, the default, most robust choice because it reflects user visible structure, not DOM internals); (form controls via associated ); (substring by default, for full match, best for non interactive content); and finally, the deliberate escape hatch for elements with no accessible role, label, text, or alt (an icon only button, a drag handle). The Playwright team explicitly positions getByTestId as a legitimate, stable app test contract, not a cop out, but the discipline is to use it only when semantic alternatives genuinely don't apply, and to leave a comment explaining why when you do (it's often a sign an is missing and worth fixing). Raw CSS/XPath selectors are still supported but are the last resort, they encode implementation details ("second button in a div with this exact class") rather than user facing meaning, so a designer renaming a class breaks the test even though nothing the user cares about changed.

Composing locators: chaining  narrows into nested DOM scope; narrows a locator by an extra condition without nesting (e.g. find the list item containing "Alice," don't nest a listitem inside a listitem, a common confusion is using chaining when you meant filtering); requires both conditions on the same element; matches either, useful for pages with two valid states, though heavy use signals unclear test intent.

Web first assertions, toBeVisible, toHaveText, toHaveValue, toBeChecked, toHaveCount, toHaveAttribute, toHaveClass, toHaveURL, toHaveTitle, re evaluate the locator on each poll and retry until the condition holds or the assertion timeout (default 5s, verify current docs) expires, throwing a rich diff on timeout. Negated forms  also retry, they keep polling until the condition becomes false, which is the correct tool for "wait for the spinner to disappear," replacing a sleep then check pattern entirely. Contrast this with non retrying assertions: against an already resolved plain value checks once, immediately. The rule of thumb: if the left side is a Locator, use a web first assertion; if it's a value you've already extracted (like or ), a plain assertion is fine, but using a one shot extraction  against dynamic content is one of the most common sources of flake, because it captures a single instant that can race the actual UI update.

Prove it.

Convert a suite of CSS/XPath selectors and non retrying expects into role based locators with web first assertions. Resolve every strict mode violation by narrowing the locator (parent scoping, adding ) rather than reaching for; document why each surviving locator choice will hold up under a future DOM refactor.

Level 4, Novice: Fixtures and Test Isolation.

Capability: Use built in fixtures (page, context, browser, request); understand per test isolation as the default guarantee. Write custom fixtures with, understand test vs worker scope, dependency resolution, and why fixtures beat beforeEach blobs.

Cluster: built in fixtures and their scopes, the use setup/teardown pattern, fixture scopes, automatic fixtures, dependency resolution and ordering, fixtures vs beforeEach.

Teaching.

The function arguments page, context, browser, request you've been using since Level 1 are fixtures, values the runner provisions for you, not things you construct. Of the four built ins, browser is worker scoped (one launched process shared across all tests running in that worker, expensive, so reused), while context and page are test scoped (fresh per test, cheap, so never shared). This scope split is the actual mechanism behind test isolation: every test gets its own BrowserContext, and that's what makes parallel execution safe without extra code.

defines custom fixtures. Each fixture is an async function receiving its declared dependencies and a use callback: code before is setup, the value is handed to the test at that call, and code after use returns is teardown, guaranteed to run even if the test throws. This "compute setup, yield, cleanup" shape is the single idiom you reuse for every fixture you ever write.

Scope is declared with a tuple. test scope (default) means fresh setup/teardown per test, full isolation, no sharing. worker scope means set up once when the worker starts, torn down when it exits, shared across every test that worker runs, the right place for genuinely expensive, safely shareable setup like an auth token or DB connection, and the wrong place for anything mutable that a test might change (a shared object at worker scope lets tests pollute each other, keep mutable state test scoped). Note also a hard runtime/type level rule: a worker scoped fixture cannot depend on a test scoped fixture (like page), because the worker fixture outlives any individual test.

Automatic fixtures  are provisioned for every test even when not listed in the test's parameter list, useful for cross cutting concerns like resetting a DB or capturing console errors, infrastructure every test needs silently.

The runner resolves the full fixture dependency graph before any test runs: if loggedInPage depends on page and authToken, it provisions dependencies first, runs the test, and tears down in strict reverse order, you never write ordering logic yourself.

Why this structurally beats beforeEach/shared globals: (1) beforeEach results usually land in let variables at describe scope, any test can mutate them, and test order starts to matter; (2) you can't cleanly compose two beforeEach blocks from different files without nesting; (3) understanding what a test needs means reading the whole beforeEach chain above it, whereas with fixtures the test's parameter list is the dependency list, fully self documenting. Fixtures also guarantee teardown runs on test failure, where an afterEach never fires if its paired beforeEach threw partway through.

Prove it.

Replace a beforeEach blob and shared global state (a logged in page, a seeded entity stored in module scope lets) with typed custom fixtures. Prove isolation holds by running tests in random order with no shared side effects, verify teardown fires (even after a test deliberately breaks something the fixture created) by making cleanup idempotent.

Level 5, Intermediate: Page Object Model and Suite Structure.

Capability: Structure suites with Page Object classes wrapping locators and exposing intent revealing methods. Use Component Objects for reusable widgets. Combine POMs with fixtures. Know where assertions belong and resist god objects.

Cluster: Page Object Model classes, component objects, assertion placement (POM vs spec), avoiding leaky abstractions/god objects, wiring POMs through fixtures, POM vs inline locator tradeoff.

Teaching.

A Page Object is an ordinary class whose constructor takes a Page and assigns locators to readonly properties, safe to do because locators are lazy (Level 3), so storing them doesn't capture a stale DOM handle. Methods express user intent, not mechanics, not five chained / calls scattered across a spec. The payoff is concrete: when the UI changes, you edit one class instead of hunting selectors across fifty test files.

Wiring: exactly the mechanism from Level 4, just yielding a constructed class instance instead of a raw value. Because the fixture depends on the built in page fixture, isolation is automatic and free, POM objects are lightweight wrappers costing essentially nothing to create. Spec files then import test/expect from your fixtures.ts, never directly (a common mistake: importing from in a spec silently loses access to custom POM fixtures, make it a lint rule).

Component objects extend the same idea to reusable widgets spanning multiple pages, a nav bar, a modal, a data table, that a full Page Object composes rather than duplicates. Keep nesting shallow: page becomes widget is the right depth; a chain like has mapped DOM nesting into class hierarchy, and any DOM restructuring now cascades through multiple layers. Component objects should reflect user meaningful structure, not literal markup nesting.

The assertion placement debate has a clear default: assertions live in the spec, not in POM action methods. Putting inside signInAs couples the method to one expected outcome, a test that deliberately expects login to fail now can't reuse that method without the buried assertion firing and failing spuriously. The accepted exception is a narrow guard assertion inside a navigation method, confirming you actually landed where expected before returning control, kept minimal and commented, since it exists to prevent confusing downstream cascade failures, not to do the test's real verification work.

The god object trap: a single 40 locator, 25 method class covering the whole app means any UI change has a blast radius of the entire file, and finding what you need takes longer than reading the raw selectors would have. Split aggressively, one class per meaningful page or widget; if a class exceeds roughly 150 lines, it's probably modeling two surfaces. The opposite trap is POM for everything: building a PasswordResetPage class for a single never repeated test pays an abstraction cost (a file to maintain, indirection to trace) with no benefit. The governing question is always "will this selector appear in more than one test file?", if not, an inline locator is fine and requires no guilt.

Prove it.

Refactor a sprawling multi step spec (login becomes search becomes add to cart, all raw calls) into Page Objects delivered through fixtures, so the spec body reads as pure business intent, zero raw selectors visible anywhere in the test file.

Level 6, Intermediate: Network Interception and Mocking.

Capability: Intercept requests with, fulfill/abort/modify, wait for and assert on responses, record/replay full traffic via HAR, and judge when to mock vs test against a real backend.

Cluster, with overrides, HAR recording/replay via routeFromHAR, mock vs real judgment.

Teaching.

registers a handler in the browser's CDP network layer; before a matching request reaches the network, CDP pauses it and asks your Node process what to do. The handler receives a Route and a Request, and must resolve it with exactly one of: (return a synthetic response, the request never leaves the machine; the shorthand sets and serializes automatically); (kill it with a network error, default ); (forward it, optionally with modified headers/URL/method/body, e.g. injecting an auth header on every API call); or then (make the real call yourself, inspect/mutate the response, then return it, useful for injecting a synthetic item into a real API's response). If a handler branch never calls one of these (e.g. an branch with no else), the unmatched requests hang until timeout, always resolve every branch.

Patterns can be a glob string, a regex, or a predicate function; matching is against the full URL. page.route scopes to one page; context.route scopes to every page in that BrowserContext, typically attached inside a fixture so a whole test group gets consistent mocking without repetition.

returns a Promise resolving to the first matching Response, critically, it must be created before the action that triggers the request, because if you await the click first, the response may have already arrived and you'll wait forever. This ordering pitfall recurs throughout later levels (it resurfaces verbatim in Level 9's flake debugging examples), it's one of the highest value habits to internalize early.

HAR (HTTP Archive) is a JSON capture of full request/response pairs from a real session. Record with, this makes real network calls and writes them to the file; run once, commit the HAR, then drop the flag. Replay with (no update), matching requests are served from the archive with zero real network calls, so the real call happens exactly once and every subsequent run is deterministic and instant. The notFound option controls behavior when a request isn't in the HAR: (loud failure, good for CI, catches a stale HAR immediately) vs (passes through to the real network, good for partially recorded sessions but risks silently hitting a live endpoint you didn't intend to call). An important caveat: Service Workers intercept requests before Playwright's CDP layer sees them, so page.route/HAR replay silently misses anything a Service Worker handles, the fix is on the browser context, especially important with HAR.

The judgment call, mock vs real, is not "always mock": mock at the boundary of what you don't control (third party APIs, flaky staging, rate limited or billing endpoints, non deterministic data like live weather); run your own API for real (or a contract tested fake) where the integration itself is what you're verifying, since mocking everything only proves your UI renders a hardcoded payload correctly and tells you nothing about your actual backend's real shape.

Prove it.

Make one flaky test deterministic: mock a fragile third party endpoint with, replay a captured HAR for the rest of the page's own traffic, and measure the before/after flake rate.

Level 7, Advanced: Auth and Session Reuse.

Capability: Authenticate once in a dedicated setup project, serialize storageState, reuse it across all test projects via project.dependencies. Understand teardown projects, per role storage states, and token expiry handling.

Cluster: storageState (cookies + localStorage + sessionStorage snapshot), setup projects via project.dependencies, teardown projects, per role storage states, token expiry, why setup project beats legacy globalSetup.

Teaching.

storageState is a JSON snapshot, cookies (including HttpOnly/Secure ones JS can't read but the browser still sends), per origin localStorage, and sessionStorage, captured via. When a new BrowserContext is created with in its options, Playwright replays the entire snapshot into that fresh context before any navigation; the server sees a request with valid cookies attached and treats the session as already authenticated. Crucially, this does not mean reusing one context across tests, Level 4's isolation guarantee is fully intact. What changes is only what a fresh context is initialized with; network state, page history, and everything else stays fresh per test.

The project dependency model: a playwright.config.ts project can declare. The runner runs the named dependency first (in full, with retries), and only proceeds to the dependent project if it passed, both show up in the HTML report. This is explicitly the modern replacement for the legacy globalSetup function, which runs in a bare Node process with none of the test runner scaffolding: its failures are opaque, it can't be retried with, it doesn't appear as a named report step, and it can't use test/expect. A setup project is a real Playwright project, its login test is traceable, retryable, and observable exactly like any other test.

A setup test looks like: navigate to, fill credentials from process.env (never hardcoded, inject as CI secrets), click sign in, wait for a reliable post login signal ( is the most reliable, because it waits through all redirect hops), then call. That ordering matters: serializing too early, before the redirect chain and cookie setting complete, silently captures a logged out state, and tests using it will start unexpectedly logged out even though "setup passed."

A declaration on the setup project runs a separate project after all dependents finish, regardless of pass/fail, the right place to revoke tokens or delete seeded test data (finally block semantics).

Multi role suites use separate storage files per role (ADMIN AUTH FILE, USER AUTH FILE) written by independent calls in the same setup project (Playwright can run these in parallel, halving setup time), wired as the storageState default per project, or overridden per describe block with for suites that need multiple roles inside one spec file.

Token expiry handling has three tiers depending on session lifetime: rely on a CI only long lived session server flag (simplest); add a token refresh call via the request fixture in a beforeEach; or, for the rare case where even per suite reuse doesn't cover mid run expiry, authenticate once per worker via a worker scoped fixture rather than per suite or per test, trading some setup cost for guaranteed freshness within a worker's lifetime.

Prove it.

Build a setup project that logs in once and writes storageState; wire the main test projects to declare it as a dependency; prove the suite never performs a browser login per test even under full parallelism (e.g. temporarily assert no test ever navigates to ).

Level 8, Advanced: Parallelism, Sharding, and CI Integration.

Capability: Understand worker processes and file level by default parallelism, fullyParallel, serial mode overrides, tuning worker counts, horizontal sharding with the blob reporter and, retries, and CI artifact hygiene.

Cluster: worker processes, worker count tuning, blob reporter, retries, process.env.CI, browser binary caching (or not), artifact upload.

Teaching.

Two independent scaling axes. Workers (vertical): separate Node.js child processes, each owning its own browser instance, each pulling the next test/file from a shared queue and reporting back, no shared memory between workers, which structurally eliminates a whole class of cross test race conditions. Default behavior is file level parallelism: files run in parallel across workers, but tests within one file run sequentially in a single worker (the safe default, protecting files written assuming sequential execution). (global or per project) treats every individual test as independently schedulable across workers, highest throughput, but requires tests to truly share no file level state. overrides this locally per block; forces sequence and skips later tests on an earlier failure, useful for a deliberately ordered workflow, but a design smell in most suites.

Worker count (workers config / ) defaults to roughly half the logical CPU cores locally. On CI, official guidance leans conservative, some Playwright examples even show for maximum stability/reproducibility, others use as a middle ground. When sharding is in play, per shard worker count matters more than a single global number; the practical rule given is start at 2 workers per shard in CI, measure wall clock and failure rate, then tune, CI only flakiness is frequently over parallelism starving CPU/memory, not a real test bug.

Sharding (horizontal) splits the suite across independent CI jobs: runs only the deterministic bucket assigned to shard 2 of 4 (same file always lands in the same shard for a given total, so retries land consistently). Critical caveat: sharding distributes by file, not by test count, unless fullyParallel is enabled, one 200 test file and three 5 test files split across 4 shards badly imbalances load unless fullyParallel lets the scheduler distribute individual tests.

Each shard writes a blob report, a archive bundling every result, screenshot, and trace for that shard, deterministically named. A separate merge job downloads all shard blobs into one flat directory and runs, producing the standard HTML report as if a single runner had done everything, the merge itself is just fast file stitching, no re running tests.

is the canonical split: real flakes (network hiccups, slow runner timing) get a buffer on CI, while locally you want zero retries so failures surface immediately instead of silently passing on attempt three. Playwright detects and sets process.env.CI automatically. bails a badly broken run early, saving runner minutes.

On caching browser binaries: official guidance is explicitly against it in CI, cache restore time is comparable to a fresh, and Linux OS level dependencies can't be cached through the normal mechanism anyway, so a fresh install is simpler and just as fast.

A full GitHub Actions pattern: a matrix job with (essential, without it, one shard failing cancels all other shards mid run, leaving the merge job with incomplete data) running and uploading its blob report with (uploads on both success and failure, using bare loses exactly the report you need when something breaks) and short (blobs are only needed briefly by the merge job); then a job that downloads all blob artifacts with (without it, nests each artifact in its own subdirectory, which doesn't expect) and uploads the final HTML report with a longer retention.

Prove it.

Stand up a GitHub Actions matrix that shards the suite across multiple machines, each running parallel workers, and merges the blob reports into a single HTML report uploaded as a workflow artifact, verify by downloading the artifact after a run and confirming every shard's tests are represented.

Level 9, Expert: Traces, Debugging, and Flake Elimination.

Capability: Use Trace Viewer to root cause a CI only failure via DOM snapshots, timeline, network, and console; configure capture policies deliberately; use UI mode and the Inspector; follow a systematic flake elimination method that fixes root causes rather than masking them.

Cluster: Trace Viewer (DOM snapshots, action timeline, network waterfall, console, source), trace/screenshot/video capture policies (, on, off, ), UI mode, Playwright Inspector /, systematic flake elimination method, distinguishing test bugs from app bugs.

Teaching.

A trace archive is a self contained, written after a test finishes (pass or fail, if enabled), containing: action entries (every click/fill/goto/expect with start time, duration, locator string, pass/fail); DOM snapshots before/after each action, rendered as interactive frozen pages you can inspect attributes and computed styles on; screenshots per action; a full network log (method, URL, status, timing, headers, bodies); console messages interleaved with Playwright's own internal wait log; and source location linking back to the exact test line. Open it with or via a "Traces" link embedded next to every failed/retried test in the HTML report.

The viewer's four panels: the timeline strip (action blocks sized by duration, with screenshot thumbnails to visually scan for the break point); the actions list (chronological API calls; orange status means the action eventually succeeded but only after auto wait retries, your primary timing flake signal); the DOM snapshot (toggle Before/After, locator highlighted, zero or multiple highlights is immediate evidence of a bad selector); and the Network/Console/Source/Call tabs. The Call tab's auto wait log is the single most diagnostic artifact here: a line like tells you the element was racing the action; zero attempts followed by a failed assertion tells you the issue isn't visibility, it's application state.

Capture policies live under use.trace: (never), (every test, every run, explicitly discouraged as a permanent CI setting because it produces gigabytes of artifacts and slows the runner via I/O), (only if the test ultimately fails after all retries, the right choice if you run with zero retries), (the canonical CI recommendation: if a test passes first try you don't need evidence; if it fails, the first retry captures a trace, guaranteeing evidence for every flake at a fraction of 's storage cost), and. screenshot and video follow the same policy vocabulary; video is heavier but captures animations/transitions DOM snapshots handle poorly, a common compromise is trace always on retry with video reserved for the most unstable tests.

UI Mode  is an Electron app wrapping the same Trace Viewer engine, built for active development: watch mode (auto rerun on save, appending a new trace entry each run for before/after comparison), a filter bar, step forward/backward controls syncing all panels, and a live locator picker, hover an element, get the recommended role based locator, or type a locator and see matches highlighted live before pasting it into a test.

The Inspector, triggered by, forces headed mode, disables all timeouts, and opens automatically with Resume/Step over controls and the same Pick Locator tool, useful for slowing a run to human speed against a highly dynamic DOM. is lighter: it exposes a playwright helper (window.playwright) in DevTools so you can test selectors from the console without pausing execution. Critically, must never leak into CI config, with timeouts disabled, a paused run hangs indefinitely until the CI job itself times out.

The systematic flake elimination loop: configure and real retries in CI beforehand (you cannot debug blind); let CI actually produce the failure rather than burning time trying to reproduce locally first; download and open the trace; find the first red action and read its Call tab auto wait log; classify the root cause into one of five buckets, slow CI rendering (many retries, eventual success becomes use a role locator + adequately timed web first assertion), a race in app state (assertion fires immediately with a wrong value becomes swap a one shot read for a retrying toHaveText), a test isolation leak (passes alone, fails after another test becomes move shared state into properly scoped fixtures), a hard coded wait too short for loaded CI machines (delete it, use waitForResponse/a web first assertion), or an order dependency (a test assumes data a prior test created becomes have each test create its own data via a fixture); fix the root cause, never add a retry or a sleep as the fix; then stress test with locally, and, because local stress runs are strong evidence, not a guarantee, given CI's different CPU/memory contention, watch the next several real CI runs before removing any quarantine tag.

Distinguishing a test bug from an app bug: the trace shows what the browser did, not what the app should have done. If the Network tab shows the underlying request actually succeeded (200/201, correct body) and only the rendering lagged, that's a test timing bug to fix in the test. If the request itself returned a 500, the app is genuinely broken and the test is correctly catching a real regression, never patch the test to paper over that.

Prove it.

Given a test that fails only in CI, download its trace artifact, root cause the flake using the Trace Viewer's DOM snapshots and network timeline, fix the underlying timing/isolation defect at the source, then prove stability by running the fixed test repeatedly with both locally and across several subsequent CI runs.

Level 10, Master: Visual, Accessibility, and Suite Ownership.

Capability: Add visual regression baselines with masking and animation freezing, add accessibility gates, and reason at the architect level about test pyramid placement, speed budgets, flake quarantine, and baseline update process.

Cluster, masking, animation disabling (, stylePath), the CI rendering trap and platform specific baselines, toMatchAriaSnapshot, / AxeBuilder, test pyramid placement, speed budgets, flake quarantine, stable vs coverage strategy, component testing's positioning.

Teaching.

is Playwright's built in visual regression assertion. First run: no baseline exists, so it captures one, writes it to screenshots (or your configured snapshotDir/snapshotPathTemplate), and fails deliberately, forcing you to review and commit the image rather than silently trusting whatever rendered. Subsequent runs pixel compare a fresh capture against the committed baseline using pixelmatch in YIQ color space; threshold (default 0.2, per pixel tolerance) and maxDiffPixels (an absolute cap) control sensitivity, settable per assertion or globally under expect.toHaveScreenshot in config.

Masking  paints a locator's bounding box a solid color before comparison, normalizing dynamic content (timestamps, avatars, live counters) so it can't cause spurious diffs, it doesn't skip the region, it neutralizes it in both images. Animation handling: is the default and freezes CSS animations/transitions before capture, but it does not catch JavaScript driven animation (a carousel, a skeleton loader mid frame), for that you inject a global freeze stylesheet via stylePath, and separately wait for an explicit "content loaded" signal before the shot fires.

The CI rendering trap is the single most common visual test failure mode: anti aliasing, font hinting, and GPU compositing differ across macOS/Linux/Windows, so a baseline captured on a developer's Mac will show hundreds of "different" pixels on Linux CI even though nothing actually changed. The fix is structural, not tolerance tuning: generate and update baselines inside the same Docker/CI environment that runs the tests, never locally, and commit what comes out of that container. If you must support multiple platforms, snapshotPathTemplate can bake / into the file path so each OS/browser combination maintains its own baseline set. toMatchAriaSnapshot is a related but distinct tool that locks down the accessible element tree structure rather than pixels, useful where you care that the right roles/labels exist, not that the rendering is pixel identical.

Accessibility: Playwright ships no built in a11y assertions; the officially recommended integration is, wrapping Deque's engine (the same engine behind Lighthouse and browser extensions) via a chainable AxeBuilder. Usage, then. scopes the scan to WCAG rule sets (wcag2a, wcag2aa, wcag21a, wcag21aa are the common baseline set, verify the current tag list, it expands with axe releases); and let you carve out known/third party violations, but each exclusion should carry a linked ticket and an expiry, it's easy for a "temporary" disabled rule to become permanent while real regressions hide behind it. A related pitfall: running axe against a page that's silently in a broken/error state (a JS crash collapsed half the DOM) can pass trivially because axe only scans what's actually present, always assert a real content element is visible before running the scan, so you know you're auditing a correctly rendered page.

At the architect level: the test pyramid places E2E at the narrow, expensive apex, typically 5, 10% of total test count, covering only flows the business genuinely cannot ship without, while unit/integration tests do the bulk of the verification work cheaply. An E2E suite that takes 45 minutes and flakes 15% of the time is described as worse than no suite at all, because it trains engineers to stop trusting (and eventually stop waiting for) the signal. A speed budget is a hard, stated ceiling (e.g. "critical path ≤10 min, full suite ≤20 min with sharding") that acts as a forcing function: a PR that would breach it forces a real conversation about sharding more or whether the new test belongs at the E2E layer at all, without a stated number, suites drift toward slow by default. Flake quarantine is a defined, time boxed process, not an informal "we'll get to it": a test needing a retry to pass on two consecutive CI days gets auto tagged and moved off the blocking pipeline into its own project, a ticket is filed against the last author, and there's a hard deadline (commonly one sprint) after which an unfixed quarantined test is simply deleted, deletion here is framed as keeping the suite trustworthy, not as failure. The baseline update workflow mirrors flake quarantine's discipline: an intentional UI change fails the visual test, CI uploads the diff artifact, a human reviewer confirms the change is deliberate, and only then does a CI triggered job (never a local machine) regenerate and commit new baselines.

Finally, component testing ( for React/Vue/Svelte/etc.) mounts individual framework components into a real browser in isolation via a mount fixture, reusing the underlying page/context fixtures across tests in a worker for speed. It's explicitly flagged as experimental as of the source material's writing (2025, 2026), worth tracking, positioned between unit and E2E in the pyramid, but its exact framework support and API stability should be checked against current docs before production adoption.

Prove it.

Add masked, animation disabled visual baselines plus an accessibility gate to a critical user flow. Then write a one page suite ownership policy, speed budget, flake quarantine workflow, baseline update procedure, specific enough that a new team member could act on it without asking anyone a follow up question.

Glossary.

Accessibility scan, an automated audit of ARIA roles, labels, and contrast within a test, typically via +; catches things like missing alt text or insufficient contrast that Playwright's own assertions don't cover.

Actionability checks, the pre conditions (attached, visible, stable, enabled, receives events, editable) Playwright verifies before firing any interaction. If unmet within the timeout, the action throws rather than acting on a not ready element.

Auto fixture, a fixture declared, set up for every test in scope without needing to be listed in the test's parameters.

Auto waiting, Playwright's default polling until ready behavior for every locator action and web first assertion; eliminates the need for manual sleeps in the vast majority of tests.

axe core, the open source accessibility rules engine (Deque Systems) that wraps; Playwright itself ships no a11y assertions.

Baseline snapshot, the reference image toHaveScreenshot stores on first run; subsequent runs diff against it pixel by pixel.

blob reporter, a reporter  that serializes an entire shard's results, including attachments, into one binary archive, the input format for.

Browser, a single launched browser process (Chromium/Firefox/WebKit); spawns BrowserContexts; managed via the browser fixture, not instantiated directly in Playwright Test.

BrowserContext, an isolated, incognito like session (own cookies/storage/cache/permissions) within a Browser. Fresh per test by default, the mechanism behind test isolation.

Chaining locators, composing a child Locator via on a parent, narrowing the search into nested DOM scope.

CI matrix, a CI config fanning out runs across browser/OS/shard combinations; reassembles the results.

codegen; records interactions as Playwright code in real time via the Playwright Inspector, favoring robust locators.

Component object, a Page Object variant modeling a reusable widget (modal, nav bar, table) rather than a whole page; composed into Page Objects.

Component testing, the experimental feature that mounts individual framework components in a real browser; check current docs for framework support and stability.

describe block; groups tests for reporting/scoped hooks; shares no state between contained tests.

expect, the assertion entry point; web first (retrying) against Locator/Page, one shot against plain values.

Filtering locators, narrowing a multi match locator without nesting.

Fixture, a named, runner managed dependency injected via a test's parameter list; setup before use, teardown after; scoped test or worker.

Flake / flaky test, a test that passes/fails non deterministically with no code change, usually from timing, external state, or over specific selectors.

fullyParallel, config flag making Playwright parallelize individual tests (not just files) across workers.

getByLabel / getByRole / getByTestId / getByText / getByPlaceholder, the semantic locator strategies, in priority order role label placeholder text alt title testId, each finding elements the way a real user (or screen reader) would identify them.

global setup, one time pre suite logic; the modern approach is a setup project with project.dependencies, superseding the legacy globalSetup function (no report visibility, no retries, no fixtures).

HAR file, an HTTP Archive JSON capture of a session's full request/response traffic; recorded/replayed via routeFromHAR.

headed / headless mode, visible window vs no GUI browser execution; headless is default and correct for CI.

HTML reporter, the built in self contained interactive report, opened with; auto opens only on failure.

Locator, the lazy, auto retrying, re evaluated handle to matching elements; the DOM isn't queried until an action or assertion actually fires.

masking, blacking out a region before screenshot comparison to suppress noise from dynamic content.

merge reports; combines per shard blob archives into one unified report.

page, the primary fixture, a Page (browser tab) isolated inside a fresh BrowserContext per test.

page.route / page.waitForResponse / page.waitForTimeout, network interception entry point; a Promise resolving to the first matching response (must be registered before the triggering action); and the fixed duration sleep that is a code smell in almost every case.

Page Object Model (POM), classes encapsulating a page's locators and user meaningful action methods, so tests call intent revealing methods instead of embedding selectors.

project / project dependencies, a named config block (browser, base URL, options) in projects; sequences one project to complete before another starts (used for setup becomes test ordering).

PWDEBUG, env var launching debug mode: headed, no timeouts, Inspector auto opened; exposes a lighter DevTools console helper instead.

request interception, catching outgoing HTTP before it reaches the network via /, resolved with abort, fulfill, or continue.

retries, automatic re execution of a failed test; a diagnostic buffer for real flake, never a substitute for fixing a deterministic failure.

route fulfillment / routeFromHAR, responding to an intercepted request with synthetic data via; replaying recorded traffic from a HAR file via routeFromHAR.

selector, a raw string (CSS/XPath/ARIA/text) identifying elements; the public API of choice is the semantic locator methods, not hand written selector strings.

setup project, a project whose sole purpose is prerequisite work (auth, seeding) run before dependents via dependencies; the current recommended replacement for globalSetup.

sharding, splitting the suite across CI machines with; each shard writes a blob report, later merged.

speed budget, an informal but enforced ceiling on suite runtime, used to gate parallelism/sharding decisions and test pyramid placement.

storageState, a JSON snapshot of cookies/localStorage/sessionStorage; passed to new BrowserContexts to restore a logged in session without repeating the login UI flow.

strict mode / strict mode violation, Playwright's default: a locator resolving to more than one element during a single element action throws, rather than silently acting on the first match.

teardown project, a project  run after all dependents finish, pass or fail, for cleanup (deleting seeded data, revoking tokens).

test fixture / test isolation, a test scoped fixture (default scope, fresh per test); the property that each test starts from clean, independent state, achieved primarily through per test BrowserContexts.

test pyramid, many cheap unit tests at the base, fewer integration/component tests in the middle, a lean E2E layer at the top; over investing at the E2E layer slows the whole feedback loop.

test quarantine, tagging known flaky tests to exclude them from blocking CI while tracking and time boxing their fix or delete resolution.

test.extend, the API creating an extended test object carrying custom fixtures, used exactly like the built in test in spec files.

timeout, four distinct layers: actionTimeout (per action), navigationTimeout (per navigation), expect.timeout (per assertion), test.timeout (whole test), each independently configurable.

toHaveScreenshot, the visual regression assertion; first run creates a baseline, subsequent runs pixel diff against it with configurable threshold, maxDiffPixels, mask, animations, stylePath.

Trace Viewer, the replay UI ( or trace.playwright.dev) showing action timeline, before/after DOM snapshots, network log, console, and source location for a recorded run.

trace on first retry, the recommended CI policy: record a trace only when a test is retried, guaranteeing evidence for every flake without tracing every passing test.

UI mode; an interactive split pane runner (test list + live Trace Viewer) for watch and debug local development.

visual regression, the class of test catching unintended UI change via screenshot comparison over time; toHaveScreenshot is the primary Playwright mechanism.

waitForResponse / waitForTimeout, see / above.

web first assertion, any assertion that polls and retries until the condition holds or times out, rather than checking the DOM once.

WebSocket mocking, intercepting WebSocket connections via, enabling full offline testing of real time features.

worker process / worker scoped fixture, an independent OS process running a subset of tests, each with its own browser instance; a fixture set up once per worker and shared across all tests that worker runs, torn down only when the worker exits.

XPath selector, a or prefixed selector string; expressive but brittle and verbose; semantic locators are strongly preferred in almost all cases.


Part 5. First Test And The Runner.

Your First Test and the Runner Mental Model.
The runner is the product: Playwright is a full test runner, CLI, reporter, and assertion library, not just a browser automation library you bolt onto a test framework.

Tier: Beginner Lesson handle: Scaffold a fresh Playwright project, record one flow with codegen, then hand edit it into a clean named test that passes headed and headless and opens its HTML report.

Intuition.

Imagine hiring a QA engineer on day one. You could hand them a browser API reference and say "figure it out." They'd eventually click through the right things, but they'd have no way to run tests systematically, no way to report results, and no way to re run only failures.

That's the difference between the raw playwright library and. The library gives you the browser API. The test package gives you the QA engineer's entire workflow: a way to declare what a test is, a way to assert what should be true, a CLI to run everything and collect results, a full HTML dashboard to inspect what happened, and a code recorder so you can capture a real interaction as a starting draft.

The analogy that tends to stick: think of as Jest or Vitest for browsers, but built so deeply into the browser layer that it knows when a button is actually clickable before it tries to click it. That waiting intelligence is the subject of the next lesson, for now, just internalize that you are working with a runner, not a scripting library.

What's actually happening.

The package split.

When you run, the create script installs, not the lower level playwright package. re exports everything you need: the test and expect globals, typed fixtures like page and browser, the CLI runner, and the reporter system. The lower level playwright package is for non test scripts (scraping, automation) where you manage your own browser lifecycle. In a test suite you almost never import from playwright directly.

The scaffold.

Running in an empty directory:
Prompts you for TypeScript vs JavaScript, a tests folder name, whether to add a GitHub Actions workflow, and whether to download browsers.
Writes playwright.config.ts (or ), the single source of truth for which browsers to target, timeouts, base URL, retries, reporters, and more.
Creates an example.spec.ts (or ) inside your chosen tests folder showing test, expect, and a simple page navigation.
Optionally creates.
Downloads Chromium, Firefox, and WebKit browser binaries into a local cache (not node modules), these are Playwright specific builds tuned for automation.

The resulting directory looks like:

The test function and expect.

Every test is declared with test, the name is what appears in the report, the async callback receives injected fixtures (more on those in L04). page is the most common fixture: a fresh browser page scoped to this test.

expect is Playwright's assertion library. It works differently from Node assertion libraries: most matchers against a Locator or a Page object are web first, they retry until the condition becomes true or the timeout expires, rather than checking once and failing immediately. You'll study this in depth in L03. For now just know that toHaveTitle, toBeVisible, toHaveText, and their siblings are retrying, not snapshot.

describe blocks.

groups related tests under a heading that appears in the HTML report:

describe does not share state between tests, each test still gets a fresh browser context. It's purely organizational.

Headed vs headless.
Headless (default): The browser runs without drawing any pixels. Faster, no window required. This is what CI uses.
Headed: The browser window opens so you can watch the test run. Add to the CLI command.

You can also set in playwright.config.ts under to make headed the default for local development, which some teams do.

The CLI.

The flag opens an interactive mode where you can watch tests run, see a live action log, and even time travel through actions. It's excellent during development but is not the same as the recorded HTML report.

The HTML report.

After each run, Playwright writes an HTML report to by default. It opens automatically if any test fails; you can open it manually any time:

The report is a self contained local web app, no server needed. It shows pass/fail/skip per test, duration, the steps that ran inside each test, and (with traces enabled) screenshots and network captures. Filtering by browser, status, and tag makes it practical for large suites. Check the current docs for the exact report format for your version, as the UI evolves across releases.

Codegen.

Codegen records your browser interactions and emits them as Playwright test code:

This opens two windows: a browser window (where you interact with the site) and the Playwright Inspector (which shows the generated code in real time). When you click, type, or navigate, the Inspector appends the corresponding Playwright call. When done, you copy the code from the Inspector into a file.

Codegen is smart about locators: it tries to pick role based, user facing selectors (getByRole, getByLabel, getByText) over fragile CSS selectors. That said, the output is a first draft, not a finished test. It captures what you did mechanically, it does not know what you meant to assert. Your job after recording is to:
Give the test a meaningful name.
Add expect assertions for the things that actually matter.
Remove noise (extra waitForURL calls, redundant clicks, boilerplate the recorder added defensively).
Clean up any CSS selectors the recorder fell back to when no better locator was available.

The workflow (copy this).

Follow these steps exactly, in order, to produce the lesson artifact.

Step 1, Scaffold a new project

In an empty directory (not inside an existing Node project):

Accept the defaults: TypeScript, tests folder, yes to GitHub Actions, yes to install browsers. This takes a couple of minutes while browsers download.

Step 2, Run the bundled example to prove the setup works

You should see output like:

The exact numbers depend on the example tests included in your version. If everything is green, your setup is healthy.

Step 3, Open the HTML report

Browse the report. Click a test to see its steps expanded. Close the browser tab when done.

Step 4, Record a flow with codegen

In the browser window that opens:
Click "Docs" in the top navigation.
Click "Getting Started" (or any docs link).
Stop when you land on a page with a clear.

In the Playwright Inspector, click the copy button to copy the generated code.

Step 5, Create your test file

Create and paste the recorded code. It will look roughly like:

Step 6, Hand edit into a clean test

Transform the raw recording into a meaningful test:

Changes made from the raw recording:
Wrapped in a describe block with a clear subject.
Renamed the test from to something that reads like a sentence.
Replaced waitForURL with the web first toHaveURL assertion.
Added an assertion that the heading is visible, this confirms the page rendered content, not just that the URL changed.
Removed any superfluous steps the recorder added.

Step 7, Run headed to watch it work

Watch the browser open, navigate, and close. Confirm the test passes.

Step 8, Run headless to confirm it passes without a window

No window should appear. Test should still pass.

Step 9, Open the report and inspect your test

Find your test in the report. Expand its steps. Notice each await call appears as a numbered step with timing. This is the foundation for debugging failures later.

Produce the artifact.

After completing the workflow, your should look like this (adapt URLs/locators to match what the live site actually renders when you record, the docs site changes):

Acceptance criteria:
passes (you see the browser).
passes (headless, no window).
opens and shows the test with its two assertion steps visible.

Pitfalls.

Pitfall 1: Importing from playwright instead of.

Symptom: TypeScript errors about missing test or expect, or tests that run but produce no output in the reporter.

Fix: Always import from:

The library package and the test package are separate. The test package re exports everything you need.

Pitfall 2: Treating codegen output as a finished test.

Symptom: A test that "passes" but asserts nothing, it just navigates and returns. A passing test with no assertions is not a test; it's a script.

Fix: Every test needs at least one expect call that verifies something meaningful about the page state. The first thing to add after recording is usually a URL assertion and a content assertion.

Pitfall 3: Using waitForTimeout (hard coded sleep) when things seem flaky.

Symptom: You add after a click because the next assertion sometimes fails. The test becomes slower and still occasionally fails.

Fix: Do not add sleeps. Playwright's web first assertions already retry. If toBeVisible times out, the right response is to investigate why the element isn't appearing, not to sleep longer. This is the central message of L02.

Pitfall 4: Running in a directory with no playwright.config.ts.

Symptom: Playwright cannot find any tests and exits with zero results, or throws a config error.

Fix: Always run from the project root where playwright.config.ts lives, or pass explicitly.

Pitfall 5: Thinking headed mode is required for CI and headless is a nice to have.

Symptom: Confusion about why the CI run "doesn't open a browser."

Fix: Headless is the correct mode for CI, it's faster and requires no display server. Headed mode is a local development convenience. Tests must pass in both modes. If a test only passes headed, there's a real bug hiding behind the UI.

Pitfall 6: Leaving the test name as.

Symptom: The HTML report shows a list of tests all named. When one fails, you can't tell which feature broke.

Fix: Always give tests a sentence style name that describes the user intent, not the implementation. beats or.

Pitfall 7: The HTML report doesn't open automatically after a passing run.

Symptom: You run the tests, they all pass, and no browser window opens. You think the report wasn't generated.

Fix: By default the HTML reporter opens automatically only when there are failures. After a fully green run, open it manually:

The report was generated either way, it's in.

Terms used.

The full Playwright test runner package. Includes test, expect, built in fixtures, the CLI, and the reporter system. Distinct from the lower level playwright package.

The function used to declare a test case. name appears in reports and CLI output. fn is an async function that receives fixtures.

Groups related tests under a heading. Purely organizational, does not share state between the contained tests.

Playwright's assertion function. Against Page and Locator subjects most matchers are web first (retrying). Against plain values they behave like standard one shot assertions.

Fixture (page, browser, context)
Values injected into your test function by the runner. page is a fresh Page object scoped to the test. Fixtures are the subject of L04.

Headed mode
Browser runs with a visible window. Enabled with. Used during development to watch tests run.

Headless mode
Browser runs without rendering any pixels to screen. Default. Correct for CI and generally faster.

playwright.config.ts
The project configuration file. Controls browsers (projects), base URL, timeouts, retries, reporters, and use options that apply globally or per project.

HTML report
A self contained local dashboard generated in after each run. Open with. Shows test results filterable by browser, status, and tag, with per test step expansion.

Codegen
The built in test recorder. Run with. Opens a browser and the Playwright Inspector, which emits Playwright code as you interact with the page.

Playwright Inspector
The GUI panel that appears alongside the browser during codegen. Shows generated code in real time and lets you copy it. Also appears when debugging with.

Web first assertion
An assertion that retries until true (up to a timeout) rather than checking once. Examples: toHaveTitle, toHaveURL, toBeVisible, toHaveText. The subject of L03.

The CLI command that opens the last generated HTML report in your default browser.

Going deeper.

You now have a working Playwright project, a hand written test that runs both headed and headless, and an HTML report you can inspect. The surface you've touched, test, expect, the CLI, and the HTML report, is the skeleton every future lesson builds on.

The single most important question left unanswered: when you, how does Playwright know the link is ready to click? What happens if the link is in the DOM but hidden, or disabled, or behind a loading spinner? That is the subject of L02: Architecture and Auto Waiting, where you build the mental model of actionability conditions and understand why hard coded sleeps are the root cause of almost every flaky Playwright suite.


Part 6. Architecture And Auto Waiting.

Architecture and Auto Waiting.
The engine waits so you don't have to: Every Playwright action holds until the element is genuinely ready, no sleep calls required.

Tier: Beginner Lesson handle: Take a test that uses page.waitForTimeout / sleep hacks and rewrite it to rely entirely on auto waiting actionability checks, then explain in a comment what each action waits for.

Intuition.

Picture a stage crew setting up for a live show. An inexperienced director yells "curtain up!" on a fixed timer, two minutes, whether the set is ready or not. Sometimes it works. Sometimes a stagehand is still bolting down a flat when the curtain rises and the whole thing collapses.

A veteran director instead says: "Curtain up when the set is dressed, the lights are focused, and the actors are in position." The crew signals readiness; the curtain rises exactly when conditions are met, not a second too early, not a second too late.

is the inexperienced director. You pick a number out of thin air, hope the page finishes what it's doing in that window, and pray your CI runner isn't slower than your laptop. Half the time it's too short and the test fails. The other half it's ten times too long and your suite takes forever.

Playwright's auto waiting is the veteran director. Before every action, every click, fill, check, hover, Playwright interrogates the element: Is it attached to the document? Is it visible? Is it done moving? Is it enabled? Will it actually receive my click event? Only when every relevant condition passes does the action fire. Your tests become statements of intent ("click the Submit button") instead of fragile time management exercises.

What's actually happening.

The out of process architecture.

When you run a Playwright test, three distinct processes are alive at once:
Your test process, the Node.js (or Python, Java.NET) process running your test file. This is where your code lives.
The Playwright server, a thin intermediary that manages browser lifecycle. In most configurations this is embedded inside the Playwright library itself, but it is logically separate from your code.
The browser process, a real, bundled Chromium, Firefox, or WebKit binary that Playwright ships alongside the library. It runs as a completely separate OS process.

Your test process never touches the browser directly. Instead, it speaks to the browser over a persistent WebSocket connection using the Chrome DevTools Protocol (CDP) for Chromium, or equivalent vendor protocols for Firefox and WebKit. When you call, your test sends a message over that WebSocket. The browser receives it, processes it, and sends back acknowledgments and events. This channel stays open for the entire test run, it is not one HTTP request per action the way older tools like Selenium WebDriver Classic work.

Why does this matter? Because the browser's event loop and your test's event loop are synchronized through that channel. Playwright can inject JavaScript into the page, listen for DOM mutations, watch animation frames, and receive precise callbacks when elements change state, all without polling on a timer. That is the foundation that makes auto waiting possible.

Bundled browser binaries.

Playwright ships its own builds of Chromium, Firefox, and WebKit. When you run, it downloads these binaries to a local cache. The key consequence: Playwright can instrument these builds more deeply than a tool that talks to whatever browser the user happens to have installed. That deeper instrumentation is part of what allows it to hook into the rendering pipeline for stability detection.

BrowserContext: the isolated incognito session.

The object hierarchy is:

A BrowserContext is Playwright's equivalent of an incognito window taken to an extreme: completely isolated cookies, cache, local storage, session storage, service workers, and permissions. Nothing leaks between two BrowserContexts, even if they share the same underlying Browser process. Creating a new context is fast (milliseconds) because it does not spin up a new process.

This is why Playwright's test runner gives every test its own fresh context by default. Your login cookies from test A cannot contaminate test B. You do not need beforeEach blocks that navigate to a logout page or clear storage. The isolation is structural, not procedural.

Actionability checks: the exact list.

Before any action fires, Playwright evaluates a set of actionability checks against the target element. The specific checks depend on the action:
Verify against current docs: The exact table of which checks apply to which actions lives at playwright.dev/docs/actionability and is updated with each release. The list above reflects the stable set as of mid 2025/2026 but always confirm.

Playwright checks these conditions in a polling loop driven by the browser's own requestAnimationFrame cycle, not by sleeping on the test side and re querying. When a condition is not yet met, Playwright waits for a DOM mutation or animation frame that might change it, then re evaluates. This is fundamentally different from: "sleep 100ms, try again, sleep 100ms, try again."

Playwright's auto wait as a polling loop over the persistent CDP connection, not a client side sleep.

The default timeout for an action to succeed is 30 seconds (configurable globally via playwright.config.ts or per action). If all conditions are not met within that window, Playwright throws a TimeoutError with a detailed message describing which check failed. Check current docs for exact default values, they can change between major versions.

A real TimeoutError names the failing check, not just "it timed out":

Why waitForTimeout is the cardinal sin.

This has three compounding problems:

1. It is wrong on slow machines. 2000 ms is enough on your laptop but your CI runner under load may take 3500 ms to render the same transition. The test is now flaky, it passes locally and fails in CI intermittently.

2. It is wrong on fast machines. The button may be ready in 50 ms. You just made every test run that path take 2000 ms minimum. In a suite of 500 tests, sleeps like this can add minutes to your pipeline.

3. It hides the real problem. If you need a sleep at all, something is either animating (use stability checks), loading over the network (use waitForResponse or web first assertions), or your test is coupled to implementation timing instead of observable user state. The sleep patches over the symptom. The bug (flaky timing assumption) is still there, just suppressed.

The correct posture: trust the action. will not fire until the element is attached, visible, stable, enabled, and receives events. You do not need to warm it up first.

The workflow (copy this).

Use this procedure any time you encounter a test with waitForTimeout, sleep, or time.sleep:
Identify every pause. Search the file for waitForTimeout, setTimeout inside tests, sleep, delay. List them all before touching anything.
For each pause, ask: what is it waiting for? Common answers:
"Waiting for an animation to finish" becomes remove the sleep; click / hover already waits for stability.
"Waiting for a network request to return" becomes replace with or a web first assertion on the result appearing in the DOM.
"Waiting for a redirect" becomes replace with.
"Waiting for a toast/snackbar to appear" becomes replace with.
"I don't know why it's here" becomes delete it, run the test, see if it still fails. If it does, the real cause surfaces.
Delete the sleep. Rewrite with the appropriate auto waiting alternative.
Add an explanatory comment on the action that replaced it. Document which actionability condition the engine is now handling. This is the lesson's core habit, annotating what the engine waits for so the next reader doesn't reintroduce the sleep.
Run the test three times. A single passing run is not enough evidence. Run it three times in a row locally to confirm it is not hiding a race. If it fails on run 2 or 3, the sleep was masking a real synchronization problem you now need to address at the root.
Check the timeout. If you had a 5 second sleep because the action occasionally took 4 seconds, consider whether the default 30 second action timeout is appropriate, or whether you need in playwright.config.ts. The point is: express the timeout as a safety net on the action, not as a pre baked sleep before it.

Produce the artifact.

Below is a before/after pair. The "before" is a realistic test as it often arrives, riddled with timing hacks that accumulated as the team fought flake. The "after" deletes every sleep, replaces each one with auto waiting, and annotates what the engine now guarantees.

Before (the sleep riddled original).

Total artificial delay: 7.9 seconds minimum, per run, regardless of actual page speed. The test is also fragile, run it on a slow CI box and any of those windows might not be long enough.

After (auto waiting, annotated).

Artificial delay eliminated: 0 seconds. The test now takes exactly as long as the application needs, no more, no less.
Note on locators vs. direct selectors: In the "after" example above, raw CSS selectors are used to keep the diff minimal and focused on the sleep removal lesson. Lesson 3 will show you how to replace these with role based locators (getByRole, getByLabel, etc.) which are more resilient to markup changes. The auto waiting behavior described here applies equally regardless of selector strategy.

The skeleton to fill in for your own test.

When you encounter a sleep infected test, use this scaffold:

Fill this out for every sleep you delete. After a few passes, the pattern becomes automatic, you stop adding sleeps because you already know the engine has you covered.

Pitfalls.

Pitfall 1: Replacing waitForTimeout with waitForTimeout.

The mistake:

Why it's still wrong: page.waitForTimeout is Playwright's own fixed duration pause. It is just as arbitrary and fragile as. The Playwright docs themselves describe it as a debugging aid, not a production pattern. If you're using it outside of a debugging session, you have the same problem as before.

The fix: Ask what condition you're waiting for. There is always a specific, observable state change you can wait on instead.

Pitfall 2: Using when an action already waits.

The mistake:

Why it's redundant: page.click already waits for the element to be attached, visible, and stable. The waitForSelector call is not harmful but it is noise, it adds a second round trip, creates a dangling ElementHandle that can go stale, and suggests to the reader that click does not wait (the wrong mental model).

The fix: Delete the waitForSelector. Trust the action.

Exception: waitForSelector is useful when you need to know an element appeared without acting on it, for example, waiting for a loading spinner to disappear. But for the common pattern of "wait then act," the action alone suffices.

Pitfall 3: Ignoring TimeoutError by increasing the timeout.

The mistake:

Why it's wrong: A TimeoutError on a click means one of the actionability checks never passed. The element was never visible, or never stable, or was always covered by something else. Extending the timeout hides that signal, you are now waiting 60 seconds for a condition that will never become true, which means your failure mode is a 60 second hang rather than a 30 second hang. Neither is correct.

The fix: Read the TimeoutError message carefully. Playwright tells you exactly which check failed. Use the Playwright Inspector  or Trace Viewer to watch what actually happened. Fix the root cause: the element is not becoming visible because of a logic bug, a missing API response, or a selector that doesn't match.

Pitfall 4: Thinking page.goto means "the page is interactive".

The mistake:

Why it's tricky: By default page.goto resolves after the load event, which means the HTML is parsed and synchronous resources are fetched. But if your app hydrates client side (React, Vue, etc.), interactive elements may appear in the DOM before their event listeners are wired up. The check catches some of this but not all, a button may be visible and clickable at the DOM level before its JavaScript handler is attached.

The fix: Use if your app has a meaningful idle state, or better, wait for a specific element that only renders after hydration is complete:

Alternatively, architect your app's loading states with a clear signal (a attribute, a specific element appearing) that tests can wait on precisely.

Pitfall 5: Assuming the same BrowserContext across tests.

The mistake:

Why it happens: Newcomers assume tests in the same file share a session, the way Selenium tests might when running against a shared browser instance.

The fix: Understand the isolation model. By default, each Playwright test gets a brand new BrowserContext, fresh cookies, fresh storage, no knowledge of prior tests. This is a feature, not a bug. If you need a logged in state, establish it inside the test (or in a fixture, as Lesson 4 covers, or via saved storageState as Lesson 7 covers). Never rely on state leaking from a previous test.

Terms used.

Out of process: Playwright's browser runs as a separate OS process from your test code. Communication happens over a network protocol (WebSocket + CDP), not shared memory or in process API calls.

Chrome DevTools Protocol (CDP): The wire protocol used to control Chromium based browsers. Playwright uses CDP for Chromium and equivalent protocols for Firefox and WebKit. It enables bidirectional, event driven communication over a persistent WebSocket.

BrowserContext: A fully isolated browser session within a single Browser process. Think of it as an incognito window with its own cookies, local storage, and service workers, completely walled off from other contexts.

Actionability checks: The set of conditions Playwright evaluates before executing an action on an element. The core checks are: attached, visible, stable, enabled, receives events, and (for fill) editable. The exact set varies by action, see the official actionability docs.

Attached: The element is present in the DOM and connected to the document (not detached by a React re render or DOM manipulation).

Visible: The element has a non empty bounding box and is not hidden via, or zero size dimensions.

Stable: The element's bounding box is not changing between consecutive animation frames, it has finished moving, scaling, or transitioning.

Enabled: The element (or its controlling form owner) does not have the disabled attribute or property set.

Receives events: A pointer hit test at the element's center confirms this element, not something covering it, would receive the event.

Editable: The element is an input like control that is not readonly and not disabled.

waitForTimeout: Playwright's fixed duration pause method. Despite being part of Playwright's API, it is an anti pattern in production tests, it introduces the same fragility as a raw sleep. Use it only during debugging sessions, never in committed test code.

TimeoutError: The error thrown when an action's actionability checks do not all pass within the configured timeout window. The message names which specific check failed, making it a diagnostic tool when you read it rather than suppress it.

Polling loop: Playwright's internal mechanism for re evaluating actionability checks. Rather than sleeping on a timer, it listens for DOM mutations and animation frame callbacks and re evaluates conditions in response to actual browser events.

Going deeper.
Official actionability reference: playwright.dev/docs/actionability, bookmark this; the per action tables are the authoritative source.
Browser contexts and isolation: playwright.dev/docs/browser contexts, understand the full isolation model before Lesson 7 (auth and session reuse).
Best practices (official): playwright.dev/docs/best practices, Playwright's own list of patterns to avoid, including the waitForTimeout anti pattern.
Timeouts explained: playwright.dev/docs/test timeouts, three distinct timeout types (action, navigation, test) and how they compose.

Bridge to Lesson 3: You now know when Playwright acts (after actionability passes), but you haven't yet controlled what it acts on. Hard coded CSS selectors like and are brittle, a designer renames a class and your test breaks. Lesson 3 introduces locators: lazy, auto retrying queries that target elements the way a real user would identify them, by role, label, text, or placeholder, making your suite resilient to markup changes without changing your test intent.


Part 7. Locators And Web First Assertions.

Locators and Web First Assertions.
Lazy queries and retrying expectations: Role based locators eliminate more flake than any other single change; web first assertions keep retrying until they are true.

Tier: Novice Lesson handle: Convert a suite of CSS/XPath selectors and non retrying expects into role based locators with web first assertions, and resolve every strict mode violation without resorting to.

Intuition.

Imagine you are a friend who volunteers to pick up a coffee order. You walk into the café and look for "the person in the red coat." You do not photograph the café the moment you arrive and then stare at that photograph, you look at the room as it actually is, right now. If the person stepped outside and came back, you would still find them. If two people walked in wearing red coats, you would stop and ask which one.

A Playwright Locator works exactly like that. It is a description of an element, not a captured reference to one. Every time you perform an action through a locator, click, fill, check its text, Playwright re queries the DOM from scratch using your description. The element does not need to be present when you write the locator; it only needs to be present when the action fires.

Compare that to what most people intuitively reach for: a CSS selector like or an XPath like. Those descriptions are implementation details. When a designer renames a class or adds a wrapper div, the selector breaks, not because the button moved, but because the selector was never talking about "the button the user clicks to submit." It was talking about "the second button inside a div that has exactly this class name." That is a contract with the implementation, not with the interface.

Role based locators, describe elements the same way a screen reader does: by what they are and what they say. They survive most visual redesigns. They also document intent inline: a reader of your test immediately knows which element is meant.

Web first assertions carry the same philosophy one level further. When you write, Playwright does not read the text once and fail if it is wrong. It reads the text, checks, reads again, checks again, for up to the configured assertion timeout (5 seconds by default, check current docs for your version). The page gets time to finish what it is doing. The assertion is a contract with the eventual state, not the instantaneous state.

These two ideas, lazy re querying locators and retrying assertions, are the core of rung 3.

What's actually happening.

The Locator object.

returns a Locator object immediately. Nothing happens to the DOM at that point. The locator holds a recipe: "find all elements whose computed ARIA role is button and whose accessible name contains or equals Submit."

When you subsequently call, or pass the locator to expect, Playwright evaluates that recipe against the live DOM at that moment. The evaluation is repeated on each retry during auto waiting (covered in rung 2) and on each polling cycle during assertion retrying.

This is why locators are called "lazy." They are queries, not results.

Strictness.

Playwright enforces strict mode on all locator actions. If a locator recipe matches more than one element when an action is attempted, Playwright throws a error rather than silently operating on the first match. This is intentional: if your locator is ambiguous, your test was probably testing the wrong thing. Strict mode surfaces that problem immediately.

Strict mode does not prevent you from using locators that match multiple elements when you explicitly work with them as a list, but it does prevent ambiguous single element actions.

The user facing locator ladder.

Playwright's official documentation and built in code generator recommend locators in roughly this priority order, from most to least preferred, maps to ARIA roles and accessible names. Works for buttons, links, headings, checkboxes, comboboxes, textboxes, and everything the accessibility tree exposes. This is the default choice., locates form controls by the text of their associated. Ideal for inputs where role alone does not disambiguate., locates inputs by their placeholder attribute. Useful when no label is present (though label less inputs are an accessibility problem worth fixing)., locates elements by their visible text content. Best for paragraphs, headings, and non interactive elements where role is not relevant., locates images by their alt attribute., locates elements by their title attribute., locates by the value of a attribute (configurable). The deliberate escape hatch.

CSS and XPath selectors are still supported via and, but they are the last resort. Use them only when no user facing locator can reach the element.

getByTestId, the escape hatch.

When an element has no accessible role, no label, no meaningful text, and no alt, a custom icon button, a drag handle, a canvas, getByTestId is the right answer. Add a attribute to that element in the application code and query it by name. The attribute name is configurable via playwright.config.ts (testIdAttribute in use), defaulting to.

This is not a cop out. The Playwright team explicitly positions getByTestId as a deliberate, stable coupling point, a contract between your app and your tests. The key discipline is: use it only when the semantic alternatives genuinely do not apply, and never use it as a shortcut to avoid thinking about semantics.

Filtering and chaining.

Two locators in the same scope can be composed:
Chaining narrows scope. first finds all list items, then within each one finds a Delete button. Because the outer locator returns a collection, each action on the chained locator is scoped to that sub tree.
narrows a locator by an additional condition. returns only the list item(s) that contain the text "Alice." The has option accepts another locator.
narrows a locator by requiring both conditions to match the same element. Useful when you need to combine two independent locators that both point at the same node.
returns a locator that matches either condition. Use this when a page can be in one of two valid states and you want to branch on whichever is present, though heavy use signals unclear test intent.

Web first assertions., and all their siblings are web first assertions. They:
Re evaluate the locator on each polling cycle.
Retry the check until it passes or the assertion timeout expires.
Throw a meaningful error on timeout that includes what was expected, what was actually found, and a snapshot of the element.

The default assertion timeout is 5 seconds (check current docs for the exact default in your version and how to set expect.timeout in playwright.config.ts).

Negated forms  also retry, they keep polling until the element is not visible, or time out.

Non retrying expectations, things like where value is a plain JavaScript value you already extracted, check once and fail immediately if wrong. They have their place (asserting the result of or ), but using them on dynamic content is a common source of flake. The rule of thumb: if the left side is a Locator, use a web first assertion. If the left side is a resolved value, a plain Jest style assertion is fine.

Key web first assertions to know:

The workflow (copy this).

Work through this in order every time you write or convert a locator.

Step 1, Name what you are trying to find in user terms.
Ask: what would a person with a screen reader call this element? "The Submit button." "The Email address field." "The list of search results." "The image of a golden retriever." If you can answer this, a semantic locator exists.

Step 2, Pick the highest locator on the ladder.

Step 3, Check for strict mode violations.
Run the test. If you see "strict mode violation: locator resolved to N elements," do not reach for. Instead:
Add or to your getByRole call.
Chain from a more specific parent.
Use to narrow the match.
Only after all else fails, use, and document why.

Step 4, Pair every locator with a web first assertion before acting.
If you click a button and then want to confirm a result, do not extract a value and assert it. Point expect at a locator:

Step 5, Delete hard coded waits.
If you see anywhere near a web first assertion, delete it. The assertion is already waiting. The sleep is noise that makes the suite slower without making it more reliable.

Step 6, Verify the negative case retries correctly.
For elements that disappear (spinners, toasts, overlays), use not forms:

This will keep retrying until the spinner is gone, not just check once.

Produce the artifact.

Below is a before/after conversion exercise. Study the "before" block, it is a realistic but flaky test written the way many people first write Playwright tests. Rewrite it using the workflow above. The "after" block follows.

Before (fragile).

After (robust).

A filtering example.

Suppose you have a table of orders and want to assert the status of a specific one:

No index math. No fragile nth child. If the table reorders, the test still finds Alice's row.

A getByTestId example.

An icon only "close drawer" button has no visible text and no accessible name (a bug worth filing, but you still need a test):

Leave a comment in the test explaining why getByTestId was necessary. It is a sign that the accessibility contract needs attention.

Pitfalls.

Pitfall 1: Resolving strict mode violations with.

Mistake:

Why it hurts: silently picks whichever Delete button appears first in the DOM. If the layout changes, you test a different element with no warning.

Fix: Narrow the locator instead.

If you genuinely mean "the first one in the list by design," add a comment saying so and consider whether is clearer than for communicating intent.

Pitfall 2: Using instead of toHaveText.

Mistake:

Why it hurts: textContent resolves the text at a single point in time. If the status updates asynchronously, this assertion runs before the update arrives and fails, or worse, passes on a stale value.

Fix:

The web first form retries until the text matches.

Pitfall 3: Chaining locators when you meant to filter.

Mistake:

Why it hurts: Chaining queries nested DOM trees. If your intent is "find the list item that has certain content," use not a second.

Fix:

Pitfall 4: Asserting toHaveText with the full trimmed string when only a substring is needed.

Mistake:

Fix options:
Pass a RegExp, matches substring, case insensitive.
Pass option for substring matching.
Use if you want the element to contain the text among other content.

Pitfall 5: Forgetting that not assertions also retry.

Many people write:

The not web first assertion makes this obsolete:

This keeps checking until the spinner disappears, or reports a clean timeout message if it never does. No sleep. No magic number.

Pitfall 6: Using CSS attribute selectors when getByTestId exists.

Mistake:

Fix:

getByTestId is the idiomatic form. It uses the configured attribute name automatically, so if your team ever changes from to, a single config change updates all tests rather than a global find and replace.

Pitfall 7: Adjusting assertion timeout with waitForTimeout instead of the timeout option.

Mistake:

Fix: Pass the timeout directly to the assertion:

Or set it globally in playwright.config.ts:

The sleep approach makes all subsequent assertions slower; the option makes only this assertion more patient.

Terms used.

Locator
An object that holds a description (recipe) for finding one or more elements. The DOM is not queried until an action or assertion is performed. Every use re evaluates the recipe against the current DOM.

Strict mode
Playwright's default behavior of throwing a error when a locator action targets an element but the recipe matches more than one node. Prevents silent wrong element bugs.

Strict mode violation
The error thrown when a locator resolves to more than one element during an action that expects exactly one. Resolved by narrowing the locator, not by appending.

Locates elements by their computed ARIA role and optionally their accessible name. The highest priority user facing locator.

Locates form controls by the text content of their associated element. Works with for/id linking and with label elements that wrap the input.

Locates inputs by their placeholder attribute value.

Locates elements by their visible text content. Accepts a string (exact or substring) or a RegExp.

Locates image elements (and others with an alt attribute) by their alt text.

Locates elements by their title attribute.

Locates elements by their attribute (or whichever attribute is configured in testIdAttribute). The deliberate escape hatch for elements with no accessible semantics.

Narrows an existing locator by hasText (string or regex) or has (another locator). Returns a new locator that matches only elements satisfying both the original recipe and the filter condition.

Returns a new locator that matches elements satisfying both the original recipe and other. Both locators must match the same element.

Returns a new locator that matches elements satisfying either the original recipe or other. Useful for pages with multiple valid states.

Web first assertion
An assertion that polls the locator and retries the check until the condition is satisfied or the assertion timeout expires. Contrasted with a plain one shot assertion on an already resolved value.

Assertion timeout
The maximum time a web first assertion will keep retrying before throwing. Defaults to 5 seconds (verify in current docs). Configurable globally via expect.timeout in playwright.config.ts or per assertion via.

Web first assertion that passes when the locator's element contains text matching expected (string or RegExp). Retries until match or timeout.

toBeVisible
Web first assertion that passes when the locator's element is attached to the DOM and visible (not hidden by CSS). Retries until visible or timeout.

Web first assertion that passes when a form control's current value matches value. Use instead of extracting inputValue and asserting once.

Web first assertion that passes when the element's text content contains text as a substring (looser than toHaveText).

Going deeper.

You now have locators and assertions as your primary tool. Two natural next problems appear as a suite grows:
Setup repetition. Every test navigates to the same page, logs in, maybe seeds data. That logic belongs somewhere reusable. In rung 4 (Fixtures and Test Isolation) you will move shared setup out of beforeEach hooks and into typed, dependency resolved fixtures, the composable, observable way to express what each test needs.
Object sprawl. As more tests share the same locators, you find yourself copying in five files. In rung 5 (Page Object Model) you will learn to encapsulate locators and user meaningful actions behind thin, intent focused objects, wired in through those same fixtures.

The bridge to rung 4 is the question: once you have solid locators and assertions, how do you share the state those tests depend on, a logged in session, a seeded database, an authenticated API token, without duplicating beforeEach blocks or hiding side effects in helpers no one notices?

Sources consulted: Locators Playwright LocatorAssertions Playwright Assertions Playwright Best Practices Playwright Other locators Playwright


Part 8. Fixtures And Test Isolation.

Fixtures and Test Isolation.
Composable, observable setup: Move shared setup out of hooks and into typed, dependency resolved fixtures with explicit lifetimes, every test gets a fresh isolated context automatically.

Tier: Novice Lesson handle: Replace a beforeEach blob and shared globals with typed custom fixtures (a logged in page and a seeded entity), proving each test still runs in full isolation.

Intuition.

Picture a restaurant kitchen. In a badly run kitchen, each cook grabs whatever tools are lying on the counter, some clean, some dirty from the last order. If one cook leaves a pan coated in last night's sauce, the next dish comes out wrong, and nobody knows why.

A well run kitchen has a prep station: everything is set up fresh per order, in a defined sequence, and cleaned up afterward. The chef calls for "a medium saucepan, deglazed" and it appears, clean, right size, ready to go. The chef does not care how it was washed.

Playwright fixtures are that prep station. Each test declares what it needs; the runner provisions it fresh, in the right order, and tears it down afterward. Tests do not share state. Nobody finds a dirty pan.

The alternative, beforeEach hooks and shared variables, is the messy kitchen. State leaks, test order matters, and failures in one test corrupt the next. Fixtures eliminate this entire class of problem at the architectural level.

What's actually happening.

The built in fixture layer.

When you write a Playwright test, you have already been using fixtures without calling them by that name. The function arguments page, context, browser, and request are fixtures injected by the runner:

These four are the core built ins:

The key insight is that browser is worker scoped (expensive to launch, so shared), while context and page are test scoped (cheap to create, so fresh for every test). This is why tests are isolated by default: every test gets its own BrowserContext, which is Chromium/Firefox/WebKit's native isolation unit, separate cookies, separate storage, separate network state.

How works.

Custom fixtures are defined with. You pass an object where each key is a fixture name and each value is an async function that:
Does setup work before
Calls to hand the fixture to the test
Does teardown work after returns

The runner resolves the dependency graph automatically. If fixture B depends on fixture A, the runner provisions A first and tears it down last, no manual ordering required.

Fixture scopes.

Every fixture has a scope: either (the default) or.
test scope: Set up before each test that uses it, torn down after that test. Full isolation; no sharing.
worker scope: Set up once when the worker starts, torn down when the worker exits. Shared across all tests in that worker process. Use for expensive one time work: launching a database, seeding reference data, authenticating once.

You declare scope with a tuple:

Notice the generic split. Worker scoped fixtures go in the second type argument. This is enforced at the type level, TypeScript will complain if you put a worker scoped fixture value in the test scoped slot.

Automatic fixtures.

A fixture can opt in to being provisioned for every test automatically, even if the test doesn't list it in its argument list:

With, every test using this test object gets auditLog set up, silently. Useful for things like resetting a database to a clean snapshot, clearing caches, or capturing console errors, infrastructure every test needs but that clutters the argument list.

Dependency resolution and ordering.

The runner resolves the fixture dependency graph before any test runs. If your loggedInPage fixture depends on page and authToken, the runner:
Provisions authToken (and whatever authToken depends on)
Provisions page (via context via browser)
Provisions loggedInPage using both
Runs the test
Tears down in reverse order: loggedInPage becomes page becomes context becomes authToken

You never write teardown ordering logic. The graph does it.

Provisioning runs in dependency order; teardown unwinds in the reverse order automatically.

Why this beats beforeEach.

beforeEach hooks have three structural problems:
Shared mutable variables: Setup results are stored in let variables at describe block scope. Any test can mutate them. Order dependency creeps in.
All or nothing: You can't compose two beforeEach blocks from different files without nesting or inheritance.
Opacity: To understand what a test needs, you have to read the entire beforeEach chain above it. With fixtures, the test signature IS the dependency list.

Fixtures solve all three: values are passed as function arguments (no shared state), they compose by name (just add to the argument list), and the signature is self documenting.

The workflow (copy this).

Follow these steps to migrate a real beforeEach blob into fixtures.

1. Identify what your beforeEach is producing

Look at your existing hook. It probably does two or three things: launch a page, authenticate, seed some data. Each of those becomes a fixture.

2. Create a fixtures.ts file

Keep fixtures in a dedicated file so they can be imported by any spec.

3. Import from your fixtures file, not from

4. Verify isolation

Run the tests with. Each test should show a fresh context being created. To be certain, add a console log inside the fixture and confirm it fires per test (for test scoped) or once per worker (for worker scoped).

5. Delete the old beforeEach block

Once your fixture handles the same work, remove the hook. If a test was relying on the hook's side effects in ways fixtures don't cover, that's a signal the test had hidden dependencies, surface and fix them.

Produce the artifact.

Here is a self contained example you can drop into a real project. It models a Todo app with an API, an auth system, and a database. The before state (what you're replacing) is shown first, then the after state (fixtures).

Before: the beforeEach anti pattern.

Problems: page and todoId are shared mutable state. The afterEach runs only if beforeEach succeeded. If one test throws before todoId is set, cleanup skips. Test order matters.

After: the fixtures pattern.

Each test is fully self describing. The teardown for seededTodo runs even if the test body throws, the pattern guarantees it.

Adding a worker scoped fixture to speed things up.

If login is expensive (real OAuth round trip, MFA, etc.), do it once per worker:

Now login happens once per worker. Each test still gets a fresh page and context (fully isolated), but they skip the login flow. The isolation guarantee holds because context is test scoped, the worker shared token is just a string, not a live browser session.

Pitfalls.

Pitfall 1: Putting teardown logic after use but forgetting await.

The delete fires but isn't awaited. The runner moves on. Your database accumulates stale rows. The fix is always await your teardown.

Pitfall 2: Sharing mutable state through worker scoped fixtures.

Worker scoped fixtures are shared, so if one test mutates the shared value, later tests see the mutation. Use worker scope only for immutable values (tokens, connection objects that are themselves stateless) or values that have their own thread safe isolation.

If you need mutable state per test, keep it test scoped. Worker scope is for setup cost reduction, not data sharing.

Pitfall 3: Importing from instead of your fixtures file.

Your specs must import test from your fixtures file, not directly from. If you import from the wrong place, your custom fixtures don't exist and TypeScript will tell you, but only if you've typed them properly.

Pitfall 4: Trying to use a test scoped fixture in a worker scoped one.

The runner enforces this: a worker scoped fixture cannot depend on a test scoped fixture, because the worker fixture outlives any individual test. TypeScript will catch this at the type level if you've split your type arguments correctly. At runtime you'll get a clear error.

Pitfall 5: Storing fixture output in a let variable at module scope.

This is how beforeEach anti patterns sneak back in:

Never do this. If another test needs the page, give it the authenticatedPage fixture directly.

Pitfall 6: Forgetting that teardown runs even on test failure.

This is actually a feature, not a pitfall, but newcomers are sometimes surprised. The code after runs regardless of whether the test passed or failed. This is what makes fixture teardown reliable for cleanup. Design your teardown to be idempotent: if the entity was already deleted by the test, the DELETE call should handle a 404 gracefully.

Pitfall 7: Not exporting expect from your fixtures file.

After creating fixtures.ts, developers sometimes forget to re export expect. Then specs have two imports, one from your file for test, one from Playwright for expect, which works but is messy and will confuse future readers.

Terms used.

Fixture, A named, typed value (or side effect) provisioned by the test runner before a test and cleaned up afterward. Declared as arguments to the test function., The Playwright API for creating a new test object that includes your custom fixtures alongside the built in ones. Returns an extended test function you import instead of the default one.

use callback, The async function your fixture calls to hand its value to the test. Code before is setup; code after is teardown. Teardown is guaranteed to run.

Test scope, The default fixture lifetime. The fixture is set up fresh for each test that uses it and torn down immediately after that test finishes.

Worker scope, A fixture lifetime where the fixture is set up once when a worker process starts and torn down when it exits. Shared across all tests running in that worker. Declared with.

BrowserContext, Playwright's isolation unit for a browser session. Each test scoped context fixture creates a fresh one, separate cookies, storage, and network state from every other test.

Automatic fixture, A fixture that is provisioned for every test even if the test doesn't declare it, configured with. Useful for infrastructure that all tests need silently.

Dependency graph, The network of fixtures and their dependencies. The runner computes this graph and handles provisioning and teardown ordering automatically, no manual beforeEach nesting required.

Worker, A separate process that Playwright spawns to run tests in parallel. Multiple workers run concurrently; each worker runs its tests sequentially. Worker scoped fixtures are shared within a worker but not across workers.

Going deeper.

With fixtures as your foundation, the next natural question is how to structure the growing collection of page interactions that your tests express. Right now your fixtures hand tests a raw page object; tests then do all the locating and clicking inline. As a suite grows, that duplication becomes expensive.

The next rung, Page Object Model and Suite Structure, shows how to wrap locators and user meaningful actions into thin objects, wire those objects through fixtures so specs read like plain English, and identify exactly where the abstraction helps versus where it calculates the wrong level of detail. You'll take the authenticatedPage fixture you just built and slot a Page Object around it, keeping the test body as a sequence of readable actions instead of a sequence of selectors.


Part 9. Page Object Model And Structure.

Page Object Model and Suite Structure.
Specs read like stories: encapsulate locators and actions in Page Objects, wire them through fixtures, and your test files describe intent, not mechanics.

Tier: Intermediate Lesson handle: Refactor a sprawling multi step spec into Page Objects delivered through fixtures, so the test reads as business intent with zero raw selectors in the spec file.

Intuition.

Picture a travel agency. A junior agent could handle every customer interaction by reading from a thick manual, find the right form, locate the correct field by row and column number, type the passenger name. It works, but it is slow, brittle, and every agent needs to know the manual's layout.

A senior agency instead has specialists: one person handles flight bookings, another hotels, another itineraries. Each specialist knows their domain cold. They expose a simple interface to customers: "book me a flight from Boston to Tokyo." The customer does not need to know which form field is column 4, row 7.

The Page Object Model is the specialist layer for your tests. Each page (or significant sub component) of your application gets a class. The class knows where things live and how to perform meaningful actions on that page. Your spec file is the customer: it calls high level methods like and, never raw selectors.

Add Playwright fixtures as the reception desk: they instantiate the right specialists and hand them to each test automatically, so every spec arrives pre equipped and ready to work without any boilerplate setup.

The payoff is that when the UI changes, and it will, you update one class, not fifty test files.

What's actually happening.

Page Object classes.

A Page Object is an ordinary TypeScript class. Its constructor receives a Playwright Page instance and assigns Locators to readonly properties. Because Playwright locators are lazy (re resolved on every use, as you learned in L03), storing them as properties is safe; they do not capture a stale DOM handle.

Key points:
Role based locators inside the class. The spec never sees a CSS selector or string.
Methods express user intent. signInAs is what a human does, not a sequence of low level actions.
goto is optional but helpful. Centralising the URL means a route rename is a one line fix.

Wiring Page Objects through fixtures.

Playwright's method (from L04) is the mechanism that delivers pre built Page Objects to every test that needs them. You define a fixture that constructs the POM class from the built in page fixture, then yield it, exactly as you would yield any other resource.

Because both fixtures depend on the built in page fixture, Playwright's dependency resolver ensures each test gets its own isolated browser context with a fresh page. The POM objects are just lightweight wrappers, creating them costs essentially nothing.

Your spec file now imports from fixtures.ts instead of:

Zero raw selectors. The spec reads like a specification, not a script.

Component objects for reusable widgets.

Not every abstraction maps cleanly to a whole page. Navigation bars, modals, data tables, and notification toasts appear on multiple pages. These deserve component objects, classes that also accept Page (or a Locator scope) but represent a bounded widget rather than a whole route.

A page that has a nav bar can compose it:

The spec can then call, still no raw selectors, and the NavBar class is reusable anywhere the nav bar appears.

Assertions: in the spec, not the POM.

A common early mistake is putting expect calls inside Page Object methods:

This buries the assertion inside the action. Two tests might both call signInAs but expect different outcomes, one expects success, one expects an error. If the assertion is inside the method, the second test has no way to opt out.

Rule of thumb: Page Object methods perform actions. Assertions live in the spec, against locators or properties exposed by the Page Object. The spec decides what to verify and when.

The one accepted exception: guard assertions inside navigation methods that confirm you actually landed on the page before the method returns (e.g., ). These prevent confusing downstream failures. Keep them narrow and document the intent with a comment.

The workflow (copy this).

Follow these steps when your spec file starts showing multiple repeated selectors, or when a single test file is doing setup, navigation, interaction, and assertion all in raw calls.

1. Identify the pages and widgets involved.
List each distinct UI surface the failing/growing spec touches. Each surface becomes either a Page Object or a Component Object.

2. Create a directory and one file per surface.

3. Write each Page Object class.
Constructor accepts.
Assign every locator as a readonly property using role based locators.
Write one method per meaningful user action (not one per click).

4. Create or update fixtures.ts.
Import from.
Define a MyFixtures type listing all your POM fixtures.
Call where each fixture instantiates its class from and calls.
Re export expect so spec files only ever import from fixtures.ts.

5. Update spec files to import from fixtures.ts.
Replace every with the path to your fixtures file.

6. Replace raw locator calls in specs with POM method calls.
Each or in the spec becomes a call to the appropriate POM method. Remove selectors from the spec file entirely.

7. Verify.
Run, all tests should pass without behavior change. Diff the spec files: if any raw call remains, move it to the POM.

Produce the artifact.

Below is a self contained worked example. Imagine a small e commerce site with a login flow and a product search. Start with a sprawling spec, then refactor it step by step.

Before: the sprawling spec.

Every detail of the UI is baked into the test. If the "Sign in" button label changes to "Log in", this test breaks and you must hunt it down.

After: Page Objects + fixtures.

fixtures.ts

(after refactor)

The spec now reads as a story. Every line is about what the user does, not how the browser is driven.

Pitfalls.

Pitfall 1: One giant god object Page.

Symptom: A single PageObject.ts with 40 locators and 25 methods covering the entire application.

Problem: When any part of the app changes, the blast radius is the entire file. Finding what you need takes longer than reading the raw spec would have.

Fix: One class per meaningful page or widget. If a class exceeds 150 lines, consider whether it is modelling two distinct surfaces. Split aggressively.

Pitfall 2: Assertions inside POM action methods.

Symptom: signInAs calls before returning.

Problem: A test that expects login to fail now cannot use signInAs without the assertion firing (and likely failing). The POM is now coupled to one expected outcome.

Fix: Return from the action method without asserting. Let the spec file own all expect calls. If you need a navigation guard, make it a separate method like waitForRedirect and call it explicitly from specs that need it.

Pitfall 3: Leaky raw selectors in specs.

Symptom: The spec calls directly, accessing the locator property rather than calling a method.

Problem: You have exposed the locator (a selector detail) to the spec. The spec now knows where the email input lives, which defeats the purpose of the POM.

Fix: Keep locator properties private or protected if you do not need them in assertions. Expose a method instead. For locators you do need to assert against in specs (e.g., errorMessage), keep them public but clearly named as state indicators, not action handles.

Pitfall 4: POM for everything, including one off tests.

Symptom: You create a PasswordResetPage class for a single test that will never be repeated.

Problem: Abstraction has a cost: extra files to maintain, extra indirection to trace through. If the abstraction is used once, the cost exceeds the benefit.

Fix: Apply POM to pages that multiple tests exercise, or that have complex enough selector logic to justify hiding. One off, exploratory, or ephemeral tests can use inline locators without guilt. The question is always: "Will this selector appear in more than one test file?"

Pitfall 5: Importing from instead of your fixtures file.

Symptom: A spec file imports test from directly and then wonders why the POM fixture is undefined.

Problem: Custom fixtures only exist on the extended test object. The base object from knows nothing about them.

Fix: Every spec in the suite imports from your fixtures.ts. Make this a lint rule ( in ESLint) so it is caught automatically. The re export of expect from fixtures.ts is specifically to make the single import pattern frictionless.

Pitfall 6: Instantiating Page Objects inside beforeEach hooks.

Symptom:

Problem: This replicates what fixtures already do, but less cleanly. The object leaks across test boundaries via a closure variable, and there is no type safe dependency resolution. If setup throws, the error message is worse.

Fix: Delete the beforeEach block. Define the POM as a fixture in fixtures.ts. The fixture mechanism handles scoping, ordering, and teardown correctly.

Pitfall 7: Deeply nested component hierarchies.

Symptom:

Problem: The POM has mapped every DOM nesting level into a class hierarchy. Any restructuring of the DOM requires updating multiple layers.

Fix: Component objects should reflect user meaningful structure, not DOM structure. A nav bar is one component; its internal button hierarchy is not another. Keep nesting to at most two levels: page becomes widget.

Terms used.

Page Object (PO)
A class that encapsulates locators and user meaningful action methods for a single page or route of the application. Tests interact with the PO instead of with raw Playwright APIs.

Component Object
A Page Object variant that models a reusable UI widget (modal, nav bar, data table) rather than a whole route. Can be composed into Page Objects.

The Playwright API for defining custom fixtures. Takes a fixture map where each key is a fixture name and each value is an async function receiving declared dependencies and a use callback. Returns an extended test object that specs import.

Fixture dependency resolution
The mechanism by which Playwright inspects which fixtures a test declares, builds the dependency graph, and instantiates each fixture exactly once per the correct scope (test or worker), in the right order.

God object
An anti pattern where a single class accumulates responsibilities that belong to many classes. In POM context: one class that models an entire multi page application.

Leaky abstraction
An abstraction that forces callers to know about the implementation it was supposed to hide. In POM context: a spec that accesses raw locator properties instead of calling intent revealing methods.

Guard assertion
A narrow expect call placed inside a POM navigation method to verify the page reached its expected state before the method returns. Acceptable when it prevents confusing cascade failures; should be documented and kept minimal.

import aliasing / re export
The pattern of re exporting expect from your custom fixtures.ts so specs import everything from one file, preventing accidental use of the base test object.

Going deeper.
Official Playwright POM docs: the canonical examples stay current with the API; check them after any major version upgrade.
Extending fixtures further: fixtures can themselves depend on other fixtures, try building a loggedInPage fixture that calls inside it, so tests that need an authenticated session get it automatically without any in spec setup.
Combining POM with storage state (L07): once you serialise auth state into a file (the next major rung), your login heavy fixtures become instant, no browser round trip required.

Bridge to L06: Your Page Objects now give you a clean boundary between specs and the browser. The next lesson extends that boundary further: rather than letting every action hit the real network, you will intercept HTTP traffic at the route level, stubbing, modifying, and replaying responses so your tests stay deterministic even when the backend is slow, unreliable, or not yet built.


Part 10. Network Interception And Mocking.

Network Interception and Mocking.
Own the wire: intercept, stub, modify, and replay HTTP traffic to make every test deterministic regardless of backend state.

Tier: Intermediate Lesson handle: Make one flaky test deterministic by intercepting its backend calls, mock a fragile third party endpoint with route fulfillment and replay a captured HAR for the rest of the page.

Intuition.

Imagine you are a toll booth operator on the only road into a city. Every car (request) must pass through your booth before it reaches its destination. You can wave a car through untouched, hand the driver a fake map (a mocked response), throw a spike strip in front of certain vehicles (abort), or quietly swap out a passenger before letting it continue (modify).

Playwright's routing system is exactly that toll booth. Before any HTTP request leaves the browser, Playwright gives your test code a chance to intercept it and decide its fate: let it through, fulfill it from a hand crafted response, modify its headers, or kill it outright.

This matters because real backends are not reliable test infrastructure. A third party weather API goes down. A payment processor sandbox returns 500 at 2 AM. A slow analytics endpoint adds 1.5 seconds to every page load. None of these failures are the thing your test is actually checking, yet they all cause your test to go red. Network interception lets you eliminate that entire class of flake by making your test own every response that matters.

The complementary capability is HAR replay. You record one real session against the live backend, save it as an archive file, and then play that archive back in every future test run. The real network call happens once; all subsequent runs are deterministic and instant.

What's actually happening.

The routing pipeline.

When you call, Playwright registers a handler in the browser's network layer, specifically in the Chromium DevTools Protocol (CDP) network domain or its Firefox/WebKit equivalents. Before any matching request is dispatched to the network, the CDP pauses it and asks your Node process what to do.

Your handler receives a Route object and a Request object. You then call exactly one of four methods on the Route to resolve it:

If your handler does not call any of these, Playwright will eventually time out waiting for the request to settle, so you must always resolve the route.

Pattern matching.

The first argument to page.route can be:
A string glob, Playwright's simplified glob syntax supports (match anything within a path segment) and (match across segments). Example.
A regular expression.
A predicate function.

Patterns are tested against the full URL. The first registered handler that matches is invoked. You can register multiple handlers; if a handler calls or, subsequent handlers can still fire.

Scope: page vs. context.

page.route intercepts requests from that one page only. context.route intercepts requests from every page in that browser context. For fixtures (covered in L04), you typically attach interception to the context inside your fixture so every test in the group gets consistent behavior without repetition.

page.waitForResponse and.

Sometimes you need to assert on what the browser actually received, not just what you sent. returns a Promise that resolves with the first matching Response object. Because it is a Promise, you start it before the action that triggers the request, then await both:

Note the order: Promise created first, action second, await third. If you await the action first, the response might arrive before you start listening and you will wait forever.

HAR files and routeFromHAR.

An HTTP Archive (HAR) is a JSON file that captures the full request/response pairs from a browser session. A single entry in the file looks like this:

Playwright can both record a HAR and replay it:

Recording:

Setting tells Playwright to actually make real network requests and save them into the HAR file rather than replay from it. Run this once, commit the HAR, then remove the flag.

Replaying:

You can also call context.routeFromHAR to apply the replay to all pages in the context.

Important caveat: Playwright does not intercept requests handled by a Service Worker when HAR replay is active. The recommendation is to disable Service Workers in your browser context when using HAR or route based interception:

The workflow (copy this).

Goal: take one test that is flaky because it depends on a fragile third party endpoint, and make it deterministic using route fulfillment and HAR replay.
Identify the fragile network calls. Open your app in a real browser and open DevTools becomes Network. Filter by XHR/Fetch. Note the exact URLs that your page calls, especially any third party domains you do not control.
Separate calls into two buckets:
Must mock directly, third party endpoints you cannot record reliably (rate limited, require production keys, return non deterministic data like current weather or live stock prices).
Safe to record once, your own API or a stable test backend you can hit during the recording session.
Write a route handler for the "must mock" bucket. Add it before your page navigation:
Record a HAR for the "safe to record" bucket. Create a recording script or a special test:

Run this test once with real network access. Commit dashboard.har to version control. Remove or skip the recording test.
Wire both into your real test:
Verify no real network calls escape. Run with and inspect the console for unhandled requests. Or register a catch all at the end of your setup that fails loudly:
Assert on responses when needed. If your test needs to verify what the browser received (not just the UI outcome), use waitForResponse:

Produce the artifact.

Below is a complete, runnable test file demonstrating all four route handling modes. Copy this into in a project scaffolded with.

Supporting fixture skeleton, put this in to attach mock routes to every test in a suite without repetition:

Pitfalls.

Registering the handler after the navigation.

Always call page.route (and page.routeFromHAR) before the action that triggers the request, typically before page.goto.

Awaiting waitForResponse after the triggering action.

Always create the Promise first, then perform the action:

Forgetting to resolve the route.

Every route handler must call fulfill, abort, continue, or fetch+fulfill. If you build a conditional handler and only call one of those in some branches, the hanging branch will cause the test to time out:

Service Workers silently stealing requests.

If your app uses a Service Worker for caching (common in PWAs), the Service Worker intercepts requests before they reach Playwright's CDP layer. Your page.route handlers will never see those requests.

Fix: set on the browser context. This is especially important when using HAR replay.

Stale HAR files causing mysterious 404s.

A HAR captures the exact URLs, query strings, and request bodies that were made during recording. If your API evolves, new required query parameters, versioned endpoints, changed payloads, the HAR will silently not match, and depending on your notFound setting either the request falls through to the network (potentially calling a real endpoint you didn't want) or it aborts and the page renders broken content.

Strategies:
Set during CI to get a loud failure when the HAR is stale rather than a silent pass.
Re record the HAR whenever you intentionally change API contracts.
Use URL scoped HAR replay (the url option on routeFromHAR) so you only capture the calls you care about.

Mocking too much, testing your mock, not your code.

Route fulfillment with hand written JSON is a sharp tool. If you mock every API call, your test proves only that your UI renders a specific hard coded payload correctly. It tells you nothing about whether your real backend returns that shape.

The discipline: mock at the boundary of what you control. Third party services you cannot own: mock freely. Your own APIs: run them (or a contract tested fake) in CI, and reserve HAR replay for local speed or environments where the real backend is unavailable.

Terms used., registers a network interception handler for all requests whose URL matches the pattern. The handler receives a Route and Request object., same as page.route but scoped to all pages in the BrowserContext., resolves the intercepted request by returning a synthetic HTTP response. The request never reaches the network., cancels the request with a network error. Default error is; other codes include., forwards the request to the real network, optionally overriding the URL, method, headers, or body., performs the real network call and returns a Response object without immediately resolving the route. Use this when you need to inspect or mutate the response before fulfilling., returns a Promise that resolves with the first Response matching the URL or predicate. Must be created before the action that triggers the request.

HAR (HTTP Archive), a JSON based file format that records full request/response pairs from a browser session, including headers, bodies, timings, and cookies., serves matching requests from a HAR file instead of the network. With, records real traffic into the HAR file rather than replaying it., same as page.routeFromHAR but applies to all pages in the context.

notFound option, controls what routeFromHAR does when a request does not match any entry in the HAR: kills the request (strict mode, good for CI), passes through to the real network (default, good for recording partial sessions)., a browser context option that prevents Service Workers from registering, ensuring all network requests are visible to Playwright's interception layer.

Going deeper.

What to study next:
Playwright Mock APIs docs, the official guide covers HAR recording in the CLI, which lets you record a HAR without writing any test code.
BrowserContext.route vs Page.route scoping, experiment with context level routes inside fixtures (covered in L04) to share mock configurations across all tests in a suite without repeating setup.
Request interception performance, intercepting every request with a broad pattern has overhead; narrow your patterns to only the URLs you need to control.
Postman / WireMock for contract testing, if you want stronger guarantees than HAR replay, look at contract testing tools that validate request/response shapes against a shared schema.

Bridge to L07, Auth and Session Reuse: Now that you can intercept and mock network calls, you have all the tools needed to make authentication deterministic too. L07 shows how to run a login flow once, serialize the resulting cookies and localStorage into a storageState file, and replay that authenticated session into every downstream test, no login form, no network round trip, no flake from auth servers.


Part 11. Auth And Session Reuse.

L07, Auth and Session Reuse.
Login once, run forever: a setup project authenticates and serializes storageState so every downstream test starts already signed in, no per test re authentication, no flake from overloaded login endpoints.

Tier: Advanced Lesson handle: Build a setup project that logs in once and writes storageState, wire the main projects to depend on it, and prove the test suite never re authenticates per test.

Intuition.

Imagine your test suite is a group of contractors arriving at a building site every morning. Without session reuse, each contractor walks up to the security desk, fills out a paper form, waits for a badge, and only then walks to their workbench. Multiply that by a hundred contractors and a slow security desk, and half your morning is consumed before anyone lifts a tool.

Session reuse is the equivalent of one contractor, the site manager, arriving first, completing all the paperwork, and leaving a laminated badge at each bench before anyone else shows up. Every contractor walks straight to their bench. The security desk is visited exactly once, no matter how many contractors there are.

In Playwright terms:
The setup project is the site manager. It runs before any test project, drives the real login flow, and writes the resulting browser state, cookies, localStorage, sessionStorage, to a JSON file on disk.
Each test project picks up that JSON file and hands it to every new browser context it creates, so those contexts start the session already authenticated.
storageState is the laminated badge: a portable snapshot of everything the browser knows that proves "this user is logged in."

The key insight is that this is a project level concern, not a test level one. You wire it once in playwright.config.ts and individual tests never think about login at all.

What's actually happening.

storageState: what it captures.

When you call, Playwright serializes three things into a JSON file:
Cookies, every cookie set on the browser context, including HttpOnly and Secure cookies that JavaScript cannot read but the browser sends with every request. Session tokens stored in cookies live here.
localStorage, per origin key/value pairs. Many SPAs store JWTs or session identifiers here after login.
sessionStorage, per origin, per tab pairs. Less common for auth tokens but captured anyway.

The resulting file looks roughly like:

When a new BrowserContext is created with, Playwright replays all of this into the fresh context before any navigation happens. The server sees an incoming request with the right cookies attached and considers the user already authenticated, no login page, no redirect.

Why each test still gets a fresh context.

This is the part that trips people up. Reusing storageState does not mean reusing the same browser context across tests. Playwright's isolation guarantee from L04 (each test gets its own BrowserContext) is preserved. What changes is only what that fresh context is initialized with. The setup project writes the file once; every new context reads that file as its starting point. Network state, page history, form state, and everything else is still fresh per test.

The project dependency model.

Playwright's config has a projects array. Each entry is a project: a named bundle of settings and a glob of test files. Projects can declare. When Playwright sees a dependency, it:
Runs the dependency project first (and fully, including retries).
Only proceeds to the dependent project if the dependency passed.
Shows both projects in the HTML report, giving you a clear failure trace if setup itself fails.

This is the critical advantage over the older globalSetup function approach. A globalSetup function runs in a separate Node process with no Playwright test runner scaffolding, its failures appear as an opaque error before any test starts, it cannot be retried with, it does not appear in the HTML report as a named step, and it cannot itself use test/expect primitives. A setup project is a real Playwright project: its test appears in the report, it retries like any other test, and can re run it if it was the thing that broke.

The setup project runs once and writes state to disk; every downstream project reads that file instead of driving the login UI.

The teardown property.

A setup project can declare. The teardown project runs after all dependent projects have finished, including after any failures. It is the right place to delete test data created during setup (e.g., a test user account created via API), revoke tokens, or reset database seed state. The teardown project is skipped only if setup itself never started (e.g., it was skipped with ).

The workflow (copy this).

Step 1, Create the auth directory and add it to.gitignore.

Never commit storageState files. They contain real session tokens. Treat them exactly like files.

Step 2, Write the setup test file.

Create:

Three things worth noting:
is just an alias for readability. It is the same test function from, renamed to make the file's purpose obvious at a glance.
process.env.TEST USER EMAIL, credentials come from environment variables, never hardcoded. In CI, inject them as secrets.
The waitForURL + visibility assertion before the storageState call is important. If you serialize too early, before the final redirect completes, you may capture a partial state where the session cookie has not yet been set.

Step 3, Wire the config.

The storageState key in use is the global default for every context created by that project. Individual tests can override it (you will see how in the multi role section below).

Step 4, Write a minimal teardown (optional but recommended).

If your app uses stateless JWTs that expire on their own, you can leave this file empty or omit the teardown key entirely. If your app issues long lived server side sessions, revoking them here is good hygiene.

Step 5, Verify it works.

Run the full suite once:

Open the HTML report:

You should see a "setup" project entry at the top with a single test named "authenticate as user". All other projects should follow. No test inside those projects should navigate to or fill in credentials, if one does, your storageState is not wired correctly.

To prove login never happens during tests, add a temporary network assertion:

Remove it once satisfied.

Produce the artifact.

Here is the complete skeleton for a two role app. Copy it, fill in the placeholders, and delete the roles you don't need.

File layout.

Both setup calls run in the same project. Because they are independent, Playwright can run them in parallel (subject to your worker count), halving setup time.

playwright.config.ts.

Per test role override.

When a single spec file needs to test multiple roles in different describe blocks, override storageState locally:

inside a describe applies only to that block. The project level default still applies to every test that does not override it.

Pitfalls.
Serializing too early.

Symptom: Tests start logged out even though setup "passed."

Cause: storageState was called before the login redirect completed, so the session cookie had not yet been set by the server.

Fix: Always wait for a URL or a UI element that only appears after login is fully complete before calling storageState. is the most reliable signal because it waits for the full navigation including all redirect hops.
Committing storageState files to source control.

Symptom: CI works, but anyone who pulls the repo has a stale session that may still be valid.

Cause: is not in.

Fix: Add the directory to on the first day. If you have already committed it, remove the files and add the gitignore entry in one commit.
storageState wired in config but tests still log in manually.

Symptom: The login page appears mid run. Test time is not reduced.

Cause: The test (or a fixture) calls directly without passing storageState. Any context created with ignores the project level default because that default is applied only by the runner managed context.

Fix: Never call in tests that need an authenticated session. Use the runner provided page fixture, which inherits the project level use.storageState. If you need a custom context, pass the storageState explicitly:
Token expiry between setup and test execution.

Symptom: Tests pass locally but fail in CI on long runs; errors look like "session expired" or a redirect to.

Cause: The storageState file was written at the start of the run. By the time slow tests execute, the session token has expired.

Fix options:
Ensure your test environment uses long lived sessions (a CI only configuration flag on the server). This is the simplest fix.
If the session uses a refresh token mechanism, add a beforeEach hook in a base fixture that calls your app's token refresh endpoint via request API before each test.
If you cannot extend session lifetime, re authenticate per worker using a worker scoped fixture (see below).
Using globalSetup instead of a setup project.

Symptom: Setup failures are hard to debug. does not re run setup. The HTML report shows no setup step.

Cause: The legacy globalSetup function was used.

Fix: Migrate to a setup project. The effort is minimal, it is mostly moving the same Playwright code into a test call and adding the project entry to config. The payoff is full observability: setup appears in the report, retries work, and re runs it.
Worker scope auth for very long suites.

Context: In an extremely long suite where tokens expire mid run, per test context reuse of a single file is insufficient.

Fix: Create a worker scoped fixture that authenticates once per worker process rather than once per suite. This is more expensive than suite level setup but cheaper than per test login:

Each worker logs in once, writes its own state file, and all tests in that worker reuse it. This is the right tool only when token lifetime is genuinely shorter than a full worker's test run. For most apps, project level setup is sufficient.
The.auth/ directory does not exist at runtime.

Symptom: storageState call throws.

Cause: The directory was not created before the setup test ran.

Fix: Create the directory in the setup test, or add it as part of your project bootstrap:

Terms used.

storageState
A Playwright API  that serializes the current browser context's cookies, localStorage, and sessionStorage to a JSON file. When passed to a new context as, Playwright replays all of it into the new context before any navigation. This is the mechanism that makes session reuse possible.

setup project
A Playwright project whose sole job is to run before other projects and produce a side effect (typically, a storageState file). Declared like any other project in playwright.config.ts, it becomes visible in the HTML report and participates in the normal retry and failure tracking machinery of the runner.

project dependency (dependencies)
A config level declaration on a project. The runner guarantees that the named project completes successfully before the declaring project starts. If the dependency fails, the dependent project is skipped entirely.

teardown project (teardown)
A named project attached to a setup project via. It runs after all projects that depend on the setup project have finished, regardless of whether they passed or failed, and is used to revoke tokens, delete test data, or reset server side state.

worker scoped fixture
A fixture declared with that Playwright instantiates once per worker process and shares across all tests running in that worker. Used for auth when per suite session reuse is insufficient due to short token lifetimes.

A TypeScript import alias  that gives the standard test function a more readable name inside setup files. It is the same function, the alias is purely cosmetic.

testMatch
A project level config option that overrides testDir for a specific project, selecting tests by regex or glob. Used to point a setup project at exactly one file (e.g., ) without interfering with other projects' test discovery.

A CLI flag that tells Playwright to skip project dependencies and run a project in isolation. Useful when iterating on tests without needing to re run setup, provided a valid storageState file already exists on disk from a previous run.

Going deeper.

The mechanism explored in this lesson, one authenticated session shared across many tests, generalizes into a broader principle: compute expensive preconditions once and cache the result. Session state is the most common example, but the same pattern applies to seeding a database, provisioning cloud resources, or building a compiled artifact.

Three threads worth pulling on:

Multi app architectures. If your suite tests multiple subdomains or apps under different origins, storageState captures per origin localStorage automatically. But cookies are domain scoped, so a session on admin.example.com is not automatically present on app.example.com. You may need separate setup tests per origin, or a single setup test that navigates to each origin before serializing.

API driven authentication. Browser driven login (filling the form) is the safest approach because it exercises the exact flow your users experience. But for suites with many roles, it can be slow. An alternative is to authenticate via the API directly, POST to, get the session cookie in the response, and set it on the context with. This skips the UI entirely and is orders of magnitude faster, at the cost of not exercising the login page. Check your app's API to see if this is feasible.

OTP and SSO flows. If your login requires a one time password or goes through an external SSO provider (OAuth, SAML), you need to intercept the OTP delivery channel or use a test only bypass. Playwright's (covered in L06) can mock the OTP verification endpoint in your setup test. For external SSO, most providers offer a test mode URL or an API token you can exchange for a session directly.

What comes next. L08, Parallelism, Sharding, and CI Integration, picks up exactly where session reuse leaves off. A fast, authenticated suite is only as valuable as the pipeline it runs in. The next rung shows you how to split that suite across multiple CI machines, collect per shard reports, merge them into one, and tune workers and retries so the pipeline stays green under the kind of load that exposes every assumption you made about isolation.


Part 12. Parallelism Sharding And Ci.

Parallelism, Sharding, and CI Integration.
Scale both ways: workers compress wall clock time on one machine; sharding compresses it across machines. Wire them together in CI and you get a single merged report that looks like one run.

Tier: Advanced Lesson handle: Stand up a GitHub Actions matrix that shards the suite across N machines, each running parallel workers, and merge the blob reports into a single HTML report uploaded as an artifact.

Intuition.

Picture a large jigsaw puzzle. One person working alone solves it in two hours. If you hand half the pieces to a friend sitting at the same table, you finish in one hour, that is vertical parallelism, two workers at the same desk. If you mail a box of pieces to someone across the country and both of you work simultaneously, then assemble the finished sections at the end, you finish even faster, that is horizontal sharding, two machines collaborating on separate slices and handing their results to a merge step.

Playwright implements exactly this two axis model:
Workers (vertical), multiple Node.js worker processes spawned by the Playwright runner on the same machine, each owning one browser instance and pulling test files (or individual tests) from a shared queue.
Shards (horizontal), you spin up N completely independent CI jobs, each told "you are shard X of N total," and each job runs its own worker pool. At the end, a lightweight merge job gathers the shard reports and produces one unified HTML report.

The two dimensions multiply. Four shards, each using two workers, execute up to eight test files at the same time. On a large suite that is the difference between a ten minute pipeline and a ninety second one.

The final puzzle assembly step is what Playwright calls blob reports and merge reports: every shard produces a compact that carries everything, results, traces, screenshot diffs, and the merge command stitches them into one HTML report as if a single runner had executed the whole suite.

What's actually happening.

Worker processes.

When Playwright starts, the main process reads your configuration and builds a list of test files. It then spawns worker processes, separate Node.js child processes. Each worker:
Opens a browser context.
Pulls the next test (or test file) from the shared queue maintained by the main process.
Runs it, reports results back, then pulls the next one.

Workers do not share memory. A global variable mutated in one worker is invisible to another. This is intentional: it forces isolation and eliminates the entire class of race conditions that plague shared process test runners.

Default behaviour: Playwright runs test files in parallel but runs the tests within a file sequentially in a single worker. This is the safest default, it protects tests inside one file that were written with the assumption of sequential execution.

fullyParallel: Setting in the config (globally or per project) tells Playwright to treat every individual test as independently schedulable, not just every file. This achieves the highest possible throughput but requires that all tests truly share no file level state.: You can override the parallelism mode at the describe block level without changing the global config. makes tests in that block run concurrently; forces them to run in sequence and skips later tests if an earlier one fails (useful for a deliberately ordered workflow, but a design smell in most suites).

Worker count.

The workers config option (or on the CLI) controls how many worker processes the runner spawns simultaneously. The default is "half the logical CPU cores available," which works well on a developer laptop. On CI the situation is more nuanced:
GitHub Actions hosted runners expose a certain number of logical cores per runner tier. The exact count varies by runner type and can change; check the current GitHub Actions documentation for the specific runner you are using.
Official Playwright docs suggest in CI as the most conservative setting, citing stability and reproducibility, every test gets the full machine. Their own config examples also show, which is a reasonable middle ground for most hosted runners.
If you are using sharding (and you should be for large suites), the worker count per shard is more important than global worker count. Two workers per shard on four shards equals eight concurrent browser contexts; that is generally within the resource budget of a standard hosted runner without starving it.

The practical rule: start at 2 workers per shard in CI, measure wall clock time and failure rate, then tune. Flaky tests that only appear in CI are frequently a sign of over parallelism starving the machine of CPU or memory.

Sharding.

When you run, Playwright hashes all test files into four buckets and runs only the bucket assigned to shard 2. The hashing is deterministic: the same file always lands in the same shard for a given total, so shard assignments are stable across retries.

Important caveat: sharding distributes by file, not by test count, unless fullyParallel is enabled. If one file contains 200 tests and three files contain 5 tests each, a naive four shard split will be badly unbalanced. With the scheduler distributes individual tests, which yields much better balance.

The blob reporter and merge reports.

After each shard finishes, you need its results. The blob reporter writes a file (into by default) containing the full structured result set for that shard: test outcomes, durations, error messages, and all attachments (traces, screenshots). The file is named deterministically.

A separate job (the merge job) downloads all shard blobs into one directory, then runs:

This produces the standard HTML report in as if a single runner had done everything. The merge step itself is fast, it is just file stitching, not re running tests.

Each shard runs and reports independently; the merge job is the only step that needs all of them.

You can also produce other output formats at merge time:

Retries and the CI flag.

is the canonical pattern. On CI, flakes happen: network hiccups, timing on slow runners, browser startup races. Two retries are a reasonable buffer. Locally, you want zero retries so failures surface immediately rather than silently passing on the third attempt.

Playwright sets process.env.CI automatically when it detects a CI environment (it reads from the environment, which GitHub Actions sets by default). You do not need to set it yourself.

is a companion setting: bail the run after 10 failures rather than executing the remaining 500 tests in a broken build situation. This saves runner minutes and makes broken build signals arrive faster.

Caching browser binaries.

The official Playwright documentation explicitly recommends against caching browser binaries in CI. The reasoning: the time to restore a cache is comparable to the time takes to download, and the OS level dependencies (required on Linux) cannot be cached through the normal actions/cache mechanism. The simpler, more reliable approach is always to install fresh.

The workflow (copy this).

This is the end to end procedure for wiring parallelism and sharding into a real pipeline.

1. Audit your suite for parallelism safety

Run locally with and compare results to. Any test that passes at 1 but fails at 4 has a shared state dependency. Fix those first. Common causes: shared database rows without unique IDs, shared files in, shared in memory singletons in the app under test.

2. Decide on fullyParallel

If tests within files are genuinely isolated, add to your playwright.config.ts. This unlocks balanced sharding. If any file contains ordered, dependent tests you cannot refactor, leave it off (those files will run serially within their shard).

3. Configure the blob reporter for CI

In playwright.config.ts:

The line ensures blob output in CI and a human readable HTML report locally. You can also always produce both:

4. Write the GitHub Actions workflow

Two jobs: the sharded test matrix, and the merge job that runs after.

5. Verify artifact availability

After a successful run, open the Actions tab in GitHub, find the workflow run, and download. Open index.html locally. Confirm all shards' tests appear and the shard breakdown is visible in the run metadata.

6. Tune shard count

The right number of shards is the smallest number that keeps total CI time under your budget. Four shards is a sensible starting point for suites with 200, 500 tests. Very large suites (1000+) may need 8, 16. Very small suites ( 50 tests) gain nothing from sharding and only add merge overhead, run them on one machine with workers only.

Produce the artifact.

The complete playwright.config.ts for a CI ready suite with parallelism, sharding, retries, and the blob reporter:

And the companion is the full YAML shown in step 4 above. The artifact name is deliberate: if you re run failed jobs, you get a new artifact rather than clobbering the first run's report, so you can compare the two.

Pitfalls.

Shared state between worker processes

The most common source of parallelism induced flakes. If your test helpers write to a shared file path, every worker clobbles the others' files. Fix: generate unique paths per test using the test's title or a UUID, or use Playwright fixtures to scope temporary resources to the test's testInfo.outputDir, which is already unique per test.

Unbalanced shards without fullyParallel

You enable four shards but one shard consistently takes three times longer than the others. This happens when one test file contains a disproportionate number of tests and fullyParallel is off, so the entire file lands in one shard. Fix: either enable fullyParallel (preferred) or split the large file into multiple smaller files.

forgotten on the matrix

Without, GitHub Actions cancels all running shard jobs the moment one fails. The merge job then has incomplete blob data and either fails or produces a misleading report. Always set on the matrix so all shards run to completion and the report reflects every failure.

Uploading the report only on success

Using (or omitting the if entirely, which defaults to success) on the artifact upload step means you lose the report for failed runs, exactly when you need it most. Always use. This uploads on success and on failure, but not if the job was manually cancelled.

Setting workers too high on hosted runners

More workers than the runner has CPU cores causes context switching overhead that makes tests slower, not faster, and causes timing sensitive assertions to flake. On a standard GitHub Actions hosted Linux runner, 2 workers per shard is a safe starting point. Check current GitHub documentation for the core count of the specific runner tier you are using before pushing past 2.

Caching browser binaries

It seems like it would speed up installs. The official guidance is that it rarely saves meaningful time and introduces cache invalidation complexity (the cache key must encode the exact Playwright version, and OS dependencies on Linux cannot be cached at all). Skip it and always run.

Retries masking real flakes

is not a cure. It is a buffer. A test that passes on the third attempt every time is a flaky test, and retries are hiding it. Playwright marks retried and passed tests distinctly in the HTML report, review them regularly. Lesson 9 covers flake elimination in depth.

Blob artifact retention too long

Blob reports are only needed for the merge job, which runs immediately after the shard jobs. Setting on blob artifacts keeps storage costs down. The final HTML report is what you want to keep for longer, or more.

merge multiple: true omitted on the download step

without will place each artifact in its own subdirectory (, etc.). Playwright's merge reports command expects all files to be in a single flat directory. Adding flattens them automatically.

Terms used.

Worker process, A child Node.js process spawned by the Playwright runner. Each worker owns one browser instance and executes tests pulled from a shared queue. Workers do not share memory.

fullyParallel, A config flag that tells Playwright to treat every individual test as independently schedulable across workers, not just every file. Enables balanced sharding., An API call inside a test file or describe block that overrides the parallelism mode for that scope. runs tests concurrently; forces sequential execution and skips later tests on failure.

Shard, One slice of the total test suite, identified by. Each shard is a completely independent process (typically a separate CI job) that runs its assigned tests and produces a blob report., The CLI flag passed to. X is the 1 based index of this shard; Y is the total number of shards. Playwright deterministically assigns test files to shards by hashing.

Blob reporter, A Playwright reporter that writes a file containing the full structured result set for one shard: outcomes, durations, error details, and all attachments. Designed to be the input for merge reports., The CLI command that reads a directory of blob files (one per shard) and produces a unified report in any output format (html, json, etc.). Run once per CI pipeline after all shards complete., A GitHub Actions matrix strategy option that prevents GitHub from cancelling running matrix jobs when one job fails. Required for sharding so all shards complete and the merge job has a complete dataset., A GitHub Actions step condition that runs the step on success and on failure, but not if the job was manually cancelled. The correct condition for artifact upload steps., An option on that flattens multiple matching artifacts into a single directory rather than placing each in its own subdirectory.

retries, The number of times Playwright re runs a failed test before marking it as a failure. Distinct from re running the whole suite; each retry is the same test on the same worker. Results of retried tests are tracked separately in reports.

maxFailures, A config option that aborts the run after N test failures. Prevents a completely broken suite from consuming all available runner minutes., A use option that records a Playwright trace only when a test is being retried. This means every retried failure has a trace attached, without the storage overhead of tracing every test.

Going deeper.

This lesson wired the pipeline. The next rung, Lesson 9, Traces, Debugging, and Flake Elimination, teaches you what to do with the artifacts once the pipeline delivers them: replaying traces in the Trace Viewer, using UI mode during development, and following a disciplined loop that fixes the root cause of flakes rather than absorbing them with retries.

For pipeline tuning beyond what this lesson covers: read the GitHub Actions documentation on hosted runner hardware specs (core counts change with pricing tiers and are not reproduced here), and study the Playwright release notes for changes to the sharding algorithm, the hash based file distribution has been refined across versions and fullyParallel sharding behavior in particular has evolved.

Two references to bookmark:
Playwright parallelism docs, workers, fullyParallel, serial mode
Playwright sharding docs, shard flag, blob reporter, merge reports, full GitHub Actions YAML


Part 13. Traces Debugging And Flake Elimination.

Traces, Debugging, and Flake Elimination.
Turn failures into evidence: capture a trace on the first retry, replay it in the Trace Viewer to see exactly what the run did, and fix the root cause instead of adding retries.

Tier: Expert Lesson handle: Given a test that fails only in CI, download its trace, root cause the flake in the Trace Viewer, fix the underlying timing/locator/isolation defect, and prove stability by repeating the test under load.

Intuition.

Imagine you are a forensic investigator called to a crime scene, except the crime happened yesterday, on a machine you were not watching, and all you have is a ZIP file. That ZIP file is Playwright's trace archive. Inside it is a complete recording of everything the browser did: every DOM mutation, every network packet sent and received, every console message, a screenshot at each action step, and precise timing for the whole run. You do not need to reproduce the failure; you have the run on tape.

This is the fundamental shift this lesson is about. Most engineers' first instinct when a test fails intermittently is to add and re run until it goes green. That is the wrong instinct. A sleep is a confession that you do not understand why the test failed. It makes the suite slower and the flake only less frequent, not gone. The right instinct is: capture evidence, read it, identify the real cause, and surgically remove it.

Playwright's toolchain for doing this has three tiers:
Trace Viewer, for post mortem analysis of a completed run (especially a CI failure you cannot reproduce locally).
UI Mode, for interactive watch and step debugging during development, when you are actively writing or fixing a test.
Inspector and PWDEBUG, for drop in debugger moments when you need to pause execution, step through API calls, and live edit a locator to see what it matches.

Each tier serves a different moment. Knowing which tool to reach for, and not using a sleep when any of these three would do, is the mark of an expert Playwright user.

What's actually happening.

The trace archive.

When tracing is enabled, Playwright's test runner instruments every page context. After the test finishes (pass or fail), it serializes the collected data into a self contained file. That archive contains:
Action entries, every click, fill, goto, expect, and so on, with wall clock start time, duration in milliseconds, the locator string used, and pass/fail status.
DOM snapshots, a full serialized capture of the DOM before and after each action. These are rendered as frozen, interactive HTML pages inside the viewer: you can inspect element attributes, computed styles, and the accessibility tree at any point in the run.
Screenshots, one per action (when, which is the default when tracing is on).
Network log, every HTTP request and response, including method, URL, status code, timing, request headers and body, and response headers and body.
Console messages, console.log, console.warn, console.error, and console.debug output from the page, interleaved with Playwright's own internal auto wait log entries.
Source location, the exact line of your test file that triggered each action, with a link so the viewer can open it.

The viewer is a single page app. You can open it two ways:

The second command opens the full HTML report, which embeds a "Traces" link next to every failed (or retried) test. Clicking that link launches the Trace Viewer in your browser for that specific test run.

Trace capture policies.

Traces are configured per project in playwright.config.ts under use.trace. The value is a string (or an options object for fine grained control). The meaningful string values are:

For CI, the canonical recommendation is. The logic: if a test passes on the first attempt you do not need a trace; if it fails and you have retries configured, the first retry produces the trace; if it fails all retries, you still have the trace from retry 1 to examine. This keeps artifact storage small while guaranteeing you always have evidence for flakes. If you do not use retries at all (for example, in a strict no retry policy), use instead.

The options object form gives you additional toggles: screenshots, snapshots, sources. Turning off snapshots dramatically reduces archive size if you only need timing and network data, though you lose the ability to inspect the DOM at each step.

screenshot and video follow the same option vocabulary as trace. Video complements traces for animations and transitions that DOM snapshots do not capture well, but it increases artifact size significantly. A common policy: traces always on CI retry, video only for the most unstable tests.

The Trace Viewer panels in detail.

Open a trace archive. You see four main panels:

Timeline strip (top), a horizontal bar showing the wall clock span of the entire test. Each action is a block; its width is proportional to duration. You can click any block or drag the range selector to zoom into a sub interval. The strip also shows screenshot thumbnails so you can visually scan for the moment the UI broke.

Actions list (left), every Playwright API call in chronological order. Each entry shows the method name, the locator or argument, and a green/red/orange status indicator. Orange means the action eventually succeeded but hit auto wait retries before doing so, this is your primary signal for timing related flake. Clicking an action row updates all other panels to reflect the state at that instant.

DOM snapshot (center), an interactive rendering of the page at the selected action. Toggle between "Before" (state when Playwright started the action) and "After" (state when it completed). The locator that was used is highlighted with a colored overlay. If the locator matched zero or multiple elements, the overlay is absent or shows multiple highlights, immediate evidence of a bad selector.

Network / Console / Source / Call tabs (right), context sensitive detail for the selected action. Network shows all requests active during this action's time window. Console shows log lines emitted during the same window. Source shows the exact test source line. Call shows the raw arguments and return value of the Playwright API call, plus the full auto wait log: every condition Playwright checked and its outcome at each polling interval.

The Call tab's auto wait log is the single most diagnostic piece of information for flake. It reads like. If you see dozens of attempts before success, you know the element was racing the action. If you see zero attempts and the action fired immediately but the assertion failed, the issue is not visibility, it is state.

UI Mode.

UI Mode  opens a desktop application (an Electron shell wrapping the same Trace Viewer engine) that stays running while you edit your test files. It has a file tree on the left, a test list in the middle, and the familiar Trace Viewer panels on the right.

Key capabilities beyond what the static Trace Viewer offers:
Watch mode: toggle the eye icon on a test file and it re runs automatically on save. Each run appends a new trace entry to the history so you can compare before/after a code change.
Filter bar: narrow the test list by file, describe block, title substring, or tag. Useful in large suites.
Step controls: step forward and backward through actions with arrow keys; the DOM snapshot and all panels update in lockstep.
Locator editing: click "Pick Locator", hover over any element in the snapshot, and the panel shows the recommended role based locator. You can type a locator into the input field and the snapshot highlights matching elements live, ideal for verifying a locator before you paste it into your test.

UI Mode is the primary workflow tool during test authoring and local debugging. Use it instead of re running the full CLI over and over.

The Inspector and PWDEBUG.

The Inspector is a lighter weight GUI for drop in debugging. Two ways to invoke it:

sets headed mode, disables timeouts, and opens the Inspector automatically at the start of the run. The Inspector shows the current action, a "Resume" button, a "Step over" button, and the Pick Locator tool. It is useful when you want to run the test at human speed and inspect live state mid execution, for example, when the DOM is highly dynamic and snapshots alone do not tell you what a locator would match at runtime.

is a lighter variant: it exposes a playwright helper on the browser console (window.playwright) so you can call from DevTools to test CSS and role selectors against the live page without stopping execution.

The workflow (copy this).

This is the systematic flake elimination loop. Apply it every time a test fails intermittently.

1. Configure traces for CI.
Ensure playwright.config.ts has and in the CI environment. Commit this. Without traces, you are debugging blind.

2. Let CI produce a failure.
Do not try to reproduce locally first. If the failure is CI specific, local reproduction will waste time and may not be possible. Trigger or wait for a CI run that catches the flake.

3. Download the trace artifact.
In your CI provider (GitHub Actions, GitLab CI, etc.) find the test run's artifacts. Playwright writes traces to by default, and the full HTML report bundles them. Download the report directory or the specific trace ZIP.

4. Open the trace.

5. Navigate to the failure point.
In the Actions list, find the first red (failed) entry. Click it. Read the Call tab's auto wait log carefully. Look for:
Many polling attempts before the action fired becomes element was not ready becomes timing or isolation issue.
Zero polling attempts but a failed assertion becomes element was present but in wrong state becomes race condition in application state.
A network error in the Network tab coinciding with the action becomes backend or stub issue.
A JavaScript error in the Console tab before the failure becomes app crash or unhandled rejection causing downstream failures.

6. Classify the root cause.
Most CI flake falls into one of five buckets:

7. Fix the root cause.
Do not add a retry. Do not add a sleep. Make one targeted change that eliminates the underlying condition identified in step 6. See the "Produce the artifact" section for concrete patterns.

8. Stress test locally.

All 20 runs must pass. If any fail, return to step 5 with the new trace.

9. Gate on it.
Add a comment in the test source referencing the root cause. Optionally tag the test with a tag and run the stress test in a nightly CI job for a week as a stability gate before removing the tag.

Produce the artifact.

Below is a worked example. The test fails in CI about 30% of the time: the "Submit order" button click appears to succeed, but the subsequent assertion that the order confirmation number is displayed fails. Locally it always passes.

Before (flaky).

What the trace shows: The click action fires, the Call tab shows one auto wait attempt (button was immediately actionable), and the action completes in 12ms. Then the textContent call fires immediately and returns an empty string because the API response that populates the confirmation number has not arrived yet. The Network tab shows the POST to is still in flight at the moment of the assertion.

This is a race condition between the click and the network response. The fix is not to wait longer, it is to wait for the right thing.

After (fixed).

The waitForResponse promise is registered before the click so no response can be missed (a common ordering pitfall). The toHaveText is a web first assertion that polls until the DOM shows the expected value, so even if rendering is slightly delayed on a slow CI runner, the assertion waits correctly.

Capturing and reading a trace programmatically in a fixture.

When you want trace configuration per test rather than globally (for example, always tracing a known flaky test regardless of retry count):

The call places the archive inside the per test output directory that Playwright's HTML reporter already knows about, so it shows up in the report automatically.

Stress test scaffold.

Add this to your CI pipeline as a separate job that runs the previously flaky test repeatedly:

Reading a trace from the command line (quick triage).

If you are in a headless environment and cannot open the browser based viewer, Playwright's can dump a machine readable summary. But for genuine triage, always use the visual viewer, the DOM snapshot is not recoverable from JSON output.

Pitfalls.

Pitfall 1, Enabling in CI permanently.
This records a trace for every test on every run. For a large suite this produces gigabytes of artifacts per run, overwhelms artifact storage, and slows down the runner due to I/O. Fix: use in CI and only temporarily during local debugging of a specific test.

Pitfall 2, Starting the trace after the action you need to observe.
If you instrument tracing inside a test (via ), you must start it before the step you want to capture. A common mistake is starting it at the top of a beforeEach but the interesting state transition happens during the fixture's use call before beforeEach runs. Fix: start tracing in the fixture, before.

Pitfall 3, Registering waitForResponse after click.

The response can complete before the waitForResponse call is reached. Fix: always register the promise before the action that triggers the network request:

Pitfall 4, Using one shot reads in assertions.

If the DOM updates asynchronously, this races. Fix: always use web first assertions:

The distinction was covered in L03, but it is worth repeating here: the one shot form is the single most common source of CI only flake in otherwise well written suites.

Pitfall 5, Concluding a test bug is an app bug (or vice versa).
The Trace Viewer shows you what the browser did, not what your app should have done. If the DOM snapshot shows the confirmation number genuinely not present, two explanations are possible: (a) the test did not wait long enough, a test bug, or (b) the API genuinely failed, an app bug. Read the Network tab. If the request succeeded (200/201 status, correct response body), the delay was on the rendering path and the fix is in the test. If the request returned a 500, the app is broken and the test is correctly catching it. Never patch a test to paper over an app regression.

Pitfall 6, Treating stress runs as the final proof.
Twenty local passes is strong evidence, not a guarantee. CI machines have different CPU/memory contention. After landing the fix, watch the next five CI runs of the full suite before removing any quarantine annotations.

Pitfall 7, Opening a trace ZIP in the wrong version of the viewer.
Trace format versions can differ between Playwright releases. If you open a trace produced by Playwright 1.40 in a viewer from Playwright 1.30, some panels may be empty or the file may fail to load. Fix: always use from the same version of Playwright that produced the trace (check package.json).

Pitfall 8, Using in CI accidentally.
disables all timeouts, so a test that pauses waiting for Inspector input will hang indefinitely and time out the CI job. Ensure this variable is never set in CI environment definitions. Fix: treat PWDEBUG as a local only debugging tool and document it as such in your contribution guide.

Terms used.

Trace archive (.zip), The self contained file Playwright writes after a test that contains DOM snapshots, screenshots, network log, console log, and action timing for the entire run.

Trace Viewer, The browser based GUI  for replaying and inspecting a trace archive. Shows action timeline, DOM snapshots, network, console, and source panels., Capture policy that records a trace only on the first retry of a failing test; the recommended CI default for balancing evidence capture against artifact storage., Capture policy that saves the trace only when a test ultimately fails (after all retries). Use when retries are disabled.

DOM snapshot, A frozen, fully serialized copy of the page's DOM captured at a specific action step, rendered interactively in the Trace Viewer so you can inspect elements as they appeared at that exact instant.

Auto wait log, The per action log in the Trace Viewer's Call tab showing every actionability condition Playwright checked, and how many polling attempts it made before proceeding. The primary evidence source for timing related flake.

UI Mode, An Electron application wrapping the Trace Viewer engine with watch mode, file tree, test list, and live locator editing. Used during active test development.

Inspector, A lightweight GUI debugger invoked via or that lets you step through Playwright API calls and pick/test locators against a live browser., Environment variable that switches Playwright to interactive debug mode: headed, timeouts disabled, Inspector opened automatically at run start., Lighter variant that exposes window.playwright in the browser console, allowing selector testing without pausing execution.

waitForResponse, Playwright API that returns a Promise resolving to the first network response matching a URL pattern or predicate. Must be registered before the action that triggers the request.

One shot read, A pattern like that captures DOM state at a single instant with no retry; a common cause of CI only flake in assertions.

Web first assertion, An assertion that retries until the condition is true or the timeout is reached; the correct tool for all DOM state assertions., CLI flag that runs each matched test N times in the same process; used for stress testing a fix before declaring a flake eliminated.

Stress test, Running a test many times (typically 20+) under conditions that approximate CI (multiple workers, limited resources) to verify that a flake fix holds statistically.

Flake quarantine, A tagging convention (e.g., ) that marks a known flaky test for special handling: skipped from the blocking gate, tracked separately, and flagged for root cause investigation.

Test isolation, The property that a test produces the same result regardless of which tests ran before it or in parallel with it; achieved by giving each test its own data, browser context, and server state., The programmatic tracing API for per test or per fixture trace control, as an alternative to the global use.trace config.

Going deeper.
Playwright Trace Viewer docs, the canonical reference for all panel descriptions and keyboard shortcuts in the viewer.
Playwright Debugging Tests docs, full reference for PWDEBUG, VS Code integration, and the Inspector.
UI Mode docs, details on watch mode, filtering, and the locator picker workflow.
Tracing API reference, options (screenshots, snapshots, sources), for multi segment traces, and.
BrowserStack flaky test guide, practical taxonomy of flake root causes with code examples.
and CLI flags, lists all runner flags with descriptions; useful for building stress test invocations.

Bridge to L10: You now know how to turn a failure into a diagnosis and a diagnosis into a fix. L10, Visual, Accessibility, and Suite Ownership, completes the picture by adding visual regression and accessibility coverage, then stepping back to ask: how do you keep a suite healthy over months and years? Speed budgets, flake quarantine policy, triage runbooks, and the organizational habits that prevent test rot are the final rung of this curriculum.


Part 14. Visual Accessibility And Suite Ownership.

Visual, Accessibility, and Suite Ownership.
The architect's finishing move: lock down what users see, prove every screen is reachable, and write the policy that keeps a fast suite trusted forever.

Tier: Master Lesson handle: Add masked, animation disabled visual baselines and an axe core accessibility gate to a critical flow, then write a one page suite ownership policy (speed budget, flake quarantine, baseline update workflow) for the team.

Intuition.

Imagine you are a museum curator. You have spent months arranging the galleries, the unit tests that verify individual sculptures, the integration tests that confirm each room flows into the next. Now, on the morning before opening, you do two final walkthroughs.

The first is photographic: you shoot every gallery from the doorway, print the photos, and pin them to the wall. Every future morning you take the same shots and hold them up against the prints. If a painting has moved an inch, the difference is immediately visible. You are not reading code or running logic; you are comparing light patterns. That is visual regression.

The second walkthrough is with a colleague who uses a screen reader. They move through the gallery and call out every unlabeled sculpture, every doorway without a ramp, every placard written in illegible grey on white. Their checklist maps to WCAG, the accessibility standard that defines what "reachable" means for all users. That is an axe core scan.

After both walkthroughs, you write the museum's maintenance policy: how often baselines get updated, who owns a wing when a sculpture is flagged as moved, what "closed for repairs" looks like when a room is temporarily broken. That policy is suite ownership.

All three, visual, accessibility, ownership, are about protecting a working thing from entropy. They are not afterthoughts. They are the curator's discipline.

What's actually happening.

Visual regression: toHaveScreenshot.

Playwright's built in visual assertions live in. When you call:

the runner does the following:
First run (no baseline): It captures the screenshot, writes it to a screenshots directory next to your test file (or the path configured by snapshotDir / snapshotPathTemplate), and fails the test with a message telling you a new baseline was written. This is intentional, you must review and commit the baseline.
Subsequent runs: It captures a fresh screenshot, pixel compares it to the committed baseline using pixelmatch, and fails if the difference exceeds your tolerance.

A baseline is never "just there", it moves through review and commit before it can gate a run.

The comparison engine works in YIQ color space. The threshold option (default ) controls how much perceived color difference a single pixel can have before it counts as different. maxDiffPixels sets an absolute cap on how many pixels can differ. Both can be set per assertion or globally in playwright.config.ts under expect.toHaveScreenshot.

Animations are disabled by default, which tells Playwright to freeze CSS animations and transitions before the shot. If you have JavaScript driven animations you need to handle those explicitly, typically by waiting for them to finish or injecting a style that stops them.

Masking replaces a locator's bounding box with a solid rectangle (magenta by default) before comparison. The mask does not skip the region; it normalizes it so a dynamic value like a timestamp or a user avatar cannot cause a spurious diff.

stylePath injects one or more CSS files into the page before capture. This is the recommended way to globally suppress animations when is not enough:

The CI rendering trap.

The single most common failure mode for visual tests is platform dependent rendering. Anti aliasing, font hinting, subpixel rendering, and even GPU compositing differ between macOS, Linux, and Windows. A baseline captured on a developer's MacBook will fail on a Linux CI runner, not because the UI changed, but because the pixels are physically different.

The canonical solution: generate and update baselines in CI, not locally. Playwright's official Docker image  pins the browser binaries, system fonts, and rendering stack to a known state. Run your visual tests inside that container in CI, and commit the baselines that come out of it. Developers who want to update baselines run in the same Docker container, or merge a PR that has CI regenerate them.

If you need per platform baselines (for example, you must run on macOS runners), Playwright's snapshotPathTemplate lets you bake the OS and browser into the path:

This means and are separate files, each maintained by the CI that matches that platform.

Accessibility: and AxeBuilder.

The official integration package is. It wraps Deque's axe core engine, the same engine powering browser extensions and Lighthouse, and exposes a chainable AxeBuilder class.

The official path is what Playwright's own documentation recommends. AxeBuilder takes a argument and is chainable:

analyze injects axe core into the page at call time, runs the full scan, and returns an AxeResults object. The violations array is what you assert against. Each violation has an id (rule name), impact (minor, moderate, serious, critical), and nodes array:

withTags scopes the scan to specific WCAG rule sets. wcag2a and wcag2aa are the baseline; wcag21a and wcag21aa add the 2.1 additions (mobile accessibility, reflow, non text contrast). Check the current axe core docs for the full tag list, it expands with each axe release.

Known violations (third party widgets you cannot fix, or issues filed in a backlog) can be excluded with or filtered via disableRules:

Use disableRules sparingly, with a linked ticket and expiry comment. It is easy for a disabled rule to become permanent.

Suite ownership: the architect's view.

By the time you reach rung 10, your suite has become infrastructure. Infrastructure needs policy, not just code.

Test pyramid placement. E2E tests are the most expensive layer: slow to run, environment sensitive, expensive to maintain. They belong at the apex of the pyramid, typically 5, 10% of your total test count, covering only the flows the business cannot ship without. Unit and integration tests do the heavy lifting. When a product team asks "why don't we just write an E2E for everything?", the answer is: because the cost compounds. An E2E suite that takes 45 minutes and flakes 15% of the time is worse than no E2E suite, because it trains the team to ignore it.

Speed budgets. A speed budget is a hard number: "our full E2E suite must finish in under N minutes in CI." Without a number, suites drift toward slow. A common starting point is 10 minutes for the critical path, 20 minutes for the full suite with sharding. Once you have a budget, you have a forcing function: when a PR would push you over, you either shard more aggressively or you ask whether the new test is necessary at the E2E layer.

Flake quarantine. A flaky test is a test that sometimes passes and sometimes fails without any change to the product. Retries (covered in rung 9) are a diagnostic tool, not a fix. The ownership policy defines: if a test needs a retry to pass in CI for two consecutive days, it is quarantined automatically (tagged or moved to a separate project in playwright.config.ts) and a ticket is created with the owner's name. The quarantined test still runs, it just does not block the pipeline. The owner has a deadline (typically one sprint) to fix or delete it. Tests that stay quarantined past the deadline are deleted. This sounds harsh; it is necessary.

Baseline update workflow. Visual baselines committed in git are a form of snapshot, they encode intentional appearance. When a designer changes a button color, the visual test will fail. That is not a bug; it is the system working. The workflow for intentional changes: open a PR, let CI fail and upload the diff artifact, the reviewer confirms the visual change is intentional, then re run with in the CI container, commit the new baselines, and merge. Never update baselines locally and push them, the rendering environment mismatch will cause spurious failures for everyone else.

The workflow (copy this).

Phase 1: Add visual coverage
Install nothing, toHaveScreenshot is built into.
Create with the animation freezing rules above.
In playwright.config.ts, configure the snapshot path and global screenshot options:
Write your first visual test, masking dynamic regions:
Run once to generate baselines. Review every generated image manually. If they look right, the screenshots directory and commit.
In your CI pipeline, run tests normally. On failure, upload the directory as an artifact, it contains the actual screenshot, the expected baseline, and the diff image side by side.

Phase 2: Add accessibility coverage
Install:
Create an accessibility fixture so you can reuse the configured builder:
Use the fixture in your critical flow specs:

Phase 3: Write the ownership policy
Add a TESTING.md (or a section in CONTRIBUTING.md) with the team policy. See the "Produce the artifact" section below for the full template.

Produce the artifact.
Visual test with masking and animation freeze.
Accessibility gate fixture + spec.
Suite ownership policy (one pager).

Pitfalls.
Generating baselines locally, committing them, watching CI fail forever.

What happens: Your Mac renders fonts with subpixel smoothing that Linux CI does not. Every visual test fails in CI with a diff that looks fine to human eyes but has hundreds of differing pixels.

The fix: Establish a rule on day one, baselines live in the Docker environment. Either run locally, or let a CI job generate them. Check current Playwright docs for the exact Docker image tag and recommended workflow, as the image naming has evolved.
Not masking dynamic content, then papering over with huge maxDiffPixels.

What happens: A timestamp, avatar, or counter changes every run, so you set to make it pass. Now real regressions are also masked.

The fix: Mask dynamic regions precisely. Keep maxDiffPixels at a small, meaningful number (single digits to low tens). If you find yourself raising it to suppress noise, that is a signal you need more masks, not more tolerance.
Asserting on a page you haven't fixed yet.

What happens: You add the axe test before fixing known violations. It fails immediately, so you disable the rule, then disable another, until disableRules is a list of ten items.

The fix: Use the impact filter pattern from Phase 2, assert only on serious and critical to unblock CI, file tickets for the rest, and set a roadmap to tighten the gate over time. Document in the policy exactly which violations are temporarily excluded and why.
Treating as a complete solution for JS driven animations.

What happens: CSS animations freeze, but a JavaScript driven carousel or skeleton loader is still mid frame when the shot fires. You get a screenshot that shows a partially loaded skeleton, and the diff is massive.

The fix: Add or similar before the screenshot, so the component has settled into its final state. Combine with stylePath for CSS freeze and explicit waits for JS driven transitions.
Running axe on a page in an error state.

What happens: The page has an uncaught JS error that collapses half the DOM. Axe scans what's there, finds no violations in the broken half (because it's gone), and the test passes. Meanwhile the page is broken.

The fix: Always assert on at least one content element before running axe, so you know the page rendered correctly before you scan it.
No speed budget becomes suite drifts to 45 minutes.

What happens: Over 18 months, every new feature gets an E2E test. The suite grows from 50 tests to 400. CI runtime climbs from 8 minutes to 45. Engineers stop waiting for CI and merge optimistically. The suite stops being a gate and becomes a post merge notification.

The fix: Set the budget before you need it. The moment you have a budget number, adding tests becomes a conversation about architectural fit, not just coverage.
Flake quarantine with no expiry becomes quarantine list grows forever.

What happens: Quarantined tests accumulate. After six months, 30 tests are quarantined. Nobody remembers why. The pipeline is "passing" but the quarantine project is a graveyard of ignored signals.

The fix: Hard expiry enforced by CI. A script reads the tag and the date it was added (stored in a comment or a JSON sidecar). Tests past their deadline fail the quarantine project loudly, forcing a delete or fix decision.

Terms used.

The Playwright assertion that captures a screenshot, stores or compares against a named baseline, and fails on pixel differences exceeding the configured tolerance. The first run writes the baseline; all subsequent runs compare.

Baseline
The committed reference screenshot that toHaveScreenshot compares against. Baselines are first class code artifacts, they belong in git, they are reviewed in PRs, and they are regenerated intentionally, not automatically.

mask
An option on toHaveScreenshot accepting an array of Locator objects whose bounding boxes are painted over with a solid color before comparison, preventing dynamic content from causing spurious diffs.

stylePath
An option that injects a CSS file into the page before the screenshot fires. Used to freeze animations and transitions that does not cover.

The default mode for toHaveScreenshot, Playwright pauses CSS animations and transitions to a fixed state before capture.

threshold
A per pixel color difference tolerance (0, 1, default 0.2) used by the pixelmatch comparator. Lower is stricter.

maxDiffPixels
An absolute count of pixels that may differ before the comparison fails. Unset by default. Use a small, explicit value rather than a large suppression number.

snapshotPathTemplate
A config option that controls where baseline files are stored. Supports tokens like, enabling per OS, per browser baseline directories.

The official npm package that integrates the axe core accessibility engine with Playwright. Exports AxeBuilder, a chainable class for scoping and running accessibility scans.

AxeBuilder
The main class from. Instantiated with, configured with chained methods (, ), and run with.

The method that injects axe core into the page and runs the full scan. Returns an AxeResults object containing violations, passes, incomplete, and inapplicable arrays.

Scopes the axe scan to rules matching specific WCAG tags (e.g., ). Without this, axe runs all rules including experimental ones.

violations
The AxeResults array you assert against. Each entry has id (rule name), impact (minor moderate serious critical), description, and nodes (the affected DOM elements).

Speed budget
A hard time limit for how long the E2E suite may take in CI. Functions as a forcing function: when adding tests would breach the budget, the team must decide whether to shard more or challenge the test's placement in the pyramid.

Flake quarantine
A defined process for isolating tests that intermittently fail: tagging them, removing them from the blocking pipeline, assigning an owner, and enforcing a fix or delete deadline.

Test pyramid
The layered model where unit tests are the wide base (many, fast, cheap), integration tests are the middle, and E2E tests are the narrow apex (few, slow, expensive). E2E tests belong at 5, 10% of total test count.

snapshotDir
A config option (alternative to snapshotPathTemplate) that sets the root directory for all screenshot baselines.

pixelmatch
The image comparison library Playwright uses internally for toHaveScreenshot. Compares images pixel by pixel in YIQ color space.

Going deeper.

You have now completed the full Playwright curriculum. The logical next studies branch in three directions:

1. Component testing (experimental boundary). Playwright's component testing ( and its equivalents for Vue, Svelte) mounts individual components in a real browser without a full application stack. As of 2025, 2026 this feature is marked experimental, check the current Playwright docs for stability status and API surface before adopting it in production. It sits between unit and E2E in the pyramid and is worth watching.

2. Deeper accessibility engineering. axe core catches automated detectable violations, roughly 30, 40% of WCAG issues. The rest require manual audits, user testing with assistive technology, and keyboard navigation walkthroughs. The WCAG 2.1 specification and the ARIA Authoring Practices Guide are the primary references. Playwright can drive keyboard navigation tests  and focus assertions.

3. Observability and analytics. Tools like Currents and Playwright's built in blob reporter with merge give you per test flake rates, duration trends, and CI cost attribution over time. At scale, the ownership policy is only as strong as the data feeding it. Connecting your suite to an observability layer closes the loop between policy and reality.

Bridge to what you've built. You started in rung 1 with a single recorded test and a fuzzy understanding of what "the runner" meant. You now have a mental model that spans the full stack: out of process execution, auto waiting, role locators, fixture composition, page objects, network control, auth reuse, parallel sharding, trace driven debugging, visual regression, accessibility gating, and the organizational policy that keeps it all honest. The suite is only as good as the culture around it. Write the policy. Hold the budget. Trust the gate.


Part 15. Debug.

Playwright: Debugging at Staff Level.
How an E2E suite actually fails, the order you look at things, and when a staff engineer stops root causing a flake and stabilizes the build instead.

Debugging Playwright is rarely about a broken assertion. The assertion is almost always right, the app was in the wrong state when it ran, or the test raced the app, or the CI machine behaved differently than your laptop. The whole discipline is separating test bug from app bug from environment, fast, under a red build with a team watching. This is the playbook.

How this layer fails.

E2E failures cluster into a small number of characteristic shapes. Name the shape and you've halved the work.
The race (auto wait defeated). The test acted before the app settled. Usually because someone reached past auto waiting, a waitForTimeout, a captured element handle that went stale, or an assertion on a value that hadn't arrived. The symptom is intermittence: green locally, red under CI load, because load stretches the timing window the test was silently depending on.
State leak between tests. A test passes alone and fails in the suite, or passes in one order and fails in another. Something outlived its test, a seeded row not cleaned up, a shared login mutated, localStorage bleeding across a context that wasn't actually fresh. The tell is order dependence and parallelism dependence.
CI only failure. Green on every laptop, red in CI. The cause is almost always environmental: fewer cores stretching timing, a different renderer producing different pixels or fonts, missing seed data, or a different base URL. The trap is trying to fix it locally, where it will never reproduce.
The locator that drifted. The DOM refactored and a brittle selector silently now matches the wrong element, or matches two and throws strict mode. Symptom: a test that "suddenly" fails after a UI change that "shouldn't" have touched it.
Actionability stall. An action times out because one of the five gates (attached, visible, stable, enabled, receives pointer/keyboard events) never opened, an overlay eating clicks, an element mid animation never going stable, a button disabled longer than expected.
Visual diff noise. toHaveScreenshot reds out over anti aliasing, a blinking cursor, a live timestamp, or a renderer difference, a test failure masquerading as a regression.
The genuine app bug. The rarest and most valuable: the test is right, the app is wrong. Every triage move below exists partly to reach this verdict quickly, because it's the one failure that must not be retried away.

The triage sequence, the first 15 minutes.

The order is deliberate. Each step is chosen to cheaply rule out a whole failure class before you spend on the next.
Read the trace at the failing action, first, always. Open the retry trace from CI, scrub to the failed step, and look at the DOM snapshot: was the expected element there at all? This single look splits your world in two, "the element was missing/wrong" (race, state, locator) versus "the element was there but the assertion still failed" (app bug or visual). You do this first because it's the cheapest question that eliminates the most possibilities.
Check the network waterfall at that same instant. Was a request still pending when the test acted? A pending XHR under the failed action is the fingerprint of a race, the test outran the data. This is second because it's the most common root once you know the element was missing, and the trace already has it open in front of you.
Ask "does it fail alone?" Run just this test in isolation. Passes alone, fails in suite becomes state leak or isolation defect, and you've localized to between test rather than within test. Fails alone too becomes the bug is in this test's own logic or its locators. This is third because it cleanly forks race vs leak, which need completely different fixes.
Ask "does it fail locally?" If it only dies in CI, stop trying to fix it locally and pivot to environment: cores, renderer, seed data, base URL. This is fourth because it's the fork that most often gets skipped, people burn an hour reproducing locally what is structurally a CI only condition.
Only now, read the assertion itself. If the element was present, the network was quiet, it fails in isolation, and it fails everywhere, now you're likely looking at a real app bug. You saved this for last precisely because it's the least likely and the most expensive conclusion to jump to.

Localizing the fault, cutting the search space in half.

The search space in E2E is rarely "which line", it's which dimension. Bisect the dimension, not the code.
Bisect isolation with under parallelism. Run the suspect concurrently and repeatedly. If it only fails when repeated in parallel, the fault is shared state or a non fresh context, you've cut out the test's own logic entirely.
Bisect ordering. If a test fails only after a specific sibling, the two share something. Run them as a pair, then swap the order. A test that fails only in one order has a between test dependency; that halves your suspects to "what does the earlier test leave behind."
Bisect environment by the CI/local fork. The process.env.CI split is a bisection: reproduce locally vs reproduce in CI only is the single biggest cut you can make, because it separates every timing/renderer/seed cause from every logic cause.
Bisect the mock boundary. Uncertain whether the flake is your test or the backend? Put the network under and a fixed response. Flake vanishes becomes the backend (or the network to it) was the variable. Flake persists becomes it was always your test. (See L06: network interception and mocking.)
Bisect the locator. Drop the failing locator into UI mode or the Inspector's live field and watch what it matches on the real DOM. Matches nothing, matches two, or matches the wrong node, each is a different fix, and you see which in seconds instead of inferring it.

The hard bugs.

The classics that eat afternoons, and how a staff engineer corners each.

The CI only heisenbug. Green a hundred times locally, red one time in ten in CI. It vanishes the moment you try to watch it, because headed/stepped debugging destroys the timing that causes it. Corner it by not watching it: rely on the trace as your only witness, and read the network waterfall for the race the CPU starved runner exposed. Then reproduce the condition, not the failure, run under artificially constrained parallelism to squeeze the timing window until it fails on demand.

The order dependent leak. Test C fails, but only after B, and only sometimes. The instinct is to debug C; the bug is in what B left behind, a seeded entity, a mutated shared login, storage that crossed a context boundary. Corner it by trusting isolation as the invariant: every test must own a fresh context and clean up its own data via fixtures with guaranteed teardown. Reproduce by running the pair in order under; fix by moving the shared thing into a properly scoped fixture, not by adding a beforeEach patch. (See L04: fixtures and test isolation.)

The waitForTimeout time bomb. A hard coded sleep passed for months, then started flaking when the app got 200ms slower or CI got busier. It's a bomb because it's invisible until timing shifts. Corner it by treating every waitForTimeout as a defect on sight, replace it with a web first assertion that polls for the actual condition the sleep was standing in for (toBeVisible, toHaveText), so the test waits for the real signal instead of a guessed duration. (See L02: architecture and auto waiting.)

The visual diff phantom. toHaveScreenshot reds out and everyone assumes a regression. The DOM is identical; the difference is a blinking caret, a live clock, font anti aliasing, or the CI renderer differing from the machine that made the baseline. Corner it by removing the variability at the source: mask dynamic regions with the mask option, disable animations globally, and generate baselines in CI so they match the CI renderer. A visual diff that can't be explained by a real DOM change is almost always the harness, not the app. (See L10: visual, accessibility, and suite ownership.)

The strict mode ambush after a refactor. A UI change adds a second element matching an old locator; the test throws "resolved to N elements." It reads like a new bug in unrelated code. Corner it in the Inspector's live locator field, see both matches on the real page and write a filter or a more specific role/label query that keeps the intended one. Never paper it over with; that just relocates the ambush to the next refactor. (See L03: locators and web first assertions.)

False trails.

Symptoms that reliably point people at the wrong cause.
"It passed on retry, so it's fine." No, it's a live flake you've hidden. The retry absorbed the instability; the root cause is untouched and will surface again, usually louder. Watch the flaky count, not the pass count.
"It fails locally too, so it's not environmental." Sometimes your local machine happens to reproduce the CI timing, which fools you into a logic hunt when the real variable is still load or renderer. Confirm the mechanism in the trace before committing to "it's the code."
"The assertion is wrong." The assertion is the least likely culprit. Nine times in ten the assertion is correct and the app was in the wrong state when it ran. Suspect the state before you suspect the check.
"The last code change broke it." A test that starts flaking right after a deploy often had a latent waitForTimeout or brittle locator that the change merely tipped over by shifting timing or markup slightly. The change exposed the bug; it didn't author it. Fix the fragile test, not just the change.
"It's a Playwright bug." Almost never. Auto waiting, isolation, and the tooling are mature; when they seem wrong, you're usually reaching past them, a stale handle, a defeated wait, a non fresh context. Exhaust your own test before blaming the framework.

When to stop debugging.

A staff engineer knows root causing a flake and keeping the pipeline moving are two different jobs, and doesn't confuse them.

Mitigate first when the build is blocking the team. If a flaky test is reddening main and stalling everyone's merges, you do not root cause in the critical path. You quarantine it, move it into a known flaky holding area so it stops gating merges, file the ticket, and root cause on your own clock. A quarantine process that a new engineer can follow without asking is itself a suite ownership deliverable, not an admission of defeat. (See L10: visual, accessibility, and suite ownership.)

Rollback first when the app is the suspect. If your triage points at a genuine app regression rather than a test defect, the E2E suite has done its job, the decision leaves the test harness and becomes a release call. Stabilize by reverting the suspect change, then diagnose against the reverted safe baseline.

Preserve evidence while you stabilize. The cardinal rule: never mitigate in a way that destroys the witness. Before you quarantine or revert, make sure the failing run's trace, HTML report, video, and screenshots are captured as artifacts, because the moment the CI runner is gone, so is every unsaved trace, and you'll be reproducing from nothing. Quarantine the gating, not the evidence: the test keeps running and recording in the holding area; it just stops blocking merges. That way you buy the team a green build and keep the forensic trail you need to actually fix it. (See L09: traces, debugging, and flake elimination.)

The judgment line: root cause in the critical path only when the fix is cheaper than the mitigation. A one line brittle locator fix you're sure of, just fix it. A murky CI only heisenbug with the whole team blocked, quarantine, preserve, and diagnose off the critical path. Confusing "I can eventually understand this" with "I should understand this right now, while everyone waits" is the most expensive mistake in suite ownership.

See also.
Tools, the instruments this playbook drives.
Concepts ladder, the route from first test to owning the suite.
L09: traces, debugging, and flake elimination, the deep flake elimination method./debugging/ index.md, systematic debugging that generalizes beyond E2E./testing in ci/ index.md, where these failures actually bite./integration e2e testing/ index.md, E2E's place in the broader test strategy.


Part 16. Tools.

Playwright: Tools.
The staff engineer's instrument panel for an E2E suite, what each tool answers, how to actually wield it, and what it can't tell you.

Playwright ships more first party debugging surface than any other browser automation stack: a Trace Viewer, a UI mode, an Inspector, a code generator, and an HTML report, all in the one npm install. The junior mistake is to know these exist. The staff move is to know which one answers which question, to have the expensive ones already instrumented before the red build, and to know the exact question each tool refuses to answer. This page is that instrument panel.

The toolbox at a glance.

Core tools, deeply.

Trace Viewer, the flight recorder.

What it is. A self contained, offline viewer over a trace.zip that captures, for every action step: a full DOM snapshot (not a screenshot, a real, inspectable DOM you can hover and select in), the action timeline, the network waterfall, console logs, and the source location that issued the action. You open it with or straight from the HTML report.

How a staff engineer actually uses it. Not as a screenshot viewer, as a time machine for state. The tutorial reads the timeline top to bottom. You jump straight to the failing action, freeze there, and ask three questions in order: was the element I expected actually in the DOM at that instant (scrub the snapshot), was the network still in flight (read the waterfall for a pending XHR the test raced), and did the console throw something the app swallowed. The DOM snapshot is the payload, because it lets you distinguish "my locator was wrong" from "the element genuinely wasn't there yet," which are the two roots under most failures.

One power move. Set capture to in CI. The first attempt runs untraced and cheap; the moment a test fails and retries, Playwright records a full trace of the retry. You pay the tracing cost only on the tests that actually misbehave, and you get a forensic artifact for every one of them without drowning your storage in traces of green tests.

Its blind spot. A trace shows you what happened, never why the environment made it happen. If the flake is a CI machine under CPU pressure stretching animation timing, or a renderer specific font difference, the trace shows the symptom (the element wasn't stable in time) but not the cause (the box was thrashing). It also can't show you a failure it wasn't capturing, an untraced first attempt that flaked and then passed on retry leaves you with a green trace and no evidence.

UI mode, the authoring cockpit.

What it is. opens a watch mode cockpit: pick tests, run them, watch each action execute against a live DOM snapshot timeline, and re run automatically on save. It's the Trace Viewer's live sibling, the same rich per action view, but for tests you're actively writing.

How a staff engineer actually uses it. As the default authoring loop, replacing the edit save squint cycle. You keep the failing action selected, edit the spec, and watch the timeline redraw on save. The reason this matters at staff level isn't speed, it's that the live DOM snapshot at each step makes you write locators against reality instead of against what you assume the markup is, which is where brittle selectors are born.

One power move. Use the locator pick affordance in UI mode to hover the rendered page and have it surface the role based locator for that element, then paste that into your spec instead of hand authoring a CSS path. You get the locator Playwright itself would choose, which is the one most likely to survive a refactor.

Its blind spot. It's a local, headed, single machine tool. It tells you nothing about how the test behaves under CI parallelism, on the CI renderer, or when it's competing with a dozen workers for CPU. A test that's rock solid in UI mode can still be your worst CI flake.

Playwright Inspector, the single action microscope.

What it is. Launched via the environment variable, the Inspector runs the test headed with timeouts effectively disabled, lets you step action by action, edit and try locators live against the real page, and, critically, shows the actionability log for the action that's stuck.

How a staff engineer actually uses it. When one action hangs and you don't know which of the five actionability checks it's failing. The Inspector tells you the element is, say, present and visible but not stable because it's mid animation, or present but not receiving pointer events because an overlay is intercepting the click. That log turns "the click times out" from a guess into a diagnosis. You reach for it when the Trace Viewer has told you that an action failed and you need to know which actionability gate rejected it.

One power move. Paste a candidate locator into the Inspector's live locator field and watch it highlight matches on the real page in real time, this is how you resolve a strict mode "resolved to N elements" violation without blindly slapping on. You see the two matches and write a filter that keeps the right one.

Its blind spot. By design it disables timeouts and runs headed and slow, so it destroys the very timing conditions that cause most flakes. It's the right tool for logic and locator bugs, and the wrong tool for a race, because stepping through slowly makes the race vanish.

Codegen, the locator oracle.

What it is. opens a browser, records your clicks and types, and emits runnable test code using the recommended role based locators.

How a staff engineer actually uses it. Not to generate whole tests to keep, recorded tests are shapeless and assertion free. You use it as a locator oracle: interact with the one element you're fighting and read the locator codegen chose. It encodes Playwright's own priority order (getByRole, getByLabel, getByText, down to getByTestId as the escape hatch), so it's a fast way to get the resilient locator for a tricky widget without reasoning through the ladder by hand. Then you hand edit into a properly named test with explicit web first assertions.

One power move. Point codegen at a component you suspect has poor accessibility semantics. If codegen can only produce a locator by falling back to getByTestId or a raw CSS path, that's a signal the element lacks an accessible role or label, a real a11y finding surfaced as a side effect of writing a test.

Its blind spot. It records actions, not intent, and never writes an assertion. A codegen script "passes" while asserting nothing, it proves the actions ran, not that the app did the right thing. Shipping raw codegen output is how suites end up green and worthless.

The HTML report, the shared truth.

What it is. The default reporter: a browsable report of every test in the run, pass/fail, per action timeline, and attached traces/videos/screenshots. In a sharded CI run you produce binary blob reports per shard and merge them  into one HTML report.

How a staff engineer actually uses it. As the team's single source of triage truth, uploaded as a CI artifact on every run. The discipline is that nobody debugs from raw CI log scrollback, they open the report, find the red tests, and click into the attached trace. At staff level you own the pipeline that guarantees this artifact exists after a failure, because a failure with no uploaded report is a failure you have to reproduce from scratch.

One power move. In sharded CI, have each shard emit the blob reporter and merge them post run into a single HTML report. The team sees one unified view across all machines instead of hunting through per shard logs to reassemble what happened.

Its blind spot. It's a summary of what the run recorded. If tracing was off for a test, the report shows the red X with nothing behind it. The report is only ever as forensic as your capture policy allowed.

and retries, the stability proof.

What it is. runs each selected test N times in one invocation; retries re runs a failed test up to N times before declaring it failed.

How a staff engineer uses it. These are opposite tools that look similar. is your proof of a fix, after you root cause a flake, you run it 20x locally and in CI to earn the right to call it stable. Retries are a production shock absorber, they keep one unlucky timing blip from reddening the whole build. The staff discipline: retries mask flakes, so a test that only ever passes on retry is not fixed, it's hidden. Watch the "flaky" count in the report, not just the pass count.

One power move. Reproduce a suspected state leak by running the ordering sensitive tests with under full parallelism. If a test passes alone but fails when repeated concurrently, you've localized the bug to shared state or isolation, not to the test's own logic.

Its blind spot. Neither tells you why. They quantify instability and absorb it; they never diagnose it. A green run proves stability under the conditions you ran it in, repeat it on the CI renderer under load before you trust it against prod CI.

Choosing under pressure.

"A test failed only in CI and I can't reproduce it locally." Trace Viewer first, every time. Download the retry trace from the CI artifact, scrub to the failing action, read the DOM snapshot and network waterfall. Don't touch your local machine until the trace has told you whether it's a timing race, a state leak, or a genuine app bug, your local run reproduces none of those.

"One action hangs and I don't know why." Inspector. Step to the stuck action and read the actionability log, it names which of the five gates (attached, visible, stable, enabled, receives events) is rejecting. That's a diagnosis in seconds versus an afternoon of guessing.

"My locator matches the wrong element / throws strict mode." UI mode or the Inspector's live locator field. You need to see what matches on the real page. Codegen as backup to learn the locator Playwright would have chosen.

"Is this flake actually dead?" under parallelism, locally then in CI. Green once is not fixed. Earn the "stable" claim with volume, and watch the flaky count, not just pass/fail.

Setup that pays rent.

The incident is not the time to add logging. Everything here is configured before the red build so that when it comes, the evidence already exists.
in CI, from day one. The single highest leverage line in your config. It means every CI failure arrives with a forensic trace attached, at near zero cost on green runs. Adding tracing after a flake means waiting for it to recur, often days.
Upload the HTML report and traces as CI artifacts unconditionally on failure. A failure whose report evaporated with the runner is a failure you must reproduce from nothing. Wire the artifact upload so it runs even when the test step fails.
Set retries for CI (via the process.env.CI flag) but surface the flaky count. Retries keep the build honest against one off blips; the flaky count keeps you honest about tests that only pass on the second try. Both, not just the first.
Standardize storageState from an auth setup project before you have many tests. Retrofitting session reuse across a large suite is painful; building on it from the start means no test ever logs in through the UI, and every trace is shorter and clearer for it. (See L07: auth and session reuse.)
Generate visual baselines in CI, not locally. The CI renderer differs from your laptop's; a baseline captured locally will diff forever against the CI machine. Decide the baseline update procedure and where baselines are generated before the first toHaveScreenshot lands. (See L10: visual, accessibility, and suite ownership.)
Disable animations globally in the test config. Mid flight animations are a top cause of "not stable" actionability failures and of visual diff noise. Killing them once, centrally, removes a whole class of flake before you ever hit it.

See also.
Debugging at staff level, the playbook these tools feed into.
Concepts ladder, the route from first test to suite ownership.
Dictionary, every term used here, defined.
L09: traces, debugging, and flake elimination, the deep lesson on the Trace Viewer and flake method./debugging/ index.md, general debugging discipline that generalizes past Playwright./testing in ci/ index.md, where this suite lives and runs.


Part 17. Dictionary.

Playwright, End to End Testing: Dictionary.

An exhaustive, alphabetically sorted glossary of Playwright terms of art. One bolded term per entry, 1, 3 sentences, with brief examples where they add clarity. Verified against Playwright documentation as of June 2026.

A.

Accessibility scan, the practice of running an automated audit of ARIA roles, labels, and contrast within a Playwright test, typically via a third party library such as combined with. The audit catches violations like missing alt text or insufficient colour contrast that Playwright's built in assertions do not cover. Example: after mounting a component.

Actionability checks, a set of pre conditions Playwright verifies before executing any interaction (click, fill, press, etc.). The element must be attached to the DOM, visible, stable (not animating), enabled, and, for clicks, not obscured by another element. If checks do not pass within the timeout, the action throws; you never need manual waitForElement guards before.

Auto fixture, a fixture declared with that is set up for every test in its scope automatically, without the test function needing to declare it in its parameter list. Useful for cross cutting concerns like resetting a database or injecting console error listeners. Declared via the tuple syntax.

Auto waiting, Playwright's default behaviour of polling until an element or condition becomes ready before acting on it. Every action and every web first assertion retries internally until it succeeds or the configured timeout expires. Auto waiting eliminates the need for explicit sleep/waitForTimeout calls in the vast majority of tests.

axe core, an open source accessibility rules engine maintained by Deque Systems. Playwright does not ship built in accessibility assertions; is the officially recommended integration. It exposes and throws detailed violation objects. See the Playwright accessibility guide for current setup instructions.

B.

Baseline snapshot, the reference image Playwright stores on disk the first time or runs. Subsequent runs compare the live capture pixel by pixel against this baseline; failures indicate visual regressions. Baselines are committed to source control and updated intentionally with.

blob reporter, a reporter format  that serialises a test run's complete results, including attachments, screenshots, and traces, into a single binary archive. Blob reports are the primary format for distributed CI sharding: each shard writes its own blob, and combines them into a final HTML or other report. The output file path can be overridden via the outputFile option or the PLAYWRIGHT BLOB OUTPUT FILE environment variable.

Browser, a Playwright object representing a single launched browser process (Chromium, Firefox, or WebKit). A Browser spawns one or more BrowserContext instances; it is not created directly in Playwright Test, the framework manages it via the browser built in fixture. Call to release the process.

BrowserContext, an isolated browsing session within a Browser, analogous to an incognito profile. Each context has its own cookies, localStorage, sessionStorage, cache, and permissions. Playwright Test creates a fresh BrowserContext for every test by default, achieving test isolation without launching a new browser process. Multiple contexts can run concurrently inside one browser.

C.

Chaining locators, composing a child Locator from a parent Locator by calling on it, narrowing the search scope. Example: finds all elements only inside the matched list. Chaining avoids ambiguous global queries and keeps selectors readable.

CI matrix, a CI configuration (e.g., GitHub Actions ) that fans out Playwright runs across combinations of browser, OS, or shard index. A typical matrix runs Chromium + Firefox + WebKit and may add Windows/macOS rows. Each cell is an independent job; reassembles shard results into one report.

codegen, Playwright's built in code generation tool, which opens a browser and records user interactions as Playwright test code in real time. The generated code uses robust locators (getByRole, getByLabel, etc.). As of recent versions codegen also has a button for picking elements to generate aria snapshot assertions.

Component object, an extension of the Page Object Model pattern where a class encapsulates a reusable UI component (e.g., a modal, a data table) rather than a whole page. The class holds locators and methods specific to that component and can be composed into page objects. This keeps large POMs from becoming monolithic.

Component testing, an experimental Playwright feature ( packages) that mounts individual framework components (React, Vue, Svelte, etc.) into a real browser for isolated testing. It provides a mount fixture; the underlying page and context fixtures are reused across tests in the same worker for speed. Check for current framework support.

D.

describe block, a grouping that organises related tests and allows scoped beforeAll/afterAll/beforeEach/afterEach hooks. Describe blocks can be nested. overrides parallelism just for that group.

E.

expect, the assertion entry point in Playwright Test, imported from. Calling gives access to all matchers. For Locator and Page values, expect automatically uses web first (async, retrying) matchers; for plain values it behaves synchronously like Jest. Example.

F.

filtering locators, narrowing a Locator that matches multiple elements using. Example: returns only list items containing that text. Filtering composes with chaining and is preferred over index based access.

fixture, a named, automatically managed dependency injected into test functions via their parameter list. Playwright Test's built in fixtures include page, context, browser, browserName, request, and baseURL. Custom fixtures are defined with. Fixtures handle setup and teardown deterministically and support scoping, composition, and parallelism.

flake / flaky test, a test that passes and fails non deterministically without code changes, usually due to timing issues, external state, or overly specific selectors. Playwright's auto waiting and web first assertions eliminate most flake, but network latency or shared test state can still cause it. Common mitigations: increase timeout, isolate state via fixtures, use, and track with a test quarantine.

fullyParallel, a playwright.config.ts option  that runs individual tests, not just test files, in parallel across workers. By default, Playwright parallelises at the file level (all tests in a file run sequentially in one worker). fullyParallel spreads tests from a single file across workers, balancing load for large suites.

G.

getByLabel, a locator strategy that finds a form control associated with a element whose text matches. It resolves both explicit for/id associations and implicit wrapping. Preferred over CSS for form inputs because it mirrors how screen reader users navigate.

getByRole, the highest priority locator strategy, querying the ARIA accessibility tree by role (e.g., ) and optional attributes like name, exact, checked, level. It is the most robust selector because it reflects user visible structure rather than internal DOM details.

getByTestId, locates an element by its attribute (the attribute name is configurable via testIdAttribute in config). Useful when no semantic ARIA role or label is appropriate. Treat as a fallback; prefer getByRole or getByLabel for elements that have semantic meaning.

getByText, finds elements by their visible text content. The match is substring by default; pass for a full string match. Useful for asserting non interactive text, but getByRole is preferred for interactive elements because text alone may match multiple nodes.

getByPlaceholder, locates an or by its placeholder attribute text. Handy when an input has a placeholder but no associated label.

global setup, one time logic that runs before any test in the entire suite. The modern recommended approach is a setup project with project.dependencies; the legacy approach uses in config. The setup project approach is preferred because it integrates with the HTML report, allows traces, and supports fixtures.

H.

HAR file, an HTTP Archive file (JSON format) capturing all network requests and responses during a session. Playwright can record HAR via /, or via. Replaying a HAR during tests mocks the network without a live server.

headed mode, running tests with a visible browser window ( CLI flag or in config). Used during local debugging to watch tests execute; slows down CI. Playwright Inspector and PWDEBUG also trigger headed mode.

headless mode, the default: browsers run without a visible GUI, consuming less memory and CPU. All browsers Playwright supports (Chromium, Firefox, WebKit) operate headlessly; Chromium uses a dedicated headless implementation distinct from the legacy Chrome flag.

HTML reporter, Playwright's built in test reporter  that generates a self contained, interactive HTML site showing pass/fail status, timings, retries, screenshots, videos, and embedded Trace Viewer links. Generated in the directory by default. Run to serve it locally.

L.

Locator, the core abstraction for referencing page elements. A Locator is a lazy, auto retrying handle to one or more elements matching a selector, it does not query the DOM until an action or assertion is performed. Unlike element handles, locators survive navigation and re renders. All user facing locator strategies (getByRole, getByLabel, etc.) return a Locator.

M.

masking, a toHaveScreenshot / toMatchSnapshot option that blacks out specified regions before comparison, suppressing noise from dynamic content such as timestamps, ads, or user avatars. Pass to the screenshot options. Masked pixels are replaced with a solid colour (magenta by default) in both baseline and live captures.

merge reports, the CLI command  that aggregates multiple blob report archives, typically one per CI shard, into a single unified report. Run after all shards complete, pointed at a directory containing their blob files.

P.

page, the primary built in fixture in Playwright Test: a Page object representing a single browser tab, isolated inside a fresh BrowserContext per test. It is the entry point for navigation, interaction, locators, and network control.

page.route, intercepts network requests matching a URL pattern or glob and lets the test handler them: abort, fulfill with mock data, or pass through. Example. Interception applies only to the current page; use for context wide interception.

page.waitForResponse, waits for a network response matching a URL, glob, or predicate and returns the Response object. Useful for synchronising test actions with XHR/fetch calls. Example, note the await pattern where waitForResponse is called before the triggering action.

page.waitForTimeout, pauses test execution for a fixed number of milliseconds. This is an explicit, unconditional sleep and is considered a code smell in almost all cases, prefer auto waiting locator actions or waitForResponse/waitForURL. Legitimate uses are rare (e.g., waiting for a CSS animation with no observable DOM change).

Page Object Model (POM), a design pattern where each page (or significant section) of the application is represented by a class that encapsulates its locators and user action methods. Tests call methods like rather than embedding locator details inline. This centralises selector maintenance and improves test readability.

project, a named test configuration block inside the projects array of playwright.config.ts. Each project can specify a browser, device emulation, base URL, extra options, and dependencies. Projects are the unit of parallelism across browsers and environments; a single run executes all projects unless filtered.

project dependencies, the field on a project that ensures the named project's tests complete successfully before the dependent project begins. Used to sequence a setup project (auth, seeding) before functional tests. If setup fails, dependent projects are skipped.

PWDEBUG, an environment variable  that launches tests in debug mode: the browser is headed, timeouts are disabled, and Playwright Inspector opens automatically. instead makes a playwright helper object available in the browser's DevTools console for ad hoc selector queries.

R.

request interception, catching outgoing HTTP requests before they reach the network, using or. The handler receives a Route object and can call, or (optionally with overridden headers, body, etc.). Used for mocking APIs, simulating errors, and blocking analytics calls.

retries, automatic re execution of a failed test. Configured globally  or per test/describe. On each retry Playwright records a fresh trace (when is set). Retries help catch genuine network flake but should not substitute for fixing deterministic failures.

route fulfillment, responding to an intercepted request with synthetic data via. is a convenience shorthand that sets the correct and serialises the object. Fulfilling short circuits the network entirely; the browser receives the mock response as if from the server.

routeFromHAR, /, replays recorded HTTP traffic from a HAR file, fulfilling matching requests from the archive instead of hitting the network. Options include url (glob filter) and update (to refresh the HAR from live traffic). Introduced as a first class API to simplify network mocking from recordings.

S.

selector, a string that identifies DOM elements. Playwright supports CSS selectors, XPath, text selectors, ARIA selectors, and React/Vue component selectors (via plugins). Raw selector strings are used internally by Locator; the preferred public API is the semantic locator methods (getByRole, etc.) rather than hand written selector strings.

setup project, a project in playwright.config.ts whose sole purpose is to run prerequisite code (authentication, database seeding) before dependent projects. It is declared with testMatch pointing at setup files and referenced via dependencies on other projects. This is the current recommended replacement for the legacy globalSetup hook.

sharding, splitting a test suite across multiple CI machines using. Each machine runs a subset of tests ( runs the first quarter). Shards write blob reports; combines them. improves shard balance by distributing individual tests rather than whole files.

speed budget, an informal ceiling on how long a test suite is allowed to take, used to guide decisions about parallelism, sharding, and which tests belong in E2E vs. unit/integration layers (the test pyramid). If the E2E suite exceeds the budget, common remedies are adding shards, increasing workers, or moving slower tests to component/unit level.

storageState, a JSON snapshot of cookies, localStorage, and sessionStorage captured via. Saved state can be passed to BrowserContext creation options  to restore a logged in session without re running login UI flow in every test. The storageState fixture can be overridden per project for multi role suites.

strict mode, Playwright's default behaviour for locators: if a locator resolves to more than one element at the moment an action is performed, it throws a "strict mode violation" error rather than silently acting on the first match. This prevents tests from accidentally passing against the wrong element. Opt into a multi element locator intentionally with or.

T.

teardown project, a project configured to run after other projects complete, used for cleanup (removing test data, revoking tokens). Declared by setting on the project that should trigger it. The teardown project runs even when tests fail, mirroring finally semantics.

test fixture, see fixture. Specifically in Playwright Test, "test fixture" denotes a test scoped fixture (the default scope): it is set up fresh before each test and torn down immediately after, regardless of pass or fail.

test isolation, the property that each test begins from a clean, independent state with no residual side effects from previous tests. Playwright achieves this primarily via per test BrowserContext creation. Additional isolation strategies include resetting database state in beforeEach, using storageState files, and avoiding shared mutable variables across tests.

test pyramid, a mental model for balancing test types: many unit tests at the base (fast, cheap, isolated), fewer integration/component tests in the middle, and a lean set of E2E tests at the top (slow, expensive, end to end). Playwright occupies the top layer; over investing there slows feedback loops. Speed budgets enforce this balance.

test quarantine, the practice of tagging known flaky or temporarily broken tests so they are excluded from blocking CI while still being tracked. Playwright has no built in quarantine command, but teams implement it via, conditional exclusions, or third party reporters that mark tests as quarantined. The goal is to prevent one broken test from blocking everyone else while the root cause is investigated.

test.extend, the API for creating a new, extended test object that adds or overrides fixtures. The returned test is used in spec files exactly like the built in test. Example. Compose multiple extends to layer fixtures from different modules.

timeout, the maximum time (ms) Playwright waits before giving up on an action or assertion. There are four distinct timeout layers: actionTimeout (per action), navigationTimeout (per navigation), expect.timeout (per assertion), and test.timeout (total per test). Each has a separate default and can be overridden globally in config or locally per call.

toHaveScreenshot, a visual regression assertion that captures the current pixel state and compares it to a stored baseline. Options include threshold (per pixel colour tolerance), maxDiffPixels, maxDiffPixelRatio, mask, and stylePath (inject custom CSS before capture). The first run creates the baseline; subsequent runs diff against it.

Trace Viewer, a rich debugging UI (accessible at trace.playwright.dev or via ) that replays a recorded trace file. It shows a timeline of actions, DOM snapshots before and after each action, network log, console messages, and source location. Traces are the primary post mortem tool for CI failures.

trace on first retry, the recommended CI tracing strategy: in playwright.config.ts records a trace only when a test is retried (i.e., it failed once). This avoids the overhead of recording traces for every passing test while ensuring a trace is always available for any test that flaked or failed.

U.

UI mode, an interactive test runner  that provides a split pane interface: test list on the left, live Trace Viewer on the right. Tests can be run individually, filtered, and watched for file changes. Introduced as a local development alternative to the CLI for iterative test authoring.

V.

visual regression, a class of test that catches unintended UI changes by comparing screenshots over time. In Playwright, toHaveScreenshot is the primary mechanism. The workflow: commit baseline images, run tests in CI, review pixel diffs on failures, and update baselines intentionally when changes are approved. Masking and reduce noise.

W.

waitForResponse, see page.waitForResponse.

waitForTimeout, see page.waitForTimeout.

web first assertion, any assertion that automatically retries until the condition is met or the timeout expires, rather than checking the DOM state only once. Examples: toBeVisible, toHaveText, toHaveValue, toBeChecked. Web first assertions are the primary mechanism for synchronising tests with async UI state without explicit waits.

WebSocket mocking, intercepting WebSocket connections via (available in recent Playwright versions). The handler can send messages to the client, intercept client messages, or close the connection, enabling full offline testing of real time features without a live server.

worker process, an OS process spawned by Playwright Test to run a subset of tests. Workers are independent; each starts its own browser instance. Playwright reuses a worker across multiple test files when possible to amortise browser startup cost. The number of workers is controlled by workers in config (defaults to half the CPU cores) or via on the CLI.

worker scoped fixture, a fixture declared with that is set up once per worker process and shared across all tests running in that worker. Useful for expensive resources like authenticated BrowserContext or database connections that are safe to share. Torn down when the worker exits, not between tests.

X / Z.

XPath selector, a selector string beginning with or that Playwright evaluates against the DOM. XPath can express relationships CSS cannot (e.g., parent traversal), but it is brittle and verbose. Playwright strongly recommends semantic locators (getByRole, etc.) over XPath in almost all cases.

Verify exact option names, default values, and any recently added APIs against the official Playwright documentation at playwright.dev, as the framework releases frequently.
