---
title: "Angular — Debugging at Staff Level"
tags: [angular, signals, zoneless, change-detection, debugging, rxjs, forms, study-guide]
---

# Angular: Debugging at Staff Level

> Most Angular bugs are not "it threw and I have a stack trace." Most Angular bugs are "the screen didn't update," "it updated too many times," or "it updated with the wrong value" — and the stack trace, if there is one, points at the symptom's location, not its cause. Debugging this framework is the discipline of figuring out *who was supposed to notify whom*, and where that chain of notification broke.

Angular's whole job, underneath the templates and the decorators, is deciding when to re-run a piece of view logic. Every hard Angular bug is a variant of that decision going wrong: something changed and nothing re-rendered, or nothing changed and something re-rendered anyway, or two things changed in an order the code silently assumed could never happen. Signals, zoneless change detection, `OnPush`, RxJS interop, and dependency injection are four different mechanisms that all answer "when does this re-run," and a real bug usually lives at the seam between two of them. This playbook is how you find that seam.

---

## How this layer fails

The failures cluster into a small number of shapes. Learning to recognize the shape from the symptom is most of the diagnosis:

- **Silent staleness (the view didn't update).** State changed underneath the template, but the screen still shows the old value. In an `OnPush` world — which is the default now — this is the single most common Angular bug a working developer hits: some write happened outside the graph Angular is watching, so nothing told the component to re-render.
- **Re-render storm (it updated far too many times).** A `computed()` or a template expression re-runs on every tick instead of only when its real inputs change, usually because it reads something unstable — a new object literal, a `Date.now()`, an unmemoized array — so its identity looks different every time even though its meaning didn't change.
- **Effect feedback loop (it updates itself forever).** An `effect()` writes to a signal that the same effect also reads, directly or through a chain, and change detection or the effect scheduler keeps re-triggering it. Presents as a frozen tab, a runaway console log, or a "maximum call stack" style failure, but the actual bug is a data-flow cycle, not a stack overflow in the traditional sense.
- **Async/signal seam mismatch (RxJS and signals disagree about "now").** `toSignal` subscribed at the wrong time, or an observable completed/errored in a way the consuming signal never expected, and the signal graph and the observable pipeline end up telling two different stories about the current value.
- **DI resolution surprise (the wrong instance answered).** A service resolves to a different instance than the one you expected — a route-scoped provider shadowed the root one, or a lazy-loaded feature got its own copy of something meant to be a singleton — and state that "should" be shared silently isn't.
- **Interceptor/request-order bug (auth, retries, or headers apply to the wrong request).** A functional interceptor reads stale state, races a token refresh, or clones the request incorrectly, so some requests go out with the wrong headers or in the wrong order relative to a refresh.
- **Guard/navigation dead-end (the route didn't do what the guard said).** A functional guard returns something that isn't quite `true`, `false`, or a `UrlTree`, or resolves asynchronously in a way the router doesn't wait for correctly, and navigation either silently proceeds when it shouldn't or silently cancels with no visible error.
- **Forms desync (the model and the field disagree).** A Signal Forms field, a reactive form control, and the DOM element it's bound to fall out of sync — usually because something wrote to one of the three directly instead of going through the binding, or a validator's pending state was never resolved.
- **Hydration mismatch (SSR and the client rendered different things).** The server-rendered HTML and the first client render disagree — different text, different attribute, different DOM shape — and hydration either silently reconciles it wrong or throws a mismatch error the user never sees but the console does.

---

## The triage sequence

The first several minutes have an order. Each step localizes the fault or eliminates a whole class of causes before you spend real attention on it.

```mermaid
flowchart TD
    A["Symptom reported"] --> B{"What's the shape?"}
    B -->|"Didn't update"| C["Staleness family"]
    B -->|"Updated too much / looped"| D["Storm / feedback-loop family"]
    B -->|"Wrong instance / wrong value"| E["DI or async-seam family"]
    B -->|"Nav or request misbehaved"| F["Guard / interceptor family"]

    C --> G{"Is the write inside<br/>the reactive graph?"}
    G -->|"No — plain field, mutation,<br/>or outside-Angular callback"| H["Found it: the write<br/>never notified anyone"]
    G -->|"Yes, it's a signal write"| I{"Is the reading<br/>component OnPush and<br/>actually consuming the signal<br/>in its template?"}
    I -->|"Reads a snapshot, not<br/>the signal itself"| H
    I -->|"Looks correct"| J["Check zone/scheduler boundary<br/>next (see localizing)"]

    D --> K{"Does the computed/effect<br/>read something with unstable identity?"}
    K -->|"Yes — new object/array/date<br/>each run"| L["Found it: false dependency<br/>from unstable identity"]
    K -->|"No"| M{"Does an effect write back<br/>to something it also reads?"}
    M -->|"Yes"| N["Found it: feedback loop"]

    style H fill:#4a7,stroke:#333
    style L fill:#4a7,stroke:#333
    style N fill:#4a7,stroke:#333
```

1. **Classify the symptom's shape before touching anything.** Stale view, storm/loop, wrong-instance, or nav/request-misbehavior are close to disjoint causes. Thirty seconds spent naming the shape saves an hour spent instrumenting the wrong subsystem.

2. **Reproduce with the smallest possible trigger.** Isolate the one state change, one navigation, or one request that flips the behavior. Angular bugs are frequently timing-dependent — this step alone often tells you whether you're looking at an ordering problem before you've read a line of code.

3. **Check what changed recently.** A migration to zoneless, a new `OnPush` default, a refactor from a decorator-era field to a signal, a new interceptor, a new route guard. Reactivity bugs are disproportionately introduced by changes to *how something is written to*, not by changes to *what value is written*. Overlay the symptom's first appearance against recent diffs before reading any runtime state.

4. **Read the instrument the symptom class points to.** For staleness: is the offending state a signal, and is it actually read inside a template or a `computed`/`effect`, or only read imperatively somewhere that never triggers anything? For a storm: what does the computation actually depend on, versus what changes every run? For DI surprises: where in the injector tree was the provider actually registered? For guard/interceptor bugs: what did the guard or interceptor actually return, not what you assume it returned. You aim at the one gauge the symptom class implicates, not all of them.

The logic of the order is the same one that works everywhere: classify cheaply, shrink the reproduction, find the perturbation, *then* spend expensive attention on the specific instrument the symptom class names.

---

## Localizing the fault: bisecting the reactive graph

The reactive graph is a chain: a write happens somewhere → it may or may not touch a signal or observable → that signal or observable may or may not be read by something Angular is watching → Angular's scheduler may or may not decide to re-render. Localizing a fault means cutting that chain, not reading it end to end.

- **Read-vs-write bisection.** For a staleness bug, first confirm the *write* actually happened — log or inspect the underlying signal's value directly, outside the template. If the value is correct, the bug is downstream (nothing is consuming it correctly). If the value is *wrong*, the bug is upstream of where you thought you were looking, in whatever produced the write.

- **Graph-membership bisection.** For anything that isn't updating, ask: is this piece of state actually a signal (or wrapped by `toSignal`), or is it a plain field, a mutated array, or a value grabbed once from a signal and stored as a snapshot? A huge share of "why didn't this update" bugs are simply state that was never inside the graph Angular watches in the first place — mutating an array in place instead of writing a new one, or destructuring a signal's `.value` into a local variable at the wrong time.

- **Dependency-identity bisection.** For a storm, walk the computation's actual reads one at a time and ask "does this read return the same reference/value when nothing meaningfully changed?" The moment you find a read whose identity changes every time — a fresh object literal, a `new Date()`, a freshly-mapped array — you've found the false dependency, because a graph node re-runs whenever anything it reads reports a new value, whether or not that value is meaningfully different.

- **Injector-path bisection.** For a wrong-instance bug, don't guess — trace the actual path the injector walked: which providers exist at the component level, the route level, and the root level, and which one the failing resolution actually hit. Angular's DI is hierarchical on purpose; a "singleton" that isn't behaving like one is almost always shadowed by a more specific provider somewhere between the component and the root.

- **Request-timeline bisection.** For an interceptor/auth-race bug, lay out the actual wall-clock order of the requests and any token refresh in between, rather than reasoning about the code in isolation. Interceptor bugs are ordering bugs; the fix is invisible until you can see the actual interleaving of "request went out" versus "refresh completed."

- **Server/client bisection for hydration.** Diff the server-rendered markup against the first client render directly, node by node if you have to. Where they diverge is where the mismatch lives — often something that reads wall-clock time, random values, or environment-specific state during render, producing different output on the server than on the client.

The meta-principle is the same as elsewhere: the reactive graph is ordered and inspectable at each hop — write, graph membership, dependency read, injector resolution, request timeline — so you never have to hold the whole chain in your head. You cut it once and the faulty hop reveals itself.

---

## The genuinely hard bugs

These are the ones that eat a day, not five minutes. Each has a signature and a way to corner it.

- **The mutation-that-isn't-a-write.** Code pushes into an array or sets a property on an object that a signal happens to hold, instead of writing a new value to the signal. The mutation is real — the underlying data changed — but nothing observing the signal was ever told, because as far as the graph is concerned no write occurred. The signature is that the value is provably correct when you inspect it directly, but the view never updates and no error appears anywhere. You corner it by grep-style auditing every place that touches the mutated structure for whether it eventually calls back into a proper write, rather than assuming "the data changed" is the same claim as "the graph was notified." The fix is always the same shape: stop mutating, start replacing.

- **The effect that syncs state instead of deriving it.** Someone reaches for `effect()` to keep two signals in agreement — writing to B whenever A changes — instead of making B a `computed()` of A. This works until a second effect (added later, by someone else) writes back to A from B, and now there's a cycle nobody designed on purpose. The signature is behavior that was stable for months and then starts oscillating or double-firing the moment an unrelated feature touches either signal. You corner it by drawing the actual write graph of every effect that touches the signals in question — not the code, the *graph* — and finding the cycle visually; it's usually invisible in the code because the two effects live in different files. The durable fix is to replace the syncing effect with a `computed`, which cannot form a cycle because it has no independent write of its own.

- **The subscription that outlives its assumptions.** A `toSignal` or a manual subscription was set up assuming a particular lifecycle — this component's, this request's — but the underlying observable actually lives longer, or completes at a different time than assumed, so a downstream signal keeps updating (or stops updating) after the code around it assumed it was done. The signature is a bug that only appears after navigating away and back, or only on the second time a component mounts, never the first. You corner it by tracing exactly which injection context each subscription was created in and asking, explicitly, "what tears this down, and when" — not assuming symmetry between "when this was created" and "when this is cleaned up."

- **The DI resolution that depends on where you're standing.** The same injectable token resolves to different instances depending on which component asked, because a route boundary or a lazy-loaded feature introduced its own provider without anyone intending a second instance to exist. The signature is state that "leaks" between some parts of the app but not others, in a pattern that looks random until you draw the injector tree. You corner it by explicitly walking the tree from the failing component up to root and listing every provider registration along that specific path — the bug is almost always one extra registration that shouldn't be there, hiding at a boundary nobody thought to check.

- **The interceptor race during token refresh.** Multiple requests go out concurrently while a token is expired; each one triggers its own refresh attempt because the interceptor wasn't built to coalesce them, and the requests complete with a mix of old and new tokens depending on exact timing. The signature is intermittent 401s that vanish under a debugger (because stepping through serializes what was actually concurrent) and that no single-request test ever reproduces. You corner it by forcing concurrency deliberately — firing several requests at once against an already-expired token in a test — rather than trying to catch it live in the app, because the bug is fundamentally about interleaving that a debugger destroys just by being attached.

---

## False trails

Some symptoms in this domain reliably send a confident developer toward the wrong cause. Knowing them in advance saves the wasted hour.

- **"It's a change-detection bug, I need `markForCheck`/manual detection."** Reaching for a manual detection trigger almost always means a write happened outside the graph, not that Angular's scheduling is broken. Forcing a re-render papers over the symptom while leaving the actual non-signal write in place — the next similar write will silently fail the same way. Find the untracked write before you reach for a manual trigger.

- **"The console has no errors, so the component logic is fine."** Reactivity bugs are frequently silent by nature: a stale view, an unfired effect, or a shadowed provider produces no exception at all, because nothing crashed — something simply never ran. Absence of errors tells you nothing about whether notification happened.

- **"It works in isolation, so the component is correct."** A component tested by itself, injected with a fresh instance of everything, can hide a DI-scoping bug or a subscription-lifecycle bug that only appears in the real injector tree with real navigation and real teardown timing. "Passes in isolation" rules out logic bugs in the component, not the seams it lives inside.

- **"It's slower now, so it must be a performance regression, not a bug."** A re-render storm and a genuine performance regression look identical from the outside — the UI is sluggish — but one is a scheduling correctness bug (something re-runs when it shouldn't) and the other is legitimately more work being done. Check *how many times* something re-runs before assuming the work-per-run is the problem; the two get fixed completely differently.

- **"I added `effect()` and now it updates, so that's the fix."** An effect that reacts to a signal will very often make a stale-view symptom disappear, because now *something* is listening. That doesn't mean it was the right fix — if the correct relationship was a pure derivation, wrapping it in an effect instead of a `computed` trades a visible bug for an invisible feedback-loop risk later. "It updates now" is not the same claim as "the data flow is correct."

- **"It only breaks after switching routes, so it's a router bug."** Route-boundary symptoms are very often DI-scoping or subscription-lifecycle bugs that merely *reveal themselves* at navigation, because navigation is when providers get created and torn down. The router triggered the symptom's visibility; it rarely caused it.

---

## When to stop debugging

Root-causing is a luxury a broken production app can revoke. The judgment call is knowing when to stop understanding and start stabilizing, without destroying the evidence the postmortem will need.

**Revert first when a recent change is implicated and users are affected now.** If step 3 of triage pins the symptom's onset to a specific deploy — a migration to zoneless, a new interceptor, a signal-forms rename — and the app is actively broken for users, revert that change and investigate the diff at leisure afterward. Nobody owes production a live root-cause while people are staring at a frozen screen.

**Stop chasing an intermittent timing bug live and reproduce it deterministically instead.** Effect feedback loops, subscription races, and interceptor races are frequently heisenbugs: attaching a debugger changes the timing enough to make them vanish. The moment you notice a bug disappearing under observation, stop trying to catch it live — switch to constructing a minimal, deterministic reproduction (forced concurrency, an explicit signal write sequence) where you control the interleaving instead of hoping to witness it.

**Capture the actual graph state before you "fix" it away.** Before you reach for a manual re-render trigger or wrap something in an extra effect to make the symptom stop, capture what you found: which write wasn't reaching the graph, which read had unstable identity, which provider was shadowing which. A patch that makes the symptom disappear without that record tends to reappear in a different component six months later, debugged from scratch by someone with none of your findings.

**Escalate scope-widening bugs immediately.** A DI-scoping bug that leaks state between users or tenants, or a hydration mismatch that renders one user's server-side data into another user's client shell, is not merely an inconvenience — it's a data-exposure shape wearing a rendering-bug costume. Treat it with the same urgency as a security incident the moment you recognize the shape, not after you've fully explained the mechanism.

The through-line: stabilize to end user impact, capture what you actually found so the fix is a real fix and not a mask, and reserve full root-causing for the moment nobody is actively paying for your curiosity.

---

## See also

- [Concepts — the ten rungs whose failures these are](./concepts.md)
- [Rubric — rate yourself 1-10](./rubric.md)
- [L03: Signals, the reactivity shift](./lessons/L03-signals-reactivity-shift.md)
- [L04: Dependency injection and the injector tree](./lessons/L04-di-and-the-injector-tree.md)
- [L05: RxJS as the ambient idiom, and signal interop](./lessons/L05-rxjs-idiom-and-signal-interop.md)
- [L06: HttpClient, functional interceptors, and the JWT story](./lessons/L06-http-interceptors-and-jwt.md)
- [L07: Routing, guards, and lazy boundaries](./lessons/L07-routing-guards-lazy-boundaries.md)
- [L08: Forms — three systems, one decision](./lessons/L08-forms-three-systems.md)
- [L09: Change detection, zoneless, and rendering performance](./lessons/L09-change-detection-zoneless-performance.md)
