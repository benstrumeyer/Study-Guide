# RxJS as the Ambient Idiom, and Signal Interop

> **You don't choose RxJS. Angular chose it for you, decades ago, and now hands you a bridge back out.**

**Tier:** Intermediate  ·  **Lesson handle:** Build a type-ahead search twice — once as a hand-written RxJS pipeline with `switchMap`, once with `rxResource`/`httpResource` in the signal graph. Then write the two-sentence rule your team would use to pick between them.

---

## Intuition

Imagine your apartment building has two utilities. Water arrives through pipes: it flows continuously, you can turn a tap on and off, and if you leave the tap running while you're not home, water goes down the drain whether you wanted it to or not. Electricity arrives through a meter that just reports a number: how much you've used, right now, as a single readable value. You don't "subscribe" to electricity — you read the meter, and if the number needs updating because a device switched on, that's the meter's problem, not yours.

Observables are the water pipes. Signals are the meter.

Angular's own plumbing — `HttpClient`, the router's navigation events, a form control's `valueChanges` — was built when water pipes were the only utility available, and it still speaks that language today. You cannot avoid touching a pipe in real Angular code: call `http.get(...)` and what comes back is an observable, not a promise, not a signal. Subscribe to router events and you get a stream. Watch a form control for changes and you get a stream. This is not legacy cruft waiting to be swept away — it is the ambient idiom, the water system the building was plumbed with.

But somewhere around v16, Angular also installed a meter. Signals became the way the framework tracks *state* — the values a template reads, the things that trigger a re-render. And the honest, current position, as of 2026, is a division of labor rather than a replacement: **RxJS is for event streams that have time semantics — cancellation, retry, debounce, backpressure, ordering — and signals are for state.** A stream of keystrokes racing an API is a pipe problem. Whether the search-results panel is currently showing is a meter problem.

This lesson is about getting fluent enough in the pipe language to read and write real Angular code, learning the small set of operators that actually carry meaning, and then learning the valve that lets water become a meter reading — and the tap that turns a meter reading back into a stream, for the rare case you need to leave the building through the pipes again.

---

## What's actually happening

### Why you can't opt out

Three surfaces in Angular hand you an observable whether you asked for one or not:

- **`HttpClient`** — every method (`get`, `post`, `put`, `delete`, …) returns `Observable<T>`, not a promise. This matters immediately: nothing happens until something subscribes. A call to `http.get('/api/orders')` that nobody subscribes to never fires the request at all. This trips up people coming from `fetch`, where the request fires the moment you call the function.
- **Router events** — the router exposes a stream of navigation lifecycle events (start, end, cancel, error, and more granular resolution/activation events) as an observable. If you want to react to "navigation just finished," you are filtering an event stream, not registering a single callback.
- **Reactive form `valueChanges`** — a `FormControl` or `FormGroup` exposes its value changes as an observable stream, not a signal, even in a codebase that has otherwise gone all-in on signals for everything else. (Rung 8 covers how Signal Forms change this story for new forms; reactive forms still speak observables.)

Because these three surfaces are unavoidable in any nontrivial app, "I don't use RxJS" is not a real option in Angular the way it might be in a hookless React codebase that only ever awaits promises. You will read `.pipe(...)` chains in code you didn't write, and you need to know what they do.

### Cold vs hot: the single most load-bearing distinction

An observable is not "a value that changes over time" in the way a signal is. It is a *recipe* for producing values, and the recipe only runs when someone subscribes.

A **cold** observable runs its producing logic independently for every subscriber. `http.get(...)` is cold: if two different pieces of code each subscribe to the same `Observable` returned by `http.get(...)`, Angular's `HttpClient` fires the network request twice — once per subscription. This is the single most common RxJS-related bug in Angular apps: subscribing to the same HTTP call in two places (say, once in a template's `async` pipe and once in a `ngOnInit` for logging) and being confused why the network tab shows two requests.

A **hot** observable is already running, broadcasting to whoever happens to be listening, indifferent to whether anyone is. Router events are effectively hot — navigations happen whether or not you're subscribed, and a late subscriber misses whatever already happened. UI events (clicks, keystrokes wrapped in an observable) behave the same way.

The operator that turns a cold, expensive-to-repeat observable into something subscribers can share is `shareReplay`. It multicasts the source to all subscribers and replays a buffered number of the most recent values to any subscriber that joins late. The classic use: an app-config fetch that many components need but that should only ever hit the network once, cached and replayed to every late subscriber. Reach for it when you notice a network call firing more times than you have distinct triggers for it — that symptom is cold-observable re-subscription, and `shareReplay` (applied once, at the source) is the fix.

