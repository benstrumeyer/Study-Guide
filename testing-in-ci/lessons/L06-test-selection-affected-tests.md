# L06 — Test Selection and Affected-Tests: Running Less, Safely

> **The fastest test is the one you never run**: test selection buys speed by running only the tests a change can plausibly affect — but a wrong selection model silently skips the very test that would have caught the bug, so soundness is everything.

**Tier:** Intermediate  ·  **Lesson handle:** A test-selection scheme for one large suite: the mechanism chosen, the soundness risks for that codebase and how each is handled, whether selection is worth it, and the full-run safety net's cadence and trigger.

---

## Intuition

Think about what happens when you go to your doctor feeling run-down. A good doctor listens to your symptoms — fatigue, a cough, mild fever — and orders targeted tests: a blood panel, maybe a chest X-ray. They do not order every test the hospital offers. They are not lazy; they are efficient. Their model of your body tells them which tests could plausibly reveal the cause of your specific symptoms, and they lean on that model to skip the hundred other tests that almost certainly would not.

This works beautifully most of the time. But the model has a failure mode that does not announce itself. If the doctor's mental map is wrong — if they have missed a connection between your cough and, say, a rare thyroid condition — they skip the TSH panel that would have revealed it. You leave with a clean chart. Nobody flags it. The chart says green. It is only later, when the condition has progressed, that the miss surfaces. The silence was the problem. A positive test result would have been alarming and unmistakable. The absent test left no trace at all.

Test selection in CI works exactly the same way. When you run the full suite, every test either passes or fails and you know the outcome. When you run a selected subset, the tests you excluded produce no output whatsoever — no green tick, no red X, nothing. If your selection model wrongly excluded a test that would have caught a regression, that regression ships. The build was green. The test ran, you just did not know you needed it. The miss is invisible.

This is the central tension of test selection: the upside is real and sometimes enormous — on a massive codebase, running five percent of the suite instead of a hundred percent can compress a twenty-minute run down to ninety seconds — but the downside is qualitatively different from any other speed technique. Parallelization and sharding make the same tests run faster. Test selection makes fewer tests run. Those are not the same risk profile.

Understanding that distinction, in your bones, is the prerequisite for using selection responsibly.

---

## What's Actually Happening

### Selection vs. Acceleration

Before going further, it is worth drawing the contrast explicitly because it shapes every decision in this lesson.

Parallelization and sharding, covered in rung five, are acceleration techniques. You take the full set of tests and run it in less wall-clock time by distributing the work across cores or machines. Every test still executes. Every result is still produced. The risk is that bad isolation or contention causes spurious failures — but a failure is loud. You see it. You investigate.

Test selection is a reduction technique. You take the full set of tests and throw some of it away for this run, on the theory that those tests cannot possibly be affected by the change you are testing. The risk is that your theory is wrong — and when it is wrong, the failure that would have occurred simply does not occur. Nothing alerts you. The build is green. The regression ships.

This makes selection the most dangerous speed technique in the CI toolkit. Not the most expensive, not the most complicated — the most dangerous, because its failure mode is silent.

### The Three Mechanisms

There are three main ways to decide which tests to run given a change.

**Dependency graph.** The codebase is modeled as a directed graph where nodes are source files and edges are import or require relationships. When a change touches a set of files, you walk the graph in reverse — from the changed files, back to everything that depends on them, transitively — and collect the set of files whose behavior could have changed. Then you run the tests that exercise any file in that set.

This is the most principled mechanism. The graph makes the selection logic explicit and auditable. The weaknesses are also explicit: the graph is only as good as the static analysis that built it, and real codebases have dependencies that do not appear as import statements (more on those shortly).

**Explicit file-to-test mapping.** A configuration or metadata layer declares which tests cover which source files. A developer (or a tool) maintains a mapping like "changes to `src/billing/invoice.js` should trigger `tests/billing/invoice.test.js` and `tests/integration/checkout.test.js`." Selection reads the diff, looks up each changed file in the map, and runs the union of all mapped tests.

```json
{
  "src/billing/invoice.js": [
    "tests/billing/invoice.test.js",
    "tests/integration/checkout.test.js"
  ]
}
```

This is the most flexible mechanism, because you can encode knowledge that static analysis cannot infer. It is also the most maintenance-heavy, because the map must be kept in sync with the codebase as it evolves. A stale map is silently wrong in exactly the dangerous direction: it points you at tests you do not need and fails to point you at tests you do.

