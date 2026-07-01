---
title: "Next.js — Production React Framework: Complete Dictionary"
tags: [nextjs, react, dictionary, reference]
---

# Next.js — Production React Framework: Complete Dictionary

Alphabetically sorted glossary of every significant term of art in the Next.js ecosystem. Entries are grounded against official docs and the Next.js 16 release (current as of mid-2026). Where exact numbers or limits change between versions, this guide says so and directs you to current docs.

---

## A

**App Router**
The modern routing system introduced in Next.js 13 and made the recommended default from Next.js 13.4 onward, living in the `app/` directory. It embraces React Server Components, nested layouts, streaming, and the full suite of Next.js 13+ features. Contrast with the older Pages Router.

**async params / async searchParams**
In the App Router, `params` and `searchParams` props passed to pages, layouts, and `generateMetadata` are now Promises and must be `await`-ed before use (stabilized in Next.js 15). Example: `const { slug } = await params`. This was a breaking change from v14, where they were plain objects.

---

## B

**Build Output (`output` config)**
The `output` field in `next.config.js` controls what `next build` produces. `undefined` (default) emits `.next/` for `next start` or Vercel. `'standalone'` emits a minimal `.next/standalone/` suitable for Docker. `'export'` emits a fully static `out/` directory (no server; incompatible with Server Actions, ISR, or any server-side feature).

**Bundler**
The tool that transforms and packages your source files for the browser and server. Webpack was the historic default; Turbopack is now the stable default from Next.js 16 onward (see *Turbopack*).

---

## C

**Cache Components**
The umbrella label for Next.js 16's explicit, opt-in caching system built around the `"use cache"` directive, `cacheLife`, `cacheTag`, `revalidateTag`, and `updateTag`. Unlike the implicit, fetch-level caching of earlier App Router versions, Cache Components require you to opt a component or function into caching deliberately. Previously required the `experimental.dynamicIO` flag; stable in Next.js 16.

**`cacheLife(profile)`**
A function imported from `next/cache` and called inside a `"use cache"` scope to declare the lifetime profile of the cached output. Built-in profiles include `'seconds'`, `'minutes'`, `'hours'`, `'days'`, `'weeks'`, and `'max'`; each encodes a `stale`, `revalidate`, and `expire` duration. Custom profiles can be defined in `next.config.js`. Example: `cacheLife('hours')`. Previously required an `unstable_` prefix; stabilized in Next.js 16.

**`cacheTag(...tags)`**
A function imported from `next/cache` and called inside a `"use cache"` scope to attach string labels to the cached entry. Those labels can later be targeted by `revalidateTag` or `updateTag` to selectively invalidate the cache. Example: `cacheTag('products', 'featured')`.

**Cache Stampede**
A thundering-herd failure that occurs when a large number of requests simultaneously find a cold or expired cache entry and all rush to regenerate it concurrently. Next.js mitigates this at the Data Cache level through request deduplication (see *Request Memoization*) and stale-while-revalidate semantics.

**CDN / Edge Caching**
Content Delivery Networks cache HTTP responses at geographically distributed edge nodes close to the user, reducing TTFB. Next.js can emit `Cache-Control` headers that instruct CDNs to cache Full Route Cache hits. The App Router's `"use cache"` model does not replace CDN caching; both layers coexist. See the Next.js CDN Caching guide for header strategies.

**Client Component**
A React component that ships JavaScript to the browser and runs there. Declared by placing `"use client"` at the top of the file (or is implicitly a client component if imported from a Client Component). Has access to browser APIs, React state, effects, and event handlers. Cannot directly `await` server-only resources.

**`cookies()` / `headers()`**
Async functions imported from `next/headers` that give Server Components and Server Actions access to the incoming request's cookies and HTTP headers respectively. Calling them opts the route into dynamic rendering because they depend on per-request data. In Next.js 15+, both are async and must be `await`-ed: `const cookieStore = await cookies()`.

---

## D

**Data Cache**
A persistent server-side store (keyed by URL and options) that Next.js maintains for `fetch()` responses and `"use cache"` entries. Survives across requests and deployments on Vercel; on self-hosted Node.js it is in-memory by default and can be backed by a custom cache handler (e.g., Redis). The Data Cache is distinct from the browser cache and from the Router Cache.

