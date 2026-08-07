# Tables and Data Grids: Tools

> The staff engineer's instrument panel for a data grid — the small set of instruments that turn "the table feels slow" and "select-all did the wrong thing" from opinions into measurements.

A data grid fails in a very particular way: it looks fine in the demo with fifty rows and falls over the moment real data, real users, and real network latency arrive. The instruments below exist to catch that gap before your users do. None of them is exotic — they ship in your browser, your test runner, and your framework devtools. What separates a staff engineer is knowing *which* instrument answers *which* question, and having them wired up **before** the incident, not scrambling to add logging while the on-call channel fills up.

This domain has three axes that each need their own instrument: **rendering** (does the DOM stay small and the frame budget intact under 100k rows?), **data flow** (is the client sending the right server request, and reconciling responses without races?), and **correctness of the model** (does selection-as-a-query, URL state, and inline-edit dirty-state actually hold?). A tool that's great on one axis is blind on the others — the Performance panel will never tell you your select-all query is wrong, and a network log will never tell you why scroll drops to 12fps.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| **Chrome DevTools — Performance panel** | Why is scrolling janky? Where is the frame budget going — layout, paint, scripting? | Any "the grid stutters / freezes" report; verifying virtualization actually bounds the DOM. |
| **DevTools — Elements + node count** | Is windowing real? How many `tr` nodes are actually mounted right now? | Confirming virtualization renders a *bounded* window, not the whole dataset with `display:none`. |
| **React DevTools Profiler** (or your framework's) | Which component re-rendered, how often, and why? Is the sort/filter memo actually memoizing? | Typing-in-the-filter-box lag; re-render storms; suspected missing memoization. |
| **DevTools — Network panel** | What request did the grid actually send? Did responses arrive out of order? | Server-driven sort/filter/paging bugs; debounce and stale-response investigation. |
| **The URL bar + history** | Is table state serialized correctly and shareable? Does back/forward restore it? | Rung 6 state bugs — "my filtered view didn't survive reload / didn't paste right." |
| **Accessibility inspector + axe + a screen reader** | Can a keyboard and a screen reader use this grid? Does virtualization lie to the a11y tree? | Rung 9 work; roving focus, `aria-sort`, honest row/column counts. |
| **Playwright (or your E2E runner)** | Does the whole grid behave under a real browser at real row counts? | Regression-locking selection, pagination, edit-and-rollback, keyboard nav. |
| **A seeded large dataset / data generator** | What happens at 100k rows, not 50? | Before *every* performance claim — the demo dataset is a liar. |

---

## Core tools, deeply

### Chrome DevTools — the Performance panel

**What it is.** A flight recorder for a slice of time in the page: it captures the main thread frame by frame and shows you, per frame, how the 16.7ms budget (for 60fps) was spent — scripting, style recalculation, layout (reflow), paint, and compositing.

**How a staff engineer actually uses it.** Not by staring at the flame chart hoping for insight. You record a *specific* interaction — grab the scrollbar and drag through a 100k-row grid for three seconds — then you look for two things. First, the frame-rate track: are frames dropping, and do the long frames cluster during scroll or during data load? Second, you find one long frame and expand it. In a virtualization bug, you'll see enormous **Layout** and **Recalculate Style** bars that scale with total row count — the tell that the browser is reflowing nodes that shouldn't exist. In a re-render bug, the time is in **Scripting** (your framework reconciling), and the fix lives in memoization, not the DOM. That fork — layout-bound vs script-bound — is the single most useful read this tool gives you, because it points at two completely different rungs (windowing vs the memoized derived pipeline).

**One power move.** Enable CPU throttling (4x or 6x slowdown) before you record. Your dev machine hides jank that a mid-range laptop or a warehouse-floor tablet will feel hard. Staff engineers profile on a deliberately handicapped machine so the frame budget they're protecting is the *user's* budget, not their workstation's.

**Its blind spot.** It measures *time*, not *correctness*. A grid can hit a flawless 60fps while showing stale rows, a wrong selected-count, or a filtered view the URL can't reproduce. Performance is silent on every bug that isn't slowness.

### DevTools Elements — the node count

**What it is.** The live DOM tree. The instrument here is embarrassingly simple: count the rows actually mounted.

**How a staff engineer actually uses it.** After wiring virtualization (rung 4), you scroll to the middle of a 100k-row grid and check the count of rendered `tr` elements. It should be roughly *visible rows + overscan* — a few dozen — and it should stay flat as you scroll. If it climbs toward 100,000, your "virtualization" is a lie: you may be rendering everything and merely hiding off-screen rows with CSS, which pays the full layout cost and defeats the entire point. This is a ten-second check that catches a class of bug the Performance panel only hints at.

**One power move.** Watch the node count *while* scrolling. In a correct window it holds steady as content swaps; a slow leak upward means rows are being mounted but never unmounted — an overscan or recycling bug that will degrade the longer the user stays on the page.

**Its blind spot.** A bounded node count proves the DOM is small; it says nothing about whether the *right* rows are shown, whether their keys are stable, or whether the accessibility tree knows there are 100k rows behind the 30 mounted ones.

### React DevTools Profiler (or your framework's equivalent)

**What it is.** A component-level profiler that records which components rendered during an interaction, how long each took, and — crucially — *why* each rendered (props changed, state changed, parent rendered).

**How a staff engineer actually uses it.** The classic table pathology is: user types one character in the filter box, and the entire grid — every mounted row, every cell — re-renders, because the sort/filter pipeline recomputes and hands down fresh object identities. You record the keystroke, then read the "why did this render" data. If rows re-render on a keystroke that shouldn't touch them, your memoization boundary is in the wrong place or your comparator is producing new references every time. This tool turns "typing feels laggy" (rung 3's ceiling symptom) into a precise pointer at the exact component and the exact prop that broke memoization.

