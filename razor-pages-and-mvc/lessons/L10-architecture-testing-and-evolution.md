# Judgment: Architecture, Testing Strategy, and Evolution

> Choose per-surface between Pages, MVC, islands and SPAs and write the rationale down; build a layered test strategy on plain-class unit tests plus WebApplicationFactory; and hold a deliberate posture toward ASPDEPR obsoletions and platform change.

**Tier:** Master
**Lesson handle:** L10-architecture-testing-and-evolution

## Intuition

Picture a general contractor who has spent nine lessons — nine years, in the metaphor — learning every trade on the job site personally. They can frame a wall, run the wiring, hang drywall, pull a permit. That's rungs 1 through 9: the craft. This rung is the day they stop being the best framer on site and become the person who decides *which crew builds which room*, writes that decision on the blueprint so the next contractor doesn't have to re-derive it, and signs off on an inspection plan that catches problems before the drywall goes up and hides them.

Nobody hands a general contractor a rulebook that says "always use 2x4s here, always use copper there." Some of those calls are genuinely technical — code violations have right answers. But most of the calls on a real job are organizational: which subcontractor is available, which trade the client's maintenance staff already knows, what pattern this building reuses from the last one. A good contractor doesn't relitigate those every morning. They decide once, write it in the project book, and the crew reads the book instead of guessing.

That's the whole shape of this lesson. Razor Pages vs. MVC vs. an island vs. a separate SPA is, again and again, an organizational call with no benchmark-backed right answer — so the skill is not knowing a secret tiebreaker, it's *writing the decision down* so it's boring and repeatable. Testing strategy is the inspection plan: two cheap layers, applied consistently, that catch the two different classes of thing that go wrong. And the evolution posture is what the contractor does when the county updates the building code mid-project — not panic, not ignore it, but a known procedure for absorbing the change on your own schedule.

The uncomfortable part of being the person who writes the blueprint is that you also have to know where your knowledge ends. A contractor who guesses at a code requirement instead of looking it up is more dangerous than one who says "I need to check on that." The last section of this lesson is about that discipline specifically: naming what you should *not* claim, because in an "expert" rung the wrong kind of confidence is the actual failure mode, not ignorance.

## What's actually happening

**The architecture call is organizational, not technical — say that plainly and mean it.** By rung 6 you already know the facts: Razor Pages and MVC ship in the same framework, are both fully supported, sit on identical model binding, validation, tag helper, filter, and action-result machinery, and can be mixed in one application. Performance is effectively identical — that phrase, not a number, is the defensible claim, because quoting a specific benchmark figure is inventing a fact this guide has deliberately avoided at every rung. Given all of that, "which one do we use for this feature" cannot be answered by a capability gap, because there isn't one. It has to be answered by something else: team shape, code locality, and consistency with what the rest of the codebase already does.

Microsoft's own framing splits cleanly along one axis — is the logic for this URL naturally the property of *one view*, or does *one controller* naturally own *several* views? A page-focused CRUD flow (view a record, edit a record, confirm a delete) usually wants the handler and the markup that uses it living in the same folder, next to each other, which is exactly what a Razor Page is. A feature where one concept has many views sharing cross-cutting logic — or where you need controller-based JSON endpoints sitting next to your HTML views — leans MVC, because a controller and its filter pipeline are built for exactly that shape. Neither of those is a technical constraint you're discovering; they're a fit you're recognizing.

The organizational discipline is writing the fit down *before* the first feature gets built on the wrong door, because the expensive version of this decision is discovering three sprints in that half your team defaulted to Pages and half defaulted to MVC for the same *kind* of feature, with no one able to say why. A decision record with two or three sentences per surface-type ("list-and-detail CRUD → Razor Pages, Pages/{Feature}/", "anything with a JSON API sibling → MVC, Controllers/{Feature}") turns a debate that could happen in every code review into something a new team member reads once.

