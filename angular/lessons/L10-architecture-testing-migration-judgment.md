# Architecture, Testing Strategy, and Migration Judgment

> The framework stopped telling you where the walls go. Standalone components tore down NgModules as the mandatory boundary, and nothing forces a new one in — the discipline has to come from you.

**Tier:** Master  ·  **Lesson handle:** A written architecture memo naming the lazy-route boundaries in a real or hypothetical app, a default state-placement policy, and a staged migration plan for one Angular app moving from an older version to v22.

---

## Intuition

Picture an apartment building under construction. Years ago, the building code required load-bearing walls between every unit — you couldn't avoid them, so every apartment had a clear boundary whether the architect thought hard about it or not. NgModules were that code: whether you liked it or not, your feature had to declare itself inside a module, and that module became a natural (if often clumsy) unit of "this stuff belongs together."

Standalone components repealed the building code. You can now build the whole structure as one enormous open-plan loft — every component importing every other component directly, every service available everywhere, no walls at all. An open-plan loft is genuinely nice for a studio apartment. It is a disaster for a forty-unit building, because "open plan" at that scale just means noise travels everywhere, nobody owns their utility bill, and a fire in one unit reaches all forty.

The lesson of this rung is that removing the *mandatory* wall did not remove the *need* for walls — it just moved the decision from the building code to the architect. And the wall that actually holds weight in a standalone Angular app is not "which folder is this file in." It's the **lazily-loaded route with its own providers**: the seam where the router decides to fetch a separate bundle, and where you decide which services live inside that boundary versus outside it. That seam bounds three things simultaneously — how much JavaScript ships to the browser before this feature is needed, how long a service instance lives, and which team can change that service without asking anyone's permission. A flat, fully-standalone app with one shared `shared/` folder that everything imports from is not more organized than an NgModule app — it's the same mud ball with the code-enforced walls removed and no new ones built.

The rest of this lesson is about the judgment calls the framework now leaves to you: where state lives by default, how you test a codebase whose default runner just changed, and how you sequence an upgrade across a stack of interdependent changes without breaking the building while people are still living in it.

---

## What's actually happening

### The boundary that carries real weight

In the standalone era, three architectural facts remain true and none of them come from NgModules:

**Bundling.** `loadComponent()` and `loadChildren()` on a route are what actually split your JavaScript into separate chunks that download on demand. This was true before standalone (NgModules were the unit lazy-loaded) and it's true after — the router's lazy boundary is what determines whether a feature's code ships on first paint or only when the user navigates to it. Nothing else in a standalone app creates this effect. You can organize files into as many folders as you like; if every component is eagerly imported from the root, none of it is lazy, and your initial bundle contains the whole app.

