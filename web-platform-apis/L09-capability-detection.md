# Platform Capability Strategy

> The browser platform is not a monolith — it is a negotiation between what you need, what browsers support today, and what you can enforce at the edge; a principal engineer turns that negotiation into a durable org-wide policy.

## Intuition

Think of the Web Platform as a hardware store that stocks different items in different branches. The flagship downtown store (Chrome Canary) carries everything. The suburban branch (Safari 16) is missing a few aisles. The rural outpost (older Firefox) only has the basics. A good architect doesn't design a store that only works downtown — they write a shopping list that says "get the good stuff if it's there, substitute X if not, and skip the feature entirely if neither is available." That shopping list is **feature detection**. The loading dock policy — what's allowed through the back door — is the **security header layer**.

## What's actually happening

**Feature detection, not browser sniffing.** The correct pattern is always `'api' in window` (or `typeof API !== 'undefined'`), never `navigator.userAgent.includes('Chrome')`. UA strings are unreliable, spoofed, and don't tell you whether a *specific version* has the feature. Probing the object directly tells you the truth, right now, in the tab that's running.

**Three-tier degradation.** Every capability sits on one of three rungs:

1. **Native** — the API exists and can be used as-is. Zero extra cost.
2. **Polyfill / vendor-prefix** — a partial implementation exists (an older API, a vendor-prefixed form, or a JS shim). You load the polyfill only when needed, not for everyone.
3. **Unavailable** — nothing works. You either omit the feature or show a graceful message. You never crash the app.

**Origin Trials.** Between "experimental" and "stable" the browser ships features behind an *Origin Trial* — you register your origin at [developer.chrome.com/origintrials](https://developer.chrome.com/origintrials) and get a token you embed as a `<meta>` tag or `Origin-Trial` header. The feature turns on for that origin only, in production, without a flag. It's how you run real-world experiments on cutting-edge APIs before they're GA.

**Security / perf headers as policy.** Some advanced APIs are gated behind HTTP headers the server must send — they are not opt-in at the JS level. `SharedArrayBuffer` (and thus multi-threaded Atomics) requires both `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp`. Without these, `window.crossOriginIsolated` is `false` and the SAB constructor throws. A principal engineer encodes these as CDN defaults — teams opt *out* with justification, not opt *in* by remembering.

**`window.crossOriginIsolated`** is the single boolean that tells you whether COOP + COEP are both active. Always check it before reaching for `SharedArrayBuffer` or high-resolution timers.

## Walkthrough

The demo has two panels: a **capability registry** and a **policy header table**.

**Capability registry.** Five APIs are probed in order:

- *View Transitions API* — `'startViewTransition' in document`. Native in Chrome 111+, absent in Firefox and older Safari. Fallback: instant swap. Polyfill: `@view-transitions-polyfill`.
- *Compression Streams* — `typeof CompressionStream !== 'undefined'`. Available natively in Chromium and Firefox. The demo actually compresses a 1 250-byte string via a `WritableStream` + `ReadableStream` pipeline and reports the gzip savings — you see a real byte-count delta.
- *File System Access API* — `'showOpenFilePicker' in window`. Only Chromium-based browsers. First fallback: `<input webkitdirectory>`. Second fallback: `FileReader` only (no save-back).
- *Navigation API* — `'navigation' in window`. Chrome 102+. Fallback: `history.pushState`, which lacks interception of external links and back/forward navigations.
- *Scheduler API (postTask)* — `'scheduler' in window && typeof scheduler.postTask === 'function'`. Chrome 94+. Fallback: `queueMicrotask` for high-priority, `setTimeout(fn, 0)` for background — neither carries priority semantics.

Each card shows the badge (`native` / `polyfill` / `unavailable`) computed live by `detect()` and `detectFallback()`, then a **Run** button that executes the demo closure and streams log lines into the card's console area. The Compression Streams demo is genuinely async — it pipelines through the Streams API and reports real numbers.

**Policy header table.** Lists six headers that belong in every org's edge config:

- `COOP` and `COEP` — the isolation pair that unlocks `SharedArrayBuffer`.
- `CSP` — blocks XSS by restricting script sources. The key smell is `'unsafe-inline'` in the value.
- `Permissions-Policy` — explicitly denies camera, microphone, and geolocation that this app doesn't use. The principle: claim only what you need.
- `Cache-Control: immutable` — hashed static assets can be cached for a year with no revalidation cost.
- `Vary: Accept-Encoding` — ensures compressed and uncompressed responses aren't served interchangeably by intermediate caches.

Each row in the table is marked **required** (green) or **recommended** (amber), matching real policy tiers used in security programs.

**Live isolation check.** Below the table, the demo reads `window.crossOriginIsolated` and `typeof SharedArrayBuffer` from the current page context and displays them in a monospace readout. If the PoC shell doesn't set COOP/COEP headers, you'll see `false` — which is itself the teaching moment: the header, not the JS, is the gatekeeper.

## Tools

- **`'api' in window` / `typeof API`** — the only correct feature detection idiom; UA sniffing is always wrong.
- **`window.crossOriginIsolated`** — the definitive check for whether COOP + COEP are active; look here before using SharedArrayBuffer or high-resolution `performance.now()`.
- **Origin Trials (developer.chrome.com/origintrials)** — register your origin to test pre-GA APIs in production without a browser flag; embed the token in a `<meta>` or `Origin-Trial` response header.
- **`CompressionStream` / `DecompressionStream`** — native gzip/deflate in the browser via the Streams API; replaces pako or WASM zlib in modern targets.
- **`document.startViewTransition()`** — animated in-page transitions; check before calling, polyfill or instant-swap otherwise.
- **`scheduler.postTask(fn, { priority })`** — priority-aware async task scheduling; fall back to `queueMicrotask` + `setTimeout`.
- **`window.navigation`** — modern SPA navigation intercept; fall back to `history.pushState`.
- **DevTools → Application → Frames** — inspect which COOP/COEP/CSP headers are active and whether the frame is cross-origin isolated.
- **DevTools → Network → Response Headers** — verify that your CDN/edge is actually sending the policy headers you configured.
- **DevTools → Security panel** — shows origin isolation status and certificate chain; the fastest way to confirm COOP + COEP are in effect.
- **`report-to` / `Content-Security-Policy-Report-Only`** — ship CSP in report-only mode first to collect violations before enforcing; use a reporting endpoint (e.g. Sentry) to triage.
- **Bundler `browserslist`** — source of truth for which browsers you target; drives polyfill injection via `core-js`/`babel-preset-env` so you only ship shims where actually needed.
