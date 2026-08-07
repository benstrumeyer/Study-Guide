# Angular: Tools — The Instrument Panel

> Angular hides its runtime behind a compiler and a reactivity graph. These are the instruments that make the hidden machinery visible — what each one shows, the power move that separates fluent use from tutorial use, and the question it can never answer.

Angular is not just a template syntax bolted onto TypeScript — it is a compiler pipeline (templates become instructions), a change-detection scheduler (something decides when to re-render), and an injector tree (services are resolved by position in the app, not by import). None of that is visible from reading component source alone. The tools below are how you see the compiler's output, the signal graph's actual dependencies, the injector's actual resolution path, and the render scheduler's actual behavior — instead of guessing from the mental model in your head.

This is the instrument panel for the whole ladder: from a standalone component's template ([L01](./lessons/L01-standalone-components-and-templates.md)) to a zoneless production app under load ([L09](./lessons/L09-change-detection-zoneless-performance.md)).

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **Angular DevTools (browser extension)** | "What does the actual component tree look like, and what just re-rendered?" | Any "why did this re-render" or "why is this component missing from the tree" question |
| **DevTools Profiler (change-detection recording)** | "Which components ran change detection this frame, and how long did each take?" | Perceived jank, or suspicion that change detection is running far more than needed |
| **DevTools signal/injector inspection** | "What is this signal's current value, and where did this service actually get provided?" | Debugging a stale-looking signal, or an unexpected service instance (a second copy where one was expected) |
| **The Angular CLI (`ng`)** | "What does the build/serve/test toolchain say about this project, right now?" | Scaffolding, running the dev server, running the configured test runner, running schematics |
| **Migration schematics (e.g. `onpush_zoneless_migration`)** | "What would an automated migration change, and where would it stop and ask?" | Moving an existing app toward zoneless/OnPush rather than hand-editing every component |
| **TypeScript compiler diagnostics (in-editor and `ng build`)** | "Is this signal, input, or injected type actually the type I think it is?" | Nearly every debugging session — template type-checking catches a wide class of runtime-only bugs at compile time |
| **The Angular Language Service (editor extension)** | "What can this template expression see, and is it valid, right now, as I type it?" | Writing templates — autocomplete, go-to-definition into component class members, inline template diagnostics |
| **RxJS marble/`tap` debugging in an observable chain** | "In what order, and with what values, did this stream actually emit?" | Any bug in an RxJS pipeline where the mental model of operator order doesn't match observed behavior ([L05](./lessons/L05-rxjs-idiom-and-signal-interop.md)) |
| **Router debugging (`enableTracing`-style router event logging, when configured)** | "Which guards, resolvers, and lazy chunks actually ran for this navigation, and in what order?" | A route that isn't activating, a guard that isn't firing, or a lazy chunk that isn't loading when expected ([L07](./lessons/L07-routing-guards-lazy-boundaries.md)) |
| **Browser Network tab** | "What did the interceptor chain actually send and receive on the wire?" | JWT/interceptor bugs, CORS, and confirming a request was cloned correctly rather than mutated ([L06](./lessons/L06-http-interceptors-and-jwt.md)) |
| **The Angular MCP server (for AI coding assistants)** | "What does an AI assistant understand about this project's structure?" | Working with an AI coding tool that needs grounded context about the Angular app rather than guessing from training data |

The panel is layered to match the ladder: the Language Service and TypeScript diagnostics live at L01–L02 (get the component right before it runs), DevTools' signal/injector views live at L03–L04 (see the graph, not just imagine it), RxJS and router tooling live at L05–L07, the Network tab lives at L06, and the DevTools Profiler is the main instrument for L09.

---

## Core tools, deeply

### Angular DevTools — the component tree view

**What it is.** A browser extension that attaches to a running Angular app and shows the actual component tree as Angular sees it — not the DOM tree, the *component instance* tree, with each node's inputs, and (depending on what you're inspecting) its signals.

**The power move.** Click a component in the tree and read its **current input values live**, without adding a single `console.log`. When a child is rendering wrong, the first question is always "what did it actually receive?" — DevTools answers that in one click, for a tree that may be ten components deep, without you touching the source.

**Its blind spot.** It shows you the tree *as currently mounted*. A component that never mounted — because a guard blocked the route, or a structural directive's condition was false, or a `@defer` block never triggered — simply isn't there, and DevTools gives you no error, no placeholder, nothing. Absence in the tree is not itself a diagnosis; you have to already suspect a mounting problem to go looking for it.