**Coverage-based tooling.** During a full run (usually nightly), each test records which lines of code it actually executed. This produces a mapping from source lines to covering tests. When a change touches lines, you select the tests that covered any of those lines.

This mechanism is empirically grounded — it reflects what the tests actually do at runtime, not what static imports suggest — which makes it handle dynamic dispatch and late binding better than a static graph alone. The cost is that the coverage data ages. If the codebase drifts significantly between full runs, the coverage map becomes stale, and stale coverage data can miss real dependencies.

In practice, teams often combine these. A dependency graph for coarse-grained selection, patched with explicit overrides for known-tricky modules, backstopped by coverage data for hotspots. The combination is more robust than any single mechanism, though it is also more complex to maintain.

### Soundness: The Central Property

The word "soundness" has a specific meaning when applied to test selection. A selection model is sound if, for every change that could cause a test to fail, that test is included in the selection. A sound model never silently misses a relevant test.

Perfect soundness — including exactly the tests affected and no others — is called completeness as well as soundness, and it is essentially unachievable in a real codebase. The achievable target is conservative soundness: when in doubt about whether a test is affected, include it. The bias is always toward over-inclusion, never toward exclusion.

This is counterintuitive. You are buying speed by running fewer tests, and now you are told to err on the side of running more. The resolution is that over-inclusion is only a performance cost — you run some tests you did not strictly need to — while under-inclusion is a correctness cost — you fail to catch a real regression. The economics are asymmetric, so the bias should be asymmetric.

A sound selection model follows transitive dependencies faithfully. This deserves emphasis because it is the most common mistake in naive implementations.

Suppose your codebase has three modules: `A` imports `B`, and `B` imports `C`. You have tests for `A` that exercise the `A → B → C` path, and tests for `B` that exercise `B → C`. You change `C`. A naive selection model looks at the direct importers of `C` (just `B`) and selects only `B`'s tests. But `A`'s tests also exercise `C`'s behavior, through `B`. A change to `C` can cause `A`'s tests to fail. A sound model follows the dependency graph all the way to its roots — it selects tests for `A` as well.

Transitive dependency tracking is not optional. It is the difference between a selection model that is mostly right and one that is sound.

### The Unsoundness Traps

Even a carefully implemented selection model has structural blind spots. These are not bugs in the implementation — they are places where the real dependency structure of the codebase is not visible to the selection mechanism.

**Dynamic imports and reflection.** A static dependency graph is built from import statements the analysis tool can read at parse time. But many languages and ecosystems support loading modules at runtime: `require(someVariable)` in Node, dynamic `import()` expressions that resolve strings computed at runtime, plugin systems that scan a directory and load everything they find, dependency injection containers that wire up classes by name. None of these produce edges in the static graph. If a test exercises a path that loads a module dynamically, and you change that module, the static graph will not connect them, and the test will be excluded.

The mitigation is to know which parts of your codebase use dynamic loading and either mark them as requiring a broader selection (run all tests touching that plugin boundary) or treat them as "always run" anchors that selection never excludes.

**Configuration and data dependencies.** Tests often depend on files that are not source code: locale strings, feature flag defaults, database seed files, JSON configuration, environment variable defaults. A change to a feature flag default can change the behavior of dozens of tests that never import the flag file — they just read it at runtime. A static graph built from code imports will not see this dependency.

The mitigation is to maintain a list of "always trigger full run" files — configuration and data files that can affect test behavior broadly — so that a change to any of them bypasses selection entirely and runs the full suite.

**Shared fixtures and test helpers.** Your test helpers, factory functions, and shared fixtures are source files that many tests import. If you change a factory function that generates fake `User` objects, every test that uses that factory is potentially affected. A dependency graph that treats the `tests/` directory as a first-class source directory will pick this up. One that only graphs production code will miss it.

The mitigation is to make sure the dependency graph includes test files and test helpers, not just production source files.

**Environment and build tooling.** Changes to the build configuration, transpiler settings, or dependency lockfile can affect every test in the suite. A change to the webpack config or Babel preset is not a change to any source file, but it can change how every file compiles. Selection models built on source file changes will miss these entirely.

The mitigation is another category of "bypass selection" triggers: changes to build config, lockfile, CI configuration, and environment setup always run the full suite.

### The Economic Judgment

Test selection is not always worth doing. There is machinery to build and maintain — the dependency graph, the file-to-test map, the coverage ingestion — and there is a permanent ongoing risk that the model has a blind spot you have not found yet. You take on both costs in exchange for faster per-change runs.