**Where islands and SPAs enter the same decision.** Rung 9 taught you to add an island — a JS mount point or a Razor component — only with a stated data contract, never as a creeping rewrite. This rung asks you to fold that into the same written decision as Pages-vs-MVC, because it's the same kind of call at a different threshold. The question isn't "is this page complex" in some vague sense; it's a sequence of concrete questions, and writing the sequence down is what keeps the decision from being re-litigated by whoever's mood is worst that day:

```mermaid
flowchart TD
    A["New page or feature"] --> B{"Does this URL's logic<br/>belong to one view,<br/>or does one controller<br/>own several views?"}
    B -->|"one view owns it"| C["Razor Page<br/>Pages/{Feature}/"]
    B -->|"controller owns many views,<br/>or a JSON API sits alongside"| D["MVC controller<br/>Controllers/{Feature}"]
    C --> E{"Does the page need<br/>client interactivity<br/>beyond form submit?"}
    D --> E
    E -->|"no"| F["Ship server-rendered.<br/>Done."]
    E -->|"yes, bounded"| G{"Can the interactive part<br/>be scoped to one region<br/>with a stated data contract?"}
    E -->|"the whole page state<br/>must stay in sync<br/>with a client store"| H["That's not an island —<br/>reconsider a separate SPA<br/>for this surface"]
    G -->|"yes"| I["Island: JS mount point<br/>or Razor component,<br/>contract written down"]
    G -->|"no — it keeps growing"| H
```

The honest failure case in that diagram is the bottom branch. An "island" that keeps needing one more piece of shared state, one more cross-cutting concern with the rest of the page, is a signal — not a bug to fix by adding more plumbing, but evidence that the surface has actually outgrown server rendering and belongs to a genuinely separate client application talking to an API. Recognizing that early is cheaper than discovering it after six islands have quietly grown their own shadow state-management layer.

**Organizing a large `Pages/` tree.** As a `Pages/` folder grows past a handful of features, the same convention-over-configuration instinct that gave you file-system routing for free in rung 2 needs deliberate reinforcement, or it degrades into an unstructured pile. Areas — introduced in rung 6 as a route-value target — are the built-in tool for partitioning a large app into self-contained sections, each with its own `Pages`/`Views` subtree, shared conventions (`_ViewImports.cshtml`, `_ViewStart.cshtml`) applying per-area rather than globally. The organizational habit worth adopting: decide the folder boundary *once*, at the area or feature level, matching however the team already talks about the product ("Billing," "Admin," "Storefront"), and keep individual pages inside that boundary rather than letting flat sprawl at the `Pages/` root become the norm. This is the same "write it down once" instinct as the Pages-vs-MVC call, just applied to physical layout instead of framework choice.

**The test strategy has exactly two cheap layers, and the cheapness is the point.** The first layer costs nothing extra to reach, because you already have it: a `PageModel` or a controller is a plain C# class. Nothing about it requires a running server, a database, or an HTTP pipeline to exercise. You construct it directly, hand its constructor whatever fakes or mocks its dependencies need, call a handler method like `OnPostAsync` or an action method directly, and assert on the `IActionResult` (or `IActionResult`-shaped Razor Pages result) it returns — did it return `Page()`, a `RedirectToPage(...)` with the right target, a `NotFoundResult`? This is ordinary unit testing; nothing about Razor Pages or MVC makes it special, which is itself worth internalizing, because it means the bulk of your business-logic coverage is exactly as cheap and as fast as unit testing anything else in .NET.

The second layer is where the framework actually gets exercised: `Microsoft.AspNetCore.Mvc.Testing` and its `WebApplicationFactory<TEntryPoint>` boot the real application, in-memory, with the real pipeline — real routing, real filters, real model binding, real antiforgery, real dependency injection. This is what catches the class of bug a unit test structurally cannot see: a route that doesn't actually match the URL you think it does, a filter that runs in the wrong order, a piece of middleware that's missing from the pipeline, an antiforgery check that a hand-constructed test client forgot to satisfy. `WebApplicationFactory<TEntryPoint>` needs a type to boot — conventionally `Program` — and under the top-level-statements Program.cs shape that's the default in modern templates, that type isn't public by default, so it needs one line: `public partial class Program { }`. The common consumption shape is `IClassFixture<WebApplicationFactory<Program>>`, which shares one in-memory server instance across every test in a class rather than paying the boot cost per test.

