# The Convergence Reality: Why Performance Stopped Deciding

> By mid-2026, React, Vue, and Angular all solved the same problem — stop re-running work whose inputs didn't change — using three different mechanisms. The benchmark gap that used to separate them was never really "framework A vs framework B." It was hand-optimized code vs unoptimized code, and all three frameworks just automated the optimization away.

**Tier:** Beginner
**Lesson:** L01 of 10 — Frontend Framework Selection

## Intuition

Picture three kitchens that all used to have the same problem: the cook re-chops every vegetable for every dish, even the ones that haven't changed since last order. Customers wait. Reviews complain about speed.

Ten years ago you'd have judged these kitchens by stopwatch — time an order, compare the plates. That's what "framework benchmarks" were: stopwatch comparisons of rendering speed, and for a long time the numbers actually meant something, because some kitchens had prep-ahead systems and others didn't.

By 2026, all three kitchens installed a system that tracks which ingredients actually changed and only re-chops those. They installed *different* systems — one kitchen built a robot that watches the walk-in fridge and flags what moved (that's Angular's signals), one kitchen was already organized around small labeled containers so it always knew what changed without needing a robot, and now it's ripping out the "replate the whole dish" habit entirely (that's Vue's Vapor Mode, still being installed as of today), and the third kitchen kept the head chef's exact old workflow but hired an inspector who pre-marks the order ticket with what's stale before the chef even looks at it (that's React Compiler).

Different systems. Same effect: the cook stops manually deciding what to redo. And once all three kitchens have *some* version of this system running, timing them with a stopwatch tells you almost nothing about which kitchen to eat at. What actually matters now is: which kitchen has staff you can hire in your city, which one has a head chef who enforces one way of doing things across five locations, how long it takes a new hire to get productive, and what kitchen you already built.

That's the whole thesis of this guide, compressed into one lesson: **the performance question that used to justify a framework choice has been mostly answered for all three contenders. What's left is an organizational question, not an engineering one.**

## What's actually happening

### The false question this guide refuses to answer

If you go looking for "React vs Vue vs Angular performance 2026," you'll find articles with confident-looking bar charts and percentages. Treat every one of them with suspicion unless it links to a methodology you can actually inspect. The honest position — the one this guide takes — is that the benchmark-driven decision was already dying by 2023 and is close to dead now, for reasons this lesson explains. If you remember one sentence from this entire ladder, make it this one: **anyone who picks a framework primarily on a rendering benchmark in 2026 is answering a question that stopped being the deciding factor.**

That doesn't mean performance is irrelevant. It means the *specific* performance dimension benchmarks measure — "how fast does this framework re-render a component tree when data changes" — converged across all three frameworks, while the performance dimensions that actually hurt users in production (bundle size, hydration, network waterfalls, third-party scripts) never had much to do with framework choice in the first place.

### Route 1: Angular went to runtime signals and deleted the old model

Angular didn't bolt signals onto its old change-detection system as an option. It built a new reactivity primitive — `signal()`, `computed()`, `effect()`, signal-based inputs, signal-based queries — declared the whole set stable, and then did something more drastic: it made **zoneless change detection the default for new applications**, stable since Angular v20.2. That means Zone.js — the mechanism Angular used for a decade to monkey-patch nearly every async browser API (`setTimeout`, `addEventListener`, promises, all of it) just so it could figure out "something might have changed, better re-check everything" — is now optional, not load-bearing.

That's worth sitting with for a second, because it's a genuinely large architectural move. Zone.js was Angular's original answer to "how do I know when to re-render": patch the entire browser runtime and treat *any* async event as a signal to re-check the whole tree, then let a diffing pass sort out what actually changed. It worked, but it was blunt — the equivalent of re-chopping every vegetable on every order because you can't tell which ticket triggered the kitchen bell. Signals replace that with targeted, dependency-tracked updates: a `signal` knows exactly which `computed` and which template bindings read it, so an update touches only the parts of the tree that actually depend on the value that changed. Existing Angular apps don't have to migrate all at once — it's an incremental move — but new apps in mid-2026 are zoneless and signal-based by default.

Angular kept RxJS fully supported and interoperable — it's still the right tool when you're composing streams of async events (websocket messages, typeahead debouncing, that kind of thing) — but the default unit of component state moved to signals.

