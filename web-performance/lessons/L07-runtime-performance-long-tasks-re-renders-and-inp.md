# Lesson 7 — Runtime Performance: Long Tasks, Re-Renders, and INP

> **The page loaded fine. Why does it feel broken?**: After load, the main thread is still the single point of contention — long tasks, bloated event handlers, and cascading re-renders are what make a fast-loading page feel sluggish to use.

**Tier:** Advanced  ·  **Lesson handle:** A profiled slow interaction from a real app: the captured flame chart, an attribution of the latency to input delay / processing / presentation, and a shipped fix (yield, worker, or re-render reduction) with before/after interaction timing.

---

## Intuition

Picture a grocery store with one cashier. This cashier does everything: rings up groceries, restocks shelves when a new pallet arrives, answers the phone for price checks, handles returns, and also (somehow) bags everything. That is the browser's main thread — a single queue that handles JavaScript execution, style recalculation, layout, paint, and user input response, all sequentially, one at a time.

Now a customer walks up with an absolutely enormous cart. Two hundred items. The cashier puts their head down and starts ringing. While they're scanning item 87, your phone rings at the counter. The cashier cannot answer — they're mid-scan. You stand there with the phone ringing, waiting. You try knocking. Nothing. Item 138. Item 156. Finally, the order is done and the cashier looks up. "Sorry, can I help you?" 

That gap — from when the phone first rang to when the cashier finally picked it up — is your INP. The enormous cart was a long task. The phone call was a user tap. The cashier is the main thread.

This analogy carries through the whole lesson. The fixes are obvious once you see them: have the cashier ring a few items, then stop and pick up the phone, then go back to ringing (yielding). Hire a stockroom person to handle the restocking separately (Web Workers). Stop letting the same customer pile an absurd cart by fixing the upstream process (fixing re-render trees). Every fix is just a different way to give the cashier breathing room to answer the phone.

---

## What's actually happening

### The single main thread

The browser runs your page in one main thread. That thread is responsible for:

- **JavaScript execution** — your event handlers, framework rendering cycles, timers, promise microtasks
- **Style recalculation** — computing which CSS rules apply to which elements after a change
- **Layout (reflow)** — computing the geometry of every box in the document
- **Paint** — rasterizing the visual output to layers
- **Compositing** — assembling layers and sending the frame to the screen
- **Input handling** — receiving, routing, and responding to user events (taps, clicks, keypresses, scroll)

All of these compete for the same queue. When JavaScript is running, nothing else can. When layout is recalculating, nothing else can. The main thread does not multitask — it time-slices only when tasks complete and control returns to the browser's scheduler.

This is not a design flaw that will be fixed someday. It is a fundamental constraint arising from the fact that JavaScript has unrestricted access to the DOM, and the DOM is not thread-safe. Two threads touching the same DOM simultaneously would produce undefined, race-prone behavior. The browser deliberately gives JS exclusive access, and the price is this single queue.

Understanding that everything is serial is the key mental model. Every millisecond spent executing a timer callback is a millisecond where a tap is sitting in a queue, waiting its turn.

### Long tasks: the ~50ms threshold

The browser targets a new frame every roughly 16 milliseconds at 60fps — or every 8ms at 120fps on newer hardware. But the threshold that defines a "long task" in the Performance API and in tooling is approximately **50 milliseconds**.

Why 50ms? A task that takes up to 50ms can be thought of as occupying at most one "budget" unit of main-thread time while still leaving headroom in the same 100ms window for the browser to respond and deliver feedback that feels instantaneous to a human. Beyond that threshold, the delay becomes perceptible. Users start to notice the lag. The interaction feels sticky.

Any task that holds the main thread for more than about 50ms is a long task. During that task, the browser cannot pick up a new input event. The event is not dropped — it is queued — but the *delay* before the handler can even start is the duration of the blocking task.

Long tasks come from many sources:

- **Expensive JavaScript** — heavy synchronous computation, large JSON parsing, synchronous XHR (yes, still in some codebases), long synchronous module initialization
- **Framework rendering cycles** — a large component tree reconciling all at once
- **Third-party scripts** — analytics, chat widgets, A/B testing tools that run their own initialization on the main thread
- **Forced synchronous layout** — a pattern so damaging it gets its own section below

### INP defined