### DevTools Profiler — the change-detection recording

**What it is.** A recording mode inside Angular DevTools that captures each change-detection pass as a bar on a timeline, broken down by which components ran and how long each took.

**The power move.** Record a single user interaction — one click, one keystroke — and count the bars. In a healthy OnPush app ([L09](./lessons/L09-change-detection-zoneless-performance.md)), one click should produce a small, explainable number of component checks: the components whose inputs actually changed, not the whole tree. If a single click lights up forty components, that is not a vague feeling of slowness — it is a specific, countable number you can drive to zero.

**Its blind spot.** It measures Angular's own change-detection bookkeeping, not arbitrary JavaScript work. A slow synchronous computation buried inside a template expression, or a genuinely slow network call, will not show up as a change-detection cost — it shows up as wall-clock time the profiler attributes to whichever check happened to be running when it blocked. For pure computation cost, you want the browser's own JavaScript CPU profiler underneath this one, not instead of it.

### DevTools signal and injector inspection

**What it is.** Depending on what's selected, DevTools can show a component's current signal values, and can show *where in the injector tree* a given service instance was actually provided and resolved from ([L04](./lessons/L04-di-and-the-injector-tree.md)).

**The power move.** Use it to answer the single most common DI bug directly: "am I looking at one instance of this service, or two?" A service provided at both the root and a route/component level silently produces two separate instances with two separate states — code that reads fine and behaves impossibly. Walking the actual injector resolution in DevTools turns that mystery into a one-glance answer instead of an hour of `console.log(this)` sprinkled through constructors.

**Its blind spot.** It shows you a snapshot of the graph's current shape and current values — it does not replay *why* a signal changed to that value, or show you the sequence of writes that produced it. For "what sequence of events led to this value," you're back to instrumenting the write sites yourself (a `console.log` inside an `effect`, for instance), because the graph itself doesn't keep a history.

### The Angular CLI (`ng`)

**What it is.** The command-line surface for the whole toolchain: scaffolding (`generate`), the dev server (`serve`), the production build, running the configured test runner, and running schematics — including migration schematics.

**The power move.** Trust the generated defaults as a signal of current idiom, not just a convenience. Because `ng generate component` defaults match the framework's current recommended shape — standalone, OnPush implied — running the generator and diffing what it produces against an older hand-written component is a fast, concrete way to see exactly what has shifted underneath you, file by file, rather than trying to hold the whole changelog in your head.

**Its blind spot.** The CLI configures and orchestrates; it does not understand your *business logic*. It will happily scaffold a component, wire a route, or run a schematic against code that is architecturally wrong for your app — a generated file compiles and passes lint with zero opinion about whether it belongs where you put it.

### Migration schematics

**What it is.** Automated codemods, shipped for specific structural migrations — for example, a schematic that analyzes a codebase and proposes a plan for the zoneless/OnPush transition ([L09](./lessons/L09-change-detection-zoneless-performance.md)).

**The power move.** Run it in "plan" or dry-run mode first and *read the plan* before applying anything. The value isn't only the automated edit — it's the inventory: every place the schematic identifies as needing attention is a map of everywhere your app currently depends on the behavior you're migrating away from, which is exactly the list you need whether or not you let the tool touch every line itself.

**Its blind spot.** A schematic can rewrite syntax; it cannot rewrite intent. Code that relied on zone.js's implicit re-render-after-every-async-callback behavior for correctness — not just for convenience — will still be structurally correct after the migration and still silently wrong at runtime, because the schematic has no way to know your component was quietly depending on over-eager change detection to paper over a missing signal update.

### TypeScript diagnostics and template type-checking

**What it is.** The TypeScript compiler, extended to understand Angular templates — so a typo'd input binding, a mismatched signal type, or a wrong argument to a pipe is a compile-time error, not a runtime surprise.

**The power move.** Treat a red squiggle in a template the same way you'd treat one in a `.ts` file — as a bug caught for free, before you ever open a browser. The category of bug this eliminates (a component reading `user.name` when the input is actually typed to allow `undefined`) is exactly the category that used to require a bug report and a repro to find.

**Its blind spot.** It checks *types*, not *values* or *timing*. A signal correctly typed as `string` can still be logically wrong — the empty string when you meant "not loaded yet" — and the compiler has nothing to say about that, nor about the order in which effects fire, nor about whether a guard actually runs before the component that depends on its result.

### The Angular Language Service

**What it is.** An editor integration that understands template syntax, resolves expressions against the component class, and gives you autocomplete, go-to-definition, and inline diagnostics while you're still typing the template.

