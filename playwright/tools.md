# Playwright: Tools

> The staff engineer's instrument panel for an E2E suite — what each tool answers, how to actually wield it, and what it can't tell you.

Playwright ships more first-party debugging surface than any other browser-automation stack: a Trace Viewer, a UI mode, an Inspector, a code generator, and an HTML report, all in the one `npm` install. The junior mistake is to know these exist. The staff move is to know which one answers which question, to have the expensive ones already instrumented *before* the red build, and to know the exact question each tool refuses to answer. This page is that instrument panel.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **Trace Viewer** (`npx playwright show-trace`) | "What was the DOM, network, and console doing at the exact step this failed?" | Post-mortem on any failure you can't reproduce locally — above all, CI-only flakes. |
| **UI mode** (`--ui`) | "How does this test behave as I watch it, step by step, and re-run on save?" | Authoring and debugging locally with a tight feedback loop. |
| **Playwright Inspector** (`PWDEBUG=1`) | "Why does *this specific action* not do what I expect — is my locator even matching?" | Live step-through of a single stuck action; editing a locator against the real page. |
| **Codegen** (`npx playwright codegen`) | "What's the role-based locator and action sequence for this flow?" | Seeding a new test, or discovering the locator Playwright would pick for a gnarly element. |
| **HTML report** | "Which tests failed across the whole run, and what's the per-action timeline of each?" | First look after any suite run; the shared artifact the team triages from. |
| **`--repeat-each` / `--retries`** | "Is this test actually stable, or did it pass once by luck?" | Proving a flake is dead; smoking out an intermittent before you trust it. |
| **Video & screenshots** | "What did the user-visible screen look like at failure?" | Quick visual confirmation when a trace is overkill; sharing with non-engineers. |

---

## Core tools, deeply

### Trace Viewer — the flight recorder

**What it is.** A self-contained, offline viewer over a `trace.zip` that captures, for every action step: a full DOM snapshot (not a screenshot — a real, inspectable DOM you can hover and select in), the action timeline, the network waterfall, console logs, and the source location that issued the action. You open it with `npx playwright show-trace <path>` or straight from the HTML report.

**How a staff engineer actually uses it.** Not as a screenshot viewer — as a *time machine for state*. The tutorial reads the timeline top-to-bottom. You jump straight to the failing action, freeze there, and ask three questions in order: was the element I expected actually in the DOM at that instant (scrub the snapshot), was the network still in flight (read the waterfall for a pending XHR the test raced), and did the console throw something the app swallowed. The DOM snapshot is the payload — because it lets you distinguish "my locator was wrong" from "the element genuinely wasn't there yet," which are the two roots under most failures.

**One power move.** Set capture to `trace: 'on-first-retry'` in CI. The first attempt runs untraced and cheap; the moment a test fails and retries, Playwright records a full trace of the retry. You pay the tracing cost only on the tests that actually misbehave, and you get a forensic artifact for every one of them without drowning your storage in traces of green tests.