Interaction to Next Paint (INP) replaced First Input Delay (FID) as a Core Web Vital because FID only measured one thing: the input delay of the very first interaction on the page. But most pages are used repeatedly — users click buttons, type in search boxes, open dropdowns — and what matters is how *any* of those interactions felt, not just the first.

INP is defined as the latency of the single worst (or near-worst) discrete interaction across the entire page visit, measured from the moment the user acts to the moment the browser delivers the next visual update in response.

"Discrete" means gestures that have a clear start and a clear response: clicks, taps, and keypresses. Scrolling is excluded from INP because it is handled differently (often off the main thread via the compositor). Continuous gestures like mouse-drag are also excluded for the same reason.

"Near-worst" is a detail worth understanding. On a very long session with many interactions, INP is not literally the worst outlier — it trims the extreme tail slightly to avoid being dominated by accidental brushes of the keyboard. But practically, if you have any interaction that takes several hundred milliseconds, it will dominate your INP score.

The passing threshold is under 200ms. Needs improvement: 200–500ms. Poor: above 500ms. These are not arbitrary — they reflect the thresholds at which responsiveness shifts from imperceptible to frustrating to outright broken-feeling.

```mermaid
sequenceDiagram
    participant U as User
    participant MT as Main Thread
    U->>MT: Taps button
    Note over MT: Input delay<br/>(thread busy with other work)
    MT->>MT: Event handler executes
    Note over MT: Processing time
    MT->>MT: Style recalc, layout, paint
    Note over MT: Presentation delay
    MT-->>U: Next paint shown
```
*INP is not one number's worth of blame — it is three sequential phases, each with a different cause.*

### Decomposing INP: three parts, three different fixes

INP is a single number, but it is made of three distinct phases. This decomposition is the most important thing in this lesson, because each phase has a fundamentally different cause and a fundamentally different fix. Confusing them is how engineers spend days optimizing the wrong thing.

#### Part one: Input delay

Input delay is the gap between when the user acted and when the browser could start executing the event handler. During this gap, the main thread was busy with something else. The user tapped — but the cashier was mid-scan on item 87 and could not look up.

Common causes of input delay:

- **A long task was running** when the tap arrived — often a framework hydration cycle, a third-party script firing its `load` callback, or a timer-initiated batch of work
- **A microtask queue that is not draining** — an unintended chain of resolved promises keeps the thread from reaching the event
- **A recurring timer** (setInterval or repeated setTimeout) doing expensive work in the background that happens to fire at the wrong moment

The fix for input delay is about what was running when the user acted — not about the handler itself. Chunking long background work, deferring third-party initialization, and generally not holding the main thread for extended periods are what shrink input delay.

#### Part two: Processing time

Processing time is how long the event handler itself ran. Once the browser could start the handler, how long did the handler take?

This is the part most engineers instinctively reach for first, and sometimes it is the right place. An onClick handler that synchronously computes something expensive, or triggers a whole cascade of synchronous state updates, or does a synchronous fetch, will have a long processing time.

But processing time is often smaller than engineers expect, because most of the actual cost lives in the third part.

The fix for long processing time is about the handler's logic: chunking expensive computation within the handler, offloading pure computation to a Web Worker, or reducing the scope of state changes triggered per interaction.

#### Part three: Presentation delay

Presentation delay is how long the render triggered by the interaction took. After the handler ran, the browser needed to recalculate styles, run layout, paint, and composite. That pipeline cost is the presentation delay.

This is the most overlooked part of INP. A handler can be blazingly fast — 3ms — but if it triggers a style recalculation across ten thousand nodes followed by a full layout, the presentation delay can be hundreds of milliseconds.

Presentation delay is where you are no longer in JavaScript territory. You have crossed into the rendering pipeline — the territory of Rung 8. But from a diagnosis perspective, you need to know it exists, identify when it is the dominant cost, and understand that reducing it means reducing the rendering work triggered by the interaction: fewer DOM nodes in the subtree, compositor-only animations where possible, CSS containment, and careful avoidance of layout-triggering properties.

The bridge to Rung 8 is exactly this: once INP attribution points at presentation delay as the bottleneck, the lesson of Rung 8 is what to do about it.

### Reading a flame chart

The Performance panel in Chrome DevTools is the primary tool for diagnosing long tasks and INP. Here is how to read it for a slow interaction.