### Route 2: Vue was already fine-grained — now it's removing the render layer that's left

This is the one search results get wrong most often, so slow down here. Vue's reactivity system has *always* been dependency-tracked and fine-grained — that's what the Proxy-based reactivity Vue introduced years ago actually does: when a component reads `state.count`, Vue records that dependency, and when `count` changes, only the things that actually read `count` get notified. Vue never needed a "signals migration" the way Angular did, because Vue's core reactivity primitive was already doing the job signals do elsewhere. If you've written Composition API code with `ref()` and `computed()`, you've been using something signals-shaped since before "signals" was the industry's buzzword.

What Vue *did* still have, until recently, was a virtual DOM render layer sitting on top of that reactivity system — components still re-ran a render function that produced a virtual tree, which then got diffed against the previous tree to figure out what DOM to touch. Fine-grained reactivity told Vue *which* component needed to re-render; the VDOM diff was still how it figured out *what inside that component* actually needed to change in the real DOM.

**Vapor Mode removes that layer.** It's a second compilation strategy — same `<script setup>` single-file-component authoring surface you already know — that compiles templates directly into fine-grained DOM operations instead of producing a virtual tree to diff. Components that opt into Vapor skip the VDOM entirely for their own rendering.

Here's the part to get exactly right, because it's the single most-repeated wrong claim in this space: **as of August 2026, Vapor Mode is feature-complete in the Vue 3.6 release candidate. It is not in a stable release. It is not the default. It is 100% opt-in.** Latest *stable* Vue on npm is 3.5.41. The 3.6 line exists only as `rc` and `beta` dist-tags. Official guidance describes bounded adoption — using Vapor for part of an existing app, or building a small new app entirely in Vapor — not "turn it on and your whole app is VDOM-free." Nobody has shipped a large production app on stable Vapor because stable Vapor doesn't exist yet.

### Route 3: React kept the old model and built a compiler to optimize it for you

React took a philosophically different path than the other two, and the framing matters enough that it's worth stating as a rule: **React did not adopt signals.** If you write or read anything claiming "React added signals in 2026," that claim is wrong and you should distrust the rest of the source it came from.

What React actually shipped is **React Compiler**, which hit 1.0 — stable — in October 2025. Before the compiler, React's performance story for large apps depended on developers manually telling React what *not* to recompute: wrapping expensive calculations in `useMemo`, wrapping callback functions in `useCallback`, wrapping components in `React.memo`. This worked, but it was opt-in, easy to forget, easy to get wrong (a `useMemo` with a wrong dependency array is a classic bug source), and it cluttered code with performance bookkeeping that had nothing to do with what the component was actually trying to do.

React Compiler is a build-time tool. It reads your normal React code — no `useMemo`, no `useCallback`, no source rewrites required — and automatically inserts the memoization a disciplined engineer used to have to write by hand. The mental model stays exactly the same as classic React: props are immutable, a re-render is a top-down function call that produces a new virtual tree, and React still reconciles that tree against the DOM. The compiler doesn't change *how* React thinks about updates; it changes *who* does the busywork of preventing unnecessary ones. React partnered with Vite, Next.js, and Expo so new projects can start with the compiler enabled, and `eslint-plugin-react-hooks`'s recommended presets now include compiler-powered lint rules that catch patterns the compiler can't safely optimize.

The numbers React's own team published (Meta Quest Store: up to ~12% faster initial loads and cross-page navigation, some interactions over 2.5x faster) are real, but they're one company's report about one app, not a generalizable "React is now N% faster" claim — treat them the way you'd treat any vendor benchmark, as directionally interesting and not as a spec you can promise your own app will hit.

### Why the benchmark gap was never really about frameworks

Here's the mechanism worth understanding, because it explains *why* convergence happened, not just *that* it happened.

For years, framework benchmarks mostly measured this: an engineer who has memorized every `useMemo` boundary, tuned every dependency array, and hand-split every component for minimal re-render surface, writing a "React app" — versus a framework like Svelte or Solid where the compiler or fine-grained reactivity gave you that optimization for free, by default, without requiring the engineer to know where to put it. The gap in the numbers was real. But it was mostly a gap between **disciplined manual optimization and automatic optimization**, not a gap between what React-the-library and Svelte-the-compiler were fundamentally capable of. Most teams, most of the time, do not have an engineer with the discipline (or the time budget) to hand-optimize every render path in a large app. So in practice, real-world React apps often shipped without full manual optimization, and the benchmarks looked worse than React's ceiling actually was.