**One power move.** Use it to *validate* memoization after you add it, not just to find the problem. Record the same keystroke before and after: the "after" trace should show the untouched rows greyed out (did-not-render). If they still render, your `useMemo`/`memo` boundary isn't catching — verify, don't assume.

**Its blind spot.** It sees your component tree, not the network or the DOM's absolute node count. A grid that re-renders efficiently can still be janky because of layout thrash, and can still be *wrong* because of a bad server request.

### DevTools — Network panel

**What it is.** The log of every request the grid makes, with timing, order, payload, and response.

**How a staff engineer actually uses it.** Server-driven grids (rung 5) live or die on the request contract and on asynchrony. You watch the Network panel while you type in a filter and while you change sort rapidly. Two failure signatures jump out. First, **no debounce**: every keystroke fires a request — you'll see a stack of near-identical queries, most of them wasted. Second, **out-of-order responses**: you change sort A→B→C fast, and the panel shows request A *returning last*; if the grid then displays A's rows under sort C's header, you've confirmed the stale-response race the lesson warns about. Reading the actual serialized sort/filter spec in the request also catches the quiet bug where the UI shows one thing and sends another.

**One power move.** Throttle the network to a slow profile *and* keep "preserve log" on, then hammer the filter. Slow, preserved responses make the out-of-order race reproducible on demand instead of once-in-fifty-times in prod — you've turned a heisenbug into a stable repro.

**Its blind spot.** It shows what crossed the wire; it can't tell you whether your *reconciliation logic* ignored the stale one correctly, or whether the cached-server-state layer (rung 6) served the right entry. Seeing the requests is necessary but not sufficient — you still confirm the render.

### The URL bar and browser history

**What it is.** For a grid built to rung 6, the URL query string *is* the table's shareable state — the least glamorous but most load-bearing instrument for state bugs.

**How a staff engineer actually uses it.** You treat the URL as an assertion. Apply a sort, three filters, page 4, page-size 50 — then read the query string: is every non-default piece there, typed correctly, and are defaults *omitted* so the URL stays clean? Then run the three-part durability check that no other tool performs: (1) reload — does the exact view come back? (2) copy the URL into a fresh tab — does a coworker get the same view? (3) hit back/forward — does history restore prior views without spamming a new entry per keystroke? Each failure points at a distinct layer of the ephemeral/URL/cached-state model.

**One power move.** Diff the URL against the on-screen state after *every* interaction during testing. The moment they disagree — the grid shows a filter the URL doesn't encode, or vice versa — you've found the exact interaction where state and its serialization forked, which is far cheaper than reverse-engineering it from a "share didn't work" report.

**Its blind spot.** The URL only holds the *shareable* slice. It deliberately says nothing about ephemeral UI state (open menus, hover) or cached server rows — and conflating those three layers is itself the bug, so don't expect the URL to reflect state that was never meant to live there.

### Accessibility inspector, axe, and a real screen reader

**What it is.** Three complementary lenses: the browser's a11y inspector shows the accessibility tree (roles, names, states); axe (an automated auditor) flags rule violations; and an actual screen reader (VoiceOver, NVDA, JAWS) is the ground truth no automated tool replaces.

**How a staff engineer actually uses it.** The unique hazard of *this* domain is that virtualization lies to the accessibility tree exactly as it lies to the DOM — only 30 rows are mounted, so a screen reader can announce "row 30 of 30" when the truth is 100,000. You use the inspector to confirm the grid exposes honest row/column counts despite windowing, that `aria-sort` reflects the real sort direction, and that roving focus keeps exactly one cell as the tab stop. Then you *actually turn on a screen reader and drive the grid by keyboard* — because axe can prove the attributes exist but only a real screen reader proves the experience is coherent.

**One power move.** Test keyboard navigation and screen-reader output at a large row count with virtualization on, not on the fifty-row demo. The bug you're hunting — windowing desyncing the a11y tree from reality — only appears when there are far more rows than mounted nodes.