**Recording:** Open DevTools, go to the Performance panel, click Record, perform the interaction you suspect is slow (click the button, type the keystroke, open the dropdown), stop recording. This gives you a trace that shows every task, every function call, every style recalculation and layout in the period you recorded.

**Finding the long task:** Long tasks are marked with a red corner triangle on their task bar in the Main thread lane. The bar width represents duration — a wide bar is a long task. Find the wide, red-flagged bar that corresponds to your interaction.

**Reading the call tree beneath it:** Below the task bar, the flame chart shows a stacked call tree. The bottom of the stack is the entry point (often an event listener dispatch or a timer callback). Each row above it is a function that was called by the one below. Width = time spent. A wide bar at some level in the stack means that function and everything it called took a long time.

Walk down the call tree: you are looking for the widest leaf-level bar, or the widest bar that does not itself have children (meaning the cost is intrinsic to that function, not delegated). That function is your culprit.

**Distinguishing JS from rendering work:** The flame chart colors tell you what kind of work is happening:
- **Yellow bars** are JavaScript execution — your code, framework code, library code
- **Purple bars** are style recalculation and layout — the browser's rendering engine computing styles and geometry
- **Green bars** are paint and composite

When you see a long task that is mostly purple, the bottleneck is not in your JavaScript — it is in the rendering pipeline. That means the fix is not in your event handler; it is in reducing the rendering work triggered by the interaction. That is presentation delay territory, and it is Rung 8's domain.

When the long task is mostly yellow, look at the call tree. Is the wide bar your application code or a framework internal? Is it in a third-party script? Is it a recursive render function that touches hundreds of components?

**The Interactions lane and INP attribution:** The Performance panel has an Interactions lane that shows discrete user interactions as small markers. Clicking on an interaction shows its full breakdown: input delay, processing time, and presentation delay, labeled explicitly. This is the INP decomposition described above, visible directly in the trace for each recorded interaction.

### Fix family one: yielding

Yielding is the practice of breaking a long task into multiple shorter tasks, handing control back to the browser's scheduler between each slice. The cashier rings ten items, sets the scanner down, picks up the phone, then resumes. The cart eventually gets rung — nothing is lost — but the phone was answered at the first opportunity.

The classical pattern is `setTimeout(fn, 0)` — scheduling the next chunk of work as a new task, which gives the browser a chance to process any queued input events before running the next chunk. This works but is imprecise: it does not let you specify priority.

A more modern approach is `scheduler.postTask`, which allows scheduling tasks with explicit priority levels (`user-blocking`, `user-visible`, `background`). Work that is not urgent for the user's next interaction can be scheduled as `background`, ensuring it yields whenever higher-priority work is waiting.

`scheduler.yield()` is a newer API that makes the yield point explicit and minimal: you call it, the function suspends, the scheduler processes pending work, then resumes. It is the cleanest expression of "pause here, check for input, come back." As of writing, verify browser support before relying on it in production.

An older pattern that can be combined with yielding is checking `navigator.scheduling.isInputPending()` — if input is pending, yield; otherwise continue with the next chunk. This avoids unnecessary yields when the thread is not actually being contested, keeping throughput up.

The key insight about yielding: you are not deleting work. All the same computation happens. You are simply interleaving it with input handling so the user's tap does not wait for the entire computation to finish before being acknowledged.

Yielding is the right fix when the culprit is **processing time** — a long event handler — or when a **background task** (not initiated by the user) is causing input delay by holding the thread.

### Fix family two: Web Workers

If computation is truly expensive and also truly independent of the DOM — pure number-crunching, heavy data transformation, image processing, search indexing — the correct fix is not to yield the main thread periodically but to leave the main thread entirely.

A Web Worker runs in a completely separate thread. It has no access to the DOM at all. You communicate with it via `postMessage` / `onmessage`. The main thread posts data to the worker, the worker does its work on its own thread, and it posts back the result. The main thread is completely free the entire time the worker is running.

This is the right model for computation that is both expensive and does not need to touch the DOM to do its job. Examples: sorting or filtering a large dataset before rendering, parsing and transforming large JSON, running a client-side search index query, any heavy cryptography.

The limitation: because workers cannot touch the DOM, any work that involves reading from or writing to the DOM cannot be moved to a worker. The data can be computed in a worker and the result handed back to the main thread for DOM application — but the DOM interaction itself always happens on the main thread.