### The four flattening operators, by what happens to the in-flight request

Angular code is full of a specific shape: an outer stream (say, a search box's keystrokes) needs to be turned, for each value, into an inner stream (an HTTP call for that search term) — and then flattened back into a single stream the template can consume. The operator you pick decides one thing, and one thing only: **what happens to the in-flight inner observable when a new outer value arrives before the inner one finishes.**

- **`switchMap`** — cancels the in-flight inner subscription and switches to the new one. This is the type-ahead operator: if the user types "ang" then "angu" before the "ang" search returns, you don't want the stale "ang" results to ever reach the screen. `switchMap` unsubscribes from the old inner observable (which, for an HTTP call, cancels the request) and subscribes to the new one. Only the latest keystroke's results ever get delivered.
- **`concatMap`** — queues. It waits for the current inner observable to complete before starting the next one, preserving strict order. This is the operator for a sequence of writes that must land in the order they were issued — save operation A must finish before save operation B starts, even if B was requested while A was still in flight. Using `switchMap` here would silently drop A's write.
- **`mergeMap`** — runs every inner observable concurrently, delivering results as each one resolves, in whatever order they actually finish. This is the operator for independent fire-and-forget work where order and staleness don't matter — say, kicking off several unrelated analytics pings and not caring which one lands first.
- **`exhaustMap`** — ignores new outer values entirely while an inner observable is still in flight. This is the double-submit-guard operator: a form's submit button emits a click stream, and you want the second click (fired by an impatient user before the first request returns) to be dropped on the floor, not queued and not cancelling the first request.

If you remember nothing else from this section, remember the question each operator answers: *what should happen to the in-flight request when a new one arrives?* Cancel it → `switchMap`. Queue it → `concatMap`. Run both → `mergeMap`. Ignore the new one → `exhaustMap`.

```mermaid
flowchart TD
    Q{"What should happen to the<br/>in-flight inner request when<br/>a new outer value arrives?"}
    Q -->|"Cancel it, only the<br/>latest result matters"| SM["switchMap<br/>type-ahead search"]
    Q -->|"Queue it, order<br/>must be preserved"| CM["concatMap<br/>sequential ordered writes"]
    Q -->|"Run both, order<br/>and staleness don't matter"| MM["mergeMap<br/>independent concurrent calls"]
    Q -->|"Ignore the new one,<br/>stay busy until done"| EM["exhaustMap<br/>double-submit guard"]

    SM --> SMR["Old subscription is torn down<br/>(HTTP request actually cancelled)"]
    CM --> CMR["New inner observable waits<br/>in a queue until current one completes"]
    MM --> MMR["All inner observables run<br/>side by side, results interleave"]
    EM --> EMR["New outer value is dropped<br/>while current inner is still running"]
```

### Error handling with `catchError`

Every one of these pipelines needs to survive an error, because an unhandled error in an RxJS stream **completes the stream** — permanently. If your type-ahead pipeline's inner HTTP call throws and nothing catches it, the outer subscription dies, and the search box stops responding to any future keystroke, not just the one that failed.

`catchError` intercepts an error and lets you return a replacement observable — typically `of(fallbackValue)` — so the outer stream survives. The placement matters: put `catchError` inside the flattening operator's inner pipeline (catching the inner HTTP call's error) so only that one request's failure is absorbed, not the whole outer stream. Put it outside, and one failed search kills type-ahead for the rest of the session.

### `toSignal`: subscribing so you don't have to

`@angular/core/rxjs-interop` is the bridge from pipes to the meter. Its central function is `toSignal`, and it does two things that matter enough to memorize:

1. **It subscribes immediately**, when you call it (not lazily, not on first read) — because a signal needs a current value to return the moment something reads it, and there is no way to have a current value without having already started listening to the source.
2. **It unsubscribes automatically when its injection context is destroyed.**

That second behavior is rung 4 — dependency injection and the injector tree — paying for itself. `toSignal` needs to know when to stop listening, and it finds that out by using the ambient injection context (the same mechanism that lets a functional guard or interceptor call `inject()`) to hook into the destruction of whatever created it — typically a component. When the component is destroyed, `toSignal`'s underlying subscription is torn down with it, with no `ngOnDestroy` boilerplate and no manually managed `Subscription` object to unsubscribe by hand.