**The power move.** Use go-to-definition *from the template* directly into the class member it binds to. On an unfamiliar component with a long template, this is the fastest way to answer "wait, where does this value actually come from" — jumping straight from `{{ displayName() }}` in the markup to the `computed` that defines it, without manually searching the class.

**Its blind spot.** It reasons about one template file's static structure. It has no idea what data will actually flow through at runtime, so it cannot tell you a signal will be `undefined` on first render because of an async timing gap — that's a dynamic-behavior question, and this is a static-analysis tool.

### RxJS stream debugging (`tap`, marble thinking)

**What it is.** The practice of inserting a side-effecting operator into an observable chain purely to observe what's flowing through it — every emission, in order, with its value — without changing the chain's behavior ([L05](./lessons/L05-rxjs-idiom-and-signal-interop.md)).

**The power move.** When a chain's behavior doesn't match your mental model, instrument *every* operator boundary at once, not just the ends. RxJS bugs are almost always an ordering or timing surprise — a `switchMap` cancelling something you expected to complete, a `debounceTime` swallowing an emission you expected to see — and the fix is visible immediately once you can see the actual sequence of values crossing each boundary, rather than the sequence you assumed.

**Its blind spot.** It shows you what emitted, not what *didn't*. If an operator like `switchMap` silently cancelled an in-flight inner observable, there is no emission to observe — the absence is the bug, and a debugging technique built around watching emissions has nothing to show you for an emission that never happened. You have to know to suspect cancellation and go looking for it structurally.

### Router event/navigation tracing

**What it is.** Visibility into the router's own lifecycle for a given navigation — which guards ran, in what order, whether a resolver blocked activation, whether a lazy chunk was requested — surfaced through the router's own events when navigation debugging is configured ([L07](./lessons/L07-routing-guards-lazy-boundaries.md)).

**The power move.** When a navigation "does nothing" — no error, no console output, the URL doesn't even change — this is the tool that turns silence into a sequence. A guard returning `false` (rather than a redirect `UrlTree`) produces exactly this kind of silent, undiagnosable-by-eye failure, and seeing the guard fire and return a falsy result in the navigation sequence is often the entire fix: change it to return a `UrlTree` so the failure is visible instead of silent.

**Its blind spot.** It traces the router's own state machine, not what your guard or resolver's own async logic did internally. If a guard calls out to a service and that service's observable never completes, the router trace shows you the navigation stalled at that guard — it does not show you *why* the service's observable never completed; that's back to instrumenting the service itself.

### Browser Network tab

**What it is.** The browser's own record of every request that actually left the page and every response that came back — headers, body, status, timing — independent of anything Angular claims happened.

**The power move.** For any interceptor bug, check the Network tab *before* trusting your interceptor's own logging. Because requests are immutable and every interceptor step is `clone()`-then-return ([L06](./lessons/L06-http-interceptors-and-jwt.md)), a common bug is mutating or discarding the cloned request so the *real* outgoing request never carries the header you added — your interceptor's log line can claim the header was set while the actual wire request never had it, and the Network tab is the one place that can't be fooled by that mistake.

**Its blind spot.** It shows you the request and response as bytes on the wire. It has no idea *why* your code produced that request — if the JWT is stale because the refresh logic raced, the Network tab shows you a 401 and nothing about the race that caused it. Wire-level truth and application-level explanation are different layers.

---

## Choosing under pressure

The wrong first instrument burns the minutes that matter. For situations that actually recur:

- **"This component isn't updating when I expect it to."** DevTools Profiler first — record the interaction and check whether the component's change-detection check ran at all. If it never ran, the question is an OnPush/signal-dependency question ([L03](./lessons/L03-signals-reactivity-shift.md)/[L09](./lessons/L09-change-detection-zoneless-performance.md)). If it ran but showed a stale value, check the signal's actual value in DevTools before assuming the template is wrong.
- **"Some service isn't behaving the way I configured it."** Injector inspection first, not the constructor. The fastest explanation for "my service has the wrong state" is that there are two instances of it, and walking the actual resolution path settles that in seconds instead of an hour of print-debugging constructors ([L04](./lessons/L04-di-and-the-injector-tree.md)).
- **"An RxJS chain isn't emitting what I expect."** Instrument every operator boundary at once with `tap`-style logging before touching the operators themselves. Guessing which operator is "wrong" and rewriting it is slower than seeing the actual sequence once ([L05](./lessons/L05-rxjs-idiom-and-signal-interop.md)).
- **"A route isn't activating / a guard seems to be ignored."** Router event tracing first, to see whether the guard even ran and what it returned. A guard returning bare `false` produces silence indistinguishable from "nothing happened" without this instrument ([L07](./lessons/L07-routing-guards-lazy-boundaries.md)).
- **"A header/token isn't reaching the server."** Network tab, always, before trusting interceptor logs. Immutable-request mistakes lie convincingly in application-level logging and never lie on the wire ([L06](./lessons/L06-http-interceptors-and-jwt.md)).
- **"The app feels slow but I don't know why."** DevTools Profiler to count change-detection checks per interaction first — that tells you if the problem is *too much re-rendering*. Only if the checks themselves are few but individually slow do you drop down to a plain browser CPU profiler for raw computation cost.