**Default Export (page/layout)**
The App Router requires a default export from `page.tsx`, `layout.tsx`, and other special files. The export is what Next.js renders at that segment.

**`draftMode()`**
An async function from `next/headers` that returns `{ isEnabled: boolean }`. When enabled, it bypasses the Full Route Cache and the Data Cache, allowing preview of unpublished CMS content. Enable/disable it via a Route Handler that calls `draftMode().enable()` / `.disable()`.

**Dynamic APIs**
Functions whose return values depend on the incoming HTTP request and therefore cannot be known at build time: `cookies()`, `headers()`, `searchParams`, and `connection()`. Calling any of these in a component opts that route segment into dynamic (per-request) rendering, unless Partial Prerendering is active.

**Dynamic Route Segment**
A file-system folder wrapped in square brackets, e.g., `app/blog/[slug]/page.tsx`, where `slug` is a variable captured from the URL. Optional catch-all: `[[...slug]]`. Catch-all: `[...slug]`.

**`dynamic` (route segment config)**
A string export from a page or layout that overrides Next.js's automatic static/dynamic decision. `export const dynamic = 'force-static'` prevents dynamic rendering even if dynamic APIs are called (values will be empty/default). `export const dynamic = 'force-dynamic'` forces per-request SSR. `'auto'` (default) lets Next.js decide. `'error'` throws a build error if the route cannot be statically rendered.

---

## E

**Edge Runtime**
A constrained JavaScript runtime based on the Web APIs subset (Fetch, Request, Response, crypto, etc.) but without Node.js APIs such as `fs`, native modules, or most npm packages. Historically, `middleware.ts` (now `proxy.ts`) ran on the Edge runtime for global, low-latency execution. In Next.js 16, `proxy.ts` was moved to the Node.js runtime by default. Opt individual Route Handlers into the Edge runtime with `export const runtime = 'edge'`.

**`error.tsx`**
A special file in the App Router that wraps a route segment in a React Error Boundary. When a rendering error is thrown in that segment's server or client subtree, Next.js renders the `error.tsx` component instead. Must be a Client Component (`"use client"`). The sibling `global-error.tsx` handles errors in the root layout.

---

## F

**Fast Refresh**
Next.js's development-mode hot-module replacement mechanism. It preserves React component state across edits and applies changes in under a second. Powered by Turbopack in Next.js 16.

**`fetch` cache options**
The second argument to `fetch()` can carry `{ cache: 'force-cache' }` (persist result in the Data Cache until explicitly invalidated) or `{ cache: 'no-store' }` (never cache; always fetch from origin). A `next.revalidate` number sets a time-based revalidation window in seconds. In the App Router, `fetch` is extended by Next.js to hook into the Data Cache.

**Full Route Cache**
A server-side cache of a route's rendered HTML and RSC payload. Next.js populates it at build time for statically generated routes or on first request for ISR routes. Serves subsequent requests without re-rendering. Invalidated by `revalidatePath`, `revalidateTag`, or a time-based revalidation. Dynamic routes bypass it entirely unless PPR is in use.

---

## G

**`generateMetadata()`**
An async function exported from a page or layout that returns a `Metadata` object for dynamic `<head>` tags (title, description, Open Graph, etc.). Receives `{ params, searchParams }` and a `parent` resolver for inheriting from parent layouts. Next.js deduplicates any `fetch()` calls made inside it with the same calls made in the page component via Request Memoization.

**`generateStaticParams()`**
An async function exported from a dynamic route segment that returns an array of param objects to pre-render at build time. Equivalent to the Pages Router's `getStaticPaths`. Example: returns `[{ slug: 'hello' }, { slug: 'world' }]` so those paths are rendered to static HTML during `next build`.

---

## H

**`headers()` — see *`cookies()` / `headers()`***

**Hydration**
The client-side process by which React attaches event listeners and restores interactivity to server-rendered HTML. Server Components do not hydrate (they produce no client JS); only Client Components hydrate. A hydration mismatch (server HTML differs from what the client would render) is a common bug when using browser-only globals in components that also run on the server.

---

## I

**Incremental Static Regeneration (ISR)**
A rendering strategy where a statically generated page is automatically re-generated in the background after a configurable time window (`revalidate` seconds) or on demand (`revalidatePath` / `revalidateTag`). Visitors always receive a fast static response; Next.js regenerates the page on the next eligible request after the window expires (stale-while-revalidate). Configured via `export const revalidate = 60` in a route segment or via `fetch` options.