Workers also have a transfer cost: large data payloads passed via `postMessage` are serialized and copied unless you use Transferable objects (like ArrayBuffers), which move ownership with zero copy. For large data, use Transferables.

Workers are the right fix when the bottleneck is **expensive pure computation** in the processing phase.

### Framework re-renders as a runtime cost driver

In component-based frameworks (React, Vue, Svelte, Angular, and others), a "render" is the framework's process of computing what the UI should look like from current state and producing a tree of virtual (or real) DOM nodes. A "re-render" is doing that again because something changed.

Re-renders are not inherently bad — they are how the framework keeps the UI in sync with state. The problem is *unnecessary* re-renders: components re-executing when nothing in their inputs actually changed, because of identity instability in the data passed to them.

**Unstable callback identity.** In React, a function defined inside a parent component is recreated on every render of the parent. If that function is passed as a prop to a child component, the child sees a "new" prop on every parent render — different reference, same behavior. A child wrapped in `React.memo` still re-renders because the prop reference changed. The fix is `useCallback` to stabilize the function reference, but only when you have measured that the re-render is actually costly.

**Unstable object identity.** Similarly, an object literal or array literal created inline during render is a new reference each time. `<MyComponent options={{ filter: true }} />` passes a new object every render. `useMemo` can stabilize it.

**State placed too high.** If a piece of state is held in a component near the top of a large tree, every state update re-renders that component and all its descendants. Moving state down to the component that actually needs it (or to a sibling boundary) limits the blast radius.

**Context churn.** React's Context API re-renders every consumer when the context value changes. If the context value is a new object reference each render (a common mistake), all consumers re-render on every parent render even if the logical data is unchanged. Splitting contexts and stabilizing values with `useMemo` address this.

**Lists without stable keys.** When React reconciles a list of elements, it uses the `key` prop to match old nodes to new nodes. Without stable keys, or with index-as-key when the list order can change, React cannot reuse nodes — it destroys and recreates DOM nodes unnecessarily, costing layout and paint time on top of the re-render.

All of these are runtime costs. They do not appear in load metrics. They show up in INP because every user interaction that updates state triggers the rendering cycle, and if the cycle is bloated with unnecessary work, that work is processing time and presentation delay.

### Diagnosing re-renders with a profiler

React DevTools (browser extension) includes a Profiler tab that records which components re-rendered during a time window and why. After enabling it, you record a problematic interaction (click a button, type a keystroke), stop recording, and see a flamegraph or ranked list of components with their render durations and the reason for re-rendering ("Props changed" — which prop? — or "Context changed" or "Hooks changed").

The Profiler surfaces the exact component and the exact prop that caused an unnecessary re-render, turning a vague "re-rendering is slow" problem into a specific "this callback prop changes identity on every render of the parent" diagnosis.

Vue, Angular, and Svelte have their own profiling and devtools integrations that expose analogous information, though the terminology and mechanics differ by framework.

Without profiling first, you are guessing at which components are the problem. With it, you see ranked evidence.

### Memoization as a costed tool

After profiling reveals unnecessary re-renders, the fix often involves memoization: `React.memo` (or the equivalent) to skip re-rendering a component when its props are shallowly equal, `useCallback` to stabilize a callback's reference, `useMemo` to stabilize a computed value.

Memoization is a costed tool, not a free performance upgrade. Each memoized component adds:
- **A shallow comparison on every render** of the parent — comparing each prop by reference (or by value for primitives). This has a cost. For very cheap-to-render components with many props, the comparison can cost more than just re-rendering.
- **A cache entry** that must be kept alive in memory for the lifetime of the parent component.

The failure mode from over-memoizing is subtle: you add `React.memo` everywhere because you've heard it's "good for performance," but most of those components are trivial to render and the comparison overhead adds up across hundreds of components. The result is a slower app than without memoization.

The correct approach is: profile first, identify the specific components with disproportionate render cost, apply memoization precisely to those, re-profile to confirm improvement. Memoization is a targeted tool for a diagnosed problem, not a default mode.

---

## The workflow (copy this)

Follow this sequence every time you investigate a slow interaction. Do not skip steps.

