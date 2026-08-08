# Choosing a Frontend Framework: React vs Vue vs Angular
## Dictionary

Every term used across this guide, defined plainly and alphabetised. Two families of vocabulary live here on purpose: the framework-specific terms you need to read the convergence argument (signals, zoneless, the compiler, Vapor Mode, DI, SFC, RSC, hydration), and the decision vocabulary this guide actually teaches (hiring pool, bus factor, governance, TCO, migration path, ADR). For framework internals beyond what's defined here, go to [../react/_index.md](../react/_index.md), [../vue/_index.md](../vue/_index.md), or [../angular/_index.md](../angular/_index.md). For the general decision method, go to [../frontend-architecture-tradeoffs/_index.md](../frontend-architecture-tradeoffs/_index.md).

---

**ADR (Architecture Decision Record)** — A short written document that captures a technical decision: the context that forced it, the options considered, the choice made, and the consequences accepted. This guide's Rung 9 decision record is a framework-flavored ADR. Without one, a decision gets re-litigated every time someone new joins and disagrees.

**Bakeoff** — A time-boxed, scoped comparison where the same non-trivial vertical slice (real auth, a data grid, a form with server-side validation) is built in the finalist frameworks and judged against criteria written down *before* anyone saw the code. A bakeoff with a trivial task (a todo list) or criteria written after the fact proves nothing — see Rung 9.

**Binding constraint** — The single input in a constraint sheet that, if it changed, would change the framework decision. Naming it converts a sprawling debate into one testable question. See Rung 2.

**Bus factor** — The number of people who could leave before a team loses the ability to maintain a system. A small, specialized hiring pool (e.g., deep Angular expertise in a niche market) can mean a lower bus factor even when the framework itself is well-supported — see Rung 4.

**Ceiling (learning curve)** — How long it takes a new engineer to stop writing subtly wrong code that still passes review. Distinct from the floor. Angular's ceiling is unusually low because the framework's opinionation limits how wrong the code can quietly be; React's is higher because ecosystem choices and re-render intuition take longer to internalize. See Rung 6.

**Compiler (React Compiler)** — A build-time tool, stable at version 1.0 since October 2025, that automatically inserts the memoization (`useMemo`, `useCallback`, `React.memo`) an engineer used to write by hand. It is React's route to automatic update-tracking. React did **not** adopt signals — it kept immutable props and top-down re-render, and moved the optimization work to compile time instead. See Rung 1, and depth in [../react/_index.md](../react/_index.md).

**Composition API** — Vue's function-based API for organizing component logic (`ref`, `computed`, `watch`, etc.), authored inline in a component via `<script setup>`. It is the established default for new Vue code. The **Options API** (component logic organized into `data`, `methods`, `computed` blocks) remains fully supported and is not deprecated — Vue's dual-API stance is deliberate. See Rung 3.

**Constraint sheet** — The document built *before* naming a framework: team size and shape, existing skills, hiring market, timeline hardness, platform surfaces, industry/compliance posture, expected codebase lifespan, and what already exists. The framework name is the sheet's output, not its input. See Rung 2.

**Convergence (the convergence thesis)** — The observation that by 2026 all three frameworks reached the same practical outcome — automatic, fine-grained update tracking so engineers stop hand-optimizing renders — by three different routes: React via the compiler, Angular via signals, Vue via already-fine-grained reactivity now shedding its virtual DOM in Vapor Mode. The consequence is that raw render speed stopped being a deciding factor. This is the thesis the whole guide holds. See Rung 1.

**Degrees of freedom** — How many architectural decisions a framework leaves open versus makes for you. Angular makes the most decisions (one blessed router, one blessed forms library, `ng update` migrations); React makes the fewest (routing, state, data fetching, forms, and styling are all separate choices); Vue sits between with official-but-optional defaults (vue-router, Pinia). This axis inverts with team scale — see **governance**, and Rung 5.

**Dependency Injection (DI)** — A pattern where a component declares what services it needs and a container supplies them, rather than the component constructing its own dependencies. Angular's defining architectural feature: hierarchical injectors, with `inject()` as the preferred functional form over constructor injection, and `providedIn: 'root'` for tree-shakable providers. See Rung 3, and depth in [../angular/_index.md](../angular/_index.md).

**Floor (learning curve)** — How quickly a new hire ships a real, working pull request. Distinct from the ceiling. React has the lowest floor of the three (the entry is genuinely easy); Angular has the highest (DI, CLI conventions, and a large blessed API surface front-load the first weeks). See Rung 6.

**Governance** — The ongoing organizational work of keeping many engineers and teams consistent on a framework's unopinionated decisions: a platform team, a starter template, lint rules, a shared component library, upgrade campaigns. This work is real headcount whether or not it's budgeted, and it is the hidden cost behind React's degrees of freedom at scale. See Rung 5.