**Service lifetime.** A service provided at the root injector (`providedIn: 'root'`, or in `bootstrapApplication`'s providers) lives for the whole app session. A service provided in a route's own `providers` array is created fresh when that route boundary is entered and destroyed when the router leaves it (subject to route reuse strategy). This is the mechanism that makes "each feature module gets its own instance of a cache/draft/wizard-state service" work — and it is exactly the behavior NgModule-scoped providers used to give you, still available, just declared on the route config instead of on an `@NgModule`.

**Ownership.** A lazy route boundary with its own providers is a place a team can point to and say "this is ours." The route's component tree, the services scoped to it, and the state those services hold form a unit that can be reasoned about, tested, and changed without a global search across the codebase. This is a *social* fact as much as a technical one, and it's the fact NgModules gave you almost by accident — because the module system forced you to declare a boundary, teams naturally organized around those boundaries. Standalone gives you the tools to draw the same boundary deliberately; it does not draw it for you.

The judgment call, then, is not "NgModules or standalone" — that question is largely settled. The judgment call is: **where do you put your lazy route boundaries, and what do you scope to each one?** Get this wrong and you get one of two failure modes. Draw boundaries too finely (every component its own lazy chunk) and you pay in request overhead and lose any sense of feature cohesion. Draw no boundaries at all (one giant eagerly-loaded standalone tree, one shared folder everyone reaches into) and you've rebuilt the mud ball — now without even the guardrail of a module system nudging people toward grouping.

A reasonable default: **draw a lazy route boundary at each major feature or workflow a user would recognize as a distinct "section" of the app** — not at every component, not only at the top level. Inside that boundary, provide the services that hold state specific to that feature at the route's own provider array so their lifetime matches the feature's lifetime. Anything genuinely cross-cutting (auth state, a design-system service, an app-wide notification bus) lives at the root injector, deliberately, because it is deliberately shared — not because nobody bothered to scope it.

### The honest NgModule position

This deserves stating precisely, because it is a place where a guide can slide from fact into vibe, and the vibe currently circulating is wrong.

As of the current Angular API reference, **`@NgModule` is not marked deprecated.** It has an official guide. It compiles, it works, and Angular has made no announcement of a removal version. Standalone became the *default* for new code starting at v19 (you now write `standalone: false` to opt *into* NgModule membership, an inversion of the old default), but "no longer the default for new scaffolding" is a different fact than "removed" or "deprecated," and conflating them is a mistake worth catching in code review, not just in this lesson.

The correct framing, stated plainly: **NgModules are legacy, not recommended for new code, and still supported.** All three clauses matter and none of them can be dropped. "Legacy" because the ecosystem, the docs, and the tooling default have all moved to standalone — writing new NgModule-based code today swims against the current for no offsetting benefit. "Not recommended for new code" because there's no longer a reason to reach for it when starting something new. "Still supported" because the API surface is present, documented, and un-deprecated, and treating it as already gone will make you rip out working code on a schedule nobody at Angular has actually set.

If a teammate says NgModules are "hard-deprecated" or cites a blog claiming a specific version killed them off, that claim is not backed by the API reference as it currently stands. It's worth pushing back on specifically because it changes the shape of a real decision: if NgModules were truly on a removal countdown, migrating an existing NgModule codebase would be forced, time-boxed work. Since they are not, migrating an existing codebase off NgModules is an **economic decision** — you weigh the migration's cost (schematic-assisted, but not zero-cost, and every constructor-injection edge case has to be checked) against the benefit (mainly: this file structure now matches new hires' first exposure to Angular, and template-driven tooling assumptions align better). For a stable, working NgModule codebase with no other reason to touch those files, "not yet" is a legitimate, defensible answer — and an architect should be able to say so without sounding like they're behind on the framework.

### A boring default state strategy

State-management debates tend to start from "which library" when the first question should be "what's the state actually for, and how long does it need to live." A useful ladder, cheapest option first, each rung only justified when the one below it demonstrably fails:

**Component-local signal.** If a piece of state is read and written only within one component and its direct template — a form field's current value, whether a dropdown is open, the currently-hovered row — it's a `signal()` declared in that component. No injection, no lifetime question, it's created and destroyed with the component. This is the correct home for the overwhelming majority of UI state in any app, and reaching past it prematurely is the single most common over-engineering move in state management.

**Route-or-feature-scoped, service-held signal.** If state needs to be shared across a handful of sibling components within one feature — a multi-step wizard's current step and collected answers, a shared filter set across a list and its detail pane — it belongs in a service that exposes signals, provided in that feature's lazy route `providers` array. The service's lifetime now matches the feature's lifetime: enter the route, get a fresh instance; leave it, the state is gone (unless the route reuse strategy says otherwise, which is itself a decision to make deliberately, not by accident). This is the direct signal-era descendant of the old "feature module with its own providers" pattern, and it is doing the same job.

**`httpResource` / `rxResource` for anything that originates on a server.** If the state in question is fetched data — a list of records, a user's profile, search results — the default is not "fetch it in `ngOnInit` and stuff it into a signal by hand." It's `httpResource` (or `rxResource` when the source is an RxJS stream you don't control) — both stable as of v22. These give you loading/error/value states derived automatically from the request lifecycle, request/response typed together, and a signal-shaped value your templates can read directly, all without hand-rolling a loading boolean and an error field next to every fetched value. Prefer these over reaching for a store to hold "server cache" — that's exactly the job they exist to do.

**Root-provided (`providedIn: 'root'`) service holding signals.** If state genuinely needs to be visible app-wide and outlives any single feature — the authenticated user, a theme preference, a global notification queue — a root-scoped service holding signals is the plain-Angular answer, and it is usually sufficient. This is not a downgrade from "real state management" — it is state management, using the reactivity primitive the framework now ships natively.

**A third-party store.** Only reach here when you have a *specific, named* problem the previous four rungs don't solve — time-travel debugging across a large surface area, a requirement for a normalized entity cache with cross-feature invalidation rules, a team convention already deeply invested in a particular library's devtools and testing patterns. The burden of proof is on the store, not on the signals — the question to ask before adding one is "what does root-provided signals plus `httpResource` actually fail to do here," and if the honest answer is "nothing, I just wanted the familiar shape," that's a sign to stay on the boring path.

The point of stating it as a ladder is that it gives you a default to beat rather than an open debate to re-litigate on every project. A third-party store is not wrong — it's a real tool for real problems — but it should win the argument on its own merits against the boring default, not get reached for out of habit from a pre-signals codebase.

```mermaid
flowchart TD
    Q1{"Read/written only<br/>inside one component<br/>and its template?"}
    Q1 -->|Yes| A["Component-local signal()<br/>lifetime = component"]
    Q1 -->|No| Q2{"Shared across sibling<br/>components in one feature?"}
    Q2 -->|Yes| B["Route-scoped service-held signal<br/>lifetime = feature route"]
    Q2 -->|No| Q3{"Does it originate<br/>from a server request?"}
    Q3 -->|Yes| C["httpResource / rxResource<br/>loading+error+value derived"]
    Q3 -->|No| Q4{"Genuinely app-wide,<br/>outlives every route?"}
    Q4 -->|Yes| D["Root-provided service<br/>(providedIn root), signal-held"]
    Q4 -->|No| E["Reconsider — likely fits<br/>one of the rungs above"]
    D --> Q5{"Named, specific need a store<br/>solves that root signals don't?<br/>(e.g. time-travel debug,<br/>normalized cross-feature cache)"}
    Q5 -->|Yes, concretely| F["Third-party store<br/>justified by that named need"]
    Q5 -->|No / just familiar| D
```

### Application architecture at scale

The lazy route boundary is also the unit that lets an app stay comprehensible as it grows. A root shell holds the truly global concerns; each feature gets its own boundary with its own scoped providers; a shared kernel holds the small set of things every feature legitimately needs. The dependency arrows only point one way — outward from the kernel and shell, never the reverse:

```mermaid
flowchart LR
    Shell["Root shell<br/>(nav, layout, root providers:<br/>AuthService, ThemeService)"]
    Kernel["Shared kernel<br/>(design-system components,<br/>http interceptors, utility pipes)"]
    F1["Feature: Dashboard<br/>(lazy route boundary,<br/>own DashboardFilterState)"]
    F2["Feature: Onboarding<br/>(lazy route boundary,<br/>own WizardState)"]
    F3["Feature: Settings<br/>(lazy route boundary,<br/>no extra providers)"]

    Shell --> F1
    Shell --> F2
    Shell --> F3
    Kernel --> F1
    Kernel --> F2
    Kernel --> F3
    Shell --> Kernel

    F1 -.->|"must not import from"| F2
    F2 -.->|"must not import from"| F3
```

The dotted lines mark the direction that must never happen: one feature reaching directly into another feature's internals. If Dashboard needs something Onboarding owns, that thing either belongs in the shared kernel (if it's genuinely reusable) or the features need to talk through a root-provided service (if it's genuinely cross-feature state) — never a direct import from one feature folder into another. A flat, fully-standalone app with no enforced direction on these arrows is the mud ball described in the intuition section, just with better import autocomplete.

### Testing in the Vitest era

The default unit test runner has changed. `ng test` now defaults to **Vitest**, run through the **`@angular/build:unit-test`** builder — Karma is still selectable, but it is no longer what a fresh project gets. This is a build-tooling change, not a testing-philosophy change: `TestBed` remains the core API for constructing components and services under test, and everything you know about `TestBed.configureTestingModule`, fixture-based assertions, and dependency overrides continues to apply.

One genuinely new capability worth knowing: v22 lets you pass signal-based inputs and outputs directly at component creation, via bindings passed to `TestBed.createComponent`:

```ts
const fixture = TestBed.createComponent(GreetingCard, {
  bindings: [
    inputBinding('name', nameSignal),
    outputBinding('save', onSave),
  ],
});
```

This matters because it lets you drive a signal-input component's inputs the same way its real caller would — through a signal the test controls — rather than reaching into the component instance and setting a property by hand, which sidesteps the input's actual reactive contract.

What this rung will not do is hand you a specific performance number for how much faster Vitest is than Karma. Numbers like that circulate widely in blog posts and marketing copy, and they are exactly the kind of single-source claim this guide's grounding explicitly refuses to assert. What can be said with confidence is structural: the runner changed, the core testing API did not, and the new binding API gives signal-based components a cleaner test-setup story than manually poking at instance properties.

On the shape of the test pyramid itself: nothing about the Vitest switch or the signals shift changes the underlying argument for a pyramid — many fast, narrow unit tests; fewer, slower integration tests through `TestBed` exercising real component/service wiring; a small number of true end-to-end tests through the browser. What *has* shifted is what counts as "integration" inside that pyramid. A component that used to need `TestBed` gymnastics to simulate zone-driven change detection timing now, in a zoneless, signal-based component, updates its view synchronously off signal writes — tests that used to need `fakeAsync`/`tick()` scaffolding purely to force a digest cycle can, in many cases, assert directly after a signal write without that ceremony. That's a testability improvement worth knowing about, described structurally rather than as a benchmark.

### Sequencing a real migration

Migrating an existing Angular app forward is not one change — it's a stack of independent changes with different risk profiles, and the order you tackle them in determines whether you can roll back a bad step without also rolling back three good ones. A defensible sequence, moving from lowest-risk to highest-risk:

**1. Mechanical, schematic-assisted changes first.** Anything Angular ships tooling to do automatically — converting NgModule-declared components to standalone, updating control-flow syntax from `*ngIf`/`*ngFor` to `@if`/`@for`, bumping TypeScript and Node versions to what the target major requires — goes first. These changes are largely mechanical: the compiler and the schematic can verify correctness far better than a human reviewing a diff, the blast radius per change is well understood, and if something goes wrong it's usually a straightforward revert of that one commit. Do this work with the app still on its current runtime semantics — don't combine "convert to standalone" with "also flip to zoneless" in the same commit. One variable at a time.

**2. Runtime-behavior changes next, behind analysis.** Moving to zoneless change detection and to `OnPush` (or, since v22, accepting it as the new default) is not mechanical the way a syntax rewrite is — it changes *when* your app re-renders, and any code relying on zone.js patching to trigger change detection implicitly (a callback that mutates state outside Angular's view of the world, a third-party library assuming zone patching) can silently stop updating the view. Run the `onpush_zoneless_migration` schematic to get an analysis of the codebase before flipping the switch — treat its output as a checklist of places to inspect by hand, not as a green light on its own. This step deserves its own release cycle, separate from the mechanical pass, so that if something breaks, you know it's a change-detection issue and not tangled up with a syntax migration that happened in the same deploy.

**3. Build tooling.** Webpack-based tooling (`@angular-devkit/build-angular`'s webpack path, `@ngtools/webpack`) is deprecated as of v22 — the esbuild/Vite-based application builder is the supported path forward. Do this after the runtime-behavior change, not before or bundled with it, because a build-tool swap can itself introduce subtle differences (bundle splitting behavior, asset handling, dev-server behavior) and you want that class of bug isolated from a change-detection class of bug when something breaks in production.

**4. Forms, last, and per-form.** If you're bringing Signal Forms into an app that currently uses reactive forms, this is not a whole-app rewrite to schedule alongside the other three steps — it's a form-by-form decision, and `compatForm` exists specifically so you don't have to convert an entire app's forms in one push to get any benefit. Pick one form, convert it, ship it, watch it, then pick the next one. Forms carry validation logic, submission side effects, and often the highest density of business rules in a screen — they are the last place you want to be debugging "was this bug caused by the form migration or the build migration" simultaneously.

At each stage, build in an explicit decision point: does the app still work as expected after this step, measured by your actual test suite and a real staging deploy, before you start the next step? If a step fails and the fix isn't obvious within a reasonable window, the honest move is to roll back that one step and re-plan it — not to push forward and try to debug it underneath the next stage's changes as well. A migration that hasn't defined its own abort points isn't a plan, it's a hope.

```mermaid
flowchart TD
    Start(["Begin migration"]) --> S1["Stage 1: Mechanical<br/>(schematic-assisted)<br/>standalone conversion,<br/>control-flow syntax, TS/Node bump"]
    S1 --> C1{"Compiles clean,<br/>tests pass?"}
    C1 -->|No| R1["Revert this file's<br/>conversion, fix, retry"]
    R1 --> S1
    C1 -->|Yes| S2["Stage 2: Runtime behavior<br/>zoneless / OnPush, gated by<br/>onpush_zoneless_migration analysis"]
    S2 --> C2{"Views update correctly<br/>in staging + telemetry?"}
    C2 -->|No| R2["Roll back Stage 2 release<br/>independently of Stage 1"]
    R2 --> S2
    C2 -->|Yes| S3["Stage 3: Build tooling<br/>webpack to esbuild/Vite<br/>application builder"]
    S3 --> C3{"Bundle + dev-server<br/>behavior matches baseline?"}
    C3 -->|No| R3["Roll back build-tool swap,<br/>investigate isolated from<br/>Stage 2 changes"]
    R3 --> S3
    C3 -->|Yes| S4["Stage 4: Forms, per-form<br/>via compatForm"]
    S4 --> C4{"This form ships clean,<br/>observed independently?"}
    C4 -->|No| R4["Roll back only this form,<br/>next form unaffected"]
    R4 --> S4
    C4 -->|Yes| More{"More forms<br/>remaining?"}
    More -->|Yes| S4
    More -->|No| Done(["Migration complete"])
```

---

## The workflow (copy this)

**Step 1: Draw the lazy route boundaries.**
List the major features/workflows in the app a user would recognize as distinct sections. For each, decide: does it get its own lazy route boundary? What services does it need that are scoped to *only* this boundary (own `providers` array on the route), versus services it needs from the root injector?

**Step 2: Write the NgModule position, if the app has any.**
If any part of the codebase is still NgModule-based, write one paragraph stating plainly: what's still on NgModules, why it hasn't moved, and what would make it worth moving (economic terms — cost of migration vs. actual benefit realized). Do not write "it's deprecated so we have to" — that's not the documented status.

**Step 3: Apply the state-placement ladder to three real pieces of state in the app.**
Pick one piece of pure UI state, one piece of feature-shared state, and one piece of server-originated state. Name where each lives under the ladder above and why. If any of them reach for a third-party store, write the specific problem that justifies it — not "the team likes it."

**Step 4: Audit the test setup.**
Confirm which runner the project uses (`ng test --runner`) and whether `TestBed` usage is compatible with signal-input components getting `bindings` at creation time. Note any tests relying on `fakeAsync`/`tick()` purely to force change detection that could simplify once zoneless lands.

**Step 5: Sequence the migration.**
For an app moving to a newer major, write the four-stage plan — mechanical, runtime-behavior (gated by `onpush_zoneless_migration` analysis), build tooling, forms (per-form via `compatForm`) — with an explicit rollback/abort decision point after each stage.

---

## Produce the artifact

```
ARCHITECTURE & MIGRATION MEMO
App:     [Your app name]
Author:  [Name]
Date:    [Date]

─────────────────────────────────────────────────────────────
SECTION 1 — LAZY ROUTE BOUNDARIES
─────────────────────────────────────────────────────────────

| Feature/Route         | Lazy? | Route-scoped providers          | Root-scoped deps used     |
|------------------------|-------|----------------------------------|----------------------------|
| /dashboard             | Yes   | DashboardFilterState             | AuthService, ThemeService  |
| /wizard/onboarding     | Yes   | OnboardingWizardState (steps)    | AuthService                |
| /settings              | Yes   | none needed                      | AuthService, NotifyService |
| /app-shell (nav, etc.) | No — eager, needed at first paint | n/a         | AuthService, ThemeService  |

Rationale: each lazy boundary above matches a section a user perceives as
distinct. OnboardingWizardState is route-scoped because its multi-step draft
state must not survive a user leaving the wizard and returning later.

─────────────────────────────────────────────────────────────
SECTION 2 — NGMODULE POSITION
─────────────────────────────────────────────────────────────

Current state: [e.g., "Two legacy feature modules (ReportsModule,
LegacyAdminModule) remain NgModule-based; everything else is standalone."]

Position: NgModule is not deprecated in the current API reference and carries
no announced removal version. These two modules work, are tested, and are not
blocking any current feature. Migrating them is an economic decision, not a
compliance deadline.

Trigger to migrate: [e.g., "if either module needs a new lazy sub-route, or
if a new hire's onboarding cost from mixed patterns becomes a repeated
complaint, revisit."]

─────────────────────────────────────────────────────────────
SECTION 3 — STATE PLACEMENT
─────────────────────────────────────────────────────────────

| State                          | Ladder rung                        | Why |
|---------------------------------|-------------------------------------|-----|
| Search box current text         | Component-local signal              | Read/written only inside the search component. |
| Onboarding wizard step + answers| Route-scoped service-held signal    | Shared across 4 sibling step components; must reset when leaving the route. |
| Dashboard report list           | httpResource                        | Server-originated; needs loading/error states derived from the fetch. |
| Authenticated user              | Root-provided service (signal)      | Needed app-wide, outlives every route. |
| [none currently]                | Third-party store                   | No current state has demonstrated a need past the above four rungs. |

─────────────────────────────────────────────────────────────
SECTION 4 — TESTING
─────────────────────────────────────────────────────────────

Runner: [Vitest via @angular/build:unit-test / Karma — state which and why
if Karma was deliberately kept]
Signal-binding usage: [where TestBed.createComponent(..., {bindings:[...]})
has replaced manual instance-property pokes]
fakeAsync/tick cleanup candidates: [tests that exist only to force change
detection and could simplify post-zoneless]

─────────────────────────────────────────────────────────────
SECTION 5 — MIGRATION SEQUENCE (v[from] → v22)
─────────────────────────────────────────────────────────────

Stage 1 — Mechanical (schematic-assisted)
  - [standalone conversion / control-flow syntax / TS+Node bump]
  - Abort point: if any schematic-generated diff doesn't compile cleanly,
    fix or revert that file's conversion before proceeding — do not carry
    a broken mechanical change into Stage 2.

Stage 2 — Runtime behavior (zoneless / OnPush)
  - Run onpush_zoneless_migration for analysis first.
  - [list flagged areas needing manual inspection]
  - Abort point: if production telemetry shows missed view updates after
    rollout, roll back this stage's release independently of Stage 1 and 3.

Stage 3 — Build tooling (webpack → esbuild/Vite application builder)
  - Abort point: compare bundle output and dev-server behavior against
    baseline before promoting to production.

Stage 4 — Forms (per-form, via compatForm)
  - Form-by-form list: [form A, form B, ...]
  - Abort point: each form ships and is observed independently; a bad
    conversion on one form does not block or get bundled with the next.

─────────────────────────────────────────────────────────────
OPEN QUESTIONS / RISKS
─────────────────────────────────────────────────────────────
1. [e.g., third-party library X assumes zone.js patching — confirm behavior
   under zoneless before Stage 2 ships]
2. [e.g., LegacyAdminModule's migration trigger — revisit at next planning cycle]
```

---

## Pitfalls

**Pitfall 1: Treating "standalone by default" as "no architecture needed"**
The tell: a codebase where every component imports every other component directly, there is one `shared/` folder that half the app reaches into, and there is no lazy loading anywhere except possibly at the very top level. It compiles, it works in dev, and the initial bundle keeps growing.
Fix: Draw explicit lazy route boundaries at feature/workflow granularity and scope services to them. The absence of a mandatory module system is not the absence of a need for boundaries — it's a request for you to draw them on purpose.

**Pitfall 2: Declaring NgModules "hard-deprecated" without a source**
The tell: a team decision, a PR comment, or an internal wiki page states that NgModules were deprecated or are scheduled for removal in a specific version, usually citing a blog post rather than the API reference.
Fix: Check the current API reference directly. As of now it carries no deprecation notice and no removal version. State the honest three-part position — legacy, not recommended for new code, still supported — and treat any migration of working NgModule code as an economic decision with a named trigger, not a forced compliance deadline.

**Pitfall 3: Reaching for a third-party store as the first move**
The tell: a new project's first architectural decision is "which state library do we install," made before any specific state-sharing problem has actually appeared in the code.
Fix: Work the ladder — component signal, then route-scoped service-held signal, then httpResource/rxResource for server data, then root-provided service — and only add a store when a concrete rung failure can be named. The boring default should lose the argument on its own merits before a store gets added, not by default.

**Pitfall 4: Bundling zoneless migration with a syntax or build migration**
The tell: one release both converts control-flow syntax to `@if`/`@for` *and* flips to zoneless change detection *and* swaps the build tool, all in the same deploy. When something in production stops updating the view, nobody can tell which of the three changes caused it.
Fix: Sequence mechanical changes, runtime-behavior changes (gated by `onpush_zoneless_migration` analysis), and build-tooling changes as separate stages with separate release windows and separate rollback points.

**Pitfall 5: Converting all forms to Signal Forms in one pass**
The tell: a migration plan has a single line item, "migrate forms to Signal Forms," covering every form in the app, scheduled as one PR or one sprint.
Fix: Convert per-form, using `compatForm` to bridge where reactive forms and Signal Forms coexist during the transition. Ship and observe one form before starting the next — forms concentrate business logic and validation rules, and a bad conversion is easier to isolate when it's the only form that changed.

**Pitfall 6: Citing single-source performance numbers as settled fact**
The tell: a design doc or a team Slack message states a specific percentage improvement from switching to Vitest, or a specific LCP improvement from hydration, sourced from one blog post or one vendor claim, presented as an established benchmark for the reader's own app.
Fix: State the structural change honestly (the runner changed, the core testing API didn't; hydration is on by default) without quoting a number you haven't verified against your own app's measurements. If you need a number, measure it yourself.

**Pitfall 7: Assuming a stable-sounding feature has shipped because a blog says so**
The tell: a plan references selectorless components, `@boundary` error boundaries, or TSGo as available, present-day tooling, because a secondary source described them enthusiastically.
Fix: Treat selectorless as contradicted across sources (do not assert it is stable or shipped), `@boundary` as targeted for developer preview in a future quarter and not confirmed shipped, and TSGo as still in a prototyping phase. Distinguish these from genuinely confirmed v22 features like `@angular/aria` and the Angular MCP server, which are real and stable.

---

## Terms used

- **Lazy route boundary**: a router-level split point (`loadComponent`, `loadChildren`) where Angular fetches a separate JavaScript bundle on demand; the boundary that actually determines bundle size, and — when paired with route-scoped providers — service lifetime and feature ownership.

- **Route-scoped provider**: a service declared in a route's own `providers` array rather than at the root injector; created when the route is entered and destroyed when it's left (subject to route reuse strategy), giving state a lifetime matched to the feature.

- **Root-provided service**: a service provided at the application's root injector (`providedIn: 'root'`, or in `bootstrapApplication` providers); lives for the whole app session, the correct home for genuinely app-wide state.

- **Economic decision (re: NgModule migration)**: framing a migration as a cost/benefit weighing (migration effort vs. realized benefit) rather than a compliance deadline — the correct framing for NgModule migration specifically, since no removal version has been announced.

- **State-placement ladder**: the ordered default policy — component-local signal, then route/feature-scoped service-held signal, then `httpResource`/`rxResource` for server-originated data, then root-provided service — that a third-party store must outperform on a named, specific problem before it's justified.

- **`httpResource` / `rxResource`**: stable-as-of-v22 primitives that derive loading/error/value state from an HTTP request or an RxJS source respectively, replacing hand-rolled fetch-plus-loading-boolean patterns.

- **`@angular/build:unit-test`**: the builder behind `ng test`; defaults to running tests via Vitest, with Karma still selectable as an alternative runner.

- **Signal bindings at test creation**: the v22 `TestBed.createComponent(Cmp, {bindings: [inputBinding(...), outputBinding(...)]})` pattern for driving a signal-input/output component's contract directly in a test, rather than setting instance properties by hand.

- **`onpush_zoneless_migration`**: the schematic Angular ships to analyze a codebase ahead of adopting zoneless change detection and `OnPush`, surfacing places likely to need manual inspection rather than performing the change unattended.

- **`compatForm`**: the v22 bridge that lets Signal Forms and reactive forms interoperate, enabling a form-by-form migration instead of an all-at-once rewrite.

- **Application builder**: the esbuild/Vite-based build pipeline (`@angular/build`) that is the supported path forward now that webpack-based tooling (`@angular-devkit/build-angular`'s webpack path, `@ngtools/webpack`) is deprecated as of v22.

- **`@angular/aria`**: a real, stable-as-of-v22 package of headless, unstyled, accessible WAI-ARIA pattern directives — positioned alongside styled Material components and unstyled CDK primitives as the third point of that triangle.

---

## Going deeper

**Read:** The official NgModule guide and the standalone-components guide on angular.dev, read side by side. Notice that the NgModule guide has not been pulled or marked deprecated — read it as evidence for the honest position this lesson argues for, not as an endorsement to write new NgModule code.

**Read:** The Angular guidance on route-level code-splitting and provider scoping. This is the material behind "the lazy route boundary carries real weight" — read it specifically for how provider scope on a route interacts with route reuse strategy, since that interaction is where accidental state leakage across navigations tends to happen.

**Practice:** Take an app you know well (yours or a hypothetical one) and produce the full artifact above — every section, not a subset. Force yourself to write an actual trigger condition in Section 2 rather than "someday." The precision of the trigger is where honest architectural judgment becomes visible, the same way a vague migration plan reveals itself in the absence of named telemetry signals.

**Practice:** Pick one existing test in a real project that uses `fakeAsync`/`tick()` for no reason other than forcing change detection to run. Rewrite it assuming a zoneless, signal-driven component, and notice exactly what ceremony disappears — that difference is the concrete version of the abstract claim "zoneless changes testability," worth more than any cited benchmark.

**Bridge to the rest of the guide:** This rung is the capstone of the Angular guide. Every earlier rung handed you a mechanism — standalone components and the template language, signal-based inputs and outputs, the reactivity model itself, dependency injection and the injector tree, RxJS interop, HTTP interceptors, routing and guards, the three forms systems, zoneless change detection. This rung is where those mechanisms stop being individually correct answers to "how do I do X" and start being pieces you have to weigh against each other under real constraints — team size, existing codebase, migration budget, the honest state of what's actually shipped versus what's still being described in a roadmap post. That weighing, not any single API, is what the Master tier is testing.