1. **Identify the interaction anecdotally.** What does the user actually do that feels slow? Be specific: "clicking the Submit button on the checkout form" not "the checkout page is slow." Write it down.

2. **Record in the Performance panel.** Open DevTools → Performance. Set CPU throttling to 4x or 6x slowdown to simulate a median mobile device (your dev machine is fast; real users are not). Click Record, perform the interaction, stop. If you are using Chrome, the Interactions lane will show the interaction marker.

3. **Open the interaction in the Interactions lane.** Click the interaction marker to see the three-part breakdown: input delay, processing time, presentation delay. Read the numbers. Which part dominates?

4. **Find the long task.** In the Main thread lane, look for the wide bar(s) with red corner triangles. The widest one in or near your interaction is the prime suspect.

5. **Walk the call tree.** Click the long task bar and examine the Bottom-Up or Call Tree tab. Identify the specific function call responsible for the largest chunk of time. Is it your code? A framework internal? A third-party script?

6. **Classify the bottleneck:**
   - Long task *before* the handler ran → input delay → fix: chunk background work, defer third-party init, yield in competing long tasks
   - Long task *during* the handler → processing time → fix: yield the handler, offload to a worker, reduce state update scope
   - Purple bars *after* the handler → presentation delay → fix: reduce rendering work (see Rung 8)
   - Extensive yellow framework-internal bars → likely re-render cost → fix: profile with framework devtools, then memoize precisely

```mermaid
flowchart TD
    A["Long task found near the interaction"] --> B{"When did it occur<br/>relative to the handler?"}
    B -->|"Before handler ran"| C["Input delay"]
    B -->|"During the handler"| D["Processing time"]
    B -->|"Purple bars after the handler"| E["Presentation delay"]
    B -->|"Extensive yellow<br/>framework-internal bars"| F["Re-render cost"]
    C --> C1["Fix: chunk background work,<br/>defer 3rd-party init, yield"]
    D --> D1["Fix: yield the handler,<br/>offload to a worker, reduce state scope"]
    E --> E1["Fix: reduce rendering work<br/>(see Rung 8)"]
    F --> F1["Fix: profile with framework devtools,<br/>then memoize precisely"]
```
*Same symptom, four different roots — the flame chart tells you which branch you're on before you touch anything.*

7. **Apply the fix.** The fix depends entirely on the classification from step 6. Do not apply a generic fix. Match the remedy to the diagnosed part.

8. **Re-measure.** Record the same interaction again under the same throttling conditions. Read the new interaction breakdown. Confirm the dominant phase shrank. Confirm the total INP improved.

9. **Document the before/after.** Record the flame chart screenshots, the numeric breakdown, the change made, and the new numbers. This is your artifact.

---

## Produce the artifact

After completing the workflow, produce a structured interaction report. Use this template:

```markdown
## Interaction Profile: [Name of interaction]

**Date:** [date]  
**App / route:** [e.g. /checkout, ProductListPage]  
**Interaction:** [e.g. "Click the 'Add to Cart' button"]  
**CPU throttle used:** [e.g. 4x]

---

### Before fix

| INP phase         | Duration (ms) | Notes                                  |
|-------------------|---------------|----------------------------------------|
| Input delay       | [X ms]        | [e.g. "3rd-party analytics timer blocked"] |
| Processing time   | [X ms]        | [e.g. "updateCartState handler ran sync render"] |
| Presentation delay| [X ms]        | [e.g. "style recalc across 4,000 nodes"] |
| **Total INP**     | **[X ms]**    |                                        |

**Flame chart observation:**  
[One paragraph: where the long task was, what function call dominated, what type of work (JS / style recalc / paint) was in the critical path.]

**Root cause:**  
[One sentence: e.g. "The CartProvider re-renders the entire product list on every item add because the cart array reference is recreated inline."]

---

### Fix applied

**Fix type:** [Yield / Web Worker / Re-render reduction / Memoization / Other]  
**Change:** [Brief description — e.g. "Moved cart state to a dedicated CartContext, memoized item list with useMemo keyed on cart item ids."]

---

### After fix

| INP phase         | Duration (ms) | Delta      |
|-------------------|---------------|------------|
| Input delay       | [X ms]        | [±X ms]    |
| Processing time   | [X ms]        | [±X ms]    |
| Presentation delay| [X ms]        | [±X ms]    |
| **Total INP**     | **[X ms]**    | **[±X ms]** |

**Outcome:**  
[One sentence conclusion — did it pass the 200ms threshold? What is the INP now?]
```