**Intercepting Routes**
A routing convention that lets one route "intercept" another so that, when navigating client-side, a different UI (e.g., a modal) is rendered in a parallel slot rather than performing a full navigation. Uses folder-name conventions: `(.)` for same-level interception, `(..)` for one level up, `(..)(..)` for two levels up, `(...)` for root-level. Commonly combined with Parallel Routes for a photo-gallery / modal pattern.

---

## L

**`layout.tsx`**
A special file in the App Router that defines shared UI wrapping all pages within that route segment and its children. Layouts persist across navigations in the same subtree (their state is preserved) and are nested. The root `app/layout.tsx` must include `<html>` and `<body>` tags. Contrast with `template.tsx`.

**`loading.tsx`**
A special file in the App Router that Next.js automatically wraps in a `<Suspense>` boundary. When the page in the same segment is loading (streaming), Next.js shows this file's UI as the fallback. Eliminates boilerplate Suspense wrappers for route-level loading states.

---

## M

**Metadata API**
A type-safe API for defining HTML `<head>` metadata, replacing the old `<Head>` component from Pages Router. Export a static `metadata` object or an async `generateMetadata()` function from any page or layout. Supports Open Graph, Twitter cards, robots, icons, canonical URLs, and more.

---

## N

**`next/font`**
A built-in module that downloads Google Fonts (or loads local fonts) at build time and self-hosts them, eliminating any external font request at runtime. Automatically injects CSS variables or class names, and prevents layout shift via `size-adjust`. Example: `import { Inter } from 'next/font/google'`.

**`next/image`**
A built-in `<Image>` component that wraps `<img>` with automatic lazy loading, `srcset` generation, format negotiation (WebP/AVIF), blurred placeholder support, and prevention of Cumulative Layout Shift via reserved space. Images are resized and optimized on demand by the Next.js server (or a CDN-compatible image optimization service).

**`not-found.tsx`**
A special file in the App Router rendered when `notFound()` is called in a Server Component or when no route matches within a segment. The root `app/not-found.tsx` handles global 404s.

---

## O

**Optimistic UI (`useOptimistic`)**
A React hook (used in Client Components) that lets you immediately show a predicted UI state while a Server Action is still in flight. The hook takes the current state and an updater function; once the action settles, React replaces the optimistic state with the real result. Useful for instant-feeling mutations like adding a comment or toggling a like.

---

## P

**Pages Router**
The original Next.js routing system, living in the `pages/` directory. Uses file-system routing with `getStaticProps`, `getServerSideProps`, `getStaticPaths`, and React class/function components. Still fully supported in Next.js 16 but no longer the recommended approach for new projects. Cannot use Server Components or the App Router's streaming/layout features.

**Parallel Routes**
An App Router convention that lets you render multiple independent pages (slots) simultaneously in the same layout, each matching its own URL segment. Defined by folders starting with `@`, e.g., `@modal`. Each slot receives its own `loading.tsx`, `error.tsx`, and can be independently navigated. Used to build dashboards, modals, or split-pane UIs.

**Partial Prerendering (PPR)**
A hybrid rendering mode where Next.js statically pre-renders a route's "shell" (the parts that do not depend on dynamic APIs) and streams in dynamic "holes" per-request. The static shell is served from the CDN instantly; dynamic content is streamed after. Requires wrapping dynamic segments in `<Suspense>` boundaries. Stable in Next.js 16 (the earlier `experimental.ppr` flag is removed; enabled via `cacheComponents` config). Represents the convergence of SSG speed with SSR dynamism.

**`proxy.ts` (formerly `middleware.ts`)**
A file placed at the root of the project that runs before requests are matched to a route. Used to rewrite URLs, redirect, set headers, enforce authentication at the edge, or implement A/B testing. Renamed from `middleware.ts` in Next.js 16 to better describe its role as a network-boundary proxy; the default export must be named `proxy` (was `middleware`). In Next.js 16 it runs on the Node.js runtime (previously Edge-only), giving access to all npm packages. Exports a `config.matcher` array to limit which paths it intercepts.

---

## R