```mermaid
flowchart LR
    subgraph Unit["Unit layer — plain classes, milliseconds"]
        U1["new PageModel(fakeService)"] --> U2["await model.OnPostAsync()"]
        U2 --> U3["Assert result is RedirectToPageResult<br/>with the right page name"]
    end
    subgraph Integration["Integration layer — WebApplicationFactory, real pipeline"]
        I1["factory.CreateClient()"] --> I2["GET the page,<br/>extract antiforgery token"]
        I2 --> I3["POST form + token"]
        I3 --> I4["Assert real HTTP response —<br/>status, redirect Location,<br/>rendered HTML"]
    end
    Unit -.->|"catches wrong logic,<br/>wrong branch taken"| Bugs1["Business-logic bugs"]
    Integration -.->|"catches wrong wiring,<br/>missing pipeline pieces"| Bugs2["Routing, filter,<br/>antiforgery, DI bugs"]
```

Microsoft's own documentation makes an observation worth repeating because it's the same "shared substrate" theme running through this entire guide: there is virtually no configuration difference between testing a Razor Pages app and an MVC app with `WebApplicationFactory`. The factory boots the app; it doesn't care which front door your endpoints use.

**Testing through antiforgery, deliberately, not by disabling it.** The characteristic first failure anyone hits writing an integration test that posts a form is a 400 — because the test client, unlike a browser, doesn't automatically read the hidden `__RequestVerificationToken` field out of the page it just fetched and carry it forward on the next POST. There are two ways to make that 400 go away, and only one of them is a good idea. The bad one is disabling antiforgery for the test environment, or stripping `[ValidateAntiForgeryToken]`/`[AutoValidateAntiforgeryToken]` behind a test-only flag — which means your test suite is no longer testing the thing that actually runs in production, and a real CSRF regression could ship straight through green tests. The good one, and the one worth treating as a template for the whole class of "the framework protects me and my test needs to cooperate with that protection" problems: `GET` the page first with the real client, parse the returned HTML for the hidden field value, then include that value in the form data of the following `POST`. It's a few more lines than skipping the check, and those few lines are exactly what proves your understanding of rung 8 rather than routing around it. A team's willingness to write that extra step, instead of reaching for a bypass, is a decent proxy for whether they actually understood why the antiforgery layer exists in the first place.

**The evolution posture: a known procedure, not a scramble.** Software doesn't stop moving once you ship it, and a platform on an LTS cadence has a predictable rhythm of things becoming obsolete before they're removed. .NET 10 is LTS through November 14, 2028; .NET 9 and .NET 8 both reach end of support on November 10, 2026 — which means any app still targeting one of those has a forcing function coming, not a someday. The obsoletions you already met earlier in this guide are the concrete cases to keep a running list of:

| Code | What it flags | The move |
|---|---|---|
| `ASPDEPR003` | Razor runtime compilation (`AddRazorRuntimeCompilation()`) | Build-time compilation (the default) plus .NET Hot Reload for the dev loop |
| `ASPDEPR004` | `WebHostBuilder` / `IWebHost` / `WebHost` — the `Startup.cs` + `IWebHostBuilder` shape | `WebApplicationBuilder`, the modern minimal-hosting shape |
| `ASPDEPR002` | `WithOpenApi()` on API endpoints alongside pages | Whatever the current documented OpenAPI integration is at time of upgrade — check the docs fresh rather than assuming this guide's phrasing still matches |

The posture that matters more than memorizing that table: no removal version has been announced for any of these as of this guide. The documentation says "a future release." Treating "a future release" as ".NET 12" or any other specific number is inventing a fact — don't do it, and notice when someone else does it in a design doc you're reviewing. What you *can* plan around concretely is `TreatWarningsAsErrors`. A project with that flag set will fail its build the moment an `ASPDEPR` warning appears, which is a feature, not an accident — it forces the obsoletion into a ticket instead of a slowly accumulating pile of warnings nobody reads. The mature response to that failed build is not to suppress the warning code and move on; it's to treat it as a scheduled migration task with a known target (the "move" column above) and land it deliberately.

