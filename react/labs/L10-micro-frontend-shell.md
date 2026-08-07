# Micro-frontend shell

> A shell app that composes two independently-deployed micro-frontends at runtime — each team ships and versions their slice independently, and the shell brokers routing, isolation, and perf budgets.

## Intuition

Think of an airport terminal. The terminal building (the **shell**) owns the entrance, the departure board, and the shared Wi-Fi. Each gate area (a **micro-frontend**) is run by a different airline: they choose their own seating layout, staff, and boarding process. The terminal doesn't know or care about the airline's internals — it just says "gate B7 is now open" and steps aside. Passengers (users) move seamlessly between gates without realizing they've crossed an organizational boundary.

That's the micro-frontend promise: one URL, multiple independently-deployed React apps, each owned by a separate team, composed invisibly by a thin shell that handles routing and shared protocol.

## What's actually happening

**The composition protocol** is what turns a collection of separately-deployed bundles into a single product.

Three pieces make it work:

1. **Remote manifest** — a JSON file (or Webpack/Vite Module Federation config) that the shell fetches at startup. It lists every available MFE: name, version, entry URL, and the perf budget it must satisfy. The shell trusts this manifest the way a package.json trusts npm — it's the contract.

2. **Dynamic module loading** — when the user navigates to `/catalog`, the shell does the equivalent of `import('https://catalog.cdn.example.com/remoteEntry.js')`. This is a *lazy, network-based* import. The catalog team can redeploy without the shell redeploying. Nothing is bundled together at build time — the join happens at runtime in the browser.

3. **Shared event bus** — MFEs must communicate without importing each other (that would couple them). A tiny pub/sub bus on `window` (or passed via React context from the shell) lets them exchange intent: `navigate:/checkout`, `cart:updated`, `user:signed-in`. Each MFE subscribes to what it cares about, ignores the rest.

**Perf budgets as gates** close the loop. An MFE that balloons in size degrades the whole product's loading experience, but without a formal rule, teams drift. The manifest declares `budgetKb` per MFE. The shell measures actual transfer size at load time and emits a `budget:violated` event if it's exceeded. In a real CI pipeline, this check runs on every PR — a bundle-size regression fails the build before it reaches production.

**Isolation** is what lets teams move independently. Each MFE renders inside its own React error boundary in the shell. If checkout crashes, catalog keeps working. Each MFE also owns its own router segment — the shell matches the prefix (`/catalog/*`) and hands the rest to the MFE, which manages its own subroutes internally.

## Walkthrough

The demo models the full composition lifecycle without a real server.

**The shell** renders a navigation bar with two routes: Catalog and Checkout. It also holds the event bus log on the right, which records every protocol event in order.

**The remote manifest** is the `MFE_REGISTRY` object — it declares each MFE's name, version, simulated load time, bundle size, and budget. In production this would be fetched from a manifest server; here it's inlined so the demo stays self-contained.

**Navigation**: click Catalog or Checkout in the shell nav. The shell checks the load state for that route. If the MFE hasn't been fetched yet (`idle`), it simulates a dynamic import — a spinner appears for the MFE's declared load time. Once "loaded," the MFE's component mounts and the shell emits `mfe:mounted` on the event bus.

**Budget enforcement**: the checkout MFE is deliberately over budget (82 kB against a 75 kB limit). When it loads, the shell emits `budget:violated` before `mfe:mounted`, and the viewport border turns amber to signal the violation. The budget bar below the viewport shows actual vs. budget size. Catalog is within budget and renders with a green border.

**Event bus log**: every event appears in the right panel — `navigate`, `budget:violated`, `mfe:mounted` — in real time, color-coded by type. This is the communication backbone that real MFEs use to stay decoupled. You can see the order: the shell always fires `navigate` first, then (if applicable) `budget:violated`, then `mfe:mounted`.

**Reset** clears all load state, returning every MFE to `idle`, so you can reload and observe the lifecycle again from scratch.

**Edge cases covered**:
- Switching routes before a previous MFE is done loading: each MFE tracks its own phase independently, so loading states don't clobber each other.
- Budget violation doesn't block mounting — it's a warning/gate signal. In CI it would be a hard stop; at runtime the shell still renders the MFE so the user isn't blocked.
- Switching back to a previously-loaded MFE skips the loading phase — the shell keeps the component mounted in its own error boundary and simply shows it. Real Module Federation caches the remote module the same way.

## Tools

- **React (state + effect)** — the shell uses `useState` for load phases per MFE and `useEffect` to trigger loading when a route becomes active. The MFEs themselves are ordinary React components — isolation comes from composition structure, not a special API.
- **Module Federation (Webpack 5 / Rsbuild / Vite Federation plugin)** — the production mechanism for runtime dynamic imports of separately-deployed bundles. Each remote exposes an `exposes` map; the shell consumes them via `remotes`. No bundler sees across the boundary.
- **`import()` (dynamic import)** — the native primitive Module Federation builds on. You can prototype MFE composition with plain dynamic imports before reaching for Module Federation; understand this first.
- **Shared event bus (`window.dispatchEvent` / `EventTarget`)** — how decoupled MFEs communicate without importing each other. Use a typed schema (e.g. Zod) for event payloads so teams have a typed contract.
- **React error boundaries** — wrap each MFE mount point. If `checkout-mfe` throws, the boundary catches it and renders a fallback, leaving the rest of the shell intact. Essential for production isolation.
- **Framer Motion** — `AnimatePresence` with `mode="wait"` transitions between the loading spinner and the mounted MFE, making route changes feel polished without layout shift.
- **Bundle analyzer (source-map-explorer / Webpack Bundle Analyzer / Vite's `rollup-plugin-visualizer`)** — use after every significant feature to check each MFE's actual size against its declared budget. Run as part of CI via a custom Rollup plugin or a `bundlewatch` check.
- **Chrome DevTools → Network panel** — filter by JS to watch each remote entry chunk load on navigation. The waterfall reveals whether shared dependencies (React, etc.) are being double-fetched because `shared` config in Module Federation is misconfigured.
- **Chrome DevTools → Application → Frames** — inspect each MFE's iframe origin (if using iframe isolation), or check module cache state when using script-tag remotes.
- **Lighthouse CI** — set per-route performance budgets as a CI gate; failing a budget on a PR blocks merge. Pair with `lhci autorun` in GitHub Actions.
- **Single-spa / qiankun / Bit** — higher-level orchestration frameworks built on the same primitives. Evaluate them when the number of MFEs exceeds what a hand-rolled shell can coordinate.