That trade is favorable when:

- The suite is large enough that the full run is genuinely painful. If your suite runs in two minutes, selection is not solving a real problem; it is adding complexity for marginal gain.
- Changes are typically localized. If every change touches half the codebase — common in refactoring-heavy phases or tightly coupled codebases — selection does not buy much because almost everything gets selected anyway.
- The codebase has reasonably clear module boundaries. A well-structured codebase makes dependency tracking tractable. A heavily dynamic or reflection-heavy codebase makes it fragile.
- The team has the discipline to maintain the selection model. A stale file-to-test map or an unupdated coverage baseline is worse than no selection at all, because it gives false confidence.

If your suite runs in under five minutes, stop here. Parallelization and sharding are cheaper, safer tools for that regime. Selection becomes attractive when the suite is large enough that you cannot afford to run it on every commit even with those techniques — and even then, only when you are willing to own the ongoing maintenance and soundness vigilance.

### The Non-Negotiable Safety Net

No selection model is perfectly sound. Every real implementation has blind spots that have not been found yet. This is not a failure of the engineer who built it; it is an intrinsic property of the problem. Dynamic languages, configuration files, build tooling, and third-party plugins create dependencies that no static or coverage-based model can fully capture.

The answer is not to keep trying to achieve a perfect model. The answer is to accept that the model will occasionally miss something, and to design a backstop that bounds the damage when it does.

The full-run safety net is mandatory: the entire suite, without any selection, runs on a regular schedule — at minimum nightly, ideally also on any commit that targets the release branch or production. The purpose is to catch anything the selection model missed. The delay between the regression landing and the nightly full run is the maximum time you will be blind to it. That is an acceptable tradeoff for many teams. It is not acceptable if your nightly run routinely catches regressions that the per-commit selection missed and those regressions frequently reach review or staging.

If that is happening, your selection model has a systematic gap, and you need to find and close it before selection is buying you more than it costs.

The safety net has a second purpose: giving you evidence about selection quality. If you track which tests the nightly full run catches that the per-commit selected runs did not, you can see whether those misses are random noise (unlucky dynamic imports) or systematic patterns (a whole class of config dependencies the model ignores). That evidence is how you improve the model over time rather than just hoping it is good enough.

---

## The Workflow (Copy This)

Follow these steps in order when introducing test selection to an existing suite.

**Step 1: Confirm the suite is large enough to justify the machinery.**
Run the full suite and measure its wall-clock time. If it finishes comfortably within your team's pain threshold on the current parallelization setup — typically somewhere around five minutes or less — stop. Return to this lesson when the suite has grown. Apply the economics judgment from the section above before proceeding.

**Step 2: Audit the suite for isolation.**
Selection amplifies isolation defects. A test that passes in full-suite order but would fail in an arbitrary partial run is already broken, and selection will surface that in unpredictable ways. Before introducing selection, verify that the suite is genuinely isolated: tests produce the same result regardless of which other tests ran before them. Run the suite in multiple random orderings and confirm stability. If you find order-dependent tests, fix them first.

**Step 3: Choose your primary mechanism.**
Pick one of the three mechanisms — dependency graph, file-to-test mapping, coverage-based — based on your codebase's characteristics. A statically typed language with explicit module systems is a good fit for dependency graph analysis. A dynamic language with heavy runtime loading favors coverage-based tooling or explicit mapping. Whichever you choose, start simple. A rough model you understand is safer than a sophisticated model you cannot audit.

**Step 4: Enumerate the soundness risks specific to your codebase.**
Go through your codebase looking for dynamic imports, configuration file dependencies, shared fixtures in test infrastructure, and build tooling that tests implicitly depend on. Write them down. For each one, decide whether it can be added to the dependency model or whether it should trigger a broader selection or a full run.

**Step 5: Handle each risk explicitly.**
For dynamic loading hot spots: annotate them as "always expand selection to downstream" or add explicit edges to the dependency graph. For configuration files: add them to the "bypass selection" trigger list. For shared test helpers: make sure the dependency graph includes test infrastructure, not just production code. For build tooling changes: wire your CI trigger logic so that lockfile or config changes skip selection entirely.

**Step 6: Wire the full-run safety net.**
Before shipping selection for per-commit runs, configure the nightly full-run job. Test it. Confirm it runs without selection. Add monitoring so that if the nightly job is accidentally broken or disabled, someone is alerted. The safety net that no one maintains is not a safety net.

