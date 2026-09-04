# Astro

> Content-first meta-framework that renders components to HTML and ships **zero** client-side JavaScript until you opt one component in. **Concept guide:** [frontend-framework-selection](../frontend-framework-selection/_index.md) and [frontend-architecture-tradeoffs](../frontend-architecture-tradeoffs/_index.md) in the study-guides workspace.

## Meta-Framework Comparison

| | **Astro** | **Next.js** | **Nuxt** | **SvelteKit** | **Remix** | **TanStack Start** | **Qwik** | **Eleventy** | **Hugo** |
|---|---|---|---|---|---|---|---|---|---|
| **Default hydration posture** | **Zero JS** — renders to "just HTML & CSS, stripping out all client-side JavaScript automatically" | **Hydrates.** Layouts and pages default to Server Components, but the client still receives the React runtime and RSC payload, and Client Components hydrate | **Hydrates.** Universal rendering: "Vue.js takes control of the document… This is called Hydration" | **Hydrates.** Svelte app boots on the client | **Hydrates.** React app boots on the client | **Hydrates.** "Full-stack React framework" with full-document SSR | **Neither.** Resumability: "Qwik instead pauses execution on the server, and resumes execution on the client" | **No framework runtime** — build-time templates only | **No framework runtime** — build-time templates only |
| **Which direction you steer** | Opt **in**, per component | Opt **out** — leave `'use client'` off | Opt **out** — `ssr: false`, route rules, `<ClientOnly>` | Opt **out**, per page | Opt **out**, per document | Opt **out** | Nothing to opt into | You add your own `<script>` | You add your own `<script>` |
| **The mechanism** | `client:load`, `client:idle`, `client:visible`, `client:media`, `client:only` — plus `server:defer` for server islands | `'use client'`; once set, "all of its imports and the components it directly renders are included in the client bundle" | `ssr: false` globally or `'/admin/**': { ssr: false }` per route | `csr = false` — "Disabling CSR does not ship any JavaScript to the client"; also `ssr` and `prerender` | Don't render `<Scripts />` — "your app will still work like a traditional web app without JavaScript" | Router/loader configuration | Qwikloader fetches the chunk on interaction | n/a | n/a |
| **Granularity of the escape hatch** | Per **component** | Per **module graph** (and everything it pulls in) | Per route / per component wrapper | Per **page** | Per **document** (all or nothing) | Per route | Per **listener** | n/a | n/a |
| **Default output** | `output: 'static'` — prerendered at build; on-demand needs an adapter | Server-first, static/ISR per route | Universal (SSR) | Configurable per route | Server-rendered | SSR | SSR/SSG | Static | Static, "renders a complete site in seconds" |
| **UI language** | `.astro` + islands from the major UI frameworks | React | Vue | Svelte | React | React | Qwik JSX | Nunjucks / Liquid / MD / JS | Go templates |
| **Best fit** | Content, docs, marketing, commerce shells — with interactive islands | App-shaped products | App-shaped products | App-shaped products | Form/data-heavy apps that degrade gracefully | Type-safe router-first apps | Very large apps where TTI dominates | Pure content sites | Pure content sites, very large ones |

The row that matters is the first one. Everything below it is a consequence of which way the default points.

## SSG vs SSR vs ISR vs Islands vs Resumability

| | Definition | Example |
|---|---|---|
| **SSG (static)** | HTML is produced at build time and served as a file. Same bytes for everyone; no server compute per request. | Astro's default `output: 'static'`; Eleventy; Hugo; SvelteKit `prerender = true` |
| **SSR (on-demand)** | HTML is produced per request, so it can be customized per viewer. Needs a running server or an adapter. | Astro with an adapter; Next.js dynamic routes; Nuxt universal rendering |
| **ISR** | Static pages regenerated on a schedule or on demand after deploy — SSG's cost with SSR's freshness, at the price of serving a stale page until regeneration. | Next.js revalidation |
| **CSR (SPA)** | The server sends a near-empty shell; the browser downloads the framework and renders everything. Pre-JS HTML is essentially empty. | SvelteKit `ssr = false`; Astro's `client:only`; any classic SPA |
| **Islands (partial hydration)** | The page is static HTML; individually marked components hydrate independently. There is no surrounding app — no client root, no client router by default. | Astro `client:*` |
| **Server islands** | A cacheable static shell with small server-rendered holes that load in parallel, so personalization doesn't defeat caching of the whole page. | Astro `server:defer` |
| **Resumability** | No hydration pass at all: server execution state is serialized into the HTML and picked up on the client, with code fetched per interaction. | Qwik |

## Gotchas & Mental Model Traps