The common call shape supplies an initial value for the signal to hold before the source emits anything: `toSignal(obs, { initialValue })`. Without an initial value, the signal starts `undefined` until the first emission arrives — which is fine for some UIs and a `null`-check headache for others, so supplying `initialValue` explicitly is usually the right default.

Once you've called `toSignal` on, say, a form's `valueChanges` or a router event stream, the result behaves like any other signal: read it in a template, feed it into a `computed()`, and it just participates in the rest of the signal graph rung 3 already taught you to reason about. This is the seam where "the framework speaks observables" stops being your problem — you cross it once, at the boundary, and everything downstream is meter reading.

### `toObservable`: the tap, for the rare trip back out

`toObservable` runs the interop the other direction: given a signal, it returns an observable that emits the signal's current value and then a new value every time the signal changes. You reach for this only when something *downstream* genuinely needs pipe semantics that signals don't have on their own — feeding a signal-derived value into an existing RxJS pipeline that does debouncing, retries, or combination with other streams via operators like `combineLatest`.

This should be the exception, not the default. If you find yourself converting a signal to an observable just to `combineLatest` it with another converted signal and then converting the result back with `toSignal`, that's usually a sign the logic belongs in a `computed()` instead — signals already compose. Reach for `toObservable` when the destination is a genuine pipe (an existing RxJS-based library, a stream that needs `debounceTime` or `retry` semantics), not as a habit.

```mermaid
flowchart LR
    subgraph SRC["Observable sources - pipe world"]
        HTTP["HttpClient calls"]
        ROUTE["Router events"]
        FORM["valueChanges"]
    end

    HTTP --> TS["toSignal(obs, { initialValue })<br/>subscribes now,<br/>unsubscribes on context destroy"]
    ROUTE --> TS
    FORM --> TS

    TS --> SG["Signal graph - meter world<br/>(signal, computed, effect)"]

    SG --> TO["toObservable(sig)<br/>emits current value,<br/>then every change"]
    TO --> CONS["Observable consumers -<br/>existing RxJS pipelines,<br/>combineLatest, debounceTime"]

    HTTP -.->|"packaged path,<br/>skips manual toSignal"| RES["httpResource / rxResource"]
    RES --> SG

    style SG fill:#2a5,stroke:#333,stroke-width:2px
```

### `resource`, `rxResource`, and `httpResource`: the packaged path, stable in v22

Wiring `toSignal` around every HTTP call by hand is exactly the kind of boilerplate a framework should absorb, and Angular now does. **`resource`, `rxResource`, and `httpResource` are stable as of v22** (they were experimental/developer-preview before). They express "asynchronous data that belongs in the signal graph" as a first-class citizen: you get a resource whose status, value, and reload capability are all signals, without you writing the subscribe/unsubscribe plumbing yourself.

`httpResource` is the specific shape for HTTP data — it wraps an HTTP request as a resource driven by reactive parameters (change a signal the request depends on, and the resource refetches), so a search box's signal can drive a resource directly without you hand-assembling a `switchMap` pipeline for the common case. **`httpResource` integrates with Transfer State in v22**, meaning data fetched during server-side rendering can be handed to the client without an unnecessary duplicate fetch on hydration. `rxResource` is the more general form for when the underlying async source is an arbitrary RxJS observable rather than specifically an HTTP call.

The practical guidance this gives you: for the common case of "I need server data to live in the signal graph, with loading/error state, possibly refetched when some signal changes," reach for `httpResource` or `rxResource` first. Reach for a hand-written `switchMap` pipeline plus `toSignal` when you need RxJS-specific control that the resource APIs don't expose — genuinely custom cancellation semantics, combining several unrelated streams before the result lands in a signal, or debounce/retry logic more intricate than what the resource surface offers. Rung 5 is where you learn to write the manual pipeline; knowing when *not* to is part of the same competence.

---

## The workflow (copy this)

**1. Identify the shape of the problem before picking a tool.** Ask: does this need to live in the signal graph as *state* (something a template reads, something derived values depend on), or is it fundamentally a *stream with time semantics* (cancellation, ordering, retry, debounce)? State goes in signals. Time-semantics logic goes in RxJS, then crosses the bridge once at the end.

**2. For "state that happens to arrive async," reach for `httpResource`/`rxResource` first.** Wire the request directly against whatever signal parameters it depends on. Check whether the built-in status/reload surface already gives you what the UI needs before writing anything by hand.

