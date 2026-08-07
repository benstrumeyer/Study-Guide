# Frontend Fundamentals: Debugging at Staff Level

> Frontend bugs are almost always a story about *truth and pixels drifting apart* on a single main thread, across an async boundary, with a stale copy hiding somewhere. This is how a staff engineer corners them fast — and, more importantly, how they decide when to stop cornering and start stabilizing.

The [concepts ladder](./concepts.md) taught you the machinery; the [tools](./tools.md) taught you the instruments. This is the judgment that sits on top: *how you move* when the UI is doing something it shouldn't and someone is waiting. The throughline from concepts holds here too — a frontend is a projection of state onto a screen ([L04](./lessons/L04-state-as-single-source-of-truth.md)) — so nearly every bug is one of a few characteristic ways that projection breaks. Learn the taxonomy and half your debugging becomes pattern-matching.

---

## How this layer fails

Frontend has its own failure physiology. These are the modes that recur, specific to *this* layer — the browser, the main thread, the DOM, the state-to-pixels projection:

**State drift — the master failure.** The same fact lives in two places and they disagree ([L04](./lessons/L04-state-as-single-source-of-truth.md)): the variable says logged-in, the header still shows "Sign in." The UI is a *copy* of the truth instead of a *derivation* of it, and the copy went stale. This is the single most common frontend bug, and most others are special cases of it.

**Stale closure / captured-value bugs.** A handler or effect closed over a value from an earlier render and keeps using that frozen snapshot while the world moved on ([L03](./lessons/L03-the-client-event-loop.md), [L05](./lessons/L05-declarative-ui-and-reconciliation.md)). The count logs `0` forever; the "latest" value is anything but. It's state drift born from JavaScript's closure semantics meeting a re-rendering runtime.

**Identity and key bugs.** The reconciler ([L05](./lessons/L05-declarative-ui-and-reconciliation.md)) reused a DOM node it should have recreated, or recreated one it should have reused, because item *identity* was wrong — usually array index as key. Symptom: input focus, checkbox state, or animation attaches to the wrong row after a reorder. The data is perfect; the *node identity* is the bug.

**Main-thread starvation.** Long synchronous JS ([L03](./lessons/L03-the-client-event-loop.md)) blocks rendering and input — the page freezes, clicks queue up and then all fire, the spinner stops spinning *because the thread that animates it is busy*. Nothing is "broken"; the single thread is simply monopolized.

**Pipeline-cost jank.** A change enters the render pipeline at an expensive stage ([L02](./lessons/L02-the-render-pipeline.md)) — animating geometry instead of `transform`, or layout thrashing in a loop — and blows the 16.7ms frame budget. Visually identical to a cheap version, mechanically far heavier.

**Server-cache / async-truth bugs.** The remote truth is stale, arrived out of order, or was conflated with client state ([L06](./lessons/L06-data-flow-and-server-state.md)): a slow request resolves *after* a fast one and clobbers newer data; a loading state never clears; optimistic UI and server response fight. Distributed-systems problems wearing a UI costume.

**Persistent-state ghosts.** localStorage, a cookie, an IndexedDB row, or a service worker cache holds state that outlives the code's assumptions — stale token, cached old bundle, offline data that never invalidated. The code is correct for the state it *expects*; the browser handed it state from last week.

**Platform-contract breaks.** A control built from `<div>`s ([L09](./lessons/L09-accessibility-and-the-platform-contract.md)) looks right and works with a mouse but is invisible to keyboard and screen reader. It "works" for everyone who tests the way it broke.

**Environment-shear bugs.** It works on your machine and fails on theirs because something differs — device pixel ratio, viewport, a slow network exposing a race that a fast one hid, a browser engine's quirk, an ad-blocker eating a request. The code is identical; the *substrate* isn't.

---

## The triage sequence

The first fifteen minutes decide whether you spend an hour or a day. Move in this order, and the order is not arbitrary — each step either localizes the fault or rules out a whole class, cheapest and highest-yield first.

**First: reproduce it deterministically, and read the console.** You cannot fix what you can't trigger on command. Nail down the exact steps, state, and environment that make it happen — and the ones that *don't*, because the difference is a clue. While you're there, read the Console top-to-bottom: the *first* error often is the whole diagnosis, and a framework warning ([L05](./lessons/L05-declarative-ui-and-reconciliation.md)) may hand you the answer for free. Why first: an intermittent bug you can't reproduce is a research project, not a debugging session, and everything downstream assumes you can re-trigger at will.

**Second: classify the symptom into the taxonomy.** Is this *wrong pixels* (layout/style), *wrong data* (state or server), *wrong timing* (jank/freeze/race), or *wrong for some users* (environment/persistent state)? This single classification decides which instrument you open ([tools](./tools.md) — Choosing under pressure) and prevents the junior mistake of opening whichever panel is already visible. Why second: it costs thirty seconds and saves you from debugging the network when the bug is in the cache.

