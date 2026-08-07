# View Transitions & scroll-driven animations

> The browser already knows where an element was and where it needs to go — the View Transitions API lets you hand that problem to the compositor instead of writing a single line of animation JavaScript.

## Intuition

Imagine a movie editor with two stills: a wide shot of a card in a grid, and a close-up of the same image as a hero banner. A dissolve between them looks cheap. A **morph** — the card growing and repositioning until it _is_ the hero — feels native. That morph is exactly what a filmmaker would rotoscope by hand. The View Transitions API hands it to the browser automatically.

The browser's contract: you tell it which element is "the same thing" in both views by giving it a name (`view-transition-name`). When a transition fires, the browser photographs the old position, renders the new DOM, photographs the new position, and then plays an animation between the two screenshots on the compositor thread. No layout thrash, no JavaScript RAF loop — just CSS interpolation between two captured images.

## What's actually happening

**`document.startViewTransition(callback)`** is the entry point. It accepts a callback — anything that changes the DOM. The browser does this in six steps:

1. **Capture old state** — screenshot every element that has a `view-transition-name`, plus the full page as the root.
2. **Invoke your callback** — this is where React re-renders, route changes, whatever.
3. **Capture new state** — same elements, new geometry.
4. **Create pseudo-elements** — each named element gets `::view-transition-old(name)` and `::view-transition-new(name)` overlaid at the old position.
5. **Animate** — by default the browser crossfades old→new and interpolates position/size via the `FLIP` technique internally. You can override with any CSS animation on the pseudo-elements.
6. **Tear down** — pseudo-elements are removed; the real new DOM is visible.

The **root** group (`::view-transition-old(root)` / `::view-transition-new(root)`) is the whole page as a flat image. Unnamed elements are part of that flat crossfade. Named elements animate _independently_, which is why a card can morph while the rest of the page fades.

**Scroll-driven animations** (CSS Scroll Timeline — draft spec) drive animation progress with scroll position rather than time. The simpler vanilla version — reading `scrollTop / (scrollHeight - clientHeight)` in a passive scroll listener and writing a CSS width — achieves the same result without the draft spec, and it runs on the main thread without jank because the write only triggers a style recalculation, not layout.

**Progressive enhancement** is baked in: `'startViewTransition' in document` tells you whether the API exists. When it does not, the same callback runs synchronously — your app works identically; it just does not morph.

## Walkthrough

The demo simulates a magazine-style SPA with three articles. There are two views: a card grid and a detail page.

**Grid view** — three article cards, each with a colored hero band and a title. Clicking a card calls `startVT(callback)`, which wraps `document.startViewTransition`. Inside, React state flips from `'grid'` to `'detail'` and sets the active article.

**Named elements** — the hero band and title of the _active_ article carry `style={{ viewTransitionName: '...' }}`. When you click another card, the transition fires before the active ID updates, so the browser captures the outgoing card's band as `::view-transition-old(hero-band)`, then finds the detail-view band as `::view-transition-new(hero-band)` and morphs between them. The element that carries the name does not need to be the _same_ DOM node — just the same logical name in old and new views.

**Transition type toggle** — "Morph" uses the browser's default FLIP-based crossfade. "Slide" injects CSS keyframes onto `::view-transition-old(root)` and `::view-transition-new(root)` to slide the whole page, the way a native app slides between screens. Switching between them shows how the same API produces completely different motion by changing only CSS.

**Detail view** — the article text is a scrollable container. A `useScrollProgress` hook attaches a passive `scroll` listener to the container, computes `scrollTop / (scrollHeight - clientHeight)`, and stores it in state. The progress bar is a `<div>` whose `width` style mirrors that value. This is the scroll-driven pattern without the draft CSS spec: no Scroll Timeline, just a reactive read that is always available.

**Prev / Next navigation** — navigating between articles while in detail view fires another `startVT`, morphing from the current hero band to the next. The scroll position resets because the container re-mounts.

**Fallback** — if `startViewTransition` is absent (Firefox pre-126, Safari pre-18), `startVT` calls the callback directly. The Framer Motion `AnimatePresence` fade on the outer view provides a baseline transition even without the API.

**Edge cases to notice:** the `view-transition-name` attribute must be unique per frame — if two elements share a name simultaneously the browser skips that group. This is why the name is only applied to the _active_ article in the grid, not to all three cards at once.

## Tools

- **`document.startViewTransition`** — the entry point for the View Transitions API; call it wrapping any DOM-mutating callback to get automatic crossfade/morph between old and new states.
- **`view-transition-name` CSS property** — names an element so it morphs independently of the root crossfade; must be unique per rendered frame or the browser skips that group.
- **`::view-transition-old(name)` / `::view-transition-new(name)` pseudo-elements** — attach custom CSS keyframes here to override the default crossfade with any animation; the "Slide" mode in this PoC targets `::view-transition-old(root)` and `::view-transition-new(root)`.
- **Chrome DevTools → Animations panel** — pause and scrub captured view transitions; use it to inspect morph timing and identify which elements are in which group.
- **Chrome DevTools → Layers panel** — shows which elements were promoted to compositor layers during the transition; open it when a transition produces unexpected paint or flicker.
- **Chrome DevTools → Performance panel** — record while triggering a transition; "View Transitions" track appears in Chrome 117+; use it to measure transition duration and find frames dropped.
- **`'startViewTransition' in document`** — feature-detect before calling; always provide the same callback as a synchronous fallback so the app works in every browser.
- **Passive scroll listeners** — `addEventListener('scroll', handler, { passive: true })` lets the browser run the listener off the critical path; essential for the scroll-progress pattern so scrolling never blocks input.
- **CSS `scroll-animation-timeline` / `@scroll-timeline`** — the draft spec that lets you drive any animation with scroll position declaratively in CSS, without a JS listener; available behind a flag in Chrome; use it when the animation is purely visual and you want zero JS.