Two smaller platform-change items worth keeping on the same watchlist, both mentioned earlier in this guide and both representative of the *kind* of thing to track rather than a complete list: `MapStaticAssets()` is now the template default for static assets, adding build-time compression and content-hash fingerprinting, but `UseStaticFiles()` remains required — not obsolete — for anything not known at build time (disk-served files outside the build, embedded resources). And the `PipeReader`-based JSON deserialization change means any custom `JsonConverter` in the codebase should be audited for `Utf8JsonReader.HasValueSequence` handling before an upgrade, because that's exactly the kind of thing that passes every existing test and then breaks silently on payloads that happen to straddle a buffer boundary in production.

```mermaid
stateDiagram-v2
    [*] --> Shipping: App running on current LTS
    Shipping --> WarningAppears: New ASPDEPR code appears in build output
    WarningAppears --> Triaged: Logged as a ticket,<br/>not silently suppressed
    Triaged --> Scheduled: Scheduled on the team's<br/>own timeline, not urgent
    Scheduled --> Migrated: Code moved to the<br/>documented replacement
    Migrated --> Shipping: Back to steady state
    Shipping --> ForcedByEOL: Current TFM hits<br/>end of support
    ForcedByEOL --> Migrated: Upgrade path now mandatory,<br/>not optional
```

**Knowing what you cannot claim is itself part of the skill, and it belongs at this rung specifically.** Every earlier rung in this guide has modeled the discipline of saying "effectively identical" instead of quoting a benchmark, or "a future release" instead of naming a version — and at the rung where you're the one writing decision records other people will trust, that discipline stops being a nice habit and becomes the actual deliverable. Concretely: Razor Pages and MVC are not legacy, are not deprecated, are not in some maintenance-only holding pattern, and are not superseded by Blazor — nothing in the framework's own documentation supports any of those claims, and a design doc that asserts one is wrong regardless of how confidently it's written. Don't describe .NET 11 behavior — including anything you might have heard about automatic CSRF middleware — as available in an app targeting .NET 10; it hasn't shipped, and "coming soon" behavior is not a foundation to design against. Don't quote a specific jQuery version as what a fresh template ships, and don't quote a specific Pages-vs-MVC performance number in either direction — both are the kind of detail that drifts between template versions and between benchmarking methodologies, and citing a stale or cherry-picked number is worse than saying "I'd want to check that before it goes in a doc actually making a decision." An architect — or, in a smaller team, whoever is filling that role for the moment — who marks the edge of their own knowledge clearly is measurably more useful than one who fills every gap in with confident-sounding invention, because the first kind of gap gets caught and fixed and the second kind gets shipped.

## The workflow (copy this)

1. For each surface (feature area, or a representative sample if the codebase is large), write one line answering: does this URL's logic belong to one view, or does one controller own several views plus a JSON sibling? That answer is Pages or MVC — write it down, don't relitigate it per pull request.
2. For any surface that needs client interactivity beyond a form submit, apply the island decision from rung 9: can the interactive region be scoped with a stated, versioned data contract? If yes, that's an island (JS mount point or Razor component) and the contract goes in the decision record too. If the scope keeps growing, that's the signal this surface actually wants a separate SPA — name that explicitly rather than letting the island quietly absorb more and more shared state.
3. Decide the folder/area boundary once, matching how the team already talks about the product, and keep `_ViewImports.cshtml`/`_ViewStart.cshtml` conventions scoped to that boundary rather than letting the `Pages/` root sprawl flat.
4. Write the decision record: which surfaces are Pages, which are MVC, where islands are permitted and what contract each must publish, in two pages or fewer.
5. Build the unit-test layer first: for each `PageModel`/controller with real logic, construct it directly with fakes, call the handler/action, assert on the returned result type and its arguments (redirect target, view name, error state).
6. Add `public partial class Program { }` if the entry point uses top-level statements and isn't already reachable, then set up `IClassFixture<WebApplicationFactory<Program>>` for the integration layer.
7. Write at least one integration test that `GET`s a form page, extracts the antiforgery token from the response HTML, and `POST`s the form back with that token included — proving the test suite exercises the real protection instead of bypassing it.
8. Write down the team's `ASPDEPR` posture: what happens when `TreatWarningsAsErrors` starts failing on a new obsoletion code — who triages it, where it gets ticketed, what the target migration is (referencing the known codes and their documented replacements, never a guessed removal version).
9. Read the decision record and the test plan back and strike anything that names a specific benchmark number, a specific unreleased-version behavior, or a specific removal version for an `ASPDEPR` code — replace each with the honest "effectively identical" / "not yet announced" phrasing.