**Third: locate the boundary — is truth wrong, or is its projection wrong?** This is the frontend master-question. Check the *source state* directly (framework devtools, or log the authoritative value): is the underlying data correct? If the state is right but the screen is wrong, the bug is in the projection — reconciliation, rendering, CSS ([L02](./lessons/L02-the-render-pipeline.md), [L05](./lessons/L05-declarative-ui-and-reconciliation.md)). If the state itself is wrong, the bug is upstream — in your logic, a stale closure, or the server ([L04](./lessons/L04-state-as-single-source-of-truth.md), [L06](./lessons/L06-data-flow-and-server-state.md)), and no amount of staring at the DOM will help. Why third, and why it matters most: half of all frontend debugging time is wasted on the wrong side of this line — people fix the render when the state was rotten, or rewrite the logic when the data was fine and only the display drifted.

Only after these three do you dive. The dive is cheap once you know *which side of the projection* and *which class of failure* you're in; expensive and aimless before.

---

## Localizing the fault

The core skill is bisection — cutting the search space in half with each probe. Frontend gives you specific cuts most engineers never learn to make:

**Cut on the state/projection boundary.** The highest-value bisection in the whole domain (triage step three). One probe — read the source state — tells you whether the entire bug lives upstream (logic/data) or downstream (render/DOM/CSS). It halves the codebase in one look.

**Cut on the network boundary.** For any data bug, one look at the raw response ([tools](./tools.md), Network) partitions the world: correct bytes on the wire means the client is the culprit; wrong or missing bytes means the bug is server-side or in the request. You never debug both sides at once.

**Cut in time with the Performance recording.** For jank, the flame chart ([L02](./lessons/L02-the-render-pipeline.md)) is a bisection in the time domain: the longest bar *is* the cost, and its stack tells you what enqueued it. You don't search the code for slowness; the recording points at the line.

**Cut by disabling — the binary search on cause.** Comment out half the component tree, or half the effects, or toggle off a feature flag, and see if the bug survives. It survives → it's in the half you kept. Git bisect does the same across *time*: the commit that introduced it is found in log-n builds, not by reading every diff.

**Cut on the environment.** Reproduce in a clean profile / incognito. Survives → it's in the code. Vanishes → it's persistent state or an extension ([tools](./tools.md), Application/Storage). Throttle the network: a bug that only appears slow is a race the fast path was hiding.

**Cut the tree with binary elimination of nodes.** For a mysterious layout or a leak, delete DOM subtrees (or components) by halves in the live Inspector until the symptom flips. The remaining minimal subtree is your repro, often three nodes instead of three hundred.

The discipline underneath all of them: *change one thing, observe, keep the half that still fails.* Never change two variables between observations — you'll learn nothing from the result.

---

## The hard bugs

The nightmares — the ones that eat afternoons. Each has a signature and a cornering technique.

**The race that only loses sometimes (out-of-order async).** Two requests in flight ([L06](./lessons/L06-data-flow-and-server-state.md)); the slower one resolves last and overwrites fresher data, or a component unmounts before its fetch returns and writes into the void. Reproduces one time in ten because it depends on network timing. *How you corner it:* stop trying to catch it live — *induce* it. Throttle the network hard and add artificial delay to one path so the losing order becomes the *reliable* order; now the heisenbug is deterministic. The fix is almost always to make responses ignorable — tie each response to the request that asked for it and drop any that's been superseded, so late arrivals can't clobber. Reasoning: you can't fix a race by staring; you fix it by making the bad ordering happen every time, then closing the window.

