# Source maps & polyfills

> A prod build's two invisible safety nets: source maps let your error tracker show *real* code even after minification, and polyfills let your modern JS run on older browsers — but only if you target them precisely.

## Intuition

**Source maps** are like a bilingual dictionary kept in a locked room. You publish a translated (minified) book to the world, and whenever an error is reported you look up the mangled word in the dictionary and see the original. The dictionary lives in the locked room — users never see it, but your error tracker can look things up on your behalf.

**Polyfills** are like a hardware adapter. You write code for a modern socket shape (`Array.prototype.at()`), and for older devices that only have the old socket shape the polyfill plugs in a converter. You want *only the adapters the destination country actually needs*, not a bag of every adapter ever made — that is what browserslist + `useBuiltIns: 'usage'` gets you.

## What's actually happening

### Source maps

A source map is a JSON file (`.js.map`) containing a [VLQ-encoded](https://docs.google.com/document/d/1U1RGAehQwRypUTovF1KRlpiOFze0b-_2gc6fAH0KY0k/edit) mapping: every character offset in the minified output maps back to a file name, line, and column in the original source. The bundler emits it alongside the bundle.

There are four production-relevant modes (the `build.sourcemap` key in Vite):

| Mode | How it lands | Source exposed to users? | Error trackers can use it? |
|---|---|---|---|
| `false` | Not generated | No | No |
| `"inline"` | Base64 tail of the JS bundle | Yes — anyone can decode | Yes |
| `true` | Separate `.map` file, linked via `//# sourceMappingURL` | Yes — publicly served | Yes |
| `"hidden"` | Separate `.map` file, **no** `sourceMappingURL` comment | No — not linked | Yes — if you upload it |

The prod-safe pattern is `"hidden"`: generate the map, upload it to your error tracker in CI, delete or never deploy it to the CDN. Sentry, Datadog, and Rollbar all accept an upload step and symbolicate server-side.

### Polyfills

A polyfill is a JavaScript implementation of a native feature, shipped only to browsers that lack the real thing. The machinery has three parts:

1. **`core-js`** — the polyfill library. Contains implementations of every modern JS built-in (`Promise.any`, `Array.at`, `structuredClone`, …). You never `import` them manually.
2. **`@babel/preset-env`** — the Babel preset that reads your browserslist target and, when `useBuiltIns: 'usage'` is set, automatically injects the exact `core-js` imports each file needs based on the APIs it calls.
3. **Browserslist** (`.browserslistrc` or `package.json "browserslist"`) — the query that defines your target browser matrix. `last 2 years` vs `> 0.5%, not dead` vs `defaults, ie 11` each produces a very different set of required polyfills.

The crucial detail: `useBuiltIns: 'usage'` (not `'entry'`) scans your actual source code and injects only the polyfills for APIs you call, filtered to browsers that lack those APIs. A tighter browserslist target means fewer injected polyfills and a smaller bundle.

## Walkthrough

The demo has three interactive panels.

**Source map mode selector** — four buttons, one per mode. Selecting each shows the bundle overhead (in KB), whether the source is publicly accessible, whether DevTools can read it, and the production-safe recommendation. The "hidden" mode surfaces the CI upload command for Sentry — the pattern you would use in every serious prod deployment.

**Browserslist preset** — four common queries from narrowest (`last 1 year`) to widest (`defaults, ie 11`). Switching presets immediately updates the polyfill list and the estimated KB overhead bar. At `last 1 year` every polyfill in the demo is already native — zero overhead. At `defaults, ie 11` all five are injected. This makes the cost of supporting old browsers tangible.

**Polyfill cards** split into two columns: "Injected" (amber) and "Not needed — native in target" (green). Clicking any polyfill expands a detail row showing what the API does, the exact `core-js` import path Babel would add, which old browser versions need it, and which versions have it natively. Switching the browserslist preset animates items between columns.

**Config snippet** at the bottom regenerates as you change selections — a realistic `vite.config.ts` + `.browserslistrc` + `babel.config.js` pair reflecting your current choices.

The key insight the demo reveals: choosing `last 1 year` as your browserslist drops all five polyfills; choosing `ie 11` adds them all back and ~9 KB. Every team's browser support policy is a bundle-size decision, not just a feature decision.

## Tools

- **`core-js`** — the polyfill library; provides implementations of modern JS built-ins; referenced by `@babel/preset-env` automatically when you set `useBuiltIns: 'usage'`.
- **`@babel/preset-env`** — transforms modern syntax and injects polyfills for the features your code uses, targeting only browsers that need them; used via `@vitejs/plugin-legacy` in Vite projects.
- **`@vitejs/plugin-legacy`** — the Vite plugin that wires Babel + core-js together and generates a `<script type="module">` / `<script nomodule>` split for truly old browsers.
- **Browserslist** — the query language for defining your browser matrix; lives in `.browserslistrc` or `package.json`; consumed by `@babel/preset-env`, Autoprefixer, and other tools; use `npx browserslist` to see which real browser versions your query resolves to.
- **`npx browserslist`** — run in your project root to enumerate every browser version the current `.browserslistrc` matches; use it to verify your target before checking bundle size.
- **`vite build --sourcemap hidden`** (or `build.sourcemap: "hidden"` in config) — the prod-safe source map flag; emits `.map` files without linking them in the bundle.
- **`sentry-cli sourcemaps upload ./dist`** — the CI step that ships `.map` files to Sentry so it can re-symbolicate minified stack traces; run this after build, before or after CDN deploy.
- **Chrome DevTools → Sources panel** — drag a `.map` file onto DevTools (or load it inline) to see the original source; use this to verify your map was generated correctly during development.
- **Chrome DevTools → Network panel → JS file → Response** — check whether `//# sourceMappingURL` appears at the bottom of the minified bundle; if it does, the map URL is public; if not, the map is hidden.
- **`webpack-bundle-analyzer` / `rollup-plugin-visualizer`** — treemap of your bundle contents; use after a polyfill change to confirm the expected entries appeared or disappeared.
- **`source-map-explorer`** — runs on a built `.js` + `.js.map` pair and shows which original files contributed how many bytes to the minified output; use it when a bundle is larger than expected to find the culprit.