This document is your proof of work. Vague statements like "it felt faster" are not an outcome. Numbers before and after, with the methodology recorded, are.

---

## Pitfalls

**Pitfall 1: Optimizing load when INP is the problem.**
*The tell:* Your Lighthouse score is green, LCP is fast, the page loads in under two seconds — but users complain the UI feels laggy and unresponsive. You spend a week on bundle size.
*Fix:* Separate load performance from runtime performance in your thinking. After the page loads, the performance story starts over. Check field INP in your RUM data or via the Chrome User Experience Report before deciding where to invest. If INP is failing and load is passing, the work is in the runtime, not the critical path.

**Pitfall 2: Memoizing everything as a first move.**
*The tell:* You wrap every component in `React.memo`, every callback in `useCallback`, every computed value in `useMemo` — because you've read this is "best practice" — and then wonder why performance did not improve or slightly worsened.
*Fix:* Memoization has comparison overhead. Apply it after profiling shows a specific component re-rendering expensively and unnecessarily. The rule is: measure first, memoize precisely, measure again.

**Pitfall 3: Debouncing the handler but ignoring presentation delay.**
*The tell:* You add a 300ms debounce to a search input handler to reduce "too many" renders, the flame chart shows processing time is now short, but INP is still high. You are puzzled.
*Fix:* Debouncing reduces how often the handler fires, not how expensive the render is when it does fire. If the resulting style recalculation and layout are expensive, presentation delay is still the bottleneck. Debouncing does not touch the rendering pipeline cost. Profile the full breakdown, not just the handler.

**Pitfall 4: Reading a layout property mid-handler (forced synchronous layout).**
*The tell:* Your event handler reads `element.offsetWidth` or `element.getBoundingClientRect()` after modifying a style. The flame chart shows a purple layout bar appearing *inside* the yellow JavaScript task, not after it.
*Fix:* This is forced synchronous layout — the browser has to run layout immediately because your JS read a property that requires up-to-date geometry. If you must both read and write layout properties, batch all reads together first, then all writes. Reading before any writes avoids triggering a forced recalc. Libraries like FastDOM formalize this pattern.

```mermaid
flowchart TD
    A["Handler needs to both read<br/>and write layout properties"] --> B{"Order of operations?"}
    B -->|"Write a style,<br/>then read offsetWidth"| C["Browser forces layout<br/>immediately, mid-script"]
    C --> D["Forced synchronous layout<br/>(purple bar inside the yellow task)"]
    B -->|"Batch: read all first,<br/>then write all"| E["Layout runs once,<br/>on the normal schedule"]
```
*The fix isn't doing less work — it's reordering the same reads and writes so the browser only has to compute geometry once.*

**Pitfall 5: Treating one slow render in a lab trace as representative of INP.**
*The tell:* You record a performance trace on your fast laptop with no throttling, see one component that took 40ms to render, fix it, and declare INP fixed. Field data still shows INP at 600ms.
*Fix:* Lab traces on a fast machine understate what median real users experience. Always throttle CPU to simulate a realistic device. And INP is a field metric — a single lab trace is a hypothesis, not ground truth. After fixing, verify with field data (RUM, CrUX) that the p75 INP actually improved for real users.

**Pitfall 6: Confusing input delay caused by third-party scripts with your own handler cost.**
*The tell:* You instrument your event handler, it runs in 5ms, but INP is 400ms. You cannot find anything slow in your code.
*Fix:* Look at what was running *before* your handler started. Third-party scripts — analytics, chat, A/B testing tools — often fire timers and callbacks on the main thread, creating long tasks at unpredictable moments. If a third-party long task was running when the user tapped, your handler queued behind it. Use the flame chart to look at the task *before* the handler dispatch, not just the handler itself. The fix may be deferring third-party initialization to idle time.

---

## Terms used