**The stale closure (the value that's frozen in the past).** A callback logs or uses a value that's forever the initial one, no matter what the user does ([L03](./lessons/L03-the-client-event-loop.md), [L05](./lessons/L05-declarative-ui-and-reconciliation.md)). Maddening because the code *looks* like it reads the current value. *How you corner it:* log the value together with a render marker and watch it — if the value never updates while renders do, the closure captured an old snapshot. The tell is a handler or effect created once but expected to see fresh state. Reasoning: the bug isn't in your logic, it's in *when the function was created and what it captured*; make the capture visible and it collapses.

**The prod-only / hydration bug.** Perfect in development, broken in production — or the server-rendered markup and the client's first render disagree and the UI flickers or mis-wires ([L05](./lessons/L05-declarative-ui-and-reconciliation.md)). Why prod-only: minification, different build flags, real latency, or server/client environment differences that dev hides. *How you corner it:* first make prod legible — source maps ([tools](./tools.md), Setup) so the stack trace names real code. Then narrow to what *differs* between the environments: a value that's different on server vs client (a date, a random id, a browser-only API touched during render) is the usual hydration culprit. Reasoning: a bug that only exists in one environment *is* the diff between environments — find the diff, find the bug.

**The leak that grows all day.** The tab is fine for an hour, then sluggish, then unusable. A listener, closure, or subscription outlived the element it captured ([tools](./tools.md), Memory), so detached DOM nodes pile up. *How you corner it:* comparative heap snapshots around a should-be-neutral cycle (open/close, navigate away/back); the objects that survive a cycle they shouldn't — especially detached DOM nodes — are the leak, and their retaining path names the culprit. Reasoning: leaks are invisible in any single moment; only the *diff across a cycle* reveals what fails to be released.

**The layout thrash / jank that isn't your slow code.** An interaction stutters even though your logic is trivial ([L02](./lessons/L02-the-render-pipeline.md)). The cost is interleaved DOM writes and layout reads forcing synchronous layout every iteration, or animating a geometry property. *How you corner it:* record it and read the Performance flame chart — a picket-fence of purple Layout bars is thrashing; a full-pipeline stack per frame during an animation is a geometry property that should be a `transform`. Reasoning: the cost is in the *browser's* work, not your call stack, so reading the code tells you nothing and reading the pipeline tells you everything.

---

## False trails

Symptoms that reliably point people at the wrong cause. Knowing them saves the hour you'd have spent digging in the empty direction.

**"The number/state is wrong, so my calculation is wrong."** Usually the calculation is *right* and the render is stale — a missed re-render, a stale closure, or a value derived from an old snapshot ([L04](./lessons/L04-state-as-single-source-of-truth.md)). Check whether the *source state* is correct before you touch the logic; the drift is downstream more often than not.

**"It's slow, so the code is heavy."** Frequently the code is fine and the browser is doing hidden work — layout thrashing or a geometry animation ([L02](./lessons/L02-the-render-pipeline.md)) — or the app is fine and one late-starting request stalls first paint ([L06](./lessons/L06-data-flow-and-server-state.md)). Record before you refactor; the cost is rarely where the code looks heaviest.

**"It re-renders, so re-rendering is the problem."** Re-renders are usually cheap and correct; the reconciler's whole point is that describing UI often costs little ([L05](./lessons/L05-declarative-ui-and-reconciliation.md)). Chasing render counts can waste a day optimizing work that never mattered. Profile whether the render is actually on the interaction's critical path before you memoize everything.

**"It works in incognito, so it's a caching bug in my code."** More often it's *persistent state or an extension* differing between profiles ([tools](./tools.md), Application/Storage) — a stale service worker, an old token, an ad-blocker eating a request. The difference is the environment, not your cache logic.

**"It's broken on their machine, so it's their machine."** Environment shear is a real cause, but "works on mine" usually means your machine is *hiding* the bug (fast network masking a race, high-end device masking jank), not that theirs is defective. Reproduce under their conditions — throttle, resize, clean profile — before you blame the client.

**"The console is clean, so the JavaScript is fine."** Silent failures leave no trace ([tools](./tools.md), Console blind spot): an unhandled rejection, a correctly-computed value that never rendered, a swallowed error. Absence of red is not presence of correctness.

---

## When to stop debugging

The staff-level judgment isn't *how* to root-cause — it's *when to stop* root-causing and stabilize instead. Users hurting now outrank your curiosity about why.

**Stop and stabilize when the bleeding outweighs the understanding.** If the bug is actively harming users — a broken checkout, a data-losing form, a white screen — your job flips from *diagnose* to *mitigate*. The order is: stop the harm first, understand later. A staff engineer feels the pull to find the root cause and *overrides it* when users are down, because a correct root-cause an hour from now is worth less than a stopped bleed now.

**Reach for the fastest safe mitigation.** Roll back the deploy that introduced it (git bisect already told you which one). Toggle off the feature flag. Ship the narrow, ugly guard that stops the crash even though it doesn't explain it. Clear or version the poisoned cache. These are not defeats; choosing the boring reversible fix over the elegant understood one, *under fire*, is the senior move. The elegant fix comes after, when no one is hurting.

**But preserve the evidence while you stabilize** — this is the part juniors skip and regret. Before you roll back or clear that stale storage, *capture the state*: save the failing session's console output and error reports, export the Performance recording or heap snapshot, screenshot the broken DOM, note the exact repro and environment, grab the offending cached payload. A rollback that erases the only reproduction turns a solved-tomorrow bug into an unsolvable ghost that returns next month with no trace. The discipline: mitigation and forensics are two hands of the same move — stop the harm *and* bottle a sample of it, in that order but without dropping either.

**Know the difference between mitigated and fixed, and say so.** After you roll back, the bug is *contained*, not *resolved* — the root cause still lives in the branch. Staff engineers are explicit about this so the team doesn't mistake a quiet dashboard for a solved problem, and so the real fix gets scheduled with the evidence you preserved rather than forgotten because the pain stopped.

The whole judgment compresses to: *when users are hurting, the incident is not the time to satisfy your curiosity — stabilize first, preserve a sample, understand after.* That inversion of instinct is most of what separates staff-level incident work from heroic-but-costly debugging.

---

## See also

- [Tools](./tools.md) — the instrument panel this playbook wields.
- [Concepts ladder](./concepts.md) — the failure modes here are just the machinery from concepts breaking.
- [../debugging/_index.md](../debugging/_index.md) — the general systematic-debugging discipline these frontend techniques specialize.
- [../web-performance/_index.md](../web-performance/_index.md) — deeper on the jank, budgets, and metrics behind the timing bugs.
- [../accessibility/_index.md](../accessibility/_index.md) — the full treatment of the platform-contract failures ([L09](./lessons/L09-accessibility-and-the-platform-contract.md)).