**Step 7: Measure selection quality.**
After running selected builds for a few weeks, compare the nightly full run results against the selected runs. If the full run is catching failures that the selected runs missed, investigate: are those failures in tests that touch known blind spots, or in tests that should have been included? Feed findings back into step four and five. Selection quality improves iteratively, not all at once.

**Step 8: Communicate the model to the team.**
Every engineer on the team should understand that selected runs do not guarantee the same coverage as full runs, that the nightly full run is the backstop, and that certain kinds of changes — configuration, build tooling, shared infrastructure — should trigger the full suite manually or will do so automatically. Silent knowledge about the model's limits is how teams get burned.

---

## Produce the Artifact

The artifact for this lesson is a test-selection scheme document for your suite. It does not need to be long. It needs to be honest and complete. Use this template:

```markdown
# Test Selection Scheme — [Suite Name]

## Decision: Is Selection Justified?
- Full suite runtime (current): ___
- Full suite runtime with sharding (current): ___
- Changes are typically localized: yes / no / mixed
- Codebase has clear module boundaries: yes / no / partially
- **Verdict:** Selection is / is not justified because ___

## Mechanism
Primary mechanism: dependency graph / file-to-test mapping / coverage-based / hybrid
Tool or implementation: ___
How changes are fed in: ___
How selection output (test list) is consumed: ___

## Soundness Risks and Handling

| Risk | Specific Location in Codebase | Handling |
|------|-------------------------------|----------|
| Dynamic imports / runtime loading | | |
| Configuration file dependencies | | |
| Shared test fixtures / helpers | | |
| Build tooling / lockfile changes | | |
| Other: ___ | | |

**Bypass-selection triggers** (changes to these files/patterns always run the full suite):
- [ ] Lockfile (package-lock.json, Gemfile.lock, etc.)
- [ ] Build config (webpack.config.js, babel.config.js, etc.)
- [ ] CI configuration
- [ ] Shared test infrastructure (factories, helpers, fixtures)
- [ ] Locale / i18n files (if tests assert on strings)
- [ ] Feature flag defaults
- [ ] Other: ___

## Full-Run Safety Net
- Scheduled full run cadence: nightly / twice-daily / other: ___
- Additional triggers: before release branch merge / on schedule / other: ___
- Who is alerted if the safety net job fails: ___
- How selection misses are tracked and fed back into model improvement: ___

## Known Limitations
(Honest list of what this model cannot see and why it is acceptable given the safety net)
```

Fill this out for real. The act of writing it forces you to identify the places where the model is not sound and decide explicitly how to handle each one rather than discovering them later when a regression ships.

---

## Pitfalls

**Pitfall 1: Trusting a static graph that misses dynamic imports.**
The tell: your codebase uses `require(variable)`, dynamic `import()` expressions with computed paths, or a plugin system that loads modules by scanning directories. The static graph tool reports that your recently changed plugin module has no dependents. The fix: audit your codebase for dynamic loading patterns before relying on the static graph. Mark hot spots explicitly and either add synthetic edges to the graph or add the relevant files to the bypass-selection trigger list. Treat the absence of graph edges in a dynamic area as a warning sign, not a confirmation.

**Pitfall 2: Ignoring configuration and data file dependencies.**
The tell: a test starts failing intermittently after a change to a JSON config or a feature flag defaults file, but the selected run for that commit did not include any related tests because no source files changed. The fix: maintain a list of non-code files that can affect test behavior. Changes to those files should skip selection entirely and run the full suite. This list takes deliberate effort to build but is usually small — a few dozen files at most on most codebases.

**Pitfall 3: No full-run safety net.**
The tell: the team has been running selected builds for months and assumes the model is sound because no regressions have been reported. Nobody knows whether the nightly full run was disabled two sprints ago. The fix: make the full-run safety net a first-class CI job with alerting. Monitor it. Track when it catches things the selected runs missed. A selection model without a safety net is not a speed optimization; it is deferred risk accumulation.

**Pitfall 4: Adopting selection on a suite that is already fast enough.**
The tell: the suite runs in three minutes with sharding, which the team considers acceptable. Someone proposes selection to bring it down further and spends two weeks building the dependency graph tooling. The fix: apply the economic judgment before investing in the machinery. The speed gain from selection is most valuable when the suite is already too slow to run on every commit even with hardware. For shorter suites, the complexity and soundness risk are not worth it.