**Its blind spot.** Automated auditors (axe) check rules, not comprehension: they'll pass a grid that is technically labeled but practically unusable. And none of these tools measures performance or data correctness — an accessible grid can still be slow and still be wrong.

### Playwright (or your E2E runner)

**What it is.** A real-browser automation harness that drives the grid the way a user would — click, type, scroll, keyboard — and asserts on what actually renders.

**How a staff engineer actually uses it.** Grid behavior is too stateful and cross-cutting for unit tests alone to protect. You lock the dangerous, easy-to-regress flows in E2E: select-all-matching-filter then bulk-action reports the *true* count; deep pagination doesn't drop or duplicate rows; inline edit → server rejects → optimistic value rolls back and dirty-state clears; keyboard cell navigation commits on Enter and cancels on Escape. These are the behaviors that quietly break during an unrelated refactor, and a human will never re-test all of them by hand.

**One power move.** Seed a large, deterministic dataset for the E2E run so the test exercises virtualization and server paging under realistic volume, and assert against selected-*count* and server-truth rather than against which rows happen to be on screen. A test that only checks visible rows will pass while the cross-page selection model is broken — the exact bug you most need caught.

**Its blind spot.** E2E proves behavior, not performance headroom or accessibility depth, and it's slow and flaky if overused. It tells you *that* something broke, rarely *why* — you'll still return to the Performance panel or the Profiler to localize the cause.

---

## Choosing under pressure

When something's wrong and people are watching, pick the instrument that matches the *symptom*, not the one you're most comfortable with.

- **"The grid is slow / janky when I scroll."** Performance panel first, with CPU throttling on. Read the long frame: **Layout/Style-bound → virtualization problem** (then confirm with the Elements node count); **Scripting-bound → re-render problem** (then confirm with the framework Profiler). Do not touch code until you know which fork you're on — the two fixes live in different rungs.

- **"The wrong data / stale data shows after I sort or filter."** Network panel first. Check for missing debounce (a pile of requests) and out-of-order responses (an earlier request returning last and winning). This is almost always the stale-response race from rung 5, not a rendering bug.

- **"My shared/bookmarked view didn't come back."** The URL bar first. Compare the query string to the on-screen state; run reload / fresh-tab / back-forward. The fork is between *serialization* (state isn't going into the URL correctly) and *hydration* (URL isn't rebuilding state on load).

- **"Select-all did the wrong thing / bulk action hit the wrong rows."** Not a rendering tool at all — reason about the *model* first (selection as filter + include/exclude), then reach for Playwright to reproduce it against the true count across unloaded pages. The Performance panel and DOM inspector are useless here; this is a correctness bug, and only a test that asserts on server-truth count will pin it.

---

## Setup that pays rent

The staff move is that the incident is not the time to start measuring. Instrument the grid *before* you need it:

- **Keep a seeded large dataset on tap.** A generator that produces 100k+ realistic rows on demand, wired into dev and E2E. Every performance claim you make on the fifty-row demo is worthless; the wall only appears at scale, so make scale one command away. This is the single highest-leverage thing to set up early.

- **Bake performance budgets into the pipeline.** Decide the numbers that must hold at 100k rows — bounded mounted-node count, a frame-budget target during scroll, a first-paint target — and assert them in CI (Lighthouse for page-level, an E2E timing/node-count assertion for the grid specifically) so a regression fails a build instead of a user's afternoon. Rung 10 calls these budgets; wire them in before rung 4's work can rot.

- **Make table state legible by construction.** If state is serialized to the URL from day one (rung 6), you get a free reproduction mechanism for *every* future bug: the reporter pastes the URL and you're looking at their exact view. A grid whose state lives only in memory forces you to reconstruct every bug from a vague description.

- **Add accessibility checks to CI early, and keep a screen reader installed.** Running axe in the E2E suite catches attribute-level regressions the moment they land — far cheaper than an accessibility audit finding them a quarter later. And keep a real screen reader one shortcut away, because the virtualization-lies-to-the-a11y-tree bug is invisible to every automated check.

- **Log the server request contract.** In server-driven mode, log the serialized sort/filter/page spec the client sends and the selection query a bulk action resolves against. When "select-all deleted too much" arrives, you want the exact query it ran in a log line, not a reconstruction from memory. The bulk-action blast radius is precisely the thing you cannot afford to guess about after the fact.

---

## See also

- [Concepts ladder](./concepts.md) — the ten rungs these tools serve.
- [Debugging at Staff Level](./debug.md) — the playbook that turns these instruments into a diagnosis.
- [Dictionary](./dictionary.md) — precise definitions of windowing, selection-as-query, and the state layers.
- Sibling guides: [Web Performance](../web-performance/_index.md) · [URL as State](../url-as-state/_index.md) · [Accessibility](../accessibility/_index.md) · [TanStack](../tanstack/_index.md)