**Its blind spot.** A trace shows you *what happened*, never *why the environment made it happen*. If the flake is a CI machine under CPU pressure stretching animation timing, or a renderer-specific font difference, the trace shows the symptom (the element wasn't stable in time) but not the cause (the box was thrashing). It also can't show you a failure it wasn't capturing — an untraced first attempt that flaked and then passed on retry leaves you with a green trace and no evidence.

### UI mode — the authoring cockpit

**What it is.** `npx playwright test --ui` opens a watch-mode cockpit: pick tests, run them, watch each action execute against a live DOM snapshot timeline, and re-run automatically on save. It's the Trace Viewer's live sibling — the same rich per-action view, but for tests you're actively writing.

**How a staff engineer actually uses it.** As the default authoring loop, replacing the edit-save-`npx playwright test`-squint cycle. You keep the failing action selected, edit the spec, and watch the timeline redraw on save. The reason this matters at staff level isn't speed — it's that the live DOM snapshot at each step makes you *write locators against reality* instead of against what you assume the markup is, which is where brittle selectors are born.

**One power move.** Use the locator-pick affordance in UI mode to hover the rendered page and have it surface the role-based locator for that element — then paste that into your spec instead of hand-authoring a CSS path. You get the locator Playwright itself would choose, which is the one most likely to survive a refactor.

**Its blind spot.** It's a local, headed, single-machine tool. It tells you nothing about how the test behaves under CI parallelism, on the CI renderer, or when it's competing with a dozen workers for CPU. A test that's rock-solid in UI mode can still be your worst CI flake.

### Playwright Inspector — the single-action microscope

**What it is.** Launched via the `PWDEBUG=1` environment variable, the Inspector runs the test headed with timeouts effectively disabled, lets you step action by action, edit and try locators live against the real page, and — critically — shows the *actionability log* for the action that's stuck.

**How a staff engineer actually uses it.** When one action hangs and you don't know which of the five actionability checks it's failing. The Inspector tells you the element is, say, present and visible but *not stable* because it's mid-animation, or present but *not receiving pointer events* because an overlay is intercepting the click. That log turns "the click times out" from a guess into a diagnosis. You reach for it when the Trace Viewer has told you *that* an action failed and you need to know *which actionability gate* rejected it.

**One power move.** Paste a candidate locator into the Inspector's live locator field and watch it highlight matches on the real page in real time — this is how you resolve a strict-mode "resolved to N elements" violation without blindly slapping on `.first()`. You *see* the two matches and write a filter that keeps the right one.

**Its blind spot.** By design it disables timeouts and runs headed and slow — so it destroys the very timing conditions that cause most flakes. It's the right tool for logic and locator bugs, and the wrong tool for a race, because stepping through slowly makes the race vanish.

### Codegen — the locator oracle

**What it is.** `npx playwright codegen <url>` opens a browser, records your clicks and types, and emits runnable test code using the recommended role-based locators.

**How a staff engineer actually uses it.** Not to generate whole tests to keep — recorded tests are shapeless and assertion-free. You use it as a *locator oracle*: interact with the one element you're fighting and read the locator codegen chose. It encodes Playwright's own priority order (`getByRole`, `getByLabel`, `getByText`, down to `getByTestId` as the escape hatch), so it's a fast way to get the resilient locator for a tricky widget without reasoning through the ladder by hand. Then you hand-edit into a properly named test with explicit web-first assertions.

**One power move.** Point codegen at a component you suspect has poor accessibility semantics. If codegen can *only* produce a locator by falling back to `getByTestId` or a raw CSS path, that's a signal the element lacks an accessible role or label — a real a11y finding surfaced as a side effect of writing a test.

**Its blind spot.** It records actions, not intent, and never writes an assertion. A codegen script "passes" while asserting nothing — it proves the actions ran, not that the app did the right thing. Shipping raw codegen output is how suites end up green and worthless.

### The HTML report — the shared truth

**What it is.** The default reporter: a browsable report of every test in the run, pass/fail, per-action timeline, and attached traces/videos/screenshots. In a sharded CI run you produce binary blob reports per shard and merge them (`npx playwright merge-reports`) into one HTML report.

**How a staff engineer actually uses it.** As the team's single source of triage truth, uploaded as a CI artifact on every run. The discipline is that nobody debugs from raw CI log scrollback — they open the report, find the red tests, and click into the attached trace. At staff level you *own the pipeline that guarantees this artifact exists after a failure*, because a failure with no uploaded report is a failure you have to reproduce from scratch.

**One power move.** In sharded CI, have each shard emit the blob reporter and merge them post-run into a single HTML report. The team sees one unified view across all machines instead of hunting through per-shard logs to reassemble what happened.

**Its blind spot.** It's a summary of *what the run recorded*. If tracing was off for a test, the report shows the red X with nothing behind it. The report is only ever as forensic as your capture policy allowed.

### `--repeat-each` and retries — the stability proof

**What it is.** `--repeat-each=N` runs each selected test N times in one invocation; `retries` re-runs a failed test up to N times before declaring it failed.

**How a staff engineer uses it.** These are opposite tools that look similar. `--repeat-each` is your *proof of a fix* — after you root-cause a flake, you run it 20x locally and in CI to earn the right to call it stable. Retries are a *production shock absorber* — they keep one unlucky timing blip from reddening the whole build. The staff discipline: retries mask flakes, so a test that only ever passes *on retry* is not fixed, it's hidden. Watch the "flaky" count in the report, not just the pass count.

**One power move.** Reproduce a suspected state-leak by running the ordering-sensitive tests with `--repeat-each` under full parallelism. If a test passes alone but fails when repeated concurrently, you've localized the bug to shared state or isolation, not to the test's own logic.

**Its blind spot.** Neither tells you *why*. They quantify instability and absorb it; they never diagnose it. A green `--repeat-each` run proves stability under *the conditions you ran it in* — repeat it on the CI renderer under load before you trust it against prod CI.

---

## Choosing under pressure

**"A test failed only in CI and I can't reproduce it locally."** Trace Viewer first, every time. Download the retry trace from the CI artifact, scrub to the failing action, read the DOM snapshot and network waterfall. Don't touch your local machine until the trace has told you whether it's a timing race, a state leak, or a genuine app bug — your local run reproduces none of those.

**"One action hangs and I don't know why."** Inspector (`PWDEBUG=1`). Step to the stuck action and read the actionability log — it names which of the five gates (attached, visible, stable, enabled, receives events) is rejecting. That's a diagnosis in seconds versus an afternoon of guessing.

**"My locator matches the wrong element / throws strict-mode."** UI mode or the Inspector's live locator field. You need to *see* what matches on the real page. Codegen as backup to learn the locator Playwright would have chosen.

**"Is this flake actually dead?"** `--repeat-each` under parallelism, locally then in CI. Green-once is not fixed. Earn the "stable" claim with volume, and watch the flaky count, not just pass/fail.

---

## Setup that pays rent

The incident is not the time to add logging. Everything here is configured *before* the red build so that when it comes, the evidence already exists.

- **`trace: 'on-first-retry'` in CI, from day one.** The single highest-leverage line in your config. It means every CI failure arrives with a forensic trace attached, at near-zero cost on green runs. Adding tracing *after* a flake means waiting for it to recur — often days.
- **Upload the HTML report and traces as CI artifacts unconditionally on failure.** A failure whose report evaporated with the runner is a failure you must reproduce from nothing. Wire the artifact upload so it runs even when the test step fails.
- **Set `retries` for CI (via the `process.env.CI` flag) but surface the flaky count.** Retries keep the build honest against one-off blips; the flaky count keeps *you* honest about tests that only pass on the second try. Both, not just the first.
- **Standardize `storageState` from an auth setup project before you have many tests.** Retrofitting session reuse across a large suite is painful; building on it from the start means no test ever logs in through the UI, and every trace is shorter and clearer for it. (See [L07: auth and session reuse](./lessons/L07-auth-and-session-reuse.md).)
- **Generate visual baselines in CI, not locally.** The CI renderer differs from your laptop's; a baseline captured locally will diff forever against the CI machine. Decide the baseline-update procedure and where baselines are generated *before* the first `toHaveScreenshot()` lands. (See [L10: visual, accessibility, and suite ownership](./lessons/L10-visual-accessibility-and-suite-ownership.md).)
- **Disable animations globally in the test config.** Mid-flight animations are a top cause of "not stable" actionability failures and of visual-diff noise. Killing them once, centrally, removes a whole class of flake before you ever hit it.

---

## See also

- [Debugging at staff level](./debug.md) — the playbook these tools feed into.
- [Concepts ladder](./concepts.md) — the route from first test to suite ownership.
- [Dictionary](./dictionary.md) — every term used here, defined.
- [L09: traces, debugging, and flake elimination](./lessons/L09-traces-debugging-and-flake-elimination.md) — the deep lesson on the Trace Viewer and flake method.
- [../debugging/_index.md](../debugging/_index.md) — general debugging discipline that generalizes past Playwright.
- [../testing-in-ci/_index.md](../testing-in-ci/_index.md) — where this suite lives and runs.