**3. For "an event stream with real time semantics," write the RxJS pipeline and pick the flattening operator by asking the one question:** what should happen to the in-flight inner request when a new outer value arrives? Cancel (`switchMap`), queue (`concatMap`), run concurrently (`mergeMap`), or ignore the new one (`exhaustMap`).

**4. Put `catchError` inside the inner pipeline, not around the whole outer stream**, so one failed inner call doesn't permanently kill the entire outer subscription.

**5. If the pipeline's cold source is expensive and multiple subscribers need it, add `shareReplay` once, at the source** — don't let each subscriber trigger its own independent fetch.

**6. Cross into the signal graph exactly once, at the boundary, with `toSignal(obs, { initialValue })`.** Don't sprinkle `toSignal` calls throughout a component; call it near where the observable originates and pass the resulting signal down.

**7. Only reach for `toObservable` when something downstream is a genuine pipe consumer** — an existing RxJS-based integration, or operators signals don't have. If you're about to convert back to a signal immediately after, look for a `computed()` instead.

**8. Verify the network tab, not just the code.** For any cold observable (especially `http.get`), check that the number of actual requests matches the number of logical triggers you intended — a mismatch is almost always a missing `shareReplay` or an accidental double subscription.

---

## Produce the artifact

Build a type-ahead search **twice**, against the same backend endpoint and the same input box:

**Version A — hand-written RxJS.** Wire the input's keystrokes into an observable, `switchMap` into the HTTP call, `catchError` inside the inner pipeline with a fallback empty-results value, and `toSignal` the result with an `initialValue` of an empty array so the template never has to null-check. Confirm in the network tab that typing three fast keystrokes produces at most one completed, unstale response reaching the screen — earlier in-flight requests should visibly cancel.

**Version B — `httpResource`/`rxResource` in the signal graph.** Drive the same request from a signal holding the search term, letting the resource's own request-cancellation-on-param-change behavior do what `switchMap` did by hand in Version A. Confirm the same network behavior.

**The artifact is a short written comparison**, not just working code: which version had less code, which one was easier to add a loading spinner to, and which one would be easier to hand to someone who has never seen RxJS. End with the two-sentence rule your team would actually use — something like: *"If it's server data that a signal-driven UI needs to display, reach for `httpResource`/`rxResource` first. Drop to hand-written RxJS only when you need cancellation, ordering, or combination logic the resource API doesn't expose."*

---

## Pitfalls

**Subscribing to the same cold observable twice and getting two network requests.** This is the single most common RxJS mistake in Angular. `http.get(...)` is cold — every subscription re-runs the request. If your template uses `| async` on an observable *and* your component code also subscribes to it (say, to log something), you've triggered the HTTP call twice. Fix: subscribe once, at the source, and share the result (`shareReplay`, or better, hold it as a signal via `toSignal` and read the signal everywhere).

**Reaching for `switchMap` on a sequence of writes.** `switchMap` cancels the in-flight inner observable the moment a new outer value arrives. That's exactly correct for search-as-you-type and exactly wrong for "save this record, then save the next edit" — if the second edit fires before the first save's HTTP response returns, `switchMap` cancels the first save, and the first edit is silently lost. That's a `concatMap` job: preserve order, don't cancel.

**Letting `catchError` swallow the outer stream instead of just the inner one.** If `catchError` sits outside a `switchMap`/`exhaustMap`/etc. rather than inside the inner pipeline, one failed request permanently completes the whole outer subscription — meaning a single API hiccup stops a type-ahead search from ever working again for the rest of that component's lifetime, with no error and no obvious symptom beyond "the search box just stopped responding."

**Forgetting to supply `initialValue` to `toSignal` and then null-checking everywhere downstream.** Without it, the signal reads `undefined` until the source's first emission. If a `computed()` or template assumes an array or object shape immediately, you get a runtime error on first render, not a graceful loading state. Supply `initialValue` explicitly — an empty array, an empty object, a small loading-state sentinel — so the type is right from the first read.

**Converting signals to observables and back for no reason.** `toObservable(sig).pipe(map(...))` then `toSignal(...)` again is a sign the logic never needed to leave the signal graph — it belongs in a `computed()`. Reserve `toObservable` for genuine pipe consumers.