1. **"Astro is a static site generator, so it can't do dynamic."** — `output: 'static'` is the *default*, not the ceiling. Add an adapter and individual routes render on demand; `output: 'server'` flips the default the other way and you prerender the pages you choose. The docs' own advice is to stay in static mode "until you are sure that most or all of your pages will be rendered on demand."
2. **"An island is a page section."** — An island is a **component boundary**, and everything outside it is HTML with no JS at all. A production migration measured it: **171 content pages shipping zero `<script src>`**, a homepage at **61.5 KB gzipped versus 376.9 KB** for the equivalent single-page app, and **5,470 characters rendered before any JavaScript ran, versus 0**.
3. **That 5,470-character number is the SEO / AI-answer-engine number, not a performance number.** Crawlers and answer engines that don't execute JavaScript see whatever is in the HTML. With islands they see 5,470 characters of your actual argument; with the SPA they see an empty div and a script tag. Two identical-looking pages, one quotable and one invisible.
4. **"`client:visible` is the cheap directive."** — Every `client:*` directive ships the same bundle; they only change *when* it runs. `client:idle` and `client:visible` defer cost, they don't remove it. The only directive that reduces bytes is the one you didn't write.
5. **"`client:only` is `client:load` with fewer steps."** — `client:only` "skips HTML server rendering, and renders only on the client," so that subtree contributes **nothing** to the pre-JS HTML. Reach for it to dodge an SSR error and you have just deleted part of your own crawlable character count.
6. **Astro 7 ships Vite as a production dependency.** `astro@7.3.1` lists `"vite": "^8.0.13"` under `dependencies` (not dev, not peer), alongside `@astrojs/compiler-rs` and `esbuild`, and requires Node `>=22.12.0`. Astro is not a devDependency-only build tool — it is a runtime dependency graph. In a monorepo this is why an Astro app can need its own lockfile instead of sharing the root's resolution.
7. **`npm install` inside a nested Astro app can rewrite the workspace root.** Run install from the app directory and npm can walk **up** to the workspace root, rewrite the root lockfile, and delete the shared `node_modules` symlink — breaking every other package in the repo. The fix is to exclude the Astro app from the root `package.json` `workspaces` array so it owns its own `node_modules` and its own lockfile.
8. **A framework per island is not free.** Hydrating a React island and a Vue island on the same page means shipping two framework runtimes. Islands cap *how much* hydrates, not how many runtimes you invited.

## Common Misconceptions

1. **"Next.js ships zero JS now too, because of Server Components."** — Different defaults, not the same outcome. Next's own docs describe first load as: HTML shows "a fast non-interactive preview," the RSC payload "reconciles the Client and Server Component trees," then "JavaScript is used to hydrate Client Components." That is a React runtime on the wire before you write a single interactive component. Astro's default is a document with no framework runtime at all. Server Components *reduce* a bundle; islands *start* from nothing.
2. **"Opt-in and opt-out land in the same place; it's a style preference."** — Defaults decide outcomes at scale. Opt-out means one `'use client'` on a shared module silently drags "all of its imports and the components it directly renders" into the client bundle on every page that touches it. Opt-in means a page is zero-JS unless someone typed a directive on that specific component. Same team, same discipline, very different steady state after a year.
3. **"Zero JS is a performance nicety."** — It is a content-visibility property first. Page weight shows up in Lighthouse; pre-JS character count shows up in whether an AI answer engine can quote you. 61.5 KB versus 376.9 KB is the performance story; 5,470 characters versus 0 is the distribution story.
4. **"Choosing Astro means giving up React."** — Your existing components can render inside Astro; the `client:*` directive decides whether they also ship JavaScript. The migration isn't a rewrite of components, it's a decision per component about whether it needs to be interactive.
5. **"Islands are just lazy-loaded components."** — Lazy-loading defers a chunk of an app that is still a hydrated app underneath. An island has no surrounding app: no client root, no browser router, no shared client state by default. That is why cross-island state needs an explicit shared store or plain DOM events — a real architectural constraint, not a missing feature.
6. **"Eleventy or Hugo would give me this for free."** — For pages that never need components, yes: neither ships a framework runtime because neither has one. What they don't give you is a component model with a per-component hydration escape hatch. Astro's actual pitch is a zero-JS default you can break *locally*, on purpose, where the interaction lives.

## Further Reading

1. **[Astro — Islands architecture](https://docs.astro.build/en/concepts/islands/)** — zero JS by default, partial hydration, and server islands.
2. **[Astro — Template directives reference](https://docs.astro.build/en/reference/directives-reference/)** — every `client:*` directive with its options, plus `server:defer`.
3. **[Astro — On-demand rendering](https://docs.astro.build/en/guides/on-demand-rendering/)** — `output: 'static'` vs `'server'`, adapters, and per-route prerendering.
4. **[Astro 7.0 release notes](https://astro.build/blog/astro-7/)** — the Rust compiler, Vite 8 with Rolldown, and 15–61% faster builds.
5. **[Astro — Upgrade to v7](https://docs.astro.build/en/guides/upgrade-to/v7/)** — "Astro v7.0 upgrades to Vite 8 as the development server and production bundler."
6. **[`astro` on npm](https://www.npmjs.com/package/astro)** — the manifest showing `vite` under `dependencies` and `engines.node >= 22.12.0`.
7. **[Next.js — Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)** — the `'use client'` boundary and what first-load hydration actually does.
8. **[Nuxt — Rendering modes](https://nuxt.com/docs/4.x/guide/concepts/rendering)** — universal rendering, hydration, and `ssr: false` per route.
9. **[SvelteKit — Page options](https://svelte.dev/docs/kit/page-options)** — `prerender`, `ssr`, and the `csr = false` no-JavaScript escape hatch.
10. **[Remix — `<Scripts />`](https://v2.remix.run/docs/components/scripts)** — the all-or-nothing client runtime, and what the app does without it.
11. **[Qwik — Resumable](https://qwik.dev/docs/concepts/resumable/)** — resumability versus replaying application logic on the client.
12. **[TanStack Start — Overview](https://tanstack.com/start/latest/docs/framework/react/overview)** — full-document SSR, streaming, and server functions on TanStack Router.
13. **[Hugo — Introduction](https://gohugo.io/about/introduction/)** — the Go static site generator and its build-speed claim.
14. **[Eleventy — Docs](https://www.11ty.dev/docs/)** — build-time templating into a static output folder.