**React Compiler**
An experimental-to-stable Babel/SWC transform (React Compiler 1.0) that automatically inserts the equivalent of `useMemo`, `useCallback`, and `React.memo` at compile time, eliminating manual memoization. Integrated into Next.js 16 as a stable opt-in (not enabled by default while Vercel gathers broad build-performance data). Enable via `reactCompiler: true` in `next.config.js`.

**`revalidatePath(path, type?)`**
A function from `next/cache` called in a Server Action or Route Handler to invalidate the Full Route Cache and Data Cache for a specific URL path. The next request to that path triggers fresh rendering. `type` can be `'page'` (default) or `'layout'`.

**`revalidateTag(tag, profile)`**
A function from `next/cache` that invalidates all cached entries (Data Cache and Full Route Cache) associated with a given tag string. In Next.js 16 the second argument (`profile`, e.g., `'max'`) is required and controls stale-while-revalidate behavior; the single-argument form is deprecated. Use for eventual-consistency scenarios (blog posts, product catalogs). Callable in Server Actions and Route Handlers.

**Request Memoization**
A per-request, in-memory deduplication layer that collapses identical `fetch()` calls made during a single server render into one outbound request. Scoped to a single request lifecycle (not persistent like the Data Cache). Means you can call the same data-fetching function in a layout and a page without worrying about double-fetching.

**Route Groups**
A folder naming convention using parentheses, e.g., `(marketing)`, that organizes route segments without affecting the URL path. Useful for applying different layouts to groups of routes or co-locating related files. `(marketing)/about/page.tsx` maps to `/about`.

**Route Handler**
A file named `route.ts` (or `.js`) in the App Router that exports HTTP method functions (`GET`, `POST`, `PUT`, `DELETE`, etc.) to create API endpoints. Replaces Pages Router's `pages/api/` convention. Cannot coexist with `page.tsx` at the same path. Can opt into the Edge runtime.

**Router Cache (client-side)**
An in-memory cache maintained by the Next.js client-side router that stores pre-fetched and visited route segments (RSC payloads) for the duration of a browser session. Enables instant back/forward navigation and prefetching without a server round-trip. Does not persist across hard reloads. Duration is controlled by the framework and varies by segment type; check current docs for exact TTLs.

---

## S

**Serialization Boundary**
The constraint that data flowing from a Server Component to a Client Component (via props, or from a `"use cache"` scope) must be serializable — plain objects, arrays, strings, numbers, Dates, Maps, Sets, and similar JSON-like values. Functions (except Server Actions passed explicitly), class instances, and closures cannot cross this boundary.

**Server Action**
An async function marked with the `"use server"` directive (either at the function level inside a Server Component, or at the top of a file to mark all exports). Server Actions run exclusively on the server but can be called from Client Components as if they were regular async functions. They are encoded as HTTP POST requests under the hood. Used for form submissions, mutations, and any secure server-side work triggered from the client.

**Server Component (RSC)**
A React component that renders exclusively on the server and is never sent as JavaScript to the browser. Can directly `await` databases, file systems, or secrets. Its output — serialized RSC payload — is sent to the client, where Client Components hydrate independently. Server Components are the default in the App Router; you do not need any directive to make a component a Server Component.

**Server-Side Rendering (SSR)**
Rendering a page's HTML on the server for every incoming request, so the client receives fully formed markup. In the App Router, SSR happens automatically for routes that use dynamic APIs. Contrast with SSG (rendered once at build) and ISR (rendered once then periodically refreshed).

**Static Site Generation (SSG)**
Pre-rendering a page to static HTML at build time. In the App Router, a route is statically generated by default as long as it does not call dynamic APIs or use `"no-store"` fetches. `generateStaticParams` extends SSG to dynamic route segments. The output is cacheable at the CDN layer indefinitely or until revalidated.

**Streaming SSR**
An enhancement to SSR where the server sends HTML to the browser in chunks as rendering progresses, rather than waiting for the full page. Next.js uses React's streaming renderer; `<Suspense>` boundaries mark where streaming "holes" are flushed after their async data resolves. Reduces TTFB and Time to First Byte for slow-data pages.

**Suspense Boundary**
A React `<Suspense fallback={...}>` wrapper that lets React stream in its children asynchronously. In the App Router, Suspense boundaries are how you integrate streaming: wrap a slow Server Component in `<Suspense>` and the fallback renders immediately while the child resolves. `loading.tsx` is syntactic sugar that creates an implicit Suspense boundary for a whole route segment.