What changed in 2025-2026 is that all three frameworks closed that gap by making the optimization automatic:

- Angular's signals mean a component only re-evaluates the parts of its template that actually depend on changed data — no developer had to write that boundary by hand.
- Vue's reactivity already did this by default for years; Vapor Mode (still RC, remember) removes the one remaining layer of indirection.
- React Compiler inserts the `useMemo`/`useCallback`/`React.memo` equivalent automatically, so an app written by a team that never mastered manual memoization now performs closer to one that did.

In other words: the specific inefficiency that made "unoptimized React" or "unoptimized Vue" look slow in a benchmark is being compiled or signal-tracked away in all three ecosystems. That's the convergence. It's not that the three frameworks became identical — the mechanisms above are genuinely different in how they work and what they let you assume as a developer, and L03 will walk through those differences honestly. It's that **the dimension benchmarks were measuring stopped separating the frameworks, because the dimension itself got automated out of the developer's hands everywhere.**

### What actually dominates real page speed now

If the re-render optimization gap is mostly gone, what's left that actually determines whether a real app feels fast? None of it is particularly framework-specific in 2026:

- **Network waterfalls** — how many round trips does the browser make before the page is usable, and are they sequential or parallel.
- **Bundle size** — how much JavaScript has to download and parse before anything runs, which is a function of your dependencies and code-splitting discipline more than your framework's core.
- **Hydration cost** — for server-rendered apps, the gap between "HTML painted" and "page actually interactive." All three ecosystems now offer a server-rendering story (React Server Components most maturely via Next.js, Nuxt's hybrid rendering for Vue, Angular SSR with hydration) and all three have real, unresolved sharp edges in that story — this converged too, including the rough edges.
- **Image and font handling** — often the single biggest contributor to perceived load time, and entirely orthogonal to which UI framework you picked.
- **Third-party scripts** — analytics, chat widgets, ad tech. Frequently the actual performance villain in production apps, and no framework choice fixes it.
- **The shared build substrate** — Vite (created by Evan You, originally for Vue) is now the dev-server and bundler underneath React and Angular tooling too. Even the "which bundler is faster" argument stopped being a framework-differentiator, because the industry mostly standardized on one bundler.

None of this is an argument that performance doesn't matter. It's an argument that the *place* where performance is won or lost moved away from "which framework's reactivity model" and toward decisions you make regardless of framework: what you ship over the network, how you render on the server, and what third-party code you let onto the page.

## The workflow (copy this)

When you catch yourself — or a teammate, or a blog post — reaching for a performance argument to justify a framework pick, run it through this sequence before you accept the claim:

1. **Ask what's actually being measured.** "Framework X is faster" almost always means "framework X's default configuration re-renders less unnecessary work than framework Y's default configuration in this specific synthetic test." That's not the same as "apps built in X will feel faster to users."
2. **Ask whether the comparison predates the compiler/signals/Vapor rollout it's being cited against.** A lot of "React is slow because of unnecessary re-renders" content was written before React Compiler 1.0 (Oct 2025) and is now describing a problem that ships with an automatic fix.
3. **Ask whether the number attaches to a name and a method, or to nothing.** "The React team measured up to 12% faster loads on Meta Quest Store" is attributable and falsifiable. "Vue is now 97% faster with Vapor Mode" attached to no named source is not — treat it as marketing until you can trace it.
4. **Ask what's actually slow in the app you're building.** If your app's real bottleneck is a 4MB bundle, six sequential API calls before first paint, and an unoptimized hero image, no framework's reactivity model saves you. Fix the thing that's actually the bottleneck.
5. **If performance genuinely survives all four filters as the deciding factor**, name the specific workload it applies to (e.g., "a data grid re-rendering 10,000 rows on every keystroke") rather than reaching for the framework's brand as a whole. Framework-level performance claims almost never survive being made that specific — and if a claim *does* survive being made that specific, that's a sign it might be real.

## Produce the artifact

Take a framework-performance claim you've actually seen — in a blog post, a coworker's Slack message, a conference talk, anywhere — and run it through the five-step workflow above. Write two or three sentences of output: what was actually being measured, whether it's attributable to a named source, and whether the real-world bottleneck it implies is even the one your (or a hypothetical) app has. This is the muscle you're building in this lesson: not memorizing "React uses a compiler, Angular uses signals," but developing the reflex to ask "is this actually a framework question" before spending organizational energy on a benchmark-driven decision.

## Pitfalls

**Pitfall: "We should pick Vue because Vapor Mode makes it fastest now."**
Vapor Mode is not stable and not default as of mid-2026 — it's feature-complete in the 3.6 release candidate. If you build production plans around Vapor today, you're building on a moving pre-release target, and "we already use Vue and can adopt Vapor incrementally when it's stable" is a completely different, much more defensible statement than "Vue is fastest because of Vapor." Say the second one in an interview or a decision record and an interviewer who knows the ecosystem will immediately know your information is stale.

**Pitfall: "React added signals, so now it works like Angular."**
No. React Compiler and Angular signals solve the same user-facing problem (stop wasted re-renders) through opposite mechanisms — a build-time compiler that preserves React's existing immutable-props/top-down-render mental model, versus a runtime primitive that replaces Angular's old dirty-checking model outright. Conflating them tells anyone technical that you don't actually understand either mechanism. L03 covers the practical implications of that difference in depth.

**Pitfall: treating the Meta Quest Store numbers, or any single vendor's published benchmark, as a general performance ranking.**
"Up to 12%" and ">2.5x faster on some interactions" are true, specific, attributable claims about one app measured by the team that built the feature. They are not a claim that "React is now N% faster than Vue and Angular" — no such comparative claim exists from a credible source as of this writing. Cite the number attached to its actual source and scope, or don't cite it.

**Pitfall: benchmarking synthetic re-render speed and calling it "the performance decision."**
Even where real differences exist between the three frameworks' reactivity mechanisms, they're now smaller than the effect of your bundle size, your server-rendering strategy, and your third-party script tags. A team that spends a sprint benchmarking framework re-render speed and zero time on bundle analysis has optimized the wrong axis.

**Pitfall: assuming convergence means "the frameworks are now interchangeable."**
They converged on *one specific axis* — automatic update tracking — not on architecture, opinionatedness, ecosystem shape, or governance model. L03 through L08 of this ladder are entirely about the axes that *didn't* converge, which is where the real decision lives. Convergence on performance is what *clears the deck* for those other questions to be the ones that matter — it doesn't mean the questions went away.

## Terms used

- **Reactivity** — a system's mechanism for detecting that a piece of data changed and propagating that change to whatever depends on it, without the developer manually re-running everything.
- **Fine-grained reactivity** — a reactivity system that tracks dependencies at the level of individual values (not whole components), so an update touches only the specific bindings that actually read the changed value. Vue's Proxy-based reactivity and Angular's signals are both fine-grained; classic pre-compiler React's re-render model was coarser (a whole component re-runs, even parts that didn't depend on what changed) until React Compiler started pruning that automatically.
- **Virtual DOM (VDOM)** — an in-memory tree representation a framework builds to figure out what changed before touching the real browser DOM, by diffing the new tree against the previous one. React still uses this. Vue uses it by default and skips it for components that opt into Vapor Mode.
- **Zone.js / zoneless** — Zone.js was Angular's old mechanism for detecting "something might have changed" by monkey-patching browser async APIs, forcing a full change-detection pass on any async event. Zoneless means Angular no longer requires that patching, relying on signals for targeted updates instead. Stable since Angular v20.2, default for new apps by v21/v22.
- **Compiler (in this context)** — a build-time tool that transforms your source code before it ships, rather than doing work at runtime. React Compiler analyzes your components at build time and inserts memoization; it is not something your app calls or configures at runtime the way you'd call a hook.
- **Hydration** — the process of a server-rendered HTML page becoming interactive in the browser, by attaching JavaScript event handlers and reactivity to already-painted markup. A known cost center in all three ecosystems' server-rendering stories.
- **Memoization** — caching the result of an expensive computation (or a function/component's rendered output) so it isn't redone when its inputs haven't changed. What `useMemo`/`useCallback`/`React.memo` did manually, and what React Compiler now does automatically.

## Going deeper

- For what the three reactivity/rendering architectures mean in practice once you're actually writing code — not just "how they got fast," but how they differ in what you can assume as a developer — see [L03 The Three Architectures, Compared Honestly](./L03-three-architectures-honestly.md).
- For the constraints that should actually drive your framework decision now that performance has been mostly neutralized — team, hiring pool, existing codebase, industry — see [L02 Reading the Real Constraints Before Naming a Framework](./L02-reading-the-real-constraints.md).
- For deep, full-ladder coverage of each framework on its own terms — not as a comparison, but as a complete curriculum — see [../react/_index.md](../../react/_index.md), [../vue/_index.md](../../vue/_index.md), and [../angular/_index.md](../../angular/_index.md).
- For the general decision-process framework this guide's method borrows from, see [../frontend-architecture-tradeoffs/_index.md](../../frontend-architecture-tradeoffs/_index.md).

## TL;DR

By mid-2026, all three major frameworks automated away the specific inefficiency that rendering benchmarks used to measure — the gap between hand-optimized and unoptimized re-render behavior — but they did it through three different mechanisms: Angular adopted stable, zoneless-by-default signals (a runtime primitive, deleting its old Zone.js dirty-checking model); Vue's fine-grained proxy reactivity was already there, and Vapor Mode (feature-complete only in the 3.6 release candidate, not stable, not default) is now removing its remaining virtual-DOM render layer; React did not adopt signals — it shipped React Compiler 1.0, a build-time tool that auto-inserts the memoization developers used to write by hand, while keeping React's classic immutable-props, top-down, virtual-DOM model intact. Because all three now avoid recomputing unchanged work automatically, raw re-render benchmarks no longer meaningfully separate them — what actually differentiates real page speed today is bundle size, network waterfalls, hydration cost, and third-party scripts, none of which is primarily a framework decision. Watch for four specific false claims: "React added signals" (false — it added a compiler), "Vue 3.6 is out" (false — 3.5.41 is latest stable), "Vapor Mode is stable/default" (false — RC-only, opt-in), and any framework-vs-framework performance percentage without a named, attributable source (treat as marketing).

<details>
<summary>Check yourself</summary>

Before checking answers, try to answer from memory:

1. What specific problem did all three frameworks converge on solving, and why did that make old-style rendering benchmarks stop mattering?
2. Did React adopt signals? If not, what did it adopt instead, and how does that mechanism differ philosophically from Angular's approach?
3. Is Vapor Mode stable and on by default in Vue in mid-2026? What is its actual status, precisely?
4. Name three things that now dominate real-world page performance more than a framework's reactivity model does.
5. Why was the pre-2025 benchmark gap between frameworks often really a gap between "hand-optimized" and "unoptimized" code rather than a gap between the frameworks' ceilings?

Answers:
1. All three now automatically avoid recomputing/re-rendering work whose inputs didn't change — Angular via runtime signals, Vue via its existing fine-grained proxy reactivity (soon minus the VDOM in Vapor Mode), React via a build-time compiler. Because the manual-optimization gap that used to differentiate them got automated away everywhere, the thing benchmarks measured stopped separating the frameworks.
2. No. React shipped React Compiler 1.0 (Oct 2025), a build-time tool that auto-inserts memoization (replacing manual `useMemo`/`useCallback`/`React.memo`) while keeping React's classic immutable-props, top-down re-render, virtual-DOM model. Angular instead replaced its runtime model itself — deleting Zone.js's blanket dirty-checking in favor of targeted, signal-driven updates.
3. No. Latest stable Vue is 3.5.41; Vapor Mode is feature-complete only in the 3.6 release candidate (`rc: 3.6.0-rc.2` on npm) and is opt-in, not a whole-app default, when it does ship.
4. Any three of: network waterfalls, bundle size, hydration cost, image/font handling, third-party scripts.
5. Because most teams don't have the discipline or time budget to hand-place every `useMemo`/`useCallback` boundary correctly across a large app, so real unoptimized code (common in practice) looked much slower in benchmarks than a framework's actual architectural ceiling — a gap that automatic optimization (compiler or signals) closes regardless of developer discipline.

</details>