**Not knowing `toSignal`'s cleanup depends on injection context.** If you call `toSignal` somewhere outside a valid injection context (say, inside a `setTimeout` callback or after an `await`, where the ambient context is no longer available), you either get an error or lose the automatic-unsubscribe behavior, depending on how it's invoked. Call it during construction/field-initialization time, in the normal places `inject()` is legal — the same rule rung 4 taught for `inject()` itself applies here, because `toSignal` uses the same mechanism.

**Reaching for a hand-written `switchMap` + `toSignal` pipeline out of habit when `httpResource` already does it.** Since `httpResource`/`rxResource` are stable in v22, writing the manual version for a plain "signal-driven parameter → HTTP data" case is now usually more code for the same behavior, not less risk. Reserve the manual pipeline for cases the resource API genuinely doesn't cover.

**Asserting a specific RxJS version.** Don't. This lesson deliberately never names one, and neither should you when writing about Angular 22 — the exact bundled/peer version is not something to state from memory.

---

## Terms used

**Observable** — A lazy, push-based stream that produces zero or more values over time to whoever subscribes. Nothing runs until a subscription exists.

**Cold observable** — An observable whose producing logic re-runs independently for every subscriber. `http.get(...)` is cold: two subscriptions mean two network requests.

**Hot observable** — An observable that produces values on its own schedule regardless of whether anyone is subscribed; a late subscriber misses what already happened. Router events behave this way.

**`shareReplay`** — An operator that multicasts a source to all subscribers and replays buffered recent values to late subscribers, turning a cold, expensive-to-repeat source into something safely shared.

**Flattening operator** — Any of `switchMap`, `concatMap`, `mergeMap`, `exhaustMap` — operators that map each outer value to an inner observable and flatten the result into a single stream, differing in what happens to an in-flight inner subscription when a new outer value arrives.

**`switchMap`** — Cancels the in-flight inner observable and switches to the new one. The type-ahead operator.

**`concatMap`** — Queues; waits for the current inner observable to complete before starting the next, preserving order. The ordered-writes operator.

**`mergeMap`** — Runs every inner observable concurrently, delivering results as each resolves. The independent-concurrent-work operator.

**`exhaustMap`** — Ignores new outer values while an inner observable is still in flight. The double-submit-guard operator.

**`catchError`** — An operator that intercepts an error on a stream and returns a replacement observable, letting the stream survive instead of completing permanently on error.

**`@angular/core/rxjs-interop`** — The package providing the bridge functions between observables and signals.

**`toSignal(obs, { initialValue })`** — Subscribes to an observable immediately and returns a signal reflecting its latest value; unsubscribes automatically when its injection context is destroyed. `initialValue` supplies the signal's value before the source's first emission.

**`toObservable(sig)`** — Returns an observable that emits a signal's current value and then a new value on every subsequent change; the interop bridge in the other direction.

**`resource`** — A stable (as of v22) API expressing asynchronous data as a first-class part of the signal graph, with status/value/reload as signals.

**`rxResource`** — The `resource` variant driven by an arbitrary RxJS observable as its async source.

**`httpResource`** — The `resource` variant specialized for HTTP requests, driven by reactive parameters; integrates with Transfer State in v22.

**Injection context** — The ambient context in which `inject()`-style APIs are legal to call; `toSignal` uses it to know when to unsubscribe automatically (see rung 4).

---

## Going deeper

The line between "this belongs in RxJS" and "this belongs in signals" is not always crisp in practice, and reasonable engineers land in different places on the edge cases — a debounced search box's *keystroke handling* is unambiguously a stream, but whether the *debounced term itself* should then be a signal or stay in the pipe until the HTTP call resolves is a judgment call, and you'll see both done well in real codebases. Read a few older (pre-signals) Angular codebases that manage all state through `BehaviorSubject`s and services, and notice how much boilerplate existed just to give a stream a "current value" — that boilerplate is precisely what signals were built to remove, and seeing it in its native habitat makes the motivation for `toSignal` concrete rather than abstract.

Spend real time with `combineLatest`, `forkJoin`, and `debounceTime` even though they weren't drilled here — they show up constantly in router-event handling and multi-source form validation, and they compose with the flattening operators covered above rather than replacing them.

Once `httpResource`/`rxResource` feel natural for the common case, the next honest question is the one rung 6 will force: what does an interceptor do to a request that a resource API issues on your behalf, and how do you reason about auth headers and retry logic for requests you no longer write the `http.get(...)` call for by hand? That's where DI (rung 4), the interceptor chain, and this rung's resource APIs all meet.