---

## T

**Tag-Based Invalidation**
The pattern of attaching semantic string tags to cached data (`cacheTag('products')`) and later invalidating by tag (`revalidateTag('products', 'max')` or `updateTag('products')`), rather than by URL. Allows precise, targeted cache purges across multiple pages and components that share a data source.

**`template.tsx`**
Similar to `layout.tsx` — wraps its children — but is re-mounted (new instance created, state reset) on every navigation to a child route. Useful when you need per-route animations or need to re-run effects on navigation. Use `layout.tsx` when you want persistent shared state; use `template.tsx` when you want fresh state per route.

**Time to First Byte (TTFB)**
The elapsed time from when a browser sends an HTTP request to when it receives the first byte of the response. Streaming SSR dramatically lowers TTFB by sending the static shell immediately. CDN caching of full routes drives TTFB close to network latency alone.

**Turbopack**
A Rust-based incremental bundler built by Vercel to replace Webpack. Stable and the default bundler from Next.js 16 onward. Offers significantly faster dev-server startup, Hot Module Replacement, and production builds than Webpack. Compatible with the vast majority of existing webpack configurations and loaders; check current docs for any remaining gaps.

---

## U

**`updateTag(tag)`**
A function from `next/cache` that immediately expires a cache entry tagged with the given string, ensuring the calling user sees their own write right away (read-your-own-writes semantics). Unlike `revalidateTag`, it does not use stale-while-revalidate — it forces an immediate miss. Only callable inside Server Actions, not Route Handlers. Introduced as stable in Next.js 16.

**`useActionState(action, initialState)`**
A React hook (used in Client Components, imported from `react`) that wires a Server Action to a form. Returns `[state, formAction, isPending]`. The server action receives `(prevState, formData)` as arguments. Provides the action's returned value as `state` and a `isPending` boolean for disabling the submit button. Replaces the older `useFormState` hook.

**`useFormStatus()`**
A React hook (imported from `react-dom`) used in a component that is a descendant of a `<form>`. Returns `{ pending, data, method, action }` reflecting the form's current submission state. Useful for building reusable submit-button components that automatically disable while the form is submitting.

**`useOptimistic` — see *Optimistic UI***

---

## V

**Vercel Deployment**
Deploying to Vercel (the company that builds Next.js) is the zero-configuration path: `git push` triggers a build, preview deployments are created per branch, and production is promoted on merge. Vercel's infrastructure natively handles Edge Functions, ISR storage, the Data Cache, image optimization, and streaming. Self-hosting on Node.js with `output: 'standalone'` or on any platform with an adapter is fully supported but requires configuring a custom cache handler for ISR/Data Cache persistence.

---

## W

**`"use cache"` directive**
A string directive placed at the top of an async function or component file to mark it — or all functions in the file — for server-side caching. The compiler auto-generates a cache key from the function's arguments and closure. Within the function, call `cacheLife()` to set a lifetime profile and `cacheTag()` to attach invalidation tags. Cannot contain calls to dynamic APIs; Server Actions may be passed in as arguments but must not be invoked inside the cached scope. Stable in Next.js 16.

**`"use client"` directive**
A string placed at the top of a file that marks it and all its imports as Client Components, telling the React / Next.js compiler to include that code in the browser JavaScript bundle. Only necessary at the boundary between Server and Client; child imports automatically inherit client context. Typical placement: interactive widgets, components using `useState`, `useEffect`, browser APIs, or third-party client-only libraries.

**`"use server"` directive**
A string placed at the top of a file (to mark all exports as Server Actions) or at the top of an individual async function body (to mark just that function). Marks the annotated code as server-only and instructs Next.js to expose it as an RPC endpoint callable from the client. Server Actions run only on the server and have access to server-side resources.

---

*Sources consulted: [Next.js 16 release post](https://nextjs.org/blog/next-16), [Next.js upgrading guide v16](https://nextjs.org/docs/app/guides/upgrading/version-16), [Directives: use cache](https://nextjs.org/docs/app/api-reference/directives/use-cache), [Functions: cacheLife](https://nextjs.org/docs/app/api-reference/functions/cacheLife), official Next.js GitHub docs (canary). Always verify exact limits, profile names, and API signatures against the current docs for your installed version.*