**Pitfall 5: Under-inclusion as a deliberate choice.**
The tell: the team realizes the selection model is including a large fraction of tests on most changes and decides to tighten the model to exclude more, specifically to shrink the selected set. "We know those tests probably don't care about this change." The fix: tighten the model only when you have positive evidence that a class of tests is not affected, not when you want to make the numbers look better. The default bias of a sound model is toward over-inclusion. Under-inclusion to hit a speed target is the same as removing a safety margin from a bridge design to hit a cost target — it might work most of the time and fail catastrophically once.

**Pitfall 6: Assuming selection is as safe as parallelization.**
The tell: a team treats selection and sharding as equivalent speed tools and applies them with the same level of caution. When a regression ships, nobody immediately thinks to check whether the selection model excluded the relevant test. The fix: document explicitly that selection runs fewer tests and parallelization runs all tests faster. Keep these in separate mental buckets. Selection should always be paired with a full-run safety net and monitoring for misses. Parallelization requires no such companion because it changes nothing about which tests run.

---

## Terms Used

- **Test selection / affected-tests:** Running only the tests a change can plausibly affect, determined from a dependency graph, file-to-test mapping, or coverage tooling. The key word is "plausibly" — the model must err toward inclusion when uncertain.

- **Dependency graph:** A model of which code depends on which, used to select the tests a change can affect. Built by static analysis of import and require statements. Must follow transitive dependencies to be sound.

- **Transitive dependency:** An indirect dependency — A depends on B which depends on C, so A transitively depends on C. A change to C can affect A's tests even though A does not directly import C. Sound selection models follow the full transitive closure.

- **Soundness (of selection):** Whether a selection model reliably includes every test a change could affect. A sound model may over-include (run extra tests unnecessarily) but never under-includes (silently skips a relevant test). Soundness is binary in theory and probabilistic in practice.

- **Over-inclusion:** Running more tests than strictly necessary when the model is uncertain whether a test is affected. The safe bias. Costs are performance; benefits are correctness.

- **Dynamic import:** A dependency loaded at runtime via a computed or variable path, invisible to static analysis. The classic soundness gap in dependency-graph-based selection.

- **Full-run safety net:** Running the entire suite on a schedule (nightly minimum) or before release even when per-change runs use selection, so selection misses are caught with bounded delay. Non-negotiable whenever selection is in use.

- **Coverage-based tooling (for selection):** Using runtime coverage data from a full run to record which tests exercise which lines of code, then using that map to select tests when those lines change. More empirically grounded than static analysis but depends on keeping the coverage data fresh.

- **File-to-test mapping:** An explicit configuration declaring which tests cover which source files. Flexible and can encode domain knowledge, but requires ongoing maintenance to stay accurate.

- **Blast radius:** How far a change can plausibly reach, used to size how much of the suite a change should re-run. Selection is an exercise in estimating blast radius conservatively.

- **Bypass-selection trigger:** A category of file or change type that skips selection entirely and runs the full suite, because the selection model cannot reliably reason about its impact (build config, lockfile, configuration files, CI setup).

- **Isolation:** Designing each test to set up what it needs and tear down what it created, so no test can see or be affected by another's residue. A prerequisite for selection, because partial runs surface isolation defects that full runs might hide.

- **Determinism:** The property that a test gives the same result every time for the same code. Also a prerequisite for selection — a nondeterministic test makes it impossible to know whether a miss or a flake caused a failure.

---

## Going Deeper

**Read:** Your dependency analysis tool's documentation for how it handles dynamic imports and lazy loading — not what it claims to handle, what the actual behavior is when a dynamic dependency exists. That gap is where your soundness risk lives.

**Practice:** Take a real change from your codebase's history — ideally one you know caused a regression — and run your selection model against it manually. Would the model have included the catching test? If not, why not, and can that gap be closed?

**Reflect:** Calculate the concrete cost of a selection miss: how long between a regression landing in a commit and the nightly full run catching it? What is the chance the regression reaches staging or production in that window? That number tells you how much to invest in safety net cadence.

**Bridge to rung 7:** Once your suite is running quickly — either through parallelization, sharding, and selection — you will start to notice something that was always there but is now more visible: tests that fail sometimes and pass other times on the same code. Flaky tests. Speeding up the suite does not make flakiness go away; if anything, parallelization surfaces it faster and selection, by running the same tests repeatedly on focused changes, will give you a cleaner signal about which tests are unreliable. Rung seven is about running a program against that problem systematically: detecting flakiness, quarantining the offenders so they do not corrupt your green signal, using retries responsibly, and distinguishing a broken test from a broken feature. Everything you have built for speed is now the foundation for honesty.