## Produce the artifact

Write a two-page decision record for a real (or realistic) codebase, covering:

- **Surface map.** A short table or list: each major feature area, whether it's Razor Pages or MVC, and one sentence of *why* tied to the one-view-vs-many-views-plus-API question — not "MVC is more powerful" or any other capability claim, since that claim isn't true.
- **Island policy.** Where islands are currently permitted, what data contract each one publishes (shape of the JSON payload, or the Razor component's parameters), and what would trigger promoting a surface to a full separate SPA instead of another island.
- **Folder/area boundaries.** How `Pages/` (and `Controllers/`/`Views/` if MVC is in play) is partitioned, and where shared `_ViewImports.cshtml`/`_ViewStart.cshtml` conventions live.
- **Test pyramid.** What lives at the unit layer (list a few representative `PageModel`/controller classes and what's faked), what lives at the `WebApplicationFactory` integration layer, and which specific flow gets the antiforgery-token-through integration test.
- **Upgrade posture.** What the team does the day a `TreatWarningsAsErrors` build fails on a new `ASPDEPR` code — who owns triage, where it's ticketed, and the current known codes with their documented replacements (not a guessed removal version).

Then implement enough of the test layer to prove the strategy is executable: at minimum, one unit test against a `PageModel` or controller action asserting on its returned result, and one integration test using `WebApplicationFactory<Program>` that successfully posts a form carrying a valid antiforgery token extracted from a prior `GET`. A decision record that hasn't been proven executable against real code is a design document; running tests are what make it an actual strategy.

## Pitfalls

- **Treating the Pages-vs-MVC choice as a technical question and searching for a performance or capability tiebreaker that doesn't exist.** Both share the same substrate and are, per Microsoft's own framing, effectively identical in performance. A design doc that justifies the choice with a benchmark number or a claimed capability gap is building on a false premise — the honest justification is code organization and team convention, and that's a perfectly sufficient reason on its own.
- **Letting an island quietly grow into an unscoped rewrite instead of naming the moment it outgrows the pattern.** The whole point of an island is a bounded region with a stated contract. If every sprint adds "just one more" piece of shared state between the island and the rest of the page, that's not scope creep to patch — it's evidence the surface belongs to a genuinely separate client application, and the earlier that's said out loud, the cheaper the eventual migration.
- **Disabling antiforgery validation to make integration tests pass instead of testing through it.** This is the single most common shortcut in this rung's test layer, and it silently deletes coverage of the exact protection rung 8 spent an entire lesson on. Extracting the real token from a real `GET` response and posting it back costs a handful of extra lines and keeps the test suite honest.
- **Skipping `public partial class Program { }` and being confused why `WebApplicationFactory<Program>` won't compile.** Under top-level statements, the generated `Program` class isn't public by default, and `WebApplicationFactory<TEntryPoint>` needs a reachable type to boot against. This is a one-line fix, but it's a confusing error message if you don't know to look for it.
- **Treating unit-layer coverage of a `PageModel`/controller as sufficient on its own and skipping the integration layer entirely.** A unit test that constructs the class directly and calls a handler method proves the *logic* is right; it cannot catch a route that doesn't actually match, a filter running out of order, or a piece of middleware missing from the real pipeline. Those are exactly the bugs that show up in production despite a green unit-test suite, because nothing in a unit test ever asked the real router a question.
- **Suppressing an `ASPDEPR` warning instead of scheduling the migration it's pointing at.** `TreatWarningsAsErrors` failing on a new obsoletion code is the platform doing you a favor — a clear, dated signal with a known replacement. Turning the warning off (or excluding the code) converts a scheduled, low-stress migration into a surprise the day the underlying API is actually removed, on someone else's timeline instead of yours.
- **Inventing a version number, a benchmark figure, or an unreleased feature's behavior because a decision record "should sound authoritative."** This is the failure mode this entire rung exists to prevent. A stated "I don't know, and here's how to find out" is more trustworthy — and more useful to the next person who reads the doc — than a specific-sounding number that turns out to have been guessed.

## Terms used

- **Decision record** — a short, written document capturing an organizational choice (which surface uses Pages vs. MVC, where islands are permitted) and its rationale, so the choice is made once and applied consistently rather than re-argued per feature or per code review.
- **`WebApplicationFactory<TEntryPoint>`** — the `Microsoft.AspNetCore.Mvc.Testing` type that boots a real ASP.NET Core application in-memory for integration testing, with the real routing, filter, model-binding, antiforgery, and DI pipeline intact.
- **`public partial class Program { }`** — the one-line addition needed to make the top-level-statements entry point a reachable type, required for `WebApplicationFactory<Program>` to compile and boot against it.
- **`IClassFixture<WebApplicationFactory<Program>>`** — the common xUnit pattern for sharing one in-memory `WebApplicationFactory` instance across every test in a test class, avoiding the cost of booting the app per test.
- **`ASPDEPR` codes** — the family of compiler warning codes ASP.NET Core emits for obsoleted APIs (`ASPDEPR003` for Razor runtime compilation, `ASPDEPR004` for the `WebHostBuilder`/`Startup.cs` hosting shape, `ASPDEPR002` for `WithOpenApi()`), each pointing at a documented replacement with no announced removal version as of this guide.
- **`TreatWarningsAsErrors`** — an MSBuild setting that promotes compiler warnings, including `ASPDEPR` obsoletion warnings, to build failures — the mechanism that forces an obsoletion into a scheduled ticket instead of an ignorable warning.
- **Island (recap from L09)** — a bounded, interactive client-side region with an explicit, versioned data contract, embedded deliberately into an otherwise server-rendered page; this rung's addition is the discipline of naming the point at which an island has outgrown its bound and should become a separate SPA instead.

## Going deeper

- The Pages-vs-MVC substrate this rung's architecture call rests on — model binding, validation, filters, action results — is covered across [./L03-model-binding-and-the-form-round-trip.md](./L03-model-binding-and-the-form-round-trip.md), [./L04-validation-modelstate-and-dataannotations.md](./L04-validation-modelstate-and-dataannotations.md), and [./L06-mvc-controllers-actions-views-and-filters.md](./L06-mvc-controllers-actions-views-and-filters.md).
- The antiforgery mechanics this rung's integration test exercises — the hidden field, the three validation filters, and why a hand-rolled POST 400s without a token — are the whole subject of [./L08-antiforgery-and-auth-integration.md](./L08-antiforgery-and-auth-integration.md).
- The island and Razor-component-embedding decision this rung folds into the architecture call is covered in depth in [./L09-viewmodels-mvvm-and-client-islands.md](./L09-viewmodels-mvvm-and-client-islands.md).
- A fuller treatment of test pyramids and where `WebApplicationFactory` sits inside one lives in [../integration-e2e-testing/_index.md](../../integration-e2e-testing/_index.md) and [../testing-strategy/_index.md](../../testing-strategy/_index.md).
- ../concepts.md and ../rubric.md hold this guide's shared terminology and self-assessment checkpoints — this is the last rung, so the rubric is the natural place to check your grasp of the whole ladder at once.