**Hiring pool** — The population of engineers who can realistically work on a given framework, scoped to *your* actual market (city, salary band, contractor channel, remote radius) rather than the global aggregate. A hard technical input to the framework decision, not an HR afterthought. See Rung 4.

**Hydration** — The process by which a client-side framework attaches interactivity (event listeners, state) to HTML that was already rendered on the server, so the page becomes usable without a full client-side re-render from scratch. All three frameworks converged on offering server rendering with hydration as a standard rendering mode (RSC in React/Next.js, Nuxt's hybrid rendering in Vue, Angular SSR with hydration). See Rung 1 and Rung 7.

**Meta-framework** — A layer built on top of a core framework that adds routing, server rendering, and build conventions, turning a library into a full application platform. Next.js and React Router sit above React; Nuxt sits above Vue; Angular ships its meta-framework concerns (SSR, router, forms) as part of the core. In practice, teams adopt a meta-framework more than they adopt a bare framework. See Rung 7.

**Migration path** — The realistic route from an existing codebase to a target state, ranked by cost: modernize in place, route-level strangler (two apps behind one router or reverse proxy), a shared design-token or web-component seam, micro-frontends, or full rewrite. Migration path is the central artifact of Rung 8, where "what you already run" is priced as a genuine competitive advantage rather than dismissed as legacy drag.

**RSC (React Server Components)** — A React component type that renders on the server and never ships its code to the browser, reducing client bundle size and enabling server-side data access inside components. Production-real and no longer experimental as of 2026, most maturely hosted in Next.js, but adoption is genuinely uneven — teams report server/client boundary coupling and smaller-than-expected wins. The honest framing is "mature enough to ship, still has sharp edges." See Rung 7, and depth in [../react/_index.md](../react/_index.md).

**Ramp-up** — The calendar time and cost for a new hire to become a fully productive, low-risk contributor on a given framework, combining the **floor** and the **ceiling**. See Rung 6.

**SFC (Single-File Component)** — Vue's `.vue` file format, combining a component's template, script, and scoped styles in one file. The Composition API's `<script setup>` syntax is authored inside an SFC. See Rung 3, and depth in [../vue/_index.md](../vue/_index.md).

**Signals** — A reactivity primitive that tracks exactly which pieces of state a given computation depends on, so that when state changes, only the dependent work re-runs — without a diffing pass over a larger tree. Angular's signals (`signal`, `computed`, `effect`, `linkedSignal`, signal-based inputs and queries) are stable and are the recommended default for component state, RxJS remaining available for streams and async composition. Vue's reactivity has always been fine-grained and proxy-based, which is why Vue never needed a "signals migration" the way Angular did. React deliberately did **not** adopt signals — see **compiler**. See Rung 1, and depth in [../angular/_index.md](../angular/_index.md).

**Standalone components** — Angular's default component authoring model, where a component declares its own imports directly rather than being registered inside an `NgModule`. Complete and default as of 2026; `NgModule` remains supported for backward compatibility. See Rung 3.

**TCO (Total Cost of Ownership)** — The full cost of a framework choice over its useful life, not just the cost to build the first version: hiring cost, ramp-up cost, governance cost, ecosystem/long-tail dependency cost, and eventual migration cost. The organizing idea behind treating a framework choice as an org-level decision rather than a technical preference — see Rungs 4 through 8.

**Vapor Mode** — A second, opt-in compilation strategy in Vue that compiles templates directly to fine-grained DOM operations, dropping the virtual DOM for components that opt in. As of this guide's writing, Vapor Mode is **feature-complete in the Vue 3.6 release candidate, not shipped stable, and not the default** — it is not accurate to say Vue 3.6 is out or that Vue has dropped the virtual DOM generally. See Rung 1, and depth in [../vue/_index.md](../vue/_index.md).

**Virtual DOM (VDOM)** — An in-memory representation of the UI tree that a framework diffs against the previous version to compute the minimal set of real DOM changes needed. React keeps the virtual DOM and instead automates the memoization around it (see **compiler**); Vue's Vapor Mode is specifically an effort to remove the virtual DOM render layer for components that opt in; Angular's model does not use a virtual DOM — its change detection targets components directly.

**Zoneless (zoneless change detection)** — Angular's change-detection model, stable since Angular v20.2 and the default for new apps by v21/v22, in which the framework uses signal-driven, targeted updates instead of Zone.js's global monkey-patching of browser APIs to detect changes. Existing apps can migrate incrementally; Zone.js remains supported but is no longer required. See Rung 1, and depth in [../angular/_index.md](../angular/_index.md).