The through-line: **ask whether the graph ran wrong, ran too much, or didn't run at all — in that order — before assuming your business logic is wrong.** Angular's tooling is unusually good at answering "what did the framework actually do," and that question is worth asking before you start rewriting application code.

```mermaid
flowchart TD
    A["Something is wrong"] --> B{"Did the component<br/>even mount/render?"}
    B -->|"No"| C["Check router trace / guard result<br/>and structural directive conditions"]
    B -->|"Yes"| D{"Did change detection<br/>run for it?"}
    D -->|"No"| E["Check signal dependencies<br/>and OnPush inputs (L03/L09)"]
    D -->|"Yes, but too often"| F["DevTools Profiler:<br/>count checks per interaction"]
    D -->|"Yes, value looks stale/wrong"| G{"Is the data from<br/>RxJS or a signal?"}
    G -->|"RxJS"| H["tap-instrument the chain (L05)"]
    G -->|"Signal/DI"| I["Inspect signal value +<br/>injector resolution (L04)"]
    F --> J{"Slow even though<br/>checks are few?"}
    J -->|"Yes"| K["Drop to browser CPU profiler"]
    J -->|"No"| L["Reduce unnecessary re-renders"]
```

---

## Setup that pays rent

The staff-level move is temporal: wire the instrument before you need it, because mid-bug you cannot retroactively see a render that already happened. Configure these while the app is quiet:

- **Angular DevTools installed and used routinely, not just when something breaks.** Get familiar with what a *healthy* component tree and a *healthy* single-click profile look like on your app before you ever need to spot an unhealthy one. You cannot recognize "forty components re-rendered on one click" as abnormal if you've never looked at what normal is.
- **Strict TypeScript settings left on, not loosened for convenience.** Template type-checking is only as strong as the compiler settings backing it; loosening strictness to silence an inconvenient error quietly turns off an entire category of free, compile-time bug-catching.
- **A consistent correlation/logging convention for interceptors, so a request's story is traceable end to end** ([L06](./lessons/L06-http-interceptors-and-jwt.md)). When a JWT refresh race happens once in production, you want a log line at every interceptor boundary already in place — not to be added after the fact to a bug you can no longer reproduce.
- **Router navigation tracing wired as an easy toggle, not something reconstructed from scratch under pressure.** Guards and resolvers that fail silently are the router's characteristic failure mode; make turning on visibility into that pipeline a one-line change you already know, before the day you need it in front of a confused user.
- **Migration schematics run in dry-run/plan mode early and often, even between majors, as a health check.** Treating a schematic as something you only run at major-version time means you discover a large backlog of drift all at once; running it periodically keeps the gap small and the eventual real migration boring.
- **The Language Service actually enabled in your editor, for everyone on the team.** It's free correctness feedback while typing; a teammate without it is debugging at runtime what everyone else caught at keystroke time.

Instrumentation here is the same bargain it is everywhere else: the quiet setup work is what makes the loud debugging hour short instead of long.

---

## See also

- [Concepts](./concepts.md) — the conceptual route these tools serve
- [Rubric](./rubric.md) — rate yourself 1-10
- [L03 · Signals: The Reactivity Shift](./lessons/L03-signals-reactivity-shift.md) — the graph the DevTools signal inspector shows you
- [L04 · Dependency Injection and the Injector Tree](./lessons/L04-di-and-the-injector-tree.md) — the resolution path the injector inspector walks
- [L06 · HttpClient, Functional Interceptors, and the JWT Story](./lessons/L06-http-interceptors-and-jwt.md) — the immutable-request trap the Network tab catches
- [L09 · Change Detection, Zoneless, and Rendering Performance](./lessons/L09-change-detection-zoneless-performance.md) — where the DevTools Profiler is the primary instrument