- **Main thread** — the single browser queue that handles script, style, layout, paint, and user input; the contention point that makes JavaScript so expensive.
- **Long task** — any task occupying the main thread for more than about 50 milliseconds, during which the browser cannot respond to user input.
- **Interaction to Next Paint (INP)** — the responsiveness vital: latency from a discrete user interaction (tap, click, keypress) to the next visual update; the felt harm is a frozen, unresponsive UI.
- **Input delay** — the INP component where the main thread was busy when the user acted, so the handler could not start promptly.
- **Processing time** — the INP component measuring how long the event handler itself ran.
- **Presentation delay** — the INP component measuring how long the render (style, layout, paint) triggered by the interaction took to appear.
- **Flame chart** — the DevTools Performance visualization of the call stack over time; used to find the long task and walk down to the responsible function.
- **Yielding** — breaking a long task into chunks and handing control back to the browser between them so input is serviced between slices.
- **scheduler.postTask / scheduler.yield** — scheduling APIs for prioritized tasks and for explicitly yielding the main thread; availability varies, so verify against current docs.
- **isInputPending** — a method to check whether user input is waiting, used in older patterns to decide when to yield the main thread.
- **Web Worker** — a background thread for running pure computation off the main thread, keeping the UI responsive.
- **Re-render** — a framework re-execution of a component's render; excessive re-renders are a common runtime cost driving INP.
- **Memoization** — caching a component, callback, or value to skip recomputation or re-render; a costed tool whose comparison overhead can backfire if applied blindly.
- **Reconciliation** — a framework's diffing of previous and next render output; unstable list keys force unnecessary DOM work.
- **Stable key** — a consistent identity given to list items so the framework reconciles efficiently rather than tearing down and rebuilding nodes.
- **Forced reflow (forced synchronous layout)** — when JavaScript reads a layout property after a style write, forcing the browser to recompute layout synchronously mid-script.
- **Layout (reflow)** — the pipeline stage that computes the geometry of every box: position and size; forced when JS reads a layout property after a style write.
- **Paint** — the pipeline stage that rasterizes elements into pixels on layers; triggered by properties like color, box-shadow, and background.
- **Composite** — the final pipeline stage that assembles painted layers, typically on the GPU; transform and opacity can be handled here off the main thread.
- **Rendering pipeline** — the browser's sequence of recalculate style, layout, paint, composite; which CSS property you touch decides how much of it reruns.
- **Total Blocking Time (TBT)** — a lab-only metric summing main-thread blockage beyond 50ms between FCP and interactivity; used as a lab proxy for INP, not identical to it.
- **Real User Monitoring (RUM)** — instrumenting actual visitors to collect field performance data from their real sessions, devices, and networks.
- **CPU and network throttling** — DevTools settings that simulate slower devices and connections so a lab trace reproduces what slower real users experience.

---

## Going deeper

**Read:**
- The web.dev article on INP and its three components is the authoritative reference for the decomposition described in this lesson. The attribution build of the web-vitals library surfaces input delay, processing time, and presentation delay from real user sessions — read its documentation to understand what fields come back.
- The Chrome Developers documentation on long tasks and the Long Tasks API gives the precise definition and the PerformanceObserver pattern to capture them in the wild.
- The scheduling explainers for `scheduler.postTask` and `scheduler.yield` on the WICG GitHub repository give the rationale and current status of these APIs. Confirm support tables before shipping.

**Practice:**
- Take any interaction in a real application you are working on (or a public demo site). Record a Performance trace with 4x CPU throttle. Find the worst long task. Walk the call tree to the responsible function. Write down which INP phase dominates and why. Then make one targeted fix and re-record.
- In a React application, open the React DevTools Profiler on any page with a list. Click anywhere that triggers a re-render. Look at the ranked components list — which component re-rendered most often, and why? Try applying `React.memo` to the most expensive one and verify with a second profile that it skipped.
- Implement a simple yielding pattern: take a loop that processes a large array synchronously and convert it to chunks separated by `await new Promise(r => setTimeout(r, 0))`. Use the Performance panel to confirm the single long task became several shorter ones with gaps between them.

**Bridge to Rung 8:**
Presentation delay — the third component of INP — is the doorway into the next lesson. When your flame chart shows mostly purple bars after the handler (style recalculation and layout, not JavaScript), the bottleneck is not in your code. It is in the browser's rendering pipeline. Rung 8 covers that pipeline in depth: why some CSS properties are cheap and others expensive, what layout thrashing is and how to eliminate it, how compositor-only animation keeps motion smooth even under load, and how hydration architectures shape the rendering cost of modern frameworks. The fix for presentation delay lives there.
