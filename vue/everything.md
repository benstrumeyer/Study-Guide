Vue. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/vue/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/vue/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/vue/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/vue/high-level-lesson.md)
5. [Reactive Form](https://github.com/benstrumeyer/Study-Guide/blob/main/vue/lessons/L01-reactive-form.md)
6. [Watch Effect](https://github.com/benstrumeyer/Study-Guide/blob/main/vue/lessons/L02-watch-effect.md)
7. [Composables Slots](https://github.com/benstrumeyer/Study-Guide/blob/main/vue/lessons/L03-composables-slots.md)
8. [Shallow Ref Perf](https://github.com/benstrumeyer/Study-Guide/blob/main/vue/lessons/L04-shallow-ref-perf.md)
9. [Teleport Keep Alive](https://github.com/benstrumeyer/Study-Guide/blob/main/vue/lessons/L05-teleport-keep-alive.md)
10. [Pinia Auth Spa](https://github.com/benstrumeyer/Study-Guide/blob/main/vue/lessons/L06-pinia-auth-spa.md)
11. [Nuxt Hydration](https://github.com/benstrumeyer/Study-Guide/blob/main/vue/lessons/L07-nuxt-hydration.md)
12. [Reactivity Internals](https://github.com/benstrumeyer/Study-Guide/blob/main/vue/lessons/L08-reactivity-internals.md)
13. [Component Library](https://github.com/benstrumeyer/Study-Guide/blob/main/vue/lessons/L09-component-library.md)
14. [Cross Framework Islands](https://github.com/benstrumeyer/Study-Guide/blob/main/vue/lessons/L10-cross-framework-islands.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/vue/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/vue/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/vue/dictionary.md)


Part 1. Index.

Vue.

The ladder.
Reactive form (Vue), ref as state and computed as derived value, with proxy track/trigger driving a form's validity, error message, submit binding and live preview.
Watch vs watchEffect, watch is lazy with an explicit source and old/new values; watchEffect is eager and auto tracks its reads; lifecycle hooks share the same batching scheduler.
Composables & scoped slots, Extract reactive logic into composables called inside setup, invert rendering control with scoped slots, and share a ref down the tree via provide/inject.
Reactivity depth, ref, reactive, shallowRef, shallowReactive and toRefs decide how deep the proxy walks, which is the main performance lever on large objects.
Teleport, KeepAlive & custom directives, Escape hatches: Teleport moves DOM out of the tree, KeepAlive caches instances instead of destroying them, custom directives give imperative element access.
Pinia + Vue Router auth SPA, A Pinia store as one shared reactive session instance, with router beforeEach guards reading route meta flags to allow, redirect or cancel navigation.
Nuxt hydration model, Server HTML plus payload, then node by node hydration; mismatches from time dependent values or environment branches, and deferring browser only content to fix them.
Reactivity internals, Proxy get calls track and set calls trigger against a global active effect pointer; microtask scheduling batches writes, and synchronous flush causes watcher cascades.
Component library & plugin system, The install(app, options) plugin contract, global component registration, config via globalProperties and provide, prop validators, and SSR safe library authoring.
Cross framework islands, Each island is a mount plus cleanup contract; createApp gives Vue an isolated app instance per slot so runtimes can be swapped one island at a time.

Reference.
Rubric, rate yourself
Concepts, the route up
Dictionary, every term


Part 2. Rubric.

Vue, Rubric.

Ten levels, one per lesson in this guide. Each level says what you can actually do, and then gives the honest signal that you are stuck between that level and the next, the specific thing that still surprises you.

Read the level descriptions before you pick a number. The useful answer is the lowest level whose "can do" you can demonstrate without looking anything up, not the highest level whose vocabulary you recognize.

Companion route up./concepts.md.

Level 1, Reactive state and derived values.

Source lesson./lessons/L01 reactive form.md

You can: Hold state in refs and express everything downstream of that state as computed rather than as a second variable you remember to update. You can build a form where field validity, an error message's visibility, a submit button's disabled binding, and a live preview panel all derive from the same two refs. You can explain why a ref has a at all, reads and writes have to be interceptable, and what "track on read, trigger on write" means when you say it. You know a computed caches and only recomputes when a tracked dependency actually changed.

Stuck between 1 and 2 if: you still find yourself writing an isValid variable and then hunting for every place that has to keep it up to date. Deriving vs storing is the whole level; if you store, you are still below it.

Level 2, Choosing your reaction: watch, watchEffect, lifecycle.

Source lesson./lessons/L02 watch effect.md

You can: Pick between watch and watchEffect on purpose and defend the pick. You know watch is lazy with an explicit source and hands you, which makes it the right call for compare before and after logic; watchEffect is eager, auto tracks whatever it reads on its first run, and gives you no old value. You reach for deliberately instead of being confused that watch didn't fire on setup. You know ref wraps a single value and reactive wraps a plain object that must not be destructured. You cancel watchers and release resources in onUnmounted, and you know all of this rides the same batching scheduler.

Stuck between 2 and 3 if: a watchEffect fires when you didn't expect it and you have to guess why, instead of reading the function body and pointing at the reactive read that caused it.

Level 3, Extracting logic: composables, slots, provide/inject.

Source lesson./lessons/L03 composables slots.md

You can: Write a composable, a plain function called inside setup that owns its own refs, its own onMounted/onUnmounted, and returns live reactive state, and explain that the only "magic" is that lifecycle hooks register against the currently active component instance. You can build a component that owns structure while the caller owns presentation, by calling scoped slot functions with scope data and letting the parent branch on it. You can hand a ref down through provide/inject with a typed injection key so that deeply nested consumers update through normal reactivity instead of prop drilling.

Stuck between 3 and 4 if: you can consume composables but every new reusable behavior still ends up copy pasted into components, or your only tool for "the parent needs to customize this" is adding another prop.

Level 4, Reactivity depth as a performance lever.

Source lesson./lessons/L04 shallow ref perf.md

You can: Choose between ref, reactive, shallowRef, and shallowReactive by asking how deep the proxy needs to go, and apply the rule: use the shallowest wrapper that still gives you the reactivity you need. You know that mutating inside a shallowRef is invisible to Vue and that you signal change by reassigning. You know that deep proxying a large object costs real, measurable time, and that the shallow path trades a spread for skipping the interior walk, which is a win for large objects and can be a loss for small ones. You reach for toRefs at a composable boundary so destructuring a reactive object doesn't silently produce dead plain values.

Stuck between 4 and 5 if: your reactivity choices are habit rather than argument, you can say shallowRef is "faster" but can't say what work it is actually skipping, or you have been bitten by a destructured reactive object and patched it without understanding the cause.

Level 5, Escape hatches: Teleport, KeepAlive, custom directives.

Source lesson./lessons/L05 teleport keep alive.md

You can: Recognize the three problems Vue's built in escape hatches exist for and reach for the right one. You use Teleport when a node's logical home and its required DOM home differ, a modal that must escape a parent's overflow or stacking context, and you know props, events and reactivity still flow through the component tree unchanged; only placement moves. You use KeepAlive when unmounting would throw away state a user expects to survive (tabs, multi step forms), you know the instance is cached rather than destroyed, and you use onActivated/onDeactivated for the cache hit path plus max to bound memory. You write a custom directive when the need is genuinely imperative DOM work, focus, measurement, attaching a third party library, that no data binding can express.

Stuck between 5 and 6 if: you know these features exist but each one is a thing you copy from a snippet rather than a decision you make from the symptom (clipped modal, lost tab state, "I need the element itself").

Level 6, Application shape: store plus router plus guards.

Source lesson./lessons/L06 pinia auth spa.md

You can: Wire a whole small application, not a component. You define a Pinia store with state, getters and actions, install it once, and treat it as one shared reactive instance that components, composables and router guards all read. You put authorization in router.beforeEach, one gatekeeper consulting the store, rather than sprinkling "am I allowed to be here?" checks across components, and you know a guard runs outside component context so it needs the Pinia instance passed explicitly. You use route meta for route level flags, you return true / a redirect path / false from the guard on purpose, and you defer a route's module with defineAsyncComponent so it loads on first visit.

Stuck between 6 and 7 if: your components still contain permission checks, or state that two unrelated views both need is passed by props and events instead of being read twice from one store.

Level 7, Server rendering and the hydration contract.

Source lesson./lessons/L07 nuxt hydration.md

You can: Explain what hydration actually does, Vue adopts the server's existing DOM node by node, attaching listeners and bindings rather than creating nodes, and therefore why a mismatch is expensive: Vue warns and re renders the subtree, giving back the benefit SSR was bought for. You can name the two canonical causes on sight: time dependent values that differ between server and client, and environment branches that render nodes the server never emitted. You fix the second class by deferring that content until after hydration with ClientOnly so it never joins the node by node comparison. You know the isomorphic fetch reads the serialized payload on the client instead of re requesting, while a raw fetch always makes a real call, and you can confirm which happened by whether a second request appears on load.

Stuck between 7 and 8 if: hydration warnings are noise you scroll past rather than a specific diagnosis, or you can name the fix without being able to say what the comparison it protects is comparing.

Level 8, The engine underneath: track, trigger, scheduling.

Source lesson./lessons/L08 reactivity internals.md

You can: Explain the whole reactivity system from the bottom: a proxy get trap calls track and adds the currently running effect to a set keyed by target and key; a set trap calls trigger and re runs that set. You know an effect is any function Vue manages, a render function, a computed getter, a watch source, and that Vue points a global "active effect" at it while it runs, which is the entire dependency discovery mechanism. From that one model you can re derive the rest of this guide: why exists (you cannot proxy a primitive), why reactive doesn't need it, why deep and shallow behave differently, and why a burst of synchronous writes produces one render, effects are queued into a microtask and flushed once per tick. You can explain what a synchronous flush costs you: chained sync watchers re enter each other inside one call frame, turning Vue's batching into a cascade, and you know the fix is to stop chaining writes rather than to add more watchers. You reach for a manual trigger on a shallow ref when you have deliberately mutated its interior, and you group a composable's effects into a scope so they stop together.

Stuck between 8 and 9 if: you can recite track/trigger but the guide's earlier levels still feel like ten separate rules rather than consequences of that one mechanism.

Level 9, Publishing for other people: plugins and library components.

Source lesson./lessons/L09 component library.md

You can: Ship code for callers who are not in your codebase. You know Vue's plugin contract is one method, and inside it you register components globally, attach config for Options API consumers via global properties, and provide the same config for Composition API consumers and composables to inject. You author components with explicit props and emits, with prop validators that give a runtime warning in development at no production cost, because a library's callers can't be corrected by a code review. You design for accessibility as part of the component rather than as the consumer's job, a semantic landmark role, an optional title, a slot for arbitrary body content. You know a plugin that only touches component registration, global properties and provide is inherently SSR safe, and that any browser API code must be guarded so the library doesn't break server rendering, and you ship declaration files so consumers get types on every prop and event.

Stuck between 9 and 10 if: you build components that work in your app but assume things about it, a global stylesheet, a store that happens to exist, the presence of window, and you find out at a consumer's build rather than at yours.

Level 10, Architecture across runtimes: islands.

Source lesson./lessons/L10 cross framework islands.md

You can: Make the framework itself a per slot decision instead of a per application one. You reduce every island to the same two operation contract, mount into an element, return a cleanup, and you know Vue supplies it directly, since each createApp is a fully isolated application with its own component tree, reactivity scope, plugin registry and injection context. You can state the consequence honestly: two apps on one page are two separate worlds that cannot inject from each other or share a store unless you bridge them deliberately, and that isolation is precisely the property that makes the seam real. You choose islands when a rewrite can't be afforded, the boundary lets one slot change runtime while its neighbor doesn't, and you know the server side version of the same idea is shipping the shell as static HTML and hydrating only the interactive islands. You own teardown: cleanup handles are held by the shell and called on unmount, including mid animation, and you can verify slot isolation in the DOM.

Stuck at 10 if: you can describe islands but your shell leaks, a cleanup handle isn't held, listeners survive teardown, or one island reaches into another's subtree. The architecture is only real if the boundary holds under unmount.

Every level above is derived from the lesson linked under it. If a level feels vague, the lesson is the concrete version.


Part 3. Concepts.

Vue, Concepts.

Vue is one idea repeated at increasing scale: state is read, reads are recorded, writes re run exactly what read. Every rung on this ladder is that idea applied to a bigger unit, first a field, then a component, then a page, then a server round trip, then an application, then a page made of several applications.

The order below is deliberate, and the deliberate part is where the engine sits. The internals rung is not first. You climb by using the reactivity system until its behavior is familiar, and only then open it up, so that when you read "track on get, trigger on set" it retroactively explains nine things you have already felt, instead of being a tenth rule to memorize.

Self assessment companion./rubric.md.

Rung 1, Reactive form.

Lesson./lessons/L01 reactive form.md

Cluster: ref as a state cell, computed as a derived formula, proxy interception on read and write, why exists, and the difference between storing a value and deriving it. The spreadsheet model: change one cell, everything downstream recomputes, only the affected part of the DOM repaints.

Why here: because this rung is the axiom the other nine are built on. A form is the smallest honest test of it, validity, an error message, a disabled button and a live preview are four different consumers of two pieces of state, and if you can express all four as derived values you have internalized the model. Every later rung is this same track and trigger loop with a bigger blast radius. Starting anywhere else means learning the consequences before the cause.

Handle: build a form where no variable holds validity. If you can point at the code and say "there is nothing to keep in sync here, it is all derived", you own the rung.

Rung 2, Watch vs watchEffect.

Lesson./lessons/L02 watch effect.md

Cluster: watch, lazy, explicit source, gives old and new. watchEffect, eager, auto tracking, no old value, returns a stop handle. Lifecycle hooks as fixed moments rather than data driven ones. ref versus reactive and why you must not destructure the latter. The scheduler that batches all three.

Why after rung 1: rung 1 covered everything that can be expressed as a derivation. This rung covers what is left, the things that are not derivations: firing a request, comparing before and after, releasing a subscription. Learning watchers first is how people end up writing watchers for work a computed already does. Learning them second makes the boundary obvious: derive if you can, watch only when you genuinely need the event.

The two also differ in how they learn what they depend on, which is the seed of rung 8:

Handle: make a change fire one watcher and not the other, and explain the difference before you run it.

Rung 3, Composables and scoped slots.

Lesson./lessons/L03 composables slots.md

Cluster: A composable as a plain function called inside setup that owns state, lifecycle and cleanup and returns live refs. Scoped slots as a callback the child invokes with scope data so the parent decides rendering. provide/inject with a typed key so a shared ref reaches any descendant without prop threading.

Why after rung 2: a composable is only useful once you have something worth extracting, and the interesting things to extract are exactly rung 1 and rung 2 material, refs, computeds, a listener registered on mount and removed on unmount. This rung is where reactivity stops being per component. It is also the first inversion of control in the guide: the child owns mechanics, the parent owns appearance, and neither has to grow into the other.

Handle: move a behavior out of a component with its lifecycle intact, and let a parent restyle a child's cells without the child gaining a prop for it.

Rung 4, Reactivity depth.

Lesson./lessons/L04 shallow ref perf.md

Cluster: ref, reactive, shallowRef, shallowReactive, and toRefs. How far the proxy walks, what deep proxying a large object actually costs, why mutating inside a shallow wrapper is invisible, and why destructuring a reactive object silently kills tracking unless you convert its properties to refs first.

Why after rung 3: it needs rung 3's boundary to be worth teaching. toRefs exists for the seam between a composable and its consumer, the exact seam you just built. And depth only becomes a decision once your state is bigger than one form field. The rule to carry forward: use the shallowest wrapper that still gives the reactivity you need.

Handle: measure it. Pick a large object, do the same operation deep and shallow, and be able to say what work the shallow path skipped rather than just that it was faster.

Rung 5, Teleport, KeepAlive and custom directives.

Lesson./lessons/L05 teleport keep alive.md

Cluster: Teleport for when a node's logical parent and its required DOM parent disagree. KeepAlive for when unmounting would destroy state a user expects to survive, plus the activate and deactivate hooks and a bounded cache. Custom directives for the genuinely imperative, focus, measurement, attaching an external library to an element.

Why after rung 4: these are escape hatches, and an escape hatch is only safe once you know what you are escaping from. Teleport breaks the DOM follows tree assumption. KeepAlive breaks the unmount means destroyed assumption. A directive breaks the everything is a binding assumption. Taught earlier they read as extra features; taught here they read as three named exceptions to rules you now hold firmly, each triggered by a specific symptom, a clipped modal, a tab that forgot itself, an element you need to touch directly.

Handle: name the symptom before the tool. Given "my dialog is being clipped by a parent", the answer should arrive as a diagnosis, not a search.

Rung 6, Pinia and router guards.

Lesson./lessons/L06 pinia auth spa.md

Cluster: A store as one shared reactive instance readable from components, composables and guards alike. URL to component routing with route level meta flags. beforeEach as the single gatekeeper that allows, redirects or cancels. Deferring a route's module until first visit.

Why after rung 5: everything so far lived inside one component tree. This is the first rung whose unit is the application. It only makes sense once shared reactive state is second nature, because the whole point is that the store is not special, it is the same track and trigger you have used since rung 1, just instantiated once and read from many places, including a guard that runs outside component context and therefore has to be handed the instance explicitly.

The separation of concerns is the lesson, and it is structural:

Note what the diagram does not contain: a permission check inside a view. That is the whole design.

Handle: put an authorization rule in exactly one place and prove it by trying to route around it manually.

Rung 7, Nuxt hydration.

Lesson./lessons/L07 nuxt hydration.md

Cluster: Server render to HTML plus a serialized payload, then hydration, Vue adopting existing DOM node by node, attaching listeners instead of creating nodes. Mismatch as the failure mode, with two canonical causes: time dependent values and environment branches. Deferring browser only content until after hydration so it never enters the comparison. Isomorphic fetch that reads the payload versus a plain fetch that always makes a real call.

Why after rung 6: you need a whole application before the server has anything to render, and you need rung 1's model firmly held before "the same component rendered twice must agree" means anything. This is also the first rung where the cost of being wrong is invisible rather than loud: a mismatch does not crash, it silently re renders the subtree and quietly refunds the performance you paid for.

Handle: make a mismatch on purpose, read the warning, then fix it by changing when the content is inserted rather than by suppressing the warning.

Rung 8, Reactivity internals.

Lesson./lessons/L08 reactivity internals.md

Cluster: The proxy get trap calling track, adding the currently running effect to a set keyed by target and key. The set trap calling trigger, re running that set. An effect as any function Vue manages: a render function, a computed getter, a watch source. The global active effect pointer that makes dependency discovery automatic. Effect scheduling into a microtask so a burst of writes yields one render, and what a synchronous flush costs when watchers chain into each other. Manually notifying a shallow wrapper after a deliberate inner mutation, and grouping a composable's effects so they stop together.

Why here and not at the start: this rung is placed eighth on purpose. It contains no new capability, it contains the reason for seven rungs of behavior you have already lived with. exists because you cannot put a proxy on a primitive. reactive skips it because its argument is already an object. Shallow differs from deep because the proxy stops walking. Ten writes cause one render because effects queue. Read early, these are arbitrary; read now, they collapse into one mechanism, and the collapse is the point of the rung.

Handle: write the engine small, a track function, a trigger function, an effect runner, and watch a value update with no Vue import in sight. Then re read rungs 1 through 7 and notice how few of them are still surprising.

Rung 9, Plugins and component libraries.

Lesson./lessons/L09 component library.md

Cluster: The plugin contract, one install method receiving the app and options. Registering components globally, attaching config for Options API consumers, and providing the same config for injection. Authoring with explicit props and emits, and prop validators that warn in development at no production cost. Semantic markup and ARIA as part of the component rather than the consumer's homework. Keeping the plugin free of browser APIs so it survives server rendering, and shipping declaration files so props and events are typed for callers.

Why after rung 8: because this is the first rung whose audience is not you. Every earlier decision could be revised by editing the file; here the caller is in another codebase and can only be reached through the API surface, a runtime warning, or a type error. That changes what "correct" means. It follows rung 8 because a library author has to know what the engine does under someone else's usage patterns, and it follows rung 7 because "SSR safe" is not a checkbox, it is the specific discipline of not touching browser APIs during install or first render.

Handle: install your own plugin into an app you did not write the components for, using only the public install call, and see what you forgot.

Rung 10, Cross framework islands.

Lesson./lessons/L10 cross framework islands.md

Cluster: The two operation island contract: mount into an element, return a cleanup. Vue supplying it directly, since each created app is an isolated application with its own component tree, reactivity scope, plugin registry and injection context. Isolation as a feature, two apps on a page cannot inject across, cannot share a store unless bridged. The shell holding every cleanup handle and calling them on teardown. The server side form of the same idea: ship the shell as static HTML, hydrate only the interactive slots.

Why last: it is the only rung where the framework itself is a variable. Making that call responsibly requires everything below it, you need rung 6 to know what a store's scope actually is before you can say two islands don't share one, rung 7 to know what selective hydration buys, rung 8 to know that each app carries its own effect graph, and rung 9 to know what an installed plugin's boundary is. The architectural payoff is the seam: when a rewrite cannot be afforded, an explicit boundary lets one slot change runtime while its neighbor doesn't, and users see no discontinuity.

Handle: tear it down. Navigate away mid animation and confirm every listener is gone and every subtree is clean. An island boundary is only real if it holds under unmount.

The shape of the climb.

The unit of work grows every rung; the mechanism never changes. That is why rung 8 lands where it does, by then the mechanism has been the same thing nine times, and naming it is a consolidation rather than an introduction.


Part 4. High Level Lesson.

Vue: From Reactive Forms to Cross Framework Islands.

Vue is a UI framework built around one core idea: fine grained reactivity. You declare state, declare derived values and views on top of it, and Vue keeps everything in sync automatically, like a spreadsheet where changing one cell recalculates every formula that depends on it. This lesson takes you from that first spreadsheet intuition all the way to advanced patterns: composables, performance tuning, SSR/hydration, authenticated SPAs, the internals of the reactivity engine itself, building a component library, and finally architecting a page where Vue coexists with other frameworks as independent "islands."

By the end of Level 10 you will be able to: reason about why a Vue app updates when it does (not just that it does), choose the right reactive primitive for a given performance profile, build reusable composables and flexible component APIs (slots, provide/inject, plugins), debug hydration mismatches in SSR apps, wire up authenticated routing with a central store, and understand the actual track/trigger engine well enough to explain Vue's behavior from first principles rather than by memorized rules.

The ten levels build in a deliberate arc: Levels 1 3 establish the core reactivity model and the composition patterns built on it. Levels 4 5 add performance control and Vue's built in escape hatches. Levels 6 7 scale up to real application concerns, auth/routing and server rendering. Level 8 drops below the API surface into the actual mechanism. Levels 9 10 zoom out to architecture, building software for other developers (a component library) and software that spans multiple frameworks (islands).

How to use this lesson.

Read it top to bottom once, in order, each level assumes the previous one. Then use it as a reference: ask to go deeper on any single concept, request more examples, or have any "Prove it" exercise walked through verbally. Nothing outside this file is required to follow along.

The 10 Level Map.

Level 1, Reactive Forms: ref, computed, Track/Trigger.

Capability: Build reactive state with ref/computed and understand track/trigger at a conceptual level.

Concepts in this level's cluster: ref, computed, proxies, track, trigger, fine grained reactivity, unwrapping, render functions (h), the framework agnostic hook.

Teaching

The governing metaphor for all of Vue is the spreadsheet. You write once; change A1, the total updates itself. You never write "when A1 changes, update the total", that wiring is implicit. Vue's state cells are refs, its formulas are computeds, and the visible sheet is the DOM.

Under the hood, Vue wraps reactive state in ES Proxies, objects that intercept property reads and writes. When a computed (or a render function) reads a ref, Vue's proxy get trap fires and Vue records "this computation depends on this value." That's track. When you later write the ref, the proxy's set trap fires trigger: Vue looks up everyone who read that value and re runs them. This pairing, track on read, trigger on write, is the single mechanism underneath every reactive feature in Vue, from a simple computed to a whole component tree.

A ref's value lives behind specifically so plain JavaScript reads and writes can be intercepted by a proxy, you'll see the deeper reason for this asymmetry (why ref needs and reactive doesn't) in Level 8, but for now: it is not a stylistic choice, it's structurally required. In templates, Vue auto unwraps for you, so you write rather than.

A computed is a derived value, it caches its result and only recomputes when one of its tracked dependencies actually changes. Crucially, well written Vue code never stores a value that could instead be derived. If emailValid can be computed from email, you don't create a separate isValid ref that you remember to update by hand, you write and let it recompute itself. This eliminates an entire category of bugs: state going stale because someone forgot to update a dependent value.

Because Vue's dependency graph, not a diff of the whole tree, decides what updates, this is called fine grained reactivity: the render only patches the DOM nodes whose actual inputs changed, a targeted update rather than a full re render pass.

A reactive form makes this concrete: two refs (name, email) drive two computeds (emailValid, canSubmit). Typing into a field writes, which triggers every computed and render function that read it. The email error message's visibility, the submit button's disabled state, and a live preview panel are all just views over the same two source refs, one source of truth, many synchronized presentations, with zero manual "update the UI" code anywhere.

Vue components can be authored with SFCs or with render functions, the two are semantically identical, render functions are just JavaScript all the way down, useful when you want a single dependency light file with no build step. Vue apps mounted inside a non Vue shell (e.g., a lab environment built in React) use a convention: a function that mounts the app into a DOM element and returns a cleanup function that calls, so the host environment can tear the Vue instance down cleanly.

Prove it: Build a small reactive form, two refs for name/email, two computeds deriving validity and submittability, and wire a live preview panel that mirrors the refs keystroke by keystroke, proving one source of truth can drive multiple simultaneous views with zero manual synchronization code.

Level 2, watch vs watchEffect vs Lifecycle Hooks.

Capability: Choose correctly between watch, watchEffect, and lifecycle hooks.

Concepts in this level's cluster: watch (explicit, lazy, old/new values, immediate, deep), watchEffect (eager, auto tracking, no old value, stop), reactive vs ref, lifecycle hooks (onMounted, onUpdated, onUnmounted), Vue's reactive scheduler / microtask batching.

Teaching

Three different tools react to change, and picking the wrong one produces code that technically works but reads confusingly. The metaphor: watch is a thermostat you program explicitly ("when temperature changes, run the heat"), you name the sensor, you see old and new readings, and it does nothing until something actually changes. watchEffect is a smart assistant who reads over your shoulder, you give it a job, it figures out for itself which sensors it needs by watching what it reads, and it runs the job immediately, then again whenever any of those sensors change. Lifecycle hooks are a building's shift schedule, they fire at fixed moments regardless of data.

is lazy by default: on setup it does nothing; it only runs when source, a ref, a getter, a reactive object, or an array of these, actually changes. Vue records an explicit dependency edge from that source to your callback. Its defining feature is that the callback receives, the right tool whenever you need to compare before and after, e.g. diffing, triggering an animation, or firing an API call only on a real change. overrides the laziness and fires once on setup with. This is also the most common footgun in real Vue code: developers expect watch to run on mount and forget, and their "initialize from source" logic silently never runs on load. recursively tracks nested properties of an object, useful but expensive, since Vue must walk the whole structure; prefer watching a specific getter into the object when you can.

is eager: it runs immediately on setup, and that very first run is how Vue discovers dependencies, it intercepts every reactive proxy read that happens while fn executes and tracks all of them automatically. Add a new reactive read inside the function later, and it's automatically tracked with no additional wiring. The tradeoff is that your callback receives no arguments, no old value, so if you need "compare before and after," reach for watch instead. watchEffect returns a stop function for manual cancellation.

reactive vs ref: wraps a single value (of any type), accessed via. wraps a plain object recursively; properties are accessed directly with no, but it cannot wrap primitives, and, critically, you must never destructure a reactive object, because destructuring copies the current primitive value out of the proxy, breaking reactivity entirely (you get a plain number instead of a tracked reference). Both participate in the same track/trigger system underneath. Pick ref for scalars and values you pass around; pick reactive for a component local bag of related fields you'll address by property name.

Lifecycle hooks, onMounted, onUpdated, onUnmounted, run through the same scheduler as watchers, but at pre determined moments: onMounted after the first real DOM commit, onUpdated after every subsequent DOM patch, onUnmounted just before teardown. The pairing that matters in practice: cancel subscriptions, timers, and manual event listeners in onUnmounted, or you leak them every time the component is destroyed and recreated (which happens constantly during development with hot module reload).

All three mechanisms are scheduled through Vue's reactive scheduler, a microtask queue that batches updates so a burst of synchronous writes still produces just one re render/one watcher run rather than one per write, this batching behavior becomes important again at Level 8 when you learn how to break it  and why that's usually a mistake.

A demonstration worth internalizing: a watchEffect that reads count.value and text.value fires when either changes, because it tracked both during its first run, but if it reads box.x from a object and you mutate box.y (a property it never read), nothing fires. Tracking is based on what was actually read, not on the shape of the object.

Prove it: Build a demo with a counter, a text input, and a object. Wire one, one watchEffect that reads both count and text, and lifecycle hooks that log to an event feed. Add an "immediate" toggle to observe watch's laziness firsthand, and confirm that mutating an unread reactive property produces no watchEffect firing.

Level 3, Composables & Scoped Slots.

Capability: Extract reusable logic into composables; compose components with scoped slots and provide/inject.

Concepts in this level's cluster: composables, the Composition API's "currently active component instance" binding, scoped slots, named slots, provide/inject, Composition API vs Options API.

Teaching

Composables are reusable logic power strips: instead of copy pasting "track the mouse" or "fetch some data" wiring into every component that needs it, you plug in a composable and get back a bag of live reactive refs. The mechanism is almost embarrassingly simple: a composable is just a plain function called inside setup. It can call ref, computed, watch, onMounted, onUnmounted, any Composition API primitive, because those hooks register against whichever component instance is currently active (the one whose setup is running at that moment). Calling the composable function inside setup is what correctly ties its lifecycle and reactivity to the host component; there's no other magic. The composable returns refs, not plain values, so what it returns stays live in the caller.

Two canonical examples make this concrete. useMouse registers a mousemove listener in onMounted and removes it in onUnmounted, returning as refs, a UI element that reads mouseX.value/mouseY.value tracks the cursor with zero code in the consuming component. runs a fetch in onMounted, manages a loading flag, and resolves to data or error, the consuming component has no idea how the fetch happens; you can swap the fetch strategy inside the composable and the component never changes. This is the core value proposition of composables: extractability. This is also precisely why the Options API (where data/mounted/methods are instance options, not callable functions) cannot express this pattern, useMouse simply cannot exist as an Options API primitive, because there is no function boundary to attach lifecycle hooks to independently of a component definition. Composition API expresses behavior as composable functions; Options API expresses it as a fixed bag of named slots on one component.

Scoped slots solve a different problem: how does a reusable child component (say, a generic DataTable) let its parent customize what gets rendered without the child needing to know every possible use case in advance? The metaphor is a customizable vending machine: the machine (child) handles the mechanics, shelf layout, row iteration, striping, hover state, but it hands a token of scope data back through the slot so the person filling it (parent) decides what each item looks like. Mechanically: a slot is a render function callback the parent passes down. A scoped slot receives scope data from the child (e.g. ) and returns VNodes; the child calls to obtain the parent's rendering for that cell. Named slots  work identically, the parent fills a, the child calls wherever it wants that content placed. The division of responsibility is clean: the child decides where, the parent decides what.

Provide/inject solves a third problem: passing data to a deeply nested descendant without threading it as a prop through every intermediate layer ("prop drilling"). It's a sticky note on the office fridge, one ancestor calls once, using a typed for safety, and any descendant at any depth calls to read it. The detail that matters: if the provided value is a ref, every descendant sees the same ref object, changes propagate through ordinary Vue reactivity, not an event bus, not a re fetch, not manual synchronization. A theming example demonstrates this well: a root component provides as a ref; a deeply nested table injects it to derive its border color. Clicking a theme button anywhere just writes accent.value once, and every consumer updates, no props were threaded anywhere.

Prove it: Build a demo with two composables (useMouse, useFetch) proving they work identically regardless of which component calls them, and a DataTable component using scoped slots  plus named slots (header/footer) so the parent can fully customize rendering per column. Add a provide/inject theme accent that both the parent controls and the table consumes, without a single prop being threaded for it.

Level 4, Reactivity Depth: ref, reactive, shallowRef, shallowReactive.

Capability: Control reactivity depth for large state to manage performance.

Concepts in this level's cluster: ref (deep), reactive (deep), shallowRef, shallowReactive, toRefs, the performance cost of deep proxying, triggerRef (introduced properly in Level 8).

Teaching

Vue gives you four reactive wrappers, and the one you choose determines how deep the proxy goes, which turns out to be the single biggest lever on reactivity performance for large state. The warehouse metaphor: ref is a thorough security guard who checks every room, shelf, box, and item, any change anywhere is noticed instantly. shallowRef is a guard who only checks whether the warehouse itself has been swapped for a different building; if you rearrange boxes inside, she doesn't notice, but she also doesn't slow you down with constant interior inspections. Small warehouses: use the thorough guard. A 2,000 item warehouse you replace wholesale: use the lazy one.

Mechanically, all four wrap objects in ES Proxies that intercept get (track) and set (trigger), the difference is how many keys get proxied, if value is an object, Vue recursively converts every nested property into a reactive proxy (via reactive internally). Mutating obj.someKey anywhere in the structure triggers watchers automatically., the same deep proxying, minus the wrapper; designed for objects, not primitives., only itself is watched. The contents are never proxied. Mutating is invisible to Vue, you must reassign entirely to signal a change., like reactive, but only top level keys are tracked; nested objects remain plain, unproxied values., converts each property of a reactive object into its own standalone Ref, specifically so you can destructure without losing reactivity. This solves the destructuring trap from Level 2: gives you a disconnected plain number, but gives you a live that still tracks. This matters most at the boundary between a composable and the component consuming it, where destructuring the composable's return value is natural and common.

The governing rule: use the shallowest wrapper that still gives you the reactivity you actually need. Deep proxying a 2,000 key object on every mutation carries real, measurable overhead, walking the whole structure to wrap every nested property. shallowRef pays only the cost of a single assignment, no matter how large the object behind it is.

The tradeoffs are visible under direct measurement: mutating one key on a deep ref triggers Vue's proxy to walk the dependency graph on that single write, even though only one value changed. Mutating one key on a shallowRef requires you to spread the object into a new copy first (a cost of its own) and reassign; Vue never walks the interior, it only sees ".value changed" and triggers once, for genuinely huge objects this wins, but for small ones the spread overhead can dominate and make it slower, not faster. Replacing an entire deep ref forces Vue to recursively re proxy every property of the new object immediately, visible as a real cost spike. Replacing an entire shallowRef is the fastest path available: one write, one trigger, zero interior proxying.

The practical decision rules: use ref for primitives and small to medium objects where automatic inner tracking is worth its cost. Use shallowRef for large datasets, externally owned objects (a parsed JSON blob you don't mutate piecemeal), or anything you replace wholesale rather than mutate in place. Use reactive for a component local state bag of related fields. Use toRefs any time you need to destructure a reactive object without silently discarding its reactivity.

Prove it: Build a 2,000 key object large enough to make the deep vs shallow cost difference visible under timing. Wire up parallel "mutate one key" and "replace all" operations for both a ref and a shallowRef version of the object, with trigger counters and timing bars, so the cost difference is directly observable rather than theoretical. Add a toRefs panel demonstrating safe destructuring of a point feeding a.

Level 5, Teleport, KeepAlive & Custom Directives.

Capability: Use Teleport, KeepAlive, and custom directives for DOM/lifecycle needs that fall outside normal data bindings.

Concepts in this level's cluster, onActivated/onDeactivated, custom directives, directive lifecycle hooks, withDirectives.

Teaching

Three built in escape hatches solve three problems that plain reactive bindings can't: DOM placement, instance lifecycle preservation, and imperative DOM access.

Teleport is a wormhole. You write a component in one logical place in your code, right next to the button that opens it, say, but Vue physically moves its rendered DOM output to a different location on the page. The canonical case is modals: you want the dialog authored next to its trigger for code clarity, but the DOM node must sit at the top of so no ancestor's or stacking context can clip it or bury it under other z indexed content. takes everything inside it and, after mount, moves those nodes to the first element matching selector. From Vue's perspective, props, events, reactivity, component tree, nothing changes; only DOM placement differs. The target selector must already exist in the document when Teleport mounts (the convention is a dedicated near the bottom of ). In render functions, this is.

KeepAlive is tabbed browsing for components. Normally, when a or router navigation removes a component from the tree, Vue destroys it, state wiped, timers cleared, DOM torn down. intercepts that: instead of destroying the instance, Vue detaches it from the live DOM and holds it in an internal cache (keyed by component name or the key prop). When the component reappears in the tree, Vue re attaches the same cached instance rather than creating a fresh one, scroll position, typed text, any local state, all preserved exactly as left. Two new lifecycle hooks exist only for kept alive components: onActivated fires when a cached instance is re attached (the cache hit equivalent of onMounted), and onDeactivated fires when an instance moves into the cache (the equivalent of onUnmounted for that path). You can bound memory use with the max prop (LRU eviction) and control which components are eligible with include/exclude.

Custom directives are for reaching past Vue's declarative reactivity model to touch a raw DOM element imperatively, the case where something can't be expressed as a data binding at all. The textbook example is autofocus: "focus this input when it mounts" isn't a value you can bind, it's an imperative action that must happen once, at a specific DOM lifecycle moment. A directive is an object whose hooks mirror the component lifecycle, beforeMount, mounted, beforeUpdate, updated, beforeUnmount, unmounted, and each hook receives the raw DOM element directly. mounted is the workhorse: it fires after the element exists in the DOM, so any imperative DOM API call is safe there. Directives are registered globally  or locally on a component's directives option; in templates you invoke them with; in render functions you wrap the vnode with. Beyond autofocus, directives are the right tool for attaching a third party library to a, or measuring an element's size before first paint, anything with no natural prop/binding shape.

Prove it: Build a demo with three sections. A Teleport based modal whose DOM you can verify (via the Elements panel) lives as a sibling of the app root rather than nested inside it. A tabbed KeepAlive demo (Counter/Notes/Colors tabs) with a toggle to turn KeepAlive off and on, showing state survives tab switches only when it's on, with onActivated fire counts displayed. A custom directive equivalent autofocus behavior on an input, with the directive definition code shown alongside.

Level 6, Pinia + Vue Router: Authenticated SPA.

Capability: Build an authenticated SPA with Pinia as the state source of truth and Vue Router's guards as gatekeepers.

Concepts in this level's cluster: Pinia (defineStore, useStore), Vue Router (createRouter, createWebHashHistory, router.beforeEach), navigation guards, route meta flags, defineAsyncComponent / lazy loading, useRouter/useRoute.

Teaching

The keycard building metaphor: the doors (routes) don't check permissions themselves. A central security desk (the navigation guard) intercepts every entry attempt and consults an employee database (the Pinia store) before unlocking anything. This separation of concerns is the entire point of the pattern, components never ask "am I allowed to be here?"; that logic lives in exactly one place.

Pinia is Vue's official state management library, the successor to Vuex. A store is defined with. Once installed via, any component or guard can call useSessionStore and get a reactive reference to the same shared instance, it's a Proxy underneath, exactly like reactive, so reads are tracked and writes trigger reactive updates across every consumer simultaneously, with no manual broadcasting.

Vue Router manages a URL driven component tree: routes are declared as mappings with an arbitrary meta object carrying flags like requiresAuth or requiresAdmin. createWebHashHistory keeps navigation inside the URL hash, which needs no server configuration, convenient for embedded demos, though production SPAs often use full history mode routing instead.

Navigation guards, registered via router.beforeEach, run before every route transition. A guard receives the target route and returns true to allow it, a path string to redirect elsewhere, or false to cancel the navigation outright. The guard reads to.meta flags and calls, note it must pass the Pinia instance explicitly, because a guard executes outside any Vue component's setup context, so the usual implicit instance lookup isn't available. The full flow for a role gated route: fires the guard, which reads session.isAdmin from Pinia; if false, it returns and the admin component never even loads; if true, it resolves the (possibly async) component and the route renders with Pinia backed data.

Lazy loading via defineAsyncComponent defers a component module's load until its route is first visited, rendering a loading state in the interim. In production this pairs with dynamic import for genuine code splitting, smaller initial bundles, work deferred until actually needed.

The design lesson underneath all of this: keep authorization logic centralized. Credential checks live inside a Pinia action, not scattered across components. The guard is the single checkpoint every protected route passes through. Any component that needs to know "am I logged in" or "what's my role" reads it reactively from the same store everyone else reads from, a login/logout event log rendered from session.loginLog (a plain Pinia state array) is a second, independent consumer of the exact same source of truth, requiring zero props and zero events to stay current.

Prove it: Build a hash routed SPA with a login form backed by a Pinia session store (login/logout actions, isLoggedIn/isAdmin getters), a router.beforeEach guard enforcing requiresAuth and requiresAdmin meta flags with redirects, an admin only route lazy loaded via defineAsyncComponent, and an activity log view that reads the same Pinia state array as a second consumer with no props threaded to it.

Level 7, Nuxt Hydration Model.

Capability: Understand Nuxt's SSR + hydration model well enough to diagnose and fix hydration mismatches.

Concepts in this level's cluster: server side rendering (SSR), hydration, NUXT DATA payload, hydration mismatches (time dependent values, environment branches), useFetch vs $fetch.

Teaching

The film prop metaphor: a stage crew builds a fake cardboard door (server rendered HTML, looks real, ships fast) before the actor arrives. When the actor (the Vue runtime) shows up, they swap in a real, working hinge by hinge door without the audience noticing the substitution. That swap is hydration, and it only works flawlessly if the real door's blueprint matches the cardboard one exactly. If the blueprints differ, the crew tears down the cardboard and rebuilds from scratch: a hydration mismatch, and a full client side re render that throws away the entire performance benefit SSR was supposed to provide.

Server side rendering: Nuxt runs your Vue component in a Node.js environment, calls useFetch to hit your server routes, and serializes the result into both raw HTML and a JSON payload embedded in the page ( NUXT DATA ). This HTML arrives in the browser and is visible before any JavaScript executes at all, the page's first paint requires zero client side work.

Hydration: once Vue's runtime loads client side, it reads NUXT DATA, so it does not re fetch anything, and calls hydrate instead of mount. The hydrator walks the existing server rendered DOM node by node, comparing each node against what Vue's own virtual DOM tree would produce. For every matching node, it simply attaches event listeners and reactive bindings to the existing element, no new DOM is created, the existing DOM is adopted in place.

Mismatches happen when a node in the server HTML doesn't match what Vue would render client side, producing a and forcing Vue to patch or fully replace that subtree. There are two canonical causes worth memorizing because they recur constantly in real Nuxt apps:
Time dependent values, evaluate to one value on the server and a different value milliseconds later on the client. Even a 40ms gap is enough to produce a mismatch on every single page load.
Environment branches, code checking process.client or that renders extra DOM nodes on the client the server never emitted at all. This is a structural mismatch (node count differs), not just a content mismatch, and it forces Vue to discard and rebuild the entire affected subtree rather than patch a single text node.

The fix for environment branches is Nuxt's built in component (or an equivalent isMounted guard pattern). The server renders nothing at all inside; the client defers inserting that content until after hydration has fully completed (internally, roughly a nextTick after hydration), so the client only content never participates in the node by node comparison in the first place. Server HTML has, say, 3 nodes; Vue hydrates against exactly 3 nodes, a clean match; only afterward does the extra content get inserted as an ordinary reactive update, with no warning and no wasted subtree rebuild.

useFetch vs $fetch: is Nuxt's isomorphic data fetching composable, it runs during SSR on the server and serializes its result into the page payload; on the client, it reads from that payload instead of re fetching, so there's no duplicate network request. $fetch (or a raw fetch call) always performs a genuine HTTP call, meaning it always client fetches and cannot participate in SSR data delivery. The rule of thumb: use useFetch for any data a page needs at first render; reserve $fetch for mutations or data only needed after user interaction.

Prove it: Build a scenario selector showing four side by side comparisons of server emitted HTML vs. client rendered output: (1) correct SSR with useFetch, no mismatch; (2) a in template mismatch, with the actual message text shown including server vs. client values; (3) a client only environment branch mismatch showing the extra node and the full subtree rebuild consequence; (4) the same client only content correctly deferred via, hydrating cleanly with zero warnings.

Level 8, Reactivity Internals: Track/Trigger, Scheduling, Vapor Mode.

Capability: Explain Vue's Proxy based reactivity engine, effect scheduling, and Vapor mode from first principles rather than by memorized API rules.

Concepts in this level's cluster: ES Proxy get/set traps, track/trigger functions, "effect" as the unit Vue manages, activeEffect global pointer, why is structurally required, deep vs. shallow proxying at the mechanism level, microtask batched effect scheduling, and watcher cascades, effectScope, getCurrentInstance, triggerRef, Vapor mode.

Teaching

Everything you've used through Level 7, ref, computed, watch, component re renders, is built on exactly one mechanism: a dependency graph that constructs itself at runtime by watching what your code reads. The spreadsheet metaphor returns here in its most literal form: a formula doesn't get told which cells it depends on, the sheet watches while the formula evaluates, notices it reads A1 and B1, and records those as dependencies. Change A1, and only formulas that read A1 recompute. Vue does exactly this, at runtime, for arbitrary JavaScript.

Track and trigger, precisely:
Vue wraps reactive objects in an ES Proxy. The proxy's get trap calls, which adds the currently running effect to a Set stored under. The proxy's set trap calls, which re runs every effect in that set.
An effect is any function Vue manages internally: a component's render function, a computed getter, a watchEffect callback, a watch source evaluation. Before running such a function, Vue sets a global activeEffect pointer to it. Every reactive get that fires while activeEffect is set records that effect as a dependency of whatever was read. After the function returns, Vue clears the pointer. This is the entire trick: dependency tracking isn't declared, it's observed during execution.
Why, precisely: a JavaScript primitive like is passed by value, you structurally cannot put a Proxy on a bare. Wrapping it in gives you an object, and now the Proxy's get/set traps have something to intercept when you read or write. reactive skips this wrapper because its argument is already an object with real property keys to proxy. This asymmetry is not an API design preference, it is a direct consequence of JavaScript's value semantics for primitives.
Deep vs. shallow, mechanically: recursively wraps every nested object in a Proxy at access time, so a read at any depth is tracked. shallowRef proxies only the top level box, it tracks when is replaced wholesale, but not when a property inside the current value is mutated, because that inner object was never wrapped in a proxy at all. This is the mechanism behind the Level 4 performance rule: use shallowRef for large external data structures you control mutation of directly and don't want Vue's recursive wrapping overhead on.
Effect scheduling: by default, Vue queues triggered effects into a microtask and flushes them once per tick (a Promise.then callback after all synchronous mutations in that tick complete). This is why ten synchronous writes to the same ref in a row produce exactly one re render, not ten, Vue batches. bypasses this queue entirely and runs the watcher inline, inside the triggering set call itself. Chaining sync watchers creates a watcher cascade: A writes B, B's sync watcher fires immediately (still inside A's write) and writes C, C's sync watcher fires immediately, and so on, multiple fully synchronous render/update passes within a single call frame, where Vue's default batching would have collapsed all of it into one. The fix in real code is almost always: remove unless you specifically need the updated value synchronously before the next paint, or restructure so watchers don't chain write reactive state into each other.
Vapor mode is Vue's upcoming compiler mode that generates code updating the DOM directly from reactive reads, with no virtual DOM diff step at all. Where the standard vDOM approach compares two trees and patches the differences, Vapor sets up fine grained effect functions that target one specific DOM node or attribute each. The same track/trigger engine described above powers both approaches, the difference is entirely in what the effect does when it fires: standard Vue patches a subtree via vDOM diffing; Vapor patches a single attribute or text node directly, skipping the diff entirely.

A minimal 55 line hand rolled version of this engine (makeRef/makeReactive/track/trigger/makeEffect) demonstrates the whole model is really this small: makeEffect sets activeEffect, runs the function (which reads reactive values and records itself as a dependent on each), then clears activeEffect. Every subsequent write to a tracked value finds the recorded effect and re runs it. Everything else Vue does, computed caching, watch old/new values, component instances, scheduling, is ergonomics and optimization layered on top of exactly this.

Tooling for debugging internals: manually fires watchers on a shallowRef after an imperative inner mutation, the escape hatch for when you need shallow tracking but still must notify Vue that something changed. effectScope groups multiple effects/watchers so they can all be stopped together in one call, important inside composables that set up several watchers and need one clean teardown path. getCurrentInstance retrieves the currently active component instance from inside a composable, useful when debugging which component owns a given watcher.

Prove it: Build a mini reactivity engine (makeRef, track, trigger, makeEffect) from scratch in under 60 lines and prove it reactively recomputes a derived product when either of two source values changes. Separately, build a watcher cascade using two calls chained together, and log each synchronous re entry to show all three updates land within a single call frame. Add a deep vs shallow ref demo where mutating a shallowRef's inner property visibly does not fire a watcher, but replacing wholesale does.

Level 9, Component Library & Plugin System.

Capability: Author a Vue plugin and component library with a clean, SSR safe public API.

Concepts in this level's cluster: the plugin contract, app.component, app.config.globalProperties, app.provide, defineComponent with prop validators and emits, SSR safety, deduplication.

Teaching

The contractor briefing metaphor: before a team starts work, you brief them once, house rules, shared tools, how to reach the office, and after that briefing every worker on the team knows the rules without you repeating yourself to each one. A Vue plugin is that briefing: call once at app boot, and from that moment every component anywhere in the app can use, call, or read this.$ui, with no per file import required.

The plugin contract is deliberately minimal: an object (or function) with an method. simply calls, that's the complete API surface. Inside install, you have full access to the app instance to do three things, globally registers a component so every template in the app can use as if it were a native HTML element, with zero import statements anywhere it's used., attaches a property to every component instance, so Options API components access it as this.$ui and templates can reference $ui directly., makes a value available to any component or composable calling; this is the Composition API native channel for distributing plugin configuration, and it plays cleanly with TypeScript generics via a typed.

Component authoring for a library differs subtly from authoring app internal components: a well built library component uses defineComponent with explicit props and emits declarations. Prop validator functions give runtime warnings in development ("invalid variant: purple") with zero TypeScript overhead required in production, this is exactly the pattern real component libraries like Vuetify and Naive UI use, because a library's callers are not in your codebase and can't be trusted to only pass valid values, so runtime validation carries its weight. Declaring emits explicitly lets Vue optimize event handling internally and documents the component's full public surface area in one place, a consumer reading the component definition can see every event it can fire without reading the implementation.

SSR considerations matter specifically because plugins are meant to be dropped into arbitrary apps, some of which render on the server. A plugin that only touches app.component, app.config.globalProperties, and app.provide is inherently SSR safe, none of those touch window or the DOM at all. The moment a component needs a genuine browser API (positioning a tooltip, measuring an element, initializing an animation library), that code must be explicitly guarded, by onMounted (which never runs during SSR) or a client only wrapper (recall from Level 7). Publishing a plugin that correctly separates SSR safe registration from browser only behavior is what actually separates "a component library" from "a folder of components that happen to work in one app."

A concrete plugin implementation ties all of this together: merges options over DEFAULT CONFIG, loops over a COMPONENTS registry calling for each one, then sets both (for Options API consumers) and (for Composition API consumers), covering both consumption styles from one install call. The consumer side collapses to a single line. Vue deduplicates automatically, calling use twice with the same plugin is a safe no op, which matters because shared setup code (e.g. a test harness, or multiple entry points) can call it defensively without risk.

Edge cases worth noting from real library components: a disabled prop should combine both the native HTML disabled attribute and a class, because CSS alone doesn't reliably block every event path a determined user interaction can trigger. Optional slots should degrade gracefully, a component should render correctly with just a title prop and no slot content at all, not assume the slot is always filled.

Prove it: Build three library components (UiButton with variant/size/disabled props and validators; UiAlert with an ARIA landmark and a type driven color/icon lookup table; UiBadge with a validated color prop) and a UiLibPlugin whose install registers all three globally, sets app.config.globalProperties.$ui, and calls. Demonstrate the one line consumer install  and a sandbox toggling every prop live.

Level 10, Cross Framework Islands.

Capability: Design multi framework "island" architectures with isolated runtimes and explicit, minimal seams.

Concepts in this level's cluster: the mount/cleanup contract, island isolation, createApp as an isolation boundary, why islands beat a monolithic SPA for incremental migration, Nuxt's selective hydration, coordinating independent runtimes through a neutral shell.

Teaching

The shopping mall metaphor: each store owns its own interior, one uses IKEA shelving, another custom millwork, a third is just open space, and the mall doesn't care, because it only provides the slot (the storefront) and the power (electricity, structure). The stores don't know about each other; they fill their space and leave when asked, without the mall or neighboring stores needing to understand their internals. Island architecture applies this to a web page: a shell carves the page into named slots, each island mounts into its own slot running whatever framework it wants (or no framework at all), and exposes exactly one function: cleanup. When the user navigates away, the shell calls every cleanup handle in order. No framework ever reaches into another island's DOM.

The mounting contract every island reduces to is deliberately tiny:

Vue provides this natively: to start, to stop, that unmount call is the cleanup function. A vanilla JS island is just a plain function that appends DOM nodes and returns a function that removes them and detaches any listeners. A React island would be paired with. The shell holds an array of these opaque cleanup handles and calls them all on teardown, it never needs to know what framework produced each one, only that calling the handle tears it down.

Why islands over one big SPA: in a traditional single page app, every component lives inside one shared framework tree. Migrating that app from Vue to React (or the reverse) means a big bang rewrite, because there is no natural seam anywhere in the tree, everything is entangled through shared reactivity, shared component context, shared build pipeline. Islands make the seam explicit and load bearing: each island is an independently deployable boundary. You can rewrite Island 1 in React today while Island 2 stays on Vue, ship both simultaneously, and end users never perceive a discontinuity between them. This is precisely the architectural judgment call an engineer makes when joining a large, already shipped product: a greenfield project can commit to one framework cleanly, but an existing product frequently cannot afford a full rewrite, islands let the stack evolve incrementally, team by team, feature by feature, without ever freezing feature work for a rewrite.

Nuxt / SSR fit: in a real Nuxt application, island architecture means server rendering the page shell as static HTML and then selectively hydrating only the genuinely interactive islands, the rest of the page ships as pure zero JS HTML that never needs a framework runtime at all. Nuxt's component (and the broader edge platform direction Nuxt is heading) formalizes exactly this pattern: each island hydrates independently of the others, which directly reduces both time to interactive and total shipped JS bundle size, since islands that are never interacted with never need their JS to execute.

createApp as the isolation boundary: each call to Vue's createApp creates a fully isolated application instance, its own component tree, its own reactivity scope, its own plugin registry, its own provide/inject context. Mounting two separate createApp instances on the same page produces two genuinely independent Vue worlds: they cannot inject values from each other, and they do not share Pinia stores unless you deliberately build a bridge between them (e.g., a shared event bus or a manually passed reference). This isolation is not a limitation to work around, it is the island property that makes the architecture safe: nothing about Island 1's internals can accidentally leak into or corrupt Island 2.

A concrete two island system demonstrates the full pattern: a Vue based "sentiment analyzer" island where text is a ref, words and score are computeds derived from it, and a progress bar width is itself a further computed mapping score to a percentage, everything derived, nothing manually pushed, exactly the Level 1 model scaled into an isolated widget. Alongside it, a zero framework vanilla JS "easing visualizer" island that builds DOM imperatively, tracks its own event listeners in an array so its returned cleanup function can remove every one of them, and uses requestAnimationFrame to force a style recalculation before applying a CSS transition (ensuring the animation's start position is actually painted before the transition begins, rather than the browser collapsing the initial and final states into one jump). The shell coordinating both uses Vue's ref callback trick to detect when each slot element appears in the DOM, mounts the corresponding island exactly once, stores its cleanup handle, and calls every stored cleanup inside its own onUnmounted, proving the shell needs zero framework specific knowledge of what it's tearing down.

Prove it: Build an IslandShell that owns two DOM slots and a shared reactive event log both islands write into. Mount a Vue createApp sentiment analysis widget (text becomes computed word/score/label/color chain) into one slot and a vanilla JS easing curve visualizer (imperative DOM, tracked listeners, requestAnimationFrame driven CSS transition) into the other. Prove isolation by showing neither island can read the other's internal state directly, and prove clean teardown by navigating away mid animation and confirming the vanilla island's listeners are actually removed.

Glossary.
ref, reactive wrapper for a single value of any type; accessed via; deeply proxies nested objects.
reactive, deep reactive wrapper for a plain object; properties accessed directly, no; cannot wrap primitives; never destructure it directly.
computed, a derived, cached reactive value that only recomputes when one of its tracked dependencies changes.
track, the operation where a proxy's get trap records the currently running effect as a dependent of the property being read.
trigger, the operation where a proxy's set trap re runs every effect recorded as depending on the property being written.
effect, any function Vue manages for reactivity purposes: a render function, a computed getter, a watchEffect callback, a watch evaluation.
fine grained reactivity, Vue's model of updating only the specific DOM nodes/computations whose tracked dependencies actually changed, rather than diffing the whole tree.
watch, explicit, lazy by default reactive callback that receives; supports.
watchEffect, eager, auto tracking reactive callback with no old value; tracks whatever it reads on each run.
shallowRef, reactive wrapper that only tracks whole replacement, never interior mutation.
shallowReactive, reactive wrapper that only tracks top level keys of an object; nested objects are plain.
toRefs, converts each property of a reactive object into a standalone Ref, preserving reactivity through destructuring.
composable, a plain function, called inside setup, that encapsulates reusable reactive logic (state + lifecycle) and returns live refs.
scoped slot, a slot that receives scope data from the child component and returns the parent's chosen rendering for it.
provide/inject, a mechanism for passing a value (often a ref) from an ancestor to any descendant without prop drilling., moves a component's rendered DOM to a different location in the document while preserving its logical position in the component tree., caches a component instance instead of destroying it when removed from the tree, preserving its state across remounts.
onActivated / onDeactivated, lifecycle hooks unique to KeepAlive'd components, firing on cache re attach / cache store respectively.
custom directive, an object with DOM lifecycle hooks (mounted, updated, etc.) for imperative element access outside data bindings.
Pinia, Vue's official state management library; defineStore + useStore gives every consumer a reactive reference to one shared instance.
navigation guard, a router.beforeEach callback that runs before each route transition and can allow, redirect, or cancel it.
hydration, the process by which Vue attaches reactivity/listeners to existing server rendered DOM rather than creating new DOM.
hydration mismatch, a discrepancy between server rendered HTML and the client's first render, forcing a patch or full subtree rebuild., Nuxt component that renders nothing on the server and inserts its content only after hydration completes.
activeEffect, Vue's internal global pointer to the currently running effect, used during track to know what to record a dependency against.
watcher cascade, a chain of watchers triggering each other synchronously within a single call frame, bypassing Vue's normal batching.
Vapor mode, Vue's upcoming compiler mode that updates the DOM directly from reactive effects, skipping virtual DOM diffing entirely.
plugin, the contract for packaging global component registration and shared config into one call.
island architecture, a pattern where independent framework runtimes each own a DOM slot and expose only a mount/cleanup contract to a neutral shell.
createApp, creates a fully isolated Vue application instance with its own component tree, reactivity scope, and provide/inject context.


Part 5. Reactive Form.

Reactive form (Vue).
Vue's reactivity is a spreadsheet for your UI: change one cell and every formula that depends on it recomputes, and only the affected cells repaint, automatically, with no "when X changes, update Y" wiring.

Intuition.

In a spreadsheet you write once and forget it; change A1 and the total just updates. Vue works the same way. Your state cells are refs. Your formulas are computeds. The visible sheet is the DOM. You never manually push updates around, you change a cell, and everything downstream reacts.

What's actually happening.

Vue wraps reactive state in proxies. When a computed (or the render function) reads a ref, Vue records that dependency, "this computation depends on this value" (track). When you later write the ref, Vue looks up everything that read it and re runs them (trigger). A ref's value lives behind precisely so reads and writes can be intercepted; in templates Vue unwraps it for you.

A computed is a derived value: it caches its result and only recomputes when one of its tracked dependencies actually changes. The render then patches only the DOM nodes whose inputs changed, a targeted update, not a full re render. This is "fine grained reactivity": the dependency graph, not a diff of the whole tree, decides what updates.

Walkthrough.

This PoC is a Vue 3 app mounted through the lab's framework agnostic hook, proving non React PoCs live in the same shell, built with render functions  so the whole thing is one self contained file with no SFC build step.

State: two refs, name and email. Derived values: and. Notice these are derived, never stored, there is no isValid variable you must remember to update; it's recomputed from its sources whenever they change.

Interactions:
Typing in a field runs. That write triggers every computed and render that read it.
The email error message is conditional on emailValid, it appears/disappears with no explicit toggle, because its visibility is a function of reactive state.
The submit button's disabled is bound to; it enables itself the instant both conditions hold.
The right hand live preview reads name/email/canSubmit directly, so it mirrors the form keystroke by keystroke, the clearest demonstration that one source of truth drives multiple views.
Submitting reads the current values into a confirmation; editing again clears it (another reactive dependency).

The mount function returns a cleanup that calls, so navigating away tears the Vue app down cleanly inside the React shell.

Tools.
Vue 3 reactivity runtime (ref, computed, proxy track/trigger), the entire lesson; use ref for state, computed for anything derived from it.
Render functions (h), used instead of only to keep the PoC one dependency light file; semantics are identical to.
hook, the lab's framework agnostic mount; how a non React app lives inside the React shell, with a cleanup that calls.
Vue DevTools (browser extension), inspect the component tree and, crucially, watch ref/computed values update live and see which dependencies triggered a re render; the primary Vue debugging tool.
watchEffect / console.log in a computed, quick way to log exactly when a dependency fires during development.
Vite, dev server / HMR powering the shell; Vue SFCs compile through when you use files.

This same model, scaled up, is what, watchers, and component reactivity are built on.


Part 6. Watch Effect.

Watch vs watchEffect.
Vue gives you three ways to react to change, watch, watchEffect, and lifecycle hooks, and knowing which to reach for (and why they fire at different times) is the difference between code that makes sense and code that fights you.

Intuition.

Think of a household thermostat. watch is a thermostat you program explicitly: "when temperature changes, run the heat". You know exactly which sensor it watches, you see the old value and the new value, and it does nothing until a change actually happens.

watchEffect is a smart assistant who reads over your shoulder: you give it a job description ("keep the room comfortable"), it figures out which sensors it needs to read to do that job, and it runs the job immediately on day one and again whenever any of those sensors change.

Lifecycle hooks (onMounted, onUpdated, onUnmounted) are the building's shift schedule, they fire at specific moments in the component's life regardless of data.

What's actually happening.

All three are scheduled through Vue's reactive scheduler, a microtask queue that batches updates so a burst of synchronous writes causes only one re render.

Lazy by default: the callback does not run when the component first sets up; it only fires when source actually changes.
Explicit source: you declare what to watch, a ref, a getter, a reactive object, or an array of those. Vue sets up a dependency edge from that source to your callback.
Old + new value: the callback receives, making it the right choice for "compare before and after" logic like diffing, animations, or sending API calls.
overrides laziness and fires once on setup with.
recursively tracks nested properties of an object (expensive, prefer targeting a specific getter instead).

Eager: runs immediately on setup, the first run is how Vue discovers which reactive values fn reads (by intercepting the proxy reads during execution). This means you never list sources manually.
Auto tracks: every reactive read inside fn is a dependency. Add a new ref read inside the function and it gets tracked automatically, no wiring needed.
No old value: your callback gets no arguments. Use watch if you need to compare before and after.
Returns a stop function you can call to cancel the effect manually.

reactive vs ref
wraps a single value; you access it via. It can hold anything.
wraps a plain object recursively; properties are accessed directly, no. It cannot wrap primitives, and you must not destructure it (destructuring breaks the proxy).
Both participate in the same track/trigger system. Pick ref for scalars and values you'll pass around; pick reactive for an object whose shape you want to address directly.

Lifecycle hooks run in the same microtask queue slot, but at pre determined moments: onMounted fires after the first real DOM commit, onUpdated fires after every subsequent DOM patch, onUnmounted fires just before teardown. They pair with watchEffect and watch cleanly, cancel subscriptions and release resources in onUnmounted.

Walkthrough.

The demo has two columns: controls on the left, an event log on the right.

State

Three pieces of reactive state are set up:
count, a. Increment/decrement with the buttons.
text, a. Type in the input box.
box, a object. Mutate with the x++ / y++ buttons.

Watchers (the interesting part)

This fires only when count changes. Watch it carefully: incrementing text does not trigger this watcher. The log entry always shows.

Because this function reads both count.value and text.value, Vue tracks both. Change either one and the watchEffect runs. It also fires immediately on setup, you'll see the first log entry before you've clicked anything.

Immediate toggle

Enable "immediate" and click "Restart watchers" to see watch behave like watchEffect on initialization, the callback fires once right away with. Disable it and restart to return to lazy behavior. This is the most common footgun: developers expect watch to run on mount and forget to pass.

Lifecycle hook entries

onMounted fires once when the component first mounts, you'll see it at the top of the log. Every state change that causes a re render fires onUpdated, it appears after each button click, demonstrating that lifecycle hooks and watchers share the same scheduler.

reactive vs ref in practice

Clicking x++ or y++ mutates box.x / box.y directly on the reactive object. If watchEffect read box.x it would track it, but in this demo it doesn't, so the log stays quiet. That's intentional: it shows that reactive properties are only tracked if actually read during the effect.

Cleanup

onUnmounted calls stopWatch and stopEffect. If you navigate away from the PoC, Vue tears down the component and the watchers are properly cancelled, no memory leaks, no phantom callbacks firing after the DOM is gone.

Tools., explicit, lazy, gives old+new; use when you need to compare values or delay running until after first render; the options are all here., auto tracks, eager; use when you want something to "just stay in sync" without listing sources; returns a stop fn for manual cleanup., single value reactive wrapper; access via; the default choice for state., deep reactive object; properties accessed directly; don't destructure (breaks proxy tracking)., lifecycle hooks that share the Vue scheduler; cancel watchers and subscriptions in onUnmounted.
Vue DevTools (browser extension), open the Components panel, select this component, and watch the count, text, box reactive values update live; the Timeline tab shows exactly when watchers and renders were triggered and in what order.
console.log inside watchEffect, the simplest way to confirm which reactive values a watchEffect is actually tracking during development; if you log an unexpected value, it's because the function read it.
Vite HMR, hot module replacement restarts the component on save; watchers are torn down and re created, which is why onUnmounted cleanup matters even in development.


Part 7. Composables Slots.

Composables & scoped slots.
Composables are functions that encapsulate reactive logic; scoped slots are the mechanism that lets a parent control a child's rendering without duplicating the child.

Intuition.

Composables are like power strip adapters: you plug a reusable capability (track the mouse, fetch some data) into any component that needs it, without copy pasting the wiring. The logic, including lifecycle hooks, cleanup, and internal state, lives inside the composable. Callers get back a bag of reactive refs and pay nothing extra.

Scoped slots are like a customizable vending machine. The machine (child component) handles the mechanics, shelf layout, row iteration, data flow, but it passes a token back through the slot so the person filling the machine (parent) can decide what label to print on each item. The machine and the label designer never need to merge into one giant component.

Provide/inject is like putting a sticky note on the office fridge: one component writes it once, and any descendant, no matter how deeply nested, can read it without threading props through every level in between.

What's actually happening.

Composables. A composable is just a plain function called inside setup. It can call ref, computed, watch, onMounted, onUnmounted, and any other Composition API, those hooks register against the currently active component instance (the one whose setup is running). That's the only magic: calling a composable inside setup correctly ties its lifecycle and reactivity to the host component. Return whatever reactive state the caller needs; it stays live because it's a ref, not a plain value.

Slots. A slot is a render function callback the parent passes to the child. A scoped slot receives scope data from the child, in this case, and returns VNodes. The child calls to get the parent's rendering for that cell. Named slots work the same way: renders whatever the parent put in. The child decides where to place each slot; the parent decides what each slot looks like.

Provide/inject. The root component calls where KEY is a typed. Any descendant calls to read it. Importantly, if the provided value is a ref, descendants see the same ref, changes anywhere propagate through normal Vue reactivity, not through any event bus or prop drilling.

Walkthrough.

The demo has two tabs: Composables and Scoped Slots.

Composables tab:
useMouse registers a mousemove listener in onMounted and removes it in onUnmounted. It returns as refs. The dot on the canvas follows your cursor in real time, not because of any code in App, but because App just renders mouseX.value and mouseY.value, which are reactive.
useFetch runs a fetch call in onMounted, sets loading, then resolves to data or error. App consumes with no knowledge of how the fetch is performed. Swap the URL or the fetch strategy inside the composable and the component never changes.

Scoped Slots tab (DataTable):
DataTable receives rows and columns as props. It renders the boilerplate, header row, body iteration, striped rows, hover state.
For each cell it calls. The parent fills this slot and returns different markup depending on col.key: a monospace badge for IDs, bold text for titles, muted text for body. The same slot callback handles every column; the parent branches on col.key.
The header and footer named slots let the parent inject a custom caption and attribution line without DataTable needing a title or footer prop for every possible use case.
Theme via provide/inject. App provides (a ref) at the root. DataTable injects it to pick its border and text accent colors. Clicking Emerald / Sky / Violet at the top right changes accent.value once; both the tab buttons and the table borders update, no props were threaded through.

Composition vs Options API. Everything here uses the Composition API (setup, ref, computed, provide, inject). The key advantage is extractability: useMouse and useFetch cannot exist in the Options API because mounted and data are instance hooks, not composable functions. Options API expresses behavior as a bag of named options; Composition API expresses it as plain functions that compose.

Tools.
Vue 3 Composition API (ref, computed, onMounted, onUnmounted), the foundation of composables; every Composition API primitive is callable inside a composable.
provide / inject, pass data down the component tree without prop drilling; use a typed for safety.
Slots API, call named or scoped slot functions inside setup's returned render function; the child calls it, the parent fills it.
defineComponent, wraps a component with full TypeScript inference; no SFC compiler required when using render functions.
Vue DevTools (browser extension), inspect the component tree, watch injected values, and see which slot rendered what; the "Provide/Inject" panel shows the full provide chain at a glance.
Vite +, powers the dev server; the plugin compiles SFCs, but render function components like these work without it.
console.log inside a composable, fastest way to verify that onMounted/onUnmounted fire correctly and that the returned refs are updating; add temporary in the composable while debugging.
Network panel (DevTools), verify that useFetch fires exactly once per mount and that the cleanup path does not fire a redundant request on unmount.


Part 8. Shallow Ref Perf.

Reactivity depth.
Vue gives you four reactive wrappers, ref, reactive, shallowRef, shallowReactive, and the one you pick decides how deep Vue's proxy goes, which is the single biggest lever on reactivity performance.

Intuition.

Imagine you own a warehouse. ref is a security guard who checks every room, every shelf, every box, every item inside every box, any change anywhere is immediately noticed. shallowRef is a guard who only checks whether the warehouse itself has been swapped out for a different building. If you rearrange boxes inside, she doesn't notice, but she also doesn't slow you down with constant interior inspections.

For small warehouses, the thorough guard is fine. For a warehouse with 2,000 items you're replacing wholesale, you want the lazy one.

What's actually happening.

Vue's reactivity engine works by wrapping objects in ES Proxies that intercept property reads (get) and writes (set). When a read happens inside a computed or render function, Vue records the dependency (track). When a write happens, Vue notifies every recorded watcher (trigger).

The difference between the wrappers is how many keys get proxied, if value is an object, Vue recursively converts every nested property into a reactive proxy (via reactive under the hood). Mutating obj.someKey triggers watchers automatically., same deep proxying, but without the wrapper. Designed for objects, not primitives., only itself is watched. The contents of the object are never proxied. A mutation like is invisible to Vue; you must reassign to signal a change., like reactive, but only the top level keys are tracked. Nested objects are plain, unproxied values., converts each property of a reactive object into its own standalone Ref, so you can destructure without losing reactivity. Without it, gives you a plain number that Vue can no longer track.

The key rule: use the shallowest wrapper that still gives you the reactivity you need. Deep proxying 2,000 keys on every mutation adds measurable overhead; shallowRef pays only the cost of a single assignment.

Walkthrough.

This PoC builds a 2,000 key object, large enough to make the deep vs shallow cost visible, and lets you operate on it through both ref and shallowRef side by side.

Stats rows: Each wrapper shows a trigger counter (how many reactive updates it has fired) and a timing bar (how long the last operation took). Wider bar = slower.

Mutate 1 key (ref): Changes one random key directly. Because ref deeply proxies the object, Vue's proxy intercepts the assignment, walks the dependency graph, and schedules a re render, even though only one value changed.

Mutate 1 key (shallowRef): Must spread the object into a new copy first, then reassign. The spread itself has a cost, but Vue never walks the interior, it only sees " changed" and triggers once. For truly huge objects this is faster; for small ones the spread overhead may dominate.

Replace all (ref): Assigns a brand new 2,000 key object. Vue walks it immediately, recursively proxying every property, visible as a spike in the timing bar.

Replace all (shallowRef): Assigns a brand new object without any proxying of its contents. The fastest path: one write, one trigger.

Sample grids: Show the first six keys of each wrapper's current object, updating after each operation, so you can confirm the data really changed.

toRefs panel: Demonstrates the toRefs use case, a point is destructured safely. Because each property is converted to a Ref, the re runs whenever state.x or state.y changes, even though x and y look like standalone variables. Without toRefs, destructuring would silently copy the current value and break reactivity.

The practical rule:
Use ref for primitives and small to medium objects where you want automatic inner tracking.
Use shallowRef for large datasets, external objects (e.g. a parsed JSON blob), or anything you replace wholesale rather than mutate in place.
Use reactive for component local state bags (multiple related fields).
Use toRefs whenever you need to destructure a reactive object without silently discarding reactivity, common at the boundary between a composable and the component that consumes it.

Tools.
Vue 3 reactivity runtime (ref, reactive, shallowRef, shallowReactive, toRefs), the subject of this PoC; each exported directly from vue.
Vue DevTools (browser extension), open the "Components" panel, select the demo, and watch individual ref/computed values update live; the "Timeline" tab shows exactly which effects were triggered by each mutation., used here to measure each operation's wall clock cost without any framework overhead; useful for micro benchmarking reactive operations.
Render functions (h), same semantics as, used here to keep the PoC a single self contained file with no SFC build step.
computed, cache a derived value and re run only when its tracked dependencies change; used for distance in the toRefs panel and for the data samples.
hook, the lab's framework agnostic entry point; returns a cleanup that calls so the Vue runtime tears down cleanly when you navigate away.
Vite, powers the dev server and HMR; Vue SFCs compile via, though this PoC uses render functions and skips the SFC entirely.


Part 9. Teleport Keep Alive.

Teleport, KeepAlive & custom directives.
Vue's built in escape hatches: Teleport moves DOM nodes out of your component tree into any target on the page; KeepAlive prevents a component from being destroyed when it leaves the screen; custom directives give you a clean hook for imperative DOM access.

Intuition.

Teleport is like a wormhole. You write a component in one place in your code, but Vue physically teleports its DOM output to a completely different location on the page. The canonical use case is modals: you want the dialog to live logically next to the button that opens it, but the DOM node must sit at the top of so no parent's or stacking context can clip or bury it.

KeepAlive is like tabbed browsing. When you close a browser tab you lose your place; your scrollPosition, your typed text, your video timestamp, gone. KeepAlive is Vue's "keep the tab alive in the background" switch. When a component is wrapped in, unmounting it doesn't destroy the instance, it's just parked. Re mounting it restores the exact instance, state included.

Custom directives are for when you need to reach past Vue's reactivity model and touch a DOM element imperatively. The most common example is autofocus: you can't express "focus this input when it mounts" as a data binding, but you can express it as a directive hook that runs after the element is in the DOM.

What's actually happening.

Teleport.

takes everything inside it and, after mounting, physically moves those DOM nodes to the first element matching selector. From Vue's component perspective nothing changes, props, events, context, and reactivity all flow normally through the component tree. Only the DOM placement differs. The selector must exist in the document at the time the Teleport mounts; the convention is a dedicated near the bottom of.

In render functions (which this PoC uses), Teleport is a component you import from vue and call with.

KeepAlive.

Normally, when Vue's router or a removes a component from the VDOM tree, it unmounts and destroys that component instance, state is wiped, timers are cleared, the DOM is torn down. intercepts that destruction. Instead of destroying the instance, Vue detaches it from the live DOM but holds it in an internal cache keyed by component name (or by the key prop). When the component appears in the VDOM again, Vue re attaches the cached instance instead of creating a new one.

Two new lifecycle hooks become available inside kept alive components:
onActivated, fires when the instance is re attached to the live DOM (equivalent to onMounted for the cache hit path).
onDeactivated, fires when the instance is moved to the cache (equivalent to onUnmounted for the cache path).

You can limit the cache size with the max prop and control which components are cached with include / exclude.

Custom directives.

A directive is an object with lifecycle hooks that receive the raw DOM element. The hooks mirror the component lifecycle: beforeMount, mounted, beforeUpdate, updated, beforeUnmount, unmounted. The mounted hook is the most common, it fires after the element is in the DOM and you can call any imperative DOM API on it.

Directives are registered globally on the app  or locally in a component's directives option. In templates, invokes the directive. In render functions, you wrap the vnode with.

Walkthrough.

The demo has three sections, one for each concept.

Teleport section (blue).

Clicking "Open Teleport modal" sets. The TeleportModal component checks that flag and, when true, renders an vnode. Vue places the modal's DOM, the backdrop plus the panel, directly inside, which was appended to document.body during onMounted. In DevTools Elements panel you can see this: the modal div is a sibling of the app container, not nested inside it.

The modal closes on Escape (a keydown listener added in onMounted, cleaned up in onUnmounted), on backdrop click, or on the Close button. Clicking inside the panel stops propagation so those clicks don't reach the backdrop.

KeepAlive section (purple).

Three tabs, Counter, Notes, Colors, each with local state. The tabs are rendered through a wrapper when the toggle is ON. Switch tabs freely and come back: the counter holds its value, the textarea holds its text, the color picker holds its selection.

Toggle KeepAlive OFF and the story changes completely. Each tab switch destroys the old component instance and creates a new one; state resets to zero every time. The mount count badges on each tab button show how many times that component has been created.

The CounterTab component tracks onActivated calls to show you the lifecycle difference: when KeepAlive is on, you see "onActivated fired N time(s)"; when it's off, the counter never appears because the hook only fires on the cache restore path.

Custom directive section (amber).

The input at the bottom is auto focused when the demo loads. In a real Vue SFC this would be with registered globally. In this render function PoC, autofocus achieves the same observable result (the browser's native autofocus attribute does exactly what our directive does, one direct DOM API call on mount). The code block shows the directive definition and template usage you'd write in a real project.

Custom directives are the right tool when a component has no way to express what you need as a prop or a reactive binding, focus management, third party library attachment (initializing a chart library on a ), or measuring a DOM element's size before first render.

Tools.
/, Vue built in that moves child DOM to any selector; use it for modals, toasts, tooltips, and any UI that must escape CSS containment. Import Teleport from vue.
/, Vue built in that caches component instances; use it for tabs, multi step forms, route transitions where you want to preserve scroll position or state. Import KeepAlive from vue.
onActivated / onDeactivated, lifecycle hooks only available inside KeepAlive'd components; use them for starting/stopping timers, resuming/pausing data fetching, or analytics events that distinguish re activation from fresh mount.
/ directives option, registers a custom directive; the hook gives you the raw DOM element and the directive's value. Use for imperative DOM operations that don't map to data bindings., applies directives in render functions (the template compiler does this automatically for in SFCs). Import from vue.
Vue DevTools (browser extension), the Component tree panel shows KeepAlive with its cache count; inactive (cached) instances appear greyed out. The Timeline panel shows activated / deactivated events as distinct from mounted / unmounted. Indispensable for debugging which instances are alive.
DevTools Elements panel, the definitive proof that Teleport works: open it while a modal is visible and look for the modal's DOM node as a child of the Teleport target, not the component container.
max prop on KeepAlive, limits the cache to N entries (LRU eviction); use it to prevent unbounded memory growth in apps with many routes.


Part 10. Pinia Auth Spa.

Pinia + Vue Router auth SPA.
Pinia is the single source of truth for session state; Vue Router's navigation guards are the gatekeepers, every route transition asks Pinia "are you allowed?" before it lets you through.

Intuition.

Think of a building with a keycard system. The doors (routes) don't check permissions themselves; a central security desk (the navigation guard) intercepts every entry attempt and consults the employee database (Pinia store) before unlocking anything. The database knows who you are and what role you have. The desk enforces the rules. The doors just open or stay shut.

This separation of concerns is the point: your components never ask "am I allowed to be here?" That logic lives in one place, the guard.

What's actually happening.

Pinia is Vue's official state management library. A store is defined with. Once installed via, any component or guard can call useSessionStore to get a reactive reference to the same shared instance. This is a Proxy under the hood, reads are tracked, writes trigger reactive updates across every consumer simultaneously.

Vue Router manages a URL driven component tree. Routes are declared with mappings plus a meta object for arbitrary flags (requiresAuth, requiresAdmin). createWebHashHistory keeps navigation inside the hash  so no server config is needed in this embedded demo.

Navigation guards (router.beforeEach) run before every route transition. They receive the target route and return true to allow, a path string to redirect, or false to cancel. The guard reads to.meta flags and calls, passing the Pinia instance explicitly because the guard runs outside Vue component context.

Lazy loading with defineAsyncComponent defers the component module load until the route is first visited. Here the Admin view simulates a 400 ms async import. In a real build you'd use for genuine code splitting.

The flow: becomes guard fires becomes reads session.isAdmin from Pinia becomes if false, returns redirect becomes if true, resolves AdminView (async) becomes component renders with Pinia data.

Walkthrough.

Accounts: alice / password (admin) and bob / password (user). The credentials check happens inside, a Pinia action, keeping that logic out of the component.

Sign in: Fill the login form and submit. sets username and role in Pinia state. The guard's guestOnly check then redirects you away from to. The nav bar re renders reactively because it reads session.isLoggedIn.

Home / Dashboard / Log: These routes only require requiresAuth. Both alice and bob can visit them. The Dashboard shows the guard message explaining you were redirected post login.

Admin (role guard + lazy load):
As alice: clicking Admin navigates there. You will see a brief "Loading admin module." flash (the 400 ms simulated async load), then the Admin Panel renders.
As bob: the guard reads and returns, redirecting you before the component ever loads. The guard info strip updates to show the redirect path.

Activity log: Every login and logout appends a timestamped entry to session.loginLog (a Pinia state array). The Log view renders that array reactively, no props passed, no events emitted, just a second consumer reading the same store.

Sign out: clears username/role, appends to the log, and the router pushes to. Because requiresAuth guards the other routes, manually editing the hash to will redirect back to login immediately.

Guard info strip: The thin bar below the nav shows every navigation event in real time, so you can watch the guard redirect happening as you click.

Tools.
Pinia (defineStore, useStore), Vue's official store; replaces Vuex. Define state/getters/actions in one object, install once with, then call useSessionStore anywhere, in components, in guards, in composables. Reactive everywhere.
Vue Router (createRouter, createWebHashHistory, router.beforeEach), maps URLs to components; beforeEach is the canonical place for auth logic. Access to.meta for route level config flags.
defineAsyncComponent, wraps a lazy import so Vue renders a loading slot until the module resolves; the correct hook for lazy loading route level components without a full Suspense boundary.
useRouter / useRoute, Composition API hooks for imperative navigation and reading the current route inside setup.
Vue DevTools (browser extension), inspect Pinia store state live in the "Pinia" tab; see every action dispatched, time travel between states, and watch reactive getters recalculate. The indispensable debugging tool for this PoC.
Vue DevTools, Router tab, shows the current matched route, its params, and the full route record including meta flags; essential for debugging guard logic.
console.log inside router.beforeEach, the fastest way to trace guard execution order and see what to.meta contains when a redirect fires.
Vite, dev server powering the shell; compiles SFCs; Pinia and Vue Router are tree shaken in production builds.


Part 11. Nuxt Hydration.

Nuxt hydration model.
Nuxt renders your Vue component to HTML on the server, ships that HTML to the browser for an instant first paint, then Vue "wakes up" the static markup by attaching its reactivity, and if the server's HTML and Vue's first client render don't match exactly, you get hydration warnings, flashes, or silent corruption.

Intuition.

Picture a film prop: a stage crew builds a fake door out of cardboard (server HTML, looks real, ships fast). When the actor arrives (Vue runtime), they swap in a real, working door hinge by hinge without anyone in the audience noticing. That swap is hydration.

It works perfectly as long as the real door's blueprint matches the cardboard one. If the blueprints differ, one door has three panels, the other has two, the crew has to tear down the cardboard and rebuild from scratch. That's a hydration mismatch: the fallback is a full client side re render, losing the performance benefit entirely.

What's actually happening.

Server side render (SSR): Nuxt runs your Vue component in a Node.js environment, calls useFetch to hit your server routes, and serializes the result into both HTML and a JSON payload ( NUXT DATA ). The HTML arrives in the browser before any JavaScript runs, the page is immediately visible.

Hydration: Once Vue's runtime loads, it reads NUXT DATA (so it does not re fetch) and calls hydrate instead of mount. The hydrator walks the existing DOM node by node, comparing each node against Vue's virtual DOM tree. For every matching node it simply attaches event listeners and reactive bindings. No DOM is created, it's adopted.

Mismatches: If any node in the server HTML doesn't match what Vue would render on the client, Vue emits a and patches or replaces that subtree. Two canonical causes:
Time dependent values, produce one value on the server and a different value milliseconds later on the client.
Environment branches, code that checks process.client / renders extra nodes on the client that the server never emitted.

The fix for environment branches is (Nuxt built in) or an isMounted guard. The server renders nothing inside; the client inserts the content after hydration completes, so it never participates in the node by node comparison.

useFetch vs $fetch: In Nuxt, runs on the server during SSR, serializes the result into the page payload, and on the client reads from that payload, no second network request. $fetch (or raw fetch) always runs a real HTTP call and therefore always client fetches, making SSR data unavailable.

Walkthrough.

The demo simulates the two Nuxt phases, SSR then hydration, so you can observe what happens in each scenario without a real server.

Scenario selector: Four buttons, each representing one common pattern. The highlighted button's scenario runs immediately; the left panel shows the HTML the server would emit, the right panel shows what Vue renders on the client.

Correct SSR + useFetch (no mismatch): Both panels render the same list. Vue walks the DOM, finds a match at every node, attaches events silently. A green confirmation appears, no warnings. This is the happy path every Nuxt app aims for.

Mismatch, Date.now in template: The server bakes a fixed timestamp into each. By the time Vue hydrates (even 42 ms later), is different. The right panel shows the live timestamp; the warning box shows the exact message you'd see in the browser console, including the server value vs client value. Vue patches those text nodes, a flash you can sometimes see.

Mismatch, client only branch: The server emits 3 nodes. The client renders 3 nodes plus an extra banner for a client only UI element. Vue detects the structural mismatch (node count differs), warns that it's falling back to client render, and then inserts the banner. The entire is re rendered from scratch, zero benefit from SSR for that subtree.

Fixed, wrapper: Same client only banner, but now it's deferred until nextTick after hydration (what does internally). The server HTML has 3 nodes; Vue hydrates against exactly 3 nodes, match. Then, after hydration is complete, the banner is inserted as a normal reactive update. No warning. The banner appears with a green label confirming it's safe.

Re run button: Re triggers the SSR becomes hydration animation for the current scenario, so you can watch the phase transitions.

Tools.
Nuxt 3 (nuxt, defineNuxtConfig), the full stack Vue framework; file based routing, server routes in, useFetch for isomorphic data fetching, and the hydration infrastructure., Nuxt's isomorphic fetch composable; runs on the server during SSR and reads cached payload on the client. Use this for any data a page needs at first render., thin wrapper around ofetch; always performs a real HTTP call. Use for mutations or data needed only after user interaction, not for SSR page data., Nuxt built in component; server renders nothing inside it, client renders after hydration. The canonical fix for any DOM that can only exist in the browser (maps, canvas, third party widgets)., boolean flag true during the hydration pass; lets you guard code that would otherwise mismatch.
Vue DevTools (browser extension), the Components panel shows hydration state; the Timeline panel records when hydration fires and how long it takes.
Browser console, and are the two messages to watch for; they appear in development mode only.
Nuxt DevTools, the Payload tab shows the NUXT DATA object the server embedded in the HTML, so you can verify the server fetched what you expected.
Chrome Network panel, with SSR + useFetch, you should see no second XHR to on page load; if you do, the data is being client fetched instead.


Part 12. Reactivity Internals.

Reactivity internals.
Vue's reactivity system is a dependency graph that builds itself at runtime: as your code reads reactive state, Vue silently records "you depend on this", and when that state changes, Vue re runs exactly the things that depended on it, nothing more, nothing less.

Intuition.

Think of a spreadsheet formula. The sheet doesn't ask you which cells the formula depends on, it watches while the formula evaluates, sees it read A1 and B1, and records those as dependencies. Change A1, and only formulas that read A1 are recalculated. Vue does exactly this at runtime, for arbitrary JavaScript.

The same mechanism explains every Vue primitive: why ref needs, why computed caches, why watch only fires when the right thing changes, and why mutating a shallowRef's inner property silently does nothing.

What's actually happening.

Track and trigger are the two operations that make reactivity work.
Vue wraps reactive objects in ES Proxy. The proxy's get trap calls, it adds the currently running effect to a Set stored under. The proxy's set trap calls, it re runs every effect in that set.
An effect is any function Vue manages: a component's render function, a computed getter, a watchEffect callback, a watch source. Before running the function, Vue sets a global activeEffect pointer to it. Every reactive get that fires while activeEffect is set records the dependency. After the function returns, Vue clears the pointer.
Why? A JavaScript primitive like is passed by value, you can't put a Proxy on. Wrapping it in gives you an object, so the Proxy get/set traps can fire when you read or write. reactive skips because its argument is already an object. This is the entire reason for the asymmetry, not API taste, but JS semantics.
deep vs shallow. recursively wraps every nested object in a Proxy at access time, so reads at any depth are tracked. shallowRef only proxies the top level box, it tracks when you replace entirely, not when you mutate a property inside it. Use shallowRef for large external data structures (serialized API payloads, canvas buffers) where you control mutation and don't want Vue's recursion overhead.
Effect scheduling. By default Vue queues triggered effects into a microtask and flushes them once per tick, a Promise.then after all synchronous mutations. This means ten synchronous writes to the same ref produce one re render, not ten. bypasses this queue and runs the watcher inline, inside the triggering set call. Chaining sync watchers creates a watcher cascade, A writes B, B's watcher fires immediately and writes C, C's watcher fires, etc., multiple synchronous render passes where Vue's default batching would give you one.
Vapor mode. Vue's upcoming Vapor compiler generates code that updates the DOM directly from reactive reads, without a virtual DOM diff. Where vDOM compares two trees and patches differences, Vapor sets up fine grained effect functions that target specific DOM nodes. The same track/trigger engine powers both; the difference is what the effect does: vDOM Vapor patches a sub tree, Vapor patches a single attribute or text node.

Walkthrough.

This PoC has three interactive sections, each isolating one mechanism.

Mini reactivity engine (top section). The makeRef/makeReactive/track/trigger/makeEffect functions at the top of mount.ts are not Vue imports, they are a self contained 55 line engine. makeEffect sets activeEffect, calls the fn (which reads two makeRef boxes and records itself as a dep on each), then clears activeEffect. When you click or, the proxy set trap fires trigger, which finds the recorded effect and re runs it, updating engineProduct. The log shows you the exact values after each trigger. This is Vue's whole reactivity model; everything else is optimization and ergonomics built on top.

Watcher cascade (middle section). Two Vue watch calls each use. When you click "trigger cascade":
source.value is written becomes Vue triggers sync watchers immediately.
Watcher 1 fires: writes derived1, logging the change.
That write triggers Watcher 2 immediately (still inside Watcher 1's body).
Watcher 2 fires: writes derived2, logging again.
All three updates happen within a single JS call frame. With Vue's default async flush you'd see one batched render; reveals the cascade. The fix in production code: remove (use it only when you need the new value synchronously before the next paint), or restructure so watchers don't chain write reactive state.

Deep vs shallow (bottom section). deepState is a plain ref wrapping a nested object, Vue recursively wraps every nested object in a Proxy, so mutating is tracked and the watcher fires. shallowState is also a plain ref, but the demo shows the key insight: if you use shallowRef (or rely on shallow tracking), mutating the inner property does not trigger watchers. Only replacing entirely triggers the proxy set. The "mutate shallow (inner)" button logs a message manually to show the watcher did not fire, while "replace shallow (.value)" shows it does.

Tools.
Vue 3 Proxy based reactivity (ref, reactive, shallowRef, shallowReactive, computed, watchEffect), the production API over the track/trigger engine; always prefer these over hand rolling the engine in real code.
watch with option, (default before render), (after render, default for watchEffect), (inline, for debugging or specific timing needs). Misuse of is the most common source of watcher cascades.
Vue DevTools (browser extension), "Timeline" tab shows component re renders, watcher invocations, and the exact reactive dependency graph for any component; the most direct way to see track/trigger in action without console.log., manually trigger watchers on a shallowRef after an imperative inner mutation; the escape hatch when you need shallow tracking but still must notify Vue of a change.
effectScope, group effects and watchers so they can all be stopped together; essential for composables that set up multiple watchers.
getCurrentInstance, access the current component instance from inside a composable; useful for debugging which component owns a watcher.
Chrome DevTools Performance panel, record a "cascade" scenario and read the flame chart to see synchronous watcher re entries; look for "Vue: update" frames stacked inside each other.
console.time / performance.mark, measure how many microseconds a deep reactive read over a large object costs vs a shallow one; the quantitative argument for shallowRef on large payloads.


Part 13. Component Library.

Component library & plugin system.
A Vue plugin is the handshake between a component library and any app that uses it, one call installs every component, injects shared config, and makes the library feel native to Vue.

Intuition.

Imagine hiring a contractor team. Before they start work you brief them once: here are the house rules, here are the shared tools, here is how to reach the office. After that briefing, every worker on the team knows the rules without you repeating them. A Vue plugin is that briefing. You call once when the app boots, and from that moment every component in the app can use, call, or read this.$ui, no per file import required.

What's actually happening.

The plugin contract.

Vue's plugin contract is simple: an object (or function) with an method. When you call, Vue calls. That's the entire API.

Inside install you can do anything to the app instance, globally registers a component. Every template in the app can then use as if it were a built in HTML element, with no import statement in the consuming file., attaches a property to every component instance. Options API components can access it as this.$ui; templates can use $ui directly., makes a value available to any component (or composable) that calls. This is the Composition API, friendly way to distribute plugin config; it respects Vue's dependency injection tree and plays well with TypeScript generics.

Component authoring: defineComponent + prop validators.

A well authored library component uses defineComponent with explicit props and emits. Prop validator functions give runtime warnings in development ("invalid variant: purple") without any TypeScript overhead in production, exactly what Vuetify and Naive UI do. The emits declaration lets Vue optimize event handling and documents the component's surface area.

SSR considerations.

A plugin that only touches app.component / app.config.globalProperties / app.provide is inherently SSR safe: nothing touches window or the DOM. If a component needs browser APIs (an animation, a tooltip positioning library), that code must be guarded by onMounted or a client only wrapper. Publishing an SSR safe plugin is what separates a library from a collection of components.

Walkthrough.

This PoC builds three components (UiButton, UiAlert, UiBadge) and wraps them in UiLibPlugin. Here is every moving part:

UiButton accepts variant, size, and disabled. Each prop has a validator that lists allowed values. Styles are derived from lookup tables, so adding a new variant is one line. The component emits a click event rather than binding a raw onClick, giving consumers clean ergonomics.

UiAlert wraps a landmark (screen reader accessible), an icon glyph, an optional title prop, and a default slot for body content. The alert type drives both color and icon from a single lookup table. This is the "batteries included" design a library should provide: semantic HTML, ARIA, and consistent styling in one import.

UiBadge is a minimal pill label. Its color prop is validated against five values. Slots carry the text so consumers can put anything inside, a count, a string, even nested elements.

UiLibPlugin is the glue:

The consumer side is one line.

The sandbox lets you toggle every prop on every component live. The right panel shows the plugin registry, the exact names registered, plus the two config channels (globalProperties and provide). The install code block shows consumers exactly what they would write.

Edge cases demonstrated:
disabled on UiButton uses both the HTML disabled attribute and a class, because CSS alone won't stop all event paths.
UiAlert's slot is optional, the component renders fine with title only.
UiBadge renders multiple instances side by side to show the pattern of mixing controlled and fixed colors.

Tools.
defineComponent, Vue's typed component factory; use it for any component that needs prop validation, emits declarations, or TypeScript inference. Skip it only for trivial render functions., global component registration; the core of any plugin's install. Use it in plugins; prefer local imports in application code.
app.config.globalProperties, attaches values to every component instance for Options API access (this.$ui). Augment ComponentCustomProperties in a file for TypeScript support.
app.provide / inject, the Composition API, native way to distribute plugin config down the component tree. Works in setup and composables; type safe with.
Prop validator functions, runtime validation in dev builds; zero cost in production. Essential for library components where callers are not in your codebase.
Vue DevTools (browser extension), inspect the global component registry (Components tab), view provided/injected values, and watch prop/state changes live. The fastest way to verify your plugin registered correctly., the consumer side call; Vue deduplicates plugins automatically (calling use with the same plugin twice is a no op), so it's safe to call in shared setup code.
Vite +, the standard build pipeline for Vue libraries; use lib mode in vite.config.ts to produce ESM + CJS outputs with preserved named exports for tree shaking.
/, generate declaration files for a publishable library; consumers get full type checking on every prop and event.


Part 14. Cross Framework Islands.

Cross framework islands.
Island architecture is the art of letting each piece of your page pick its own runtime, then coordinating them through a neutral shell that speaks only DOM and cleanup handles.

Intuition.

Picture a shopping mall. Each store owns its own interior: one uses IKEA shelving, another uses custom millwork, a third is just open space. The mall doesn't care, it provides the slot (the storefront) and the power (the DOM node). The stores don't know about each other; they just fill their space and leave when asked.

Islands on the web work the same way. The shell carves the page into named slots. Each island mounts into its slot, runs its own framework (or no framework), and exposes a single cleanup function. When the user navigates away, the shell calls every cleanup in order. No framework reaches into another island's DOM.

What's actually happening.

The mounting contract.

Every island reduces to two operations:

Vue gives you this via /. A vanilla island is just a function that appends DOM and returns a function that removes it. A React island would be /. The shell holds an array of these cleanup handles and calls them on teardown.

Why islands over one big SPA.

In a traditional SPA every component lives in the same framework tree. Migrating from Vue to React (or vice versa) means a big bang rewrite, because there is no seam. Islands make the seam explicit: each island is an independently deployable boundary. You can rewrite Island 1 in React today while Island 2 stays Vue, ship both, and users never notice a discontinuity.

This is also the architectural call an engineer makes when joining a large org: a greenfield project gets one framework; an existing product often can't afford a rewrite. Islands let you evolve the stack incrementally, team by team, feature by feature.

Nuxt / SSR fit.

In a Nuxt app, island architecture means server rendering the shell as static HTML, then selectively hydrating only the interactive islands. The rest of the page ships as zero JS HTML. Nuxt's component and the upcoming Nuxt Hub edge platform formalize exactly this pattern: each island hydrates independently, reducing TTI and JS bundle size. This PoC shows the client side equivalent so the concept is visible without a Node server.

Vue's createApp as an island boundary.

Each call to createApp creates an isolated Vue application instance with its own component tree, reactivity scope, plugin registry, and provide/inject context. Mounting two createApp instances on the same page means two fully independent Vue worlds, they cannot inject from each other, they don't share Pinia stores unless you explicitly bridge them. This isolation is the island property.

Walkthrough.

The PoC has three moving parts: the shell (IslandShell), Island 1 (Vue 3 sentiment analyzer), and Island 2 (vanilla JS easing visualizer).

Shell (IslandShell), A Vue component that owns two DOM slots and a reactive event log. It uses Vue's ref callback trick to detect when a slot element appears in the DOM, then calls the appropriate mount function once. It stores the vanilla cleanup handle and calls it in onUnmounted. The event log is a that both island mounts write to via a shared emit closure.

Island 1, Vue sentiment analyzer. A second is mounted into the shell's first slot. Inside, text is a, words is a computed that splits on whitespace, and score counts positive/negative keywords. label and labelColor are further computeds derived from score. The progress bar width is a computed mapping score to a 0, 100% range. Everything is derived, no manual update calls anywhere. Typing triggers, which cascades through all computeds and re renders the affected DOM nodes.

Island 2, Vanilla easing visualizer. Zero framework. builds DOM imperatively: easing selector buttons, an animation track with a dot, a play button. Clicking an easing button re renders the whole island (calls render again, which sets and rebuilds). Clicking play uses requestAnimationFrame to force a style recalculation before applying a CSS transition, animates the dot across the track and back, then re renders with. Event listeners are tracked in a listeners array so the returned cleanup can remove them all.

Interactions and edge cases:
The shell's event log shows "Vue sentiment island mounted" and "Vanilla easing island mounted" in chronological order, live proof of which island came up when.
The vanilla island's running flag prevents double clicks from stacking animations.
Vue's onUnmounted hook in the shell calls, if you navigate away mid animation, the vanilla island tears down cleanly.
The sentiment bar transitions via Tailwind's, Vue patches just the width style, leaving the rest of the DOM untouched.
The easing dot transitions via inline CSS transition with the selected, demonstrating the native CSS transition model independent of any framework.

Tools.
Vue 3 createApp, creates a fully isolated Vue application instance; the boundary that makes island architecture possible; use one per independently managed widget.
Vue 3 ref / computed, reactive state and derived values; the entire reactivity model; computed caches and only recomputes when dependencies change.
Vue 3 onUnmounted, lifecycle hook that fires when the component is torn down; the right place to call external cleanup (vanilla island, subscriptions, timers).
Vanilla JS DOM API (createElement, innerHTML, style, addEventListener), no framework; useful for zero dependency widgets, animations, or bridging third party libraries; always return a cleanup function that removes listeners and empties the container.
CSS transition + requestAnimationFrame, the browser's native animation model; rAF forces a style flush so the initial position is painted before the transition starts.
Vue DevTools (browser extension), inspect each createApp instance independently; watch computed dependency graphs; see which re renders were triggered and why; the primary tool for debugging Vue reactivity.
Browser DevTools becomes Performance panel, record a timeline to verify island mount/unmount timing, check for layout thrash in the vanilla island, and confirm Vue patches only the changed DOM nodes.
Browser DevTools becomes Elements panel, inspect the DOM tree live to verify island slot isolation: each island owns a clean subtree with no cross contamination.
Nuxt DevTools, in a real Nuxt project, shows which islands hydrated, when, and how much JS each island shipped; the production equivalent of this PoC's event log.


Part 15. Debug.

Vue: Debugging at Staff Level.
A playbook for a framework whose bugs are mostly absences, the update that didn't happen, the dependency that wasn't tracked, the node the server never rendered. You debug Vue by finding what's missing, not what's wrong.

Most frameworks fail by doing the wrong thing. Vue mostly fails by not doing a thing you assumed it would, a computed that didn't recompute, a watcher that never fired, a re render that shouldn't have happened, an SSR node that quietly got torn down and rebuilt. The through line of every hard Vue bug is the same question from the spreadsheet metaphor: did the cell actually depend on what you think it depends on? Track happens on read; trigger happens on write; if the read never happened, the dependency edge was never drawn, and no amount of writing will ever update anything. Hold that model and most of what follows is just its consequences.

How this layer fails.

A taxonomy specific to Vue's reactivity and hydration model, these are the failure shapes you'll actually see:
The severed dependency (stale value). You read a value that looks reactive but isn't wired: a destructured reactive property (destructuring copied the primitive out of the proxy, per L02/L04), a shallowRef whose interior you mutated (the inner object was never proxied, per L04/L08), or a plain non reactive variable you expected Vue to track. The UI shows an old value and never updates. Nothing errors.
The missing initial run. A watch without never runs your "initialize from source" logic on load, because watch is lazy by default (L02). The page loads with uninitialized derived state and looks broken only on first paint.
The phantom trigger (over reactivity). The opposite: something re runs too much. A watch reacting to an unrelated nested mutation, a large object passed reactive whole so any interior change re renders the world, or a render function reading more than it needs. Symptom: jank, or a watcher firing on changes you thought were unrelated.
The watcher cascade. watchers that write reactive state each other reads, firing synchronously inside one call frame, multiple full render passes where Vue's default microtask batching would have produced one (L08). Symptom: mysterious performance cliffs, or values that seem to change "twice" in one tick.
The hydration mismatch. Server HTML disagrees with the client's first render, forcing Vue to patch or fully rebuild a subtree and throw away the SSR benefit (L07). Two flavors: content mismatches (time/random values differ across the server and client gap) and structural mismatches (environment branches emitting extra nodes the server never sent).
The lifecycle leak. A listener, timer, or subscription set up in onMounted/a composable but never torn down in onUnmounted, leaking on every destroy/recreate, which happens constantly under HMR in dev and on every route change with a non kept alive component (L02, L03).
The isolation breach. Two createApp instances or two islands that were supposed to be independent but share state through an accidental global, so one island's mutation corrupts another (L10), or the reverse, an island that can't see state you assumed was shared because createApp instances don't share provide/inject or Pinia unless bridged.
The instance context miss. Calling a Composition API hook outside an active setup (or a navigation guard reading Pinia without the explicit instance, L06), so the "currently active instance" binding is absent and the hook attaches to nothing, or silently the wrong thing.

The triage sequence, the first fifteen minutes.

Order matters because each step either localizes the fault or rules out a whole category. Do them in this sequence and stop as soon as one lands:
Read the console before anything else. Vue's dev warnings are unusually precise: a hydration mismatch names the node, an out of context hook names the hook, an unmounted instance warning names the component. Reading the warning first routes you to the right category in seconds. Skipping straight to code is the single most common time waster. Why first: the framework often already told you the answer.
Confirm the actual state in Vue DevTools. Before theorizing, look at the live values: is the source ref what you expect? Is the derived computed what you expect? This one look bisects the entire problem space in two, if the source is wrong, it's an upstream data/write bug (go to Pinia / the action that wrote it); if the source is right but the derived value is wrong, it's a dependency edge bug (the read was never tracked). Why second: it splits "wrong data" from "wrong reactivity," which need completely different fixes.
If it's a reactivity edge, ask "was this value ever read reactively?" This is the crux. Trace whether the value you expected to update was accessed through a live proxy (a ref's, a reactive property, a store getter) or whether it was copied out (destructured, spread, snapshotted). A severed edge is the modal Vue bug and this question finds it directly. Why third: it's the highest probability root cause once data is ruled correct.
If it's over reactivity, find the trigger, not the symptom. DevTools re render highlight becomes which component flashes becomes onRenderTriggered on that component becomes the exact key. Don't optimize before you know the key. Why here: the fix (shallow vs. narrow vs. virtualize) depends entirely on what is triggering.
If it's SSR, classify the mismatch by node count. Same node, different text = content mismatch (time/random). Different node count = structural mismatch (environment branch). The class dictates the fix. Why last: SSR bugs are self announcing in the console, so they usually get caught at step 1, this is just the classification you apply once you're there.

Localizing the fault, cutting the search space in half.

Vue gives you several natural cut points. Use them instead of reading code linearly:
The source/derived cut (the big one). Every reactive bug lives on one side of a derivation. DevTools shows you both sides at once. Confirming which side is wrong eliminates half the codebase in one glance, a wrong source means you hunt the writer; a wrong derived value with a correct source means you hunt the edge. This single cut resolves the majority of "it won't update" reports.
The read path bisection. For a severed dependency bug, walk the value from where it's defined to where it's consumed and find the first point it stops being a live proxy. Destructuring, spreading, passing a instead of the ref, or reading a shallowRef's interior are the usual break points. You're not looking for wrong logic, you're looking for the exact hop where reactivity died.
Toggle the escape hatch off. For a KeepAlive state bug, toggle KeepAlive off (L05), if the bug changes, it's cache related (stale onActivated state); if not, it's elsewhere. For a Teleport DOM bug, this is even sharper: check the actual DOM location in the Elements panel, if the node moved but your CSS/z index assumptions were about the authored location, the Teleport worked and your mental model of where it lives is the bug.
Binary search the reactivity depth. For an over reactivity perf bug, swap the suspect ref/reactive to shallowRef/shallowReactive (L04). If the excess re renders vanish, the cost was interior deep proxying and you've localized it to that structure. If they persist, the trigger is elsewhere, keep looking. This turns a vague "it's slow" into a definite yes/no about one data structure.
Isolate the island. For a multi runtime bug (L10), the seam is already explicit: mount each island alone and see if the bug survives. Because createApp instances are genuinely isolated, a bug that only appears when both are mounted is an accidental shared global, the one thing islands are supposed to forbid, and you've narrowed it to whatever crosses the seam.
Bisect the hydration payload. For an SSR mismatch, the cut is server render vs. client render. Compare the server emitted HTML (view source, before JS runs) against the client's first render. The first node that differs is the fault. Nuxt DevTools shows whether the NUXT DATA payload even carried the value or the client re fetched something different.

The hard bugs, the classic nightmares and how to corner each.

1. The heisenbug that vanishes when you add a console.log. You log a reactive object to debug it, and suddenly it "works." The trap: logging (or DevTools inspecting) reads properties, and a read is a track, your debug statement accidentally created the dependency edge that was missing. How to corner it: this is diagnostic gold, not noise. If adding a read fixes reactivity, the bug is a missing read. Find where the real code should have read that value reactively and didn't, commonly a template that references a parent object but not the specific nested key it depends on. Remove the log and add the missing reactive read in the actual code path.

2. The stale shallowRef interior. You chose shallowRef for a large object (correctly, per L04), mutate a property inside it, and nothing updates, because the interior was never proxied (L08). How to corner it: confirm via DevTools that 's contents changed but no render fired. The fix is a deliberate choice, not an accident: either reassign wholesale (spread into a new object) to signal the change, or call triggerRef to manually fire watchers after an imperative interior mutation (L08). The bug is real only when you forgot you opted out of deep tracking, the cure is to make the notification explicit.

3. The intermittent hydration mismatch. It reproduces "sometimes," usually under load or on specific pages. How to corner it: intermittency is the tell for a time dependent value (L07). A or in a template renders one value on the server and a different one milliseconds later on the client, the mismatch appears only when the server and client gap straddles a boundary (a second tick, a formatting change). Don't chase the intermittency; grep the mismatched subtree for Date, Math.random, or anything reading process.client/window. Make the value deterministic across the boundary or defer it with. The bug is 100% reproducible once you stop thinking of it as flaky and start thinking of it as two evaluations of a non deterministic expression.

4. The prod only mismatch that dev never shows. Dev is clean; production flickers or rebuilds. How to corner it: dev and prod differ in timing and in whether warnings are stripped. A mismatch that's "harmless" in dev (Vue patches it, logs a warning you ignored) becomes a visible full subtree rebuild in prod where the cost isn't masked by dev overhead. Turn the dev hydration warning into a CI gate (it was never harmless, it was a rehearsal of the prod cost). The evidence you want is the dev warning you dismissed; go back and read it.

5. The lifecycle leak that only bites after hours. Memory climbs, or old handlers fire on stale data, only after long sessions or many navigations. How to corner it: every onMounted/composable setup must have a matching onUnmounted/stop teardown (L02, L03). Use effectScope (L08) inside composables that create several watchers so one call tears them all down. To find the leak, navigate to and away from the suspect view repeatedly while watching listener counts or memory, a monotonic climb localizes it to that view's setup. The classic culprit is a composable that registers a global listener (useMouse style) but whose consumer bypassed the teardown path, or a component destroyed and recreated by HMR without its cleanup running.

False trails, symptoms that point at the wrong cause.
"The data is wrong, so the fetch/API is broken." Usually it isn't. The data arrived fine; the view didn't subscribe to it. Check the dependency edge (source/derived cut) before you blame the network. A correct source ref with a wrong screen is never an API bug.
"It re renders too much, so I need /memoization." Memoizing before you know the trigger just hides the symptom and adds complexity. Find the triggering key with onRenderTriggered first, the real fix is usually going shallower (L04) or narrowing the template's reads, not caching.
"The hydration warning is noise, everyone has them." No. Each one is a subtree Vue tore down and rebuilt, discarding the SSR work you paid for. Treating it as ignorable is how prod time to interactive silently rots.
"KeepAlive kept stale data, so KeepAlive is buggy." KeepAlive did exactly its job, it preserved the instance and its state (L05). The bug is that you wanted fresh data on re entry and used the cache hit hook wrong; refresh in onActivated, which exists precisely for the cache hit path.
"The Teleported modal's styles are broken, so Teleport is broken." Teleport moved the DOM node exactly as asked (L05). Your CSS assumed the authored nesting; the node now lives at. Check the Elements panel, the node's real location is the point, not a bug.
"Two components share a store but one is stale, so Pinia's reactivity is unreliable." Pinia's store is a proxy like reactive; it's reliable. The stale consumer almost always destructured the store and severed reactivity (the L02/L04 trap), fix it with storeToRefs/toRefs, not by distrusting Pinia.
"The composable works in one component but not another, so it's environment specific." A composable must be called inside setup to bind to the active instance (L03). "Works here, not there" usually means the failing call site invoked it outside setup (a guard, a module scope, an event handler) where the instance binding is absent.

When to stop debugging, mitigate first, preserve evidence.

Root causing is a luxury with a time budget. A staff engineer knows when to stabilize and root cause later:
Stop and mitigate when users are actively hurt and a clean revert exists. A hydration mismatch or a runtime error that shipped in the last deploy: roll back the deploy now. The SSR/reactivity root cause will still be there to study in staging; the users won't wait. Reverting is not giving up, it's moving the investigation off the critical path.
Mitigate a crashing widget with a boundary, not a root cause hunt. If one island or embed is throwing, wrap it in onErrorCaptured and render a fallback so the rest of the app survives (L10). You've contained the blast radius; now you can root cause on your own schedule with the app healthy.
Prefer the reversible cutover. When a fix is uncertain, put it behind the same seam you'd debug through, a flag, a boundary, an island you can swap, so shipping it and un shipping it are both cheap. This is the L10 lesson applied to incident response: explicit seams make change (and un change) safe.
Preserve evidence while you stabilize. Before you revert, capture what's ephemeral: the exact text (server vs. client values), a Vue DevTools export of the component state, the onRenderTriggered/$onAction logs, a Performance profile of the slow interaction. The dev only warnings disappear in the build you're rolling forward to; grab them now or lose them. The rollback removes the reproduction, your captured artifacts become the only remaining crime scene.
The judgment line: you stop root causing when the marginal minute of investigation costs more (in user harm) than the mitigation would, and you've preserved enough evidence to resume cold. If you can revert, contain, and still reconstruct the failure later from what you saved, stabilize first, always. Heroic live root causing on a bleeding system is not staff behavior; it's ego.

See also.
Tools, the instrument panel these procedures drive
The Vue guide (high level lesson), the concept and terminology grounding for everything above (this guide has no separate concepts.md; the high level lesson is the canonical reference)
L02, watch vs watchEffect L04, reactivity depth & performance L07, Nuxt hydration L08, reactivity internals L10, cross framework islands
React Browser rendering pipeline Event loop and schedulers


Part 16. Tools.

Vue: Tools.
The staff engineer's instrument panel for a fine grained reactivity framework, the tools that answer "what did Vue track, why did it re run, and where did the SSR blueprint diverge."

Vue almost never fails loudly. Because its whole model is implicit, track on read, trigger on write, the dependency graph builds itself while your code runs, the failures are also implicit: a view that quietly went stale, a watch that never fired, a component that re rendered forty times a second, an SSR page that silently rebuilt its whole subtree on the client. The instruments below exist to make Vue's invisible machinery visible. A staff engineer's edge here is not knowing more tools; it's knowing which one turns a specific class of "it just doesn't update" into a concrete, observable fact.

The toolbox at a glance.

Core tools, deeply.

Vue DevTools, the live state microscope.

What it is: a browser extension that attaches to any Vue app on the page and gives you a live, editable view of the component tree: each component's props, its reactive state (refs, reactive objects, computeds), its emitted events on a timeline, and, critically, a highlight on update mode that flashes components as they re render.

How a staff engineer actually uses it: not to browse, to falsify a hypothesis in one look. The tutorial usage is "click around and see state." The staff usage is: you have a specific belief ("the button is disabled because canSubmit is false") and you open DevTools to confirm the actual value of that one computed against the actual values of the refs feeding it. Nine times out of ten the bug is a broken derivation chain, the source ref is what you expect but the computed disagrees, which instantly tells you the dependency wasn't tracked (you mutated an unread reactive property, per L02) rather than that your logic is wrong. You also use the re render highlight as a cheap profiler: flip it on, interact once, and watch which components flash. A component flashing that has nothing to do with your interaction is a tracking leak, it read something it shouldn't have.

One power move: turn on the component re render highlight and just use the app for ten seconds. The components that flash on unrelated interactions are your over reactivity map, no profiling session required, no code changed. This is how you find the "the whole page re renders when I type one character" class of bug in under a minute.

Blind spot: DevTools shows you state, not causality. It will happily show you that count is 7 and that Component X re rendered, but it will not tell you which read linked them. For "why did this re render," you have to drop to onRenderTriggered. It also can't see the server, anything that happened during SSR before the client runtime attached is invisible to it.

onRenderTracked / onRenderTriggered, the causality probe.

What it is: two real lifecycle debug hooks (dev mode) that fire during a component's render. onRenderTracked fires each time the render reads a reactive dependency (a track event); onRenderTriggered fires when one of those dependencies changes and forces the re render (a trigger event). Each hands you a debugger event describing the key, the target object, and the operation type.

How a staff engineer actually uses it: this is the tool for the single most confusing Vue symptom, "this component re renders and I have no idea what's changing." You register onRenderTriggered and log the event; the next re render tells you exactly which key on which object triggered it. This collapses hours of guesswork into one log line. The mental model from L08 makes this legible: an effect (here, the render function) is subscribed to whatever it read; onRenderTriggered is Vue telling you which subscription fired.

One power move: when a component re renders "for no reason," add onRenderTriggered and look at the target. If the target is a large object you're passing down whole, you've found an over deep reactivity problem, the fix is shallowRef (L04) or narrowing what the template actually reads, not memoization.

Blind spot: these only cover the render effect of one component. They say nothing about non render effects (watch, watchEffect) and nothing about children. For a watcher that misbehaves, you need the watcher's own debug options.

onTrack / onTrigger on watch and computed, the per effect wiretap.

What it is: both and accept debug options (dev mode) that fire a callback whenever that specific watcher/computed tracks a new dependency (onTrack) or gets triggered by one (onTrigger).

How a staff engineer actually uses it: to answer the two symmetric bugs of L02, "my watcher fired when it shouldn't have" and "my watcher never fired at all." onTrigger catches the first: it shows the exact key that woke the watcher, which is usually a watch reacting to a nested change you forgot it was subscribed to. onTrack catches the second: if your watcher never fires, log onTrack and see whether the dependency you think you're watching ever appears. If it doesn't, you're watching the wrong thing, commonly a destructured reactive value that copied the primitive out and severed the tracking (the L02/L04 destructuring trap), which toRefs fixes.

One power move: for the "initialize from source logic never ran on load" footgun, don't reach for the debugger, you already know the answer is a missing. Save onTrack/onTrigger for the genuinely mysterious case where the dependency graph isn't shaped the way you assume.

Blind spot: dev only, and per effect, you must already suspect which watcher is the culprit to instrument it. It won't find an unknown watcher for you.

app.config.performance + the browser Performance panel.

What it is: setting makes Vue emit User Timing marks around component init, render, and patch, which then show up on the flame timeline of the browser's built in Performance panel alongside everything else on the page.

How a staff engineer actually uses it: you record a Performance profile of the actual slow interaction, then read the Vue marks in context, not in isolation. The insight you're hunting is whether time is going to your renders/patches or to something underneath (a huge synchronous computed, layout thrash, a third party script). Because the marks sit on the same timeline as layout/paint, you can see the thing the guide warns about in L04 directly: deep proxying a 2,000 key object shows up as a real cost spike on replace, and you can watch it. This is also how you catch a watcher cascade (L08): the chain appears as multiple back to back synchronous render passes inside one frame where there should have been one batched pass.

One power move: profile the first interaction after load separately from a warm one. Cold cost that vanishes when warm is proxy construction overhead (Vue wrapping your state), a signal to go shallower. Cost that's constant every time is genuine render work, a signal to narrow reactivity or virtualize.

Blind spot: it measures time, not correctness, and it can't tell you why a render is expensive, only that it is. It also adds its own small overhead, so treat absolute numbers as relative signals, not budgets.

app.config.errorHandler / warnHandler and onErrorCaptured.

What they are: app.config.errorHandler is a single global function that receives every uncaught error thrown inside a component (render, watcher, lifecycle) with a component trace saying where it happened. warnHandler does the same for Vue's dev warnings. onErrorCaptured is a lifecycle hook that lets an ancestor component intercept errors bubbling up from its descendants, a real error boundary.

How a staff engineer actually uses it: these are setup before the incident tools (see "Setup that pays rent"). The global errorHandler is where you wire your error reporter so that a production component crash arrives with Vue's component trace attached, not as a bare stack that stops at the framework internals. onErrorCaptured is how you make an island or a risky widget fail in place, return false from it to stop the error propagating and render a fallback, so one broken third party embed doesn't blank the entire app (directly relevant to the isolation goal of L10).

One power move: wrap each island (L10) in its own onErrorCaptured boundary. The whole promise of island architecture is that one runtime's failure can't corrupt another, an error boundary per island is what makes that promise true at runtime rather than just at the DOM level.

Blind spot: errorHandler catches thrown errors. It does nothing for the far more common Vue bug, the value that's silently wrong but never throws. Stale computeds, missed triggers, and hydration mismatches don't raise exceptions.

Pinia: DevTools integration + $subscribe / $onAction.

What it is: Pinia integrates into Vue DevTools as a dedicated store view (see state, time travel through mutations), and every store exposes $subscribe (fires on any state change with a mutation descriptor) and $onAction (fires around every action call, before and after, with access to the args and the eventual result/error).

How a staff engineer actually uses it: for the hardest class of shared state bug, "the source of truth changed and I don't know who changed it." Because Pinia is the single source of truth (L06), a stale or wrong screen almost always traces to an unexpected store write. $subscribe logs every mutation with its origin; $onAction tells you which action ran, with what arguments, and whether it threw. This turns "the session says logged out but I never logged out" into a concrete log of the exact action that flipped isLoggedIn.

One power move: when a navigation guard (L06) does the wrong thing, remember the guard runs outside component setup and must be handed the Pinia instance explicitly. If a guard reads a suspiciously empty store, the bug is almost always the missing explicit pinia instance, not the store's contents, check that before you instrument anything.

Blind spot: the store view shows Pinia state, but reactivity bugs between the store and a component (a consumer that destructured the store and lost reactivity) look fine in the store view, the state is correct; the subscription is broken. That's an onTrack problem, not a Pinia problem.

The hydration warning + Nuxt DevTools.

What it is: on SSR mismatch, Vue emits, and in dev it names the offending node and shows the server value vs. the client value. Nuxt DevTools additionally exposes what SSR fetched and serialized into the payload, and which islands hydrated.

How a staff engineer actually uses it: the mismatch warning is not noise to suppress, it is a precise coordinate. Per L07, it points at one of two culprits nearly every time: a time dependent value (, ) that differs between server and client by milliseconds, or an environment branch (process.client, ) that renders extra nodes the server never emitted. The warning tells you which node; the two cause taxonomy tells you which fix. Nuxt DevTools answers the upstream question, "did useFetch actually serialize this into the payload, or is the client re fetching and getting something different?"

One power move: read the node count in the warning first. A content mismatch (same node, different text) is usually a time/random value becomes make it deterministic or defer it. A structural mismatch (different number of nodes) is an environment branch becomes wrap it in so the server renders nothing there and the node by node comparison stays clean.

Blind spot: the warning is dev only and fires after the damage, it tells you a subtree was rebuilt, not that you're about to pay that cost on every production page load. Production hydration cost is silent; you only see it as a slow time to interactive.

The 55 line hand rolled engine, a tool for thinking.

What it is: the makeRef / makeReactive / track / trigger / makeEffect mini engine from L08. It's not something you ship, it's an instrument for reasoning.

How a staff engineer actually uses it: when an abstraction is behaving in a way that contradicts your mental model, you don't argue with the docs, you ask "what would the 55 line version do here?" Almost every baffling Vue behavior becomes obvious at that altitude: a shallowRef's inner mutation doesn't fire because that inner object was never wrapped in a proxy; a destructured reactive value goes dead because destructuring copied the primitive out before any proxy could intercept it; ten writes produce one render because the scheduler batches into a microtask. Keeping the mechanism in your head is the difference between memorizing rules and deriving them.

Blind spot: it's a model, not the real engine, it omits computed caching, scheduling nuance, and the compiler. Don't mistake "the toy doesn't do X" for "Vue doesn't do X."

Choosing under pressure.
"The UI shows the wrong value." Vue DevTools first, read the actual state and the actual computed. If the source ref is right but the derived value is wrong, it's a broken/missing dependency edge becomes confirm with onTrack. Don't touch code until you've seen the live values.
"It re renders way too much / feels janky." DevTools re render highlight to find which component, then onRenderTriggered on that component to find which key. Only after you know the key do you decide between shallowRef, narrowing the template read, or virtualization. Reaching for memoization before you know the trigger is guessing.
"The SSR page flickers or rebuilds." Go straight to the console hydration warning, it names the node. Classify by node count (content vs. structural) becomes apply the L07 fix (deterministic value vs. ). Nuxt DevTools only if you suspect the payload itself.
"Shared state is wrong and I don't know who wrote it." Pinia $subscribe / $onAction to catch the write at its source. If the store is correct but a component disagrees, it's a lost reactivity subscription bug (destructured store) becomes onTrack on the consumer.

Setup that pays rent.

The incident is not the time to add logging. Instrument the seams before you need them:
Wire app.config.errorHandler to your error reporter on day one, so every production component crash arrives with a component trace instead of a framework internal stack. Retrofitting this mid incident means you're debugging blind through the exact window you most need visibility.
Put an onErrorCaptured boundary around every island and every third party embed (L10). Isolation is the whole point of islands; an error boundary per island is what makes "one island can't take down the others" true at runtime, not just in the DOM.
Add $onAction logging to critical stores (session/auth) behind a debug flag. When a "how did I get logged out?" bug lands, you want the action log already recording, not to reproduce it after the fact.
Keep app.config.performance behind a dev/staging toggle so profiling a regression is one flag away, not a code change under pressure.
Treat the hydration warning as a CI gate, not a runtime nuisance. A mismatch that appears in dev will cost you a subtree rebuild in prod on every load. Catch it when someone introduces in a template, not when time to interactive quietly degrades in production.
Standardize onRenderTriggered as a paste in snippet the whole team knows. The "why did this re render" question recurs constantly; make answering it a ten second reflex rather than a research project.

The pattern across all of these: Vue's failures are quiet, so your observability has to be loud and pre installed. You cannot add tracking visibility to a stale computed after it's already shipped a wrong number to a user, you install the microscope first, and then the invisible machinery has nowhere to hide.

See also.
Debugging at Staff Level, the playbook that puts these instruments to work
The Vue guide (high level lesson), the 10 level arc these tools serve
L02, watch vs watchEffect vs lifecycle L04, reactivity depth & performance L07, Nuxt hydration L08, reactivity internals
React Frontend architecture tradeoffs Browser rendering pipeline Web performance


Part 17. Dictionary.

Vue, Dictionary.

Every term this guide's ten lessons actually use, defined the way they use it. Alphabetical, grouped by first letter.

Companion route up./concepts.md self assessment./rubric.md

A.

activeEffect
Vue's internal, currently running effect pointer. Before running an effect (a render function, a computed getter, a watchEffect callback), Vue sets this global pointer to that effect; every reactive get that fires while it's set records the effect as a dependency. After the function returns, the pointer is cleared. This is the whole mechanism behind "Vue automatically knows what a watchEffect depends on."

Globally registers a component on an app instance so every template in that app can use it (e.g. ) with no per file import. The core call inside a plugin's install method, see plugin install contract.

Tears down a Vue application instance created by createApp, stops all reactivity, removes the DOM, and runs onUnmounted on every component in the tree. The return value of the lab's hook is a cleanup function that calls this, so navigating away from a PoC tears the Vue app down cleanly.

C.

ClientOnly
A Nuxt built in component that renders nothing on the server and inserts its content on the client only after hydration completes, so that content never participates in the server/client node by node comparison. The standard fix for a hydration mismatch caused by a client only environment branch (e.g. code that checks process.client).

computed
A derived, cached reactive value: re runs its getter only when one of the reactive values it read has changed, and returns the cached result otherwise. The rule of thumb this guide repeats: derive with computed whenever a value can be calculated from other state, never store a second variable (like isValid) that you have to remember to keep in sync.

Composable
A plain function, called inside setup, that encapsulates reactive logic, state, computeds, watchers, lifecycle hooks, and returns whatever reactive state its caller needs (typically a bag of refs). Hooks like onMounted/onUnmounted called inside a composable register against the currently active component instance, which is the only "magic" involved: calling the composable inside setup ties its lifecycle to the host component. useMouse and useFetch are the guide's examples.

Composition API
Vue's function based API style, setup, ref, computed, provide, inject, and the rest, used throughout this guide instead of the Options API. Its defining advantage is extractability: logic expressed as plain function calls (composables) can be pulled out and reused, which options like data/mounted (Options API instance hooks) cannot.

createApp
Creates a fully isolated Vue application instance, its own component tree, reactivity scope, plugin registry, and provide/inject context, and returns an object with. Calling createApp more than once on a page produces genuinely separate Vue worlds that cannot inject from each other or share a store unless explicitly bridged; this isolation is what makes island architecture possible.

Custom directive
An object with DOM lifecycle hooks (beforeMount, mounted, beforeUpdate, updated, beforeUnmount, unmounted) that receive the raw DOM element, for imperative work that has no clean reactive binding expression, autofocus, attaching a third party library to a, measuring an element's size. Registered globally with or locally via a component's directives option; invoked in templates as.

D.

Deep option
The option on watch, which recursively tracks nested properties of an object source so the callback fires on any change inside it, not just a top level reassignment. Expensive on large objects, this guide's advice is to prefer targeting a specific getter over reaching for deep.

defineAsyncComponent
Wraps a lazy import so Vue renders a loading slot until the module resolves, without needing a full Suspense boundary. Used for route level code splitting, e.g. deferring an admin panel's module load until a user with the right role first navigates to it.

defineComponent
Vue's typed component factory, used for any component that needs explicit props, emits, or full TypeScript inference. Not required when using render functions for a small PoC, but standard for library quality components, see prop validator and emits.

defineStore
Pinia's function for declaring a store. Once the returned useXStore composable is called, every caller, components, composables, navigation guards, shares the same reactive instance; reads are tracked and writes trigger updates across every consumer at once.

E.

Effect
Any function Vue manages by pointing activeEffect at it while it runs: a component's render function, a computed getter, a watchEffect callback, or a watch source/callback pair. Every reactive read inside an effect while it's active gets recorded as a dependency of that effect.

effectScope
Groups multiple effects and watchers so they can all be stopped together with one call, instead of tracking and calling each stop individually. Useful inside composables that set up several watchers at once.

emits
A component option declaring the events a component can emit. Paired with props on defineComponent, it documents the component's full public surface area and lets Vue optimize event handling, the library authoring counterpart to prop validator.

F.

Flush option
The option on watch, controlling when a triggered watcher actually runs relative to the render: (default, before the component re renders), (after the DOM patch, the default for watchEffect), and (inline, immediately inside the triggering write). is the mechanism behind a watcher cascade and should be reserved for cases that genuinely need the new value before the next paint.

G.

globalProperties
app.config.globalProperties, an object whose keys become available on every component instance for Options API access (e.g. this.$ui). The Options API facing half of a plugin's config distribution; app.provide is the Composition API facing half.

H.

h
Vue's hyperscript function for building a virtual DOM node imperatively, the underlying call that a compiles to. Used directly (a render function) when a PoC needs to be one self contained file with no SFC build step; semantics are identical to writing a template.

Hydration
The process by which Vue's runtime, given server rendered HTML already in the browser, walks that existing DOM node by node instead of creating new nodes, and attaches event listeners and reactive bindings to each matching node. No DOM is created, it's adopted. Powered by calling hydrate instead of mount.

Hydration mismatch
What happens when a node in the server rendered HTML doesn't match what Vue would render on the client during hydration, commonly caused by time dependent values  that differ between the server render and the slightly later client render, or by environment branches (process.client checks) that emit extra nodes the server never produced. Vue emits a, then patches or fully re renders the affected subtree, silently refunding the performance SSR was supposed to buy.

I.

Immediate option
The option on watch, which overrides its default laziness and fires the callback once on setup with, making watch behave like watchEffect at initialization. Forgetting to pass it, and then being surprised watch didn't run on mount, is called out as the most common watch footgun.

inject
Reads a value made available higher in the component tree by a matching provide call. If the provided value is a ref, every injecting descendant sees the same ref, changes propagate through normal reactivity, with no event bus or prop drilling involved.

InjectionKey
A typed key  used with provide/inject instead of a bare string, so TypeScript can infer and check the injected value's type at every call site.

Island architecture
A page composition pattern where the DOM is carved into named slots (a "shell"), and each slot ("island") mounts its own independent runtime, Vue, another framework, or none, exposing only a contract. Islands don't reach into each other's DOM; the shell just holds every cleanup handle and calls them on teardown. Lets one slot's framework be swapped without touching its neighbors.

K.

KeepAlive
A built in wrapper component ( / ) that, instead of destroying a component instance when it leaves the VDOM tree, detaches it from the live DOM and holds it in an internal cache. When the component reappears, Vue re attaches the cached instance with its state intact rather than creating a fresh one. Supports a max prop (LRU cache size) and include/exclude filters.

M.

Mount cleanup handle
The function an island's mount call returns, for Vue, paired with app.unmount; for a vanilla JS island, a hand written function that removes listeners and empties the container. Every island reduces to exactly this contract. A shell collects these handles and calls them in order on teardown.

N.

Named slot
A slot identified by name, in the child, filled by in the parent, used for structural regions of a component (a caption, a footer) as opposed to per row content. Contrast with scoped slot.

Navigation guard
A function registered via router.beforeEach that runs before every route transition, receives the target route, and returns true (allow), a path string (redirect), or false (cancel). Because a guard runs outside component context, it calls with the Pinia instance passed explicitly rather than relying on injection.

O.

onActivated / onDeactivated
Lifecycle hooks available only inside components wrapped by KeepAlive. onActivated fires when a cached instance is re attached to the live DOM (the cache hit counterpart to onMounted); onDeactivated fires when the instance is moved into the cache instead of being destroyed (the cache counterpart to onUnmounted).

onMounted / onUpdated / onUnmounted
The three core lifecycle hooks, tied to fixed moments rather than to data changes: onMounted fires once after the component's first real DOM commit; onUpdated fires after every subsequent DOM patch; onUnmounted fires just before teardown. All three run through the same scheduler as watch/watchEffect, and onUnmounted is the conventional place to cancel watchers, remove listeners, and release other resources.

Options API
Vue's older, object based component API, state in a data function, methods in methods, lifecycle as named options like mounted. Contrasted in this guide with the Composition API: Options API instance hooks cannot be extracted into standalone reusable functions the way Composition API calls can, which is the reason composables require the Composition API.

P.

Pinia
Vue's official state management library. A store defined with defineStore becomes, once installed via, a single shared reactive instance reachable from any component, composable, or navigation guard by calling its function, the same track/trigger system as any other reactive state, just instantiated once and read from many places.

Plugin install contract
Vue's entire plugin API: an object (or function) with an method. Calling calls. Inside install, a plugin typically calls app.component (global registration), sets app.config.globalProperties (Options API access), and calls app.provide (Composition API access), the three standard ways a plugin distributes itself through an app.

Prop validator
A validator function attached to a component prop definition that gives a runtime warning in development builds (e.g. "invalid variant: purple") if a caller passes a disallowed value, with zero cost in production and no TypeScript required. The standard way a component library documents and enforces its own API surface for callers outside the codebase.

Provide
makes a value available to any descendant component that calls with the same key, without threading it through props at every intermediate level. Typically called once near the root with a typed InjectionKey.

Proxy
The ES Proxy object Vue wraps around reactive state to intercept property reads (get) and writes (set). A get on a proxied property calls track; a set calls trigger. This proxy based interception is the entire mechanism reactivity is built on, it's also why a primitive like can't be made reactive directly and has to be boxed inside a ref's.

R.

Reactive
wraps a plain object in a deep reactive proxy, nested properties are recursively proxied, and you access them directly with no. It cannot wrap primitives, and destructuring a reactive object breaks tracking (the destructured value is a plain copy) unless you convert it with toRefs first.

Reactive scheduler
The microtask queue Vue uses to batch triggered effects, a Promise.then callback that flushes once per tick after all synchronous mutations in that tick have run. This is why ten synchronous writes to the same ref in one function produce a single re render instead of ten. watch, watchEffect, and lifecycle hooks (onUpdated) are all scheduled through it.

Ref
wraps a single value, primitive or object, in a reactive box accessed via. The indirection exists because a JavaScript primitive can't itself carry a Proxy; wrapping it in an object gives the proxy's get/set traps something to intercept. If the wrapped value is an object, Vue recursively converts its nested properties into reactive proxies too (via reactive under the hood).

Render function
A component body expressed as calls to instead of a compiled. Semantically identical to a template, the compiler turns templates into render functions anyway, used in this guide's PoCs to keep a demo to one self contained file with no SFC build step.

Route meta
An arbitrary meta object attached to a route definition (e.g. ), read by a navigation guard to decide whether to allow, redirect, or cancel a transition. Keeps permission logic declarative on the route rather than duplicated inside every view.

S.

Scoped slot
A slot the child invokes with data, so the parent's slot content can render differently per invocation while the child still owns the surrounding structure (the boilerplate, row iteration). The parent decides what each cell looks like; the child decides where and how often to call the slot.

Selective hydration
Server rendering a page's shell as static, zero JS HTML and hydrating only the interactive islands within it, rather than hydrating the whole page as one tree. Reduces time to interactive and shipped JS by scoping hydration to exactly the slots that need it.

setup
The Composition API entry point function where ref, computed, watch, lifecycle hooks, and composables are called; whatever it returns becomes available to the component's template (or render function). Hooks called inside a composable work correctly only because the composable itself is invoked from inside setup, that's what ties the composable's lifecycle to the host component's instance.

Shallow option
See shallowReactive, shallowRef, this guide doesn't use a flag; shallow tracking is chosen by using the shallow wrapper functions directly.

shallowReactive
Like reactive, but only the top level keys of the object are proxied; nested objects inside it stay plain, unproxied values with no tracking.

shallowRef
A ref variant where only itself is watched, the contents of the wrapped object are never proxied, so mutating a property inside it (e.g. ) is invisible to Vue. You must reassign entirely to signal a change. Chosen for large datasets or external payloads you replace wholesale rather than mutate in place, since it skips the cost of deep proxying.

Slot
A render function callback the parent passes to the child so the child can invoke it to get parent supplied content at a specific point in its own output. See named slot and scoped slot for the two flavors used in this guide.

SSR
Server side rendering, running a Vue component on the server (in this guide's case, Nuxt) to produce HTML before any client JavaScript runs, so the page is visible immediately. Paired with hydration, which is how the client side Vue runtime later attaches reactivity to that pre rendered HTML.

T.

Teleport
A built in component ( / ) that, after mounting, physically moves its children's DOM output to a different element in the document, most commonly used for modals, so the dialog's DOM sits outside any ancestor whose or stacking context would clip it. Props, events, and reactivity still flow normally through the component tree; only DOM placement changes.

toRefs
Converts each property of a reactive object into its own standalone Ref, so the object can be destructured without losing reactivity. Without it, gives a plain, disconnected number. Used at the boundary between a composable and the component consuming it.

Track
The half of Vue's reactivity mechanism that runs on a proxy get: it adds the currently running effect (activeEffect) to the set of dependents recorded for that specific target and key. Tracking is how Vue learns, at runtime and with no manual declaration, exactly what a computed or watchEffect reads.

Trigger
The half of Vue's reactivity mechanism that runs on a proxy set: it looks up every effect previously tracked against that target and key and re runs it (subject to the reactive scheduler's batching). A write you make is invisible to Vue until trigger fires, which is why mutating inside a shallowRef's value does nothing.

triggerRef
Manually forces the watchers on a shallowRef to re run after you've deliberately mutated something inside its value imperatively. The escape hatch for when you want shallow tracking's performance but still need to notify Vue of an inner change yourself.

U.

useFetch
Nuxt's isomorphic data fetching composable: it runs on the server during SSR, serializes the result into the page payload, and on the client reads from that payload instead of firing a second network request. Contrast with $fetch below.

$fetch
A thin wrapper around a real HTTP call (ofetch) that always performs an actual network request, on both server and client, meaning it never benefits from SSR's payload serialization the way useFetch does. Appropriate for mutations or data only needed after user interaction, not for a page's initial SSR data.

V.

Vite
The dev server and build tool powering this guide's shell; provides HMR (hot module replacement) so edits show up without a full reload. Vue Single File Components ( files) compile through the plugin, PoCs written as render functions with skip this compilation step entirely and work without it.

Vue DevTools
The browser extension used throughout this guide to inspect a live Vue app: the Components panel shows the component tree and current ref/reactive/computed values updating in real time; the Timeline tab shows exactly which effects (renders, watchers, computeds) fired and in what order; a Pinia tab time travels store state; a Router tab shows the matched route and its meta; a Provide/Inject panel shows the full injection chain for a selected component.

Vue Router
Vue's official router: maps URL paths to components via route definitions that can carry a meta object, exposes router.beforeEach for navigation guards, and provides useRouter/useRoute as Composition API hooks for imperative navigation and reading the current route inside setup.

W.

Watch, lazy by default (doesn't run until source changes), takes an explicit source (a ref, a getter, a reactive object, or an array of those), and calls its callback with. The right tool when you need to compare before and after or explicitly delay firing until after setup; see immediate option, deep option, flush option.

Watcher cascade
What happens when multiple watch calls use and each one's callback writes state that another synchronously flushed watcher is watching: watcher A's write triggers watcher B immediately, inside A's own call frame, which may trigger watcher C, and so on, several synchronous update passes within one JS call stack, instead of the single batched pass Vue's default async scheduler would produce. The fix is usually to remove or restructure so watchers don't chain write reactive state.

watchEffect, eager (runs immediately on setup) and auto tracking: its first run is how Vue discovers which reactive values fn reads, by intercepting proxy reads during that execution, so there's no source list to maintain by hand. Gives the callback no old value; returns a stop function for manual cancellation.

withDirectives
Applies a custom directive to a vnode inside a render function, the manual equivalent of what the template compiler does automatically whenever it sees in an SFC.
