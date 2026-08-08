# Performance: PPR, Assets, and Bundles
> **Architecture as a performance lever**: Partial Prerendering, optimized assets, and a trimmed client bundle are not separate concerns — they are three dials on the same instrument.

**Tier:** Expert  ·  **Lesson handle:** Take a real page and improve it measurably: enable PPR so the shell is instant, optimize images and fonts to kill layout shift, and trim the client bundle by moving a heavy dependency server-side. Report before/after Core Web Vitals and attribute each gain to a specific change.

---

## Intuition

Imagine a newspaper printing press. The front-page layout — masthead, column grid, advertisement placeholders — is typeset once and stamped instantly onto every sheet. The breaking-news headline is the only thing that gets updated right before the run. Readers see the whole page structure the moment they pick it up; they are never staring at a blank sheet waiting for the press to finish.

That is Partial Prerendering. The static shell of your page — the header, navigation, font declarations, layout chrome — is generated at build time and served from a CDN edge node in milliseconds. The dynamic holes — the user's cart count, their personalized recommendations, the live auction price — stream in behind the shell, filling the placeholders as the data arrives. The user sees *something* immediately, and that something is the right shape.

The newspaper analogy extends to the other two dials. A blurry placeholder image that jumps when it resolves is like a typesetter accidentally leaving the wrong-size box for a photo — everything reflowing at the last moment. The `next/image` component reserves the correct space before the image loads, so nothing moves. A font that swaps at paint time causes the same jarring reflow; `next/font` pre-computes a fallback with identical metrics so the text footprint is identical whether the custom font has loaded or not.

The bundle dial is the simplest: every kilobyte of JavaScript the browser must download, parse, and execute before it can respond to a user tap is latency you chose to pay. Server Components cost zero bytes on the client — not "compressed better," not "code-split," but literally zero. Moving a heavy charting library or a Markdown parser to the server side is the same as removing it from the newspaper's printing run entirely.

All three dials have one common root: knowing precisely where computation runs — at build time, at the edge, on the server, or in the browser — and routing work to the cheapest place that can handle it.

---

## What's Actually Happening

### Partial Prerendering (PPR)

**Mechanism.** PPR is a rendering strategy built on React's streaming architecture. When Next.js encounters a page with PPR enabled, it performs two passes at request time:

1. **Static pass.** React renders the component tree synchronously, stopping at every `<Suspense>` boundary whose children read a dynamic source (cookies, headers, `noStore()`, or anything marked `"use cache"` with a per-request scope). The synchronous output — everything outside those boundaries — becomes the static shell. This shell is generated once at build time (with `cacheComponents: true`) or served from a CDN cache on first hit.

2. **Dynamic pass.** The dynamic holes are rendered on the server and streamed as React's deferred chunks over the same HTTP connection. The browser receives the shell's HTML immediately, paints it, then progressively hydrates the dynamic slots as their chunks arrive.

```mermaid
sequenceDiagram
    participant Browser
    participant CDN as CDN Edge
    participant Server as Next.js Server

    Browser->>CDN: GET /dashboard
    CDN-->>Browser: stream cached static shell, instant
    CDN->>Server: forward request for dynamic Suspense holes
    Server->>Server: render DynamicUserSection, reads cookies
    Server-->>Browser: stream dynamic chunk into the shell
    Note over Browser: shell paints first, hole hydrates when its chunk arrives
```
*One HTTP response, two paces — the shell is a cache hit, the hole is a live render.*

The key insight: the browser gets a non-empty response whose `Content-Length` is not known in advance (`Transfer-Encoding: chunked`). TTFB is fast because the static shell is cached; LCP can be fast if the LCP element is in the shell.

**Configuration (Next.js 15 vs. 16).** The API changed between versions.

- *Next.js 15*: PPR was experimental. You enabled it with `experimental: { ppr: true }` in `next.config.ts`.
- *Next.js 16*: The `experimental.ppr` flag was removed. PPR is now the default behavior under the stable `cacheComponents: true` config option. The `"use cache"` directive graduates to a top-level stable feature; `experimental.dynamicIO` and `experimental.useCache` flags are deprecated and should be removed.

The `"use cache"` directive can be placed at three granularities:

- **File level**: every exported async function in the file is cached.
- **Component level**: the component function itself is cached and its output stored.
- **Inline function level**: a specific data-fetching function is cached independently.

Dynamic content — anything that cannot be cached — must be wrapped in a `<Suspense>` boundary with a fallback. The fallback is what appears in the static shell; the real content streams in.

### `next/image`

`next/image` is a wrapper around the HTML `<img>` element that does four things automatically:

1. **Format negotiation.** It serves WebP or AVIF to browsers that support them, falling back to the original format otherwise. The format decision happens at the image optimization API endpoint (`/_next/image`).
2. **Responsive srcset generation.** Based on the `sizes` prop and the `deviceSizes` / `imageSizes` config arrays, Next.js generates a `srcset` so the browser downloads only the resolution it needs — not a 3000px image scaled down in CSS.
3. **Lazy loading by default.** Every image is `loading="lazy"` unless you explicitly pass `priority`. The browser skips network requests for off-screen images entirely.
4. **Layout-shift prevention.** If you provide `width` and `height` props (or use `fill` with a positioned parent), Next.js sets the CSS `aspect-ratio` so the browser reserves the correct box before the image data arrives — eliminating CLS from image loading.

For remote images, you must declare allowed domains in `remotePatterns` inside `next.config.ts`. The old `domains` array is deprecated. `remotePatterns` lets you scope by protocol, hostname glob, port, and pathname prefix, giving you fine-grained control and preventing open-proxy abuse.

The `priority` prop disables lazy loading and adds a `<link rel="preload">` tag to the document `<head>`. Use it on any image that is likely to be the Largest Contentful Paint element — typically the hero image above the fold.

### `next/font`

`next/font` downloads font files at build time and serves them from your own domain. At runtime the browser never makes a request to `fonts.googleapis.com` or any third-party CDN. This eliminates:

- A DNS lookup + TCP handshake + TLS handshake to an external host on every page load.
- Google's ability to correlate user IP addresses with font requests (a GDPR concern for EU deployments).

The CLS elimination mechanism is more subtle. When a custom font loads after the browser has already laid out text with a system fallback, every character's width and height may differ, causing the entire text block to reflow — which counts as CLS. `next/font` uses the CSS `size-adjust`, `ascent-override`, `descent-override`, and `line-gap-override` descriptors to make the fallback font's metrics match the custom font's metrics precisely. The text block does not reflow when the font swaps; the user never sees a jump.

`next/font` accepts a `display` option (`'swap'` is the default) and a `preload` option. For fonts used only on specific pages, pass `preload: false` to avoid unnecessary preload hints on every route.

### Bundle Analysis and the Server/Client Boundary

The client bundle is everything that runs in the browser. In the App Router, only `"use client"` components and their imports end up in the bundle. Server Components, their data fetching, and any imports used exclusively in Server Components contribute zero bytes.

`@next/bundle-analyzer` wraps `webpack-bundle-analyzer` (or the Turbopack equivalent) and generates an interactive treemap. Run `ANALYZE=true next build` to open it. Look for:

- Unexpectedly large single modules (a Markdown parser, a date library with all locales, a PDF renderer).
- Duplicate packages at different versions.
- Packages that are imported in a Client Component but only used for pure computation (no DOM access, no event handling) — these can often move server-side.

The server/client boundary is not just about correctness; it is a performance lever. A component that calls `useState` or `useEffect` must be a Client Component, but that does not mean every computation it relies on must ship to the client. You can split: keep the `useState` shell as a Client Component and have it receive pre-computed server data as props, with the heavy computation staying server-side.

Dynamic imports (`next/dynamic`) complement this: for large Client Components that are not needed on initial paint (a rich text editor, a data visualization), defer their load with `dynamic(() => import('./HeavyEditor'), { ssr: false })`. This code-splits the chunk and prevents it from blocking the initial parse.

### The React Compiler

React Compiler (stable v1.0, October 2025) is a build-time Babel transform that analyzes component functions and hooks and automatically inserts memoization — the equivalent of manually placing `useMemo`, `useCallback`, and `React.memo` everywhere they would help. It works on both Client and Server Components.

In Next.js 16, the React Compiler is a stable, top-level config option:

```ts
// next.config.ts
const nextConfig = {
  reactCompiler: true,
};
```

You also need the packages:

```bash
npm install babel-plugin-react-compiler eslint-plugin-react-compiler
```

The compiler does not eliminate re-renders — it eliminates *unnecessary* re-renders. Its impact is most visible in complex interactive UIs with deep component trees. Expect slightly longer build times; the Vercel team recommends measuring your specific app before committing to it in production (check current docs for latest benchmarks).

### Core Web Vitals: What Each One Measures

| Metric | Full Name | What it measures | "Good" threshold |
|---|---|---|---|
| **LCP** | Largest Contentful Paint | When the largest image or text block in the viewport finishes rendering | ≤ 2.5 s |
| **CLS** | Cumulative Layout Shift | Total unexpected layout movement during the page's lifespan | ≤ 0.1 |
| **INP** | Interaction to Next Paint | Worst-case delay from user input to the next frame painted | ≤ 200 ms |
| **TTFB** | Time to First Byte | Server response latency (not a Core Web Vital, but a root-cause metric) | ≤ 800 ms |

INP replaced First Input Delay (FID) as a Core Web Vital in March 2024. It is stricter — it measures the worst interaction across the session, not just the first click. Heavy JavaScript bundles inflate INP because main thread parsing and execution block interaction handling.

Google's ranking signal uses **real user data** (field data from the Chrome User Experience Report), not Lighthouse scores. Lighthouse is a lab tool — useful for debugging, but not what Google measures. For real user monitoring: `@vercel/speed-insights` (if deploying on Vercel), the Web Vitals Chrome extension for spot-checking, and Google Search Console's Core Web Vitals report for aggregate field data.

---

## The Workflow (Copy This)

This procedure takes a real page from unoptimized to measured, step by step.

**Prerequisites**: Next.js 16 project; a page that has at least one hero image, loads a font, fetches some data, and imports a moderately heavy library.

### Step 1 — Establish a Baseline

Before touching anything, measure.

1. Run `next build && next start` locally.
2. Open Chrome DevTools → Lighthouse → run a Mobile audit. Record: LCP, CLS, INP (or TBT as a proxy), and Total Blocking Time.
3. Install and run the bundle analyzer:
   ```bash
   npm install --save-dev @next/bundle-analyzer
   ```
   ```ts
   // next.config.ts
   import withBundleAnalyzer from '@next/bundle-analyzer';

   const withAnalyzer = withBundleAnalyzer({
     enabled: process.env.ANALYZE === 'true',
   });

   export default withAnalyzer({
     // ...your config
   });
   ```
   ```bash
   ANALYZE=true npm run build
   ```
4. In the treemap, identify the single largest Client Component dependency. Note its size (gzipped).
5. Write all baseline numbers down. You cannot attribute gains if you did not measure before.

### Step 2 — Enable PPR (Next.js 16)

```ts
// next.config.ts
const nextConfig: NextConfig = {
  cacheComponents: true,
};

export default nextConfig;
```

Now identify which parts of your target page are dynamic (user-specific, real-time, or otherwise uncacheable). Wrap each in a `<Suspense>` boundary:

```tsx
// app/dashboard/page.tsx
import { Suspense } from 'react';
import { StaticShell } from './StaticShell';
import { DynamicUserSection } from './DynamicUserSection';
import { UserSectionSkeleton } from './UserSectionSkeleton';

export default function DashboardPage() {
  return (
    <StaticShell>
      <Suspense fallback={<UserSectionSkeleton />}>
        <DynamicUserSection />
      </Suspense>
    </StaticShell>
  );
}
```

In `DynamicUserSection`, read cookies, headers, or call `noStore()` from `next/cache` to signal that this component is dynamic and must not be included in the static shell.

**Verify**: run `next build`. The build output should show your route with a partially static indicator. Deploy and use DevTools → Network → inspect the response: the HTML for the shell should arrive immediately, and you should see subsequent chunks flush in the same response stream.

### Step 3 — Fix the Hero Image

Find the above-the-fold image. Replace `<img>` with `next/image`:

```tsx
import Image from 'next/image';

// Before:
<img src="/hero.jpg" alt="Dashboard hero" className="w-full h-64 object-cover" />

// After:
<Image
  src="/hero.jpg"
  alt="Dashboard hero"
  width={1200}
  height={400}
  priority          // preload; disable lazy loading for LCP element
  sizes="100vw"     // tells browser this spans full viewport
  className="w-full object-cover"
/>
```

If the image is from a remote host, add its pattern to `next.config.ts`:

```ts
images: {
  remotePatterns: [
    {
      protocol: 'https',
      hostname: 'images.example.com',
      pathname: '/assets/**',
    },
  ],
},
```

For images whose dimensions you do not know at build time (e.g., user-uploaded content), use the `fill` prop with a sized parent:

```tsx
<div className="relative w-full h-64">
  <Image
    src={userAvatarUrl}
    alt="User avatar"
    fill
    sizes="(max-width: 768px) 100vw, 50vw"
    className="object-cover"
  />
</div>
```

**Expected gain**: LCP improvement (faster image delivery via CDN + preload) and CLS elimination (reserved box).

### Step 4 — Self-Host the Font

```tsx
// app/layout.tsx
import { Inter } from 'next/font/google';

const inter = Inter({
  subsets: ['latin'],
  display: 'swap',       // show system font immediately, swap when ready
  variable: '--font-inter',
});

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" className={inter.variable}>
      <body className="font-sans">{children}</body>
    </html>
  );
}
```

For a locally hosted font file:

```tsx
import localFont from 'next/font/local';

const brandFont = localFont({
  src: './BrandFont-Regular.woff2',
  display: 'swap',
  variable: '--font-brand',
});
```

Remove any `<link rel="stylesheet" href="https://fonts.googleapis.com/...">` tags from your layout. They are now redundant and harmful (extra DNS + round trip on every page load).

**Expected gain**: CLS eliminated (metric fallback), plus one fewer external DNS + TCP connection on first load.

### Step 5 — Move the Heavy Dependency Server-Side

Go back to the bundle analyzer treemap from Step 1. Suppose you found `marked` (a Markdown parser) at 45 KB gzipped inside a Client Component.

Ask: does this library need to run in the browser? If it only transforms a string at render time and does not respond to user events, the answer is no.

```tsx
// Before: MarkdownRenderer was a Client Component
'use client';
import { marked } from 'marked';

export function MarkdownRenderer({ content }: { content: string }) {
  return <div dangerouslySetInnerHTML={{ __html: marked(content) }} />;
}
```

```tsx
// After: pure Server Component — marked never ships to the browser
import { marked } from 'marked';

export async function MarkdownRenderer({ content }: { content: string }) {
  const html = await marked(content);
  return <div dangerouslySetInnerHTML={{ __html: html }} />;
}
```

If the component needs *some* interactivity (e.g., a copy button), split it: keep the Server Component for rendering, add a thin Client Component for the interactive part:

```tsx
// MarkdownRenderer.tsx — Server Component
import { marked } from 'marked';
import { CopyButton } from './CopyButton'; // 'use client' inside

export async function MarkdownRenderer({ content }: { content: string }) {
  const html = await marked(content);
  return (
    <div>
      <CopyButton text={content} />
      <div dangerouslySetInnerHTML={{ __html: html }} />
    </div>
  );
}
```

Re-run `ANALYZE=true npm run build`. The `marked` module should have disappeared from the client bundle.

**Expected gain**: reduced Total Blocking Time / INP (less JS to parse and execute on the main thread).

### Step 6 — Enable the React Compiler (Optional, Measure First)

```bash
npm install babel-plugin-react-compiler eslint-plugin-react-compiler
```

```ts
// next.config.ts
const nextConfig: NextConfig = {
  cacheComponents: true,
  reactCompiler: true,
};
```

Run your build and check build time. Then run the Lighthouse audit again and compare INP / TBT. The compiler's value is most visible in apps with deep, interactive component trees. If your app is primarily server-rendered with light client interactivity, the gain may be modest and the build-time cost may not be worth it. Measure; do not assume.

### Step 7 — Measure After and Attribute

Run Lighthouse again. For each metric that changed, write down the specific change that caused it:

| Metric | Before | After | Cause |
|---|---|---|---|
| LCP | 3.8 s | 1.9 s | `priority` prop on hero image + PPR shell cached at edge |
| CLS | 0.24 | 0.02 | `next/image` reserved aspect ratio + `next/font` metric fallback |
| TBT | 380 ms | 120 ms | Removed `marked` (45 KB) from client bundle |
| TTFB | 210 ms | 55 ms | Static shell served from CDN edge, no origin hit |

If a metric did not move, you need to find a different cause. Common surprises: TTFB improved but LCP did not — the LCP element is still in a Suspense boundary that streams late; CLS improved but not to zero — there is another layout-shifting element (an ad, a third-party widget, an unsized `<video>`) you have not addressed yet.

---

## Produce the Artifact

Below is a reference page that intentionally exercises all four optimization surfaces. Your task is to wire it up correctly.

```tsx
// app/product/[id]/page.tsx
import { Suspense } from 'react';
import Image from 'next/image';
import { Inter } from 'next/font/google';
import { getProduct } from '@/lib/data';
import { marked } from 'marked';           // heavy dep — keep server-side
import { AddToCartButton } from './AddToCartButton'; // needs 'use client'
import { RecommendedProducts } from './RecommendedProducts'; // dynamic, user-specific
import { ProductSkeleton } from './ProductSkeleton';

const inter = Inter({ subsets: ['latin'], display: 'swap' });
// ^ In a real app this lives in layout.tsx, not here.
// For this exercise, note where it belongs.

export default async function ProductPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  const product = await getProduct(id); // cached at build time via "use cache"

  // Render product description as HTML on the server
  const descriptionHtml = await marked(product.description);

  return (
    <main>
      {/* TODO 1: Replace with next/image. Add priority. Set sizes. */}
      <img src={product.heroImageUrl} alt={product.name} />

      <h1 className={inter.className}>{product.name}</h1>

      {/* TODO 2: This renders fine as-is; confirm marked is NOT in client bundle */}
      <div dangerouslySetInnerHTML={{ __html: descriptionHtml }} />

      {/* TODO 3: AddToCartButton must be 'use client'. Keep it a leaf. */}
      <AddToCartButton productId={id} price={product.price} />

      {/* TODO 4: Wrap in Suspense so it becomes a dynamic hole, not a blocker */}
      <RecommendedProducts userId="__DYNAMIC__" />
    </main>
  );
}
```

```tsx
// app/product/[id]/AddToCartButton.tsx
'use client';
import { useState } from 'react';

export function AddToCartButton({
  productId,
  price,
}: {
  productId: string;
  price: number;
}) {
  const [added, setAdded] = useState(false);
  return (
    <button onClick={() => setAdded(true)}>
      {added ? 'Added!' : `Add to cart — $${price}`}
    </button>
  );
}
```

```tsx
// app/product/[id]/RecommendedProducts.tsx
// This reads user cookies — it is inherently dynamic.
// TODO: Wrap the call site in <Suspense> in the parent page.
import { cookies } from 'next/headers';
import { fetchRecommendations } from '@/lib/recommendations';

export async function RecommendedProducts({ userId }: { userId: string }) {
  const cookieStore = await cookies();
  const sessionId = cookieStore.get('session')?.value;
  const recs = await fetchRecommendations(sessionId);
  return (
    <ul>
      {recs.map((r) => (
        <li key={r.id}>{r.name}</li>
      ))}
    </ul>
  );
}
```

**Your checklist:**

- [ ] Replace `<img>` with `<Image>` — add `width`, `height`, `priority`, `sizes`, and configure `remotePatterns` if needed.
- [ ] Move the `inter` font to `app/layout.tsx` so it applies globally without re-importing per page.
- [ ] Confirm `marked` is absent from the client bundle by running `ANALYZE=true npm run build`.
- [ ] Wrap `<RecommendedProducts>` in `<Suspense fallback={<ProductSkeleton />}>`.
- [ ] Add `cacheComponents: true` to `next.config.ts` and verify the route shows a partial-static indicator in build output.
- [ ] Run Lighthouse before and after. Record each metric and attribute it to a specific change.

---

## Pitfalls

**Pitfall 1: LCP element is inside a Suspense boundary.**
If your hero image or above-the-fold heading is inside a `<Suspense>`, it streams in after the shell — which means the browser does not paint it until the dynamic chunk arrives. The LCP time becomes the dynamic streaming time, not the shell delivery time. Fix: keep the LCP element outside all `<Suspense>` boundaries, in the static shell.

**Pitfall 2: Forgetting `sizes` on `next/image`.**
Without `sizes`, Next.js generates a `srcset` but the browser assumes the image renders at `100vw`. On a product grid where each image renders at ~25vw on desktop, the browser downloads a ~4x oversized image. Always pass `sizes` with a media-condition string that matches your CSS layout.

**Pitfall 3: Using `priority` on every image.**
`priority` adds a `<link rel="preload">` tag. Multiple preloads compete for bandwidth and can actually delay the true LCP element. Use `priority` on exactly one image per page — the one most likely to be in the viewport on first paint.

**Pitfall 4: Font defined outside `layout.tsx`.**
If you instantiate a `next/font` font in a page component rather than the root layout, Next.js may generate a separate CSS file for it and inject a new `<link>` on navigation, causing a brief style-less text flash. Define fonts once in `app/layout.tsx` and pass the CSS variable down via `className` or a CSS custom property.

**Pitfall 5: `"use client"` contaminating a Server Component tree.**
If a third-party component you import uses `"use client"` internally, that is fine — React treats the directive as a boundary, not a contagion. But if *your* component at the top of a subtree adds `"use client"`, every import in that component becomes part of the client bundle, including the heavy server-only libraries. Keep `"use client"` at the leaves — the smallest components that actually need browser APIs or event handlers.

**Pitfall 6: Measuring only lab data.**
Lighthouse is deterministic — it simulates a mid-tier device on a throttled connection in a headless Chrome process. Your local machine's Lighthouse score will be better than real users' field data. For a true picture, use Google Search Console's Core Web Vitals report (which aggregates real Chrome user data) or `@vercel/speed-insights` for real-user monitoring. Do not declare victory based on Lighthouse alone.

**Pitfall 7: Assuming the React Compiler is always a win.**
The React Compiler increases build times because it runs a Babel analysis pass over your entire codebase. For apps with small client-component trees, the runtime gain is marginal and the build slowdown is measurable. Always benchmark both compile time and runtime metrics in *your* app before enabling it in production.

**Pitfall 8: `remotePatterns` too broad.**
Using `hostname: '*'` in `remotePatterns` turns your `/_next/image` endpoint into an open proxy that can be used to optimize arbitrary third-party images at your expense. Scope patterns to the specific hostnames and path prefixes your app actually uses.

**Pitfall 9: Skipping the baseline measurement.**
This is the cardinal error. If you do not record before-and-after numbers for each change, you cannot attribute gains — and you cannot catch regressions. Changes that feel like improvements sometimes make things worse (a `priority` preload fighting with a CSS preload, for example). Measure every step.

---

## Terms Used

**PPR (Partial Prerendering)** — A Next.js rendering strategy that delivers a cached static HTML shell immediately and streams dynamic content into `<Suspense>` holes over the same HTTP response.

**Static shell** — The portion of a PPR page that does not read runtime-only data (cookies, headers, uncached fetches). Generated once at build time or cached on first request; served from CDN.

**Dynamic hole** — A `<Suspense>` boundary whose children depend on runtime data. Rendered on the server and streamed as a deferred React chunk after the static shell.

**`cacheComponents`** — The Next.js 16 stable config option that enables PPR as the default rendering model. Replaces the `experimental.ppr` flag from Next.js 15.

**`"use cache"`** — A React/Next.js directive (stable in Next.js 16) that marks a component, function, or file as cacheable, opting it into the static shell of a PPR page.

**`next/image`** — Next.js's `<Image>` component. Handles format conversion (WebP/AVIF), responsive srcset, lazy loading, and aspect-ratio reservation for CLS prevention.

**`priority` prop** — An `<Image>` prop that disables lazy loading and injects a `<link rel="preload">` tag. Use on the LCP image only.

**`sizes` prop** — An `<Image>` prop that tells the browser what CSS width the image renders at for each viewport breakpoint, enabling correct srcset selection.

**`remotePatterns`** — A `next.config.ts` option that whitelists external image hostnames and path patterns for the image optimization API.

**`next/font`** — Next.js's font system. Downloads fonts at build time, self-hosts them from your domain, and applies CSS metric overrides to prevent CLS on font swap.

**CSS metric overrides** — CSS descriptors (`size-adjust`, `ascent-override`, `descent-override`, `line-gap-override`) that make a fallback system font occupy the same box dimensions as the custom font, eliminating reflow on font swap.

**`@next/bundle-analyzer`** — A Next.js plugin wrapping webpack-bundle-analyzer. Generates an interactive treemap of the client bundle when `ANALYZE=true` is set.

**LCP (Largest Contentful Paint)** — Time until the largest image or text block in the viewport is fully rendered. Core Web Vital; good threshold: ≤ 2.5 s.

**CLS (Cumulative Layout Shift)** — Total unexpected layout movement across a page session. Core Web Vital; good threshold: ≤ 0.1.

**INP (Interaction to Next Paint)** — Worst-case delay from a user interaction to the next painted frame. Replaced FID in March 2024. Core Web Vital; good threshold: ≤ 200 ms.

**TTFB (Time to First Byte)** — Server response latency. Not a Core Web Vital but the root cause of high LCP when the problem is server-side. Good threshold: ≤ 800 ms.

**React Compiler** — A build-time Babel transform (stable v1.0, October 2025) that automatically inserts memoization into React components and hooks. Enabled via `reactCompiler: true` in `next.config.ts` for Next.js 16.

**Server/client boundary** — The dividing line between code that runs on the server (Server Components, Route Handlers, Server Actions) and code that runs in the browser (`"use client"` components). Moving code across this boundary to the server side reduces the client bundle.

**Field data** — Core Web Vitals measurements collected from real users (via Chrome User Experience Report). What Google uses for ranking. Contrast with *lab data* (Lighthouse).

**Lab data** — Synthetic performance measurements under controlled conditions (Lighthouse). Useful for debugging; not what Google measures for ranking.

---

## Going Deeper

The four techniques in this lesson — PPR, image optimization, font optimization, and bundle trimming — are individual tactics. The next rung asks you to think about them as a *system* and make defensible architecture decisions about the entire rendering and deployment model.

**To go deeper on each topic:**

- **PPR internals**: Read the Next.js 16 release notes and the `cacheComponents` config reference. Pay attention to the interaction between `"use cache"` tags and `<Suspense>` depth — the static shell is determined by which boundaries Next.js can statically analyze.
- **Image optimization**: Read the `next/image` API reference closely — particularly `placeholder="blur"`, `blurDataURL`, and the `loader` prop for custom CDN integration. The built-in optimizer has request-rate limits in certain hosting environments; check current docs.
- **Font optimization**: Explore variable fonts with `next/font/local` — a single variable font file can replace a whole weight family, reducing total transfer size. Read about the `axes` option for controlling which variable axes are embedded.
- **Bundle analysis**: Study tree-shaking behavior with named imports vs. namespace imports (`import { format } from 'date-fns'` vs. `import * as dateFns from 'date-fns'`). Then look at `modularizeImports` in `next.config.ts`, which rewrites barrel-file imports into direct module imports automatically.
- **React Compiler**: Read the React Compiler 1.0 release post at react.dev. Understand the "Rules of React" it enforces — the compiler can only auto-memoize components that follow them; violations are surfaced by `eslint-plugin-react-compiler`.
- **Core Web Vitals**: Set up `@vercel/speed-insights` or the `web-vitals` library with a `reportWebVitals` export to pipe field data into your analytics. Lighthouse is for debugging; real-user data is for tracking production health.

**Bridge to Lesson 10 (Architecting and Deploying for Production):**

You now know how to turn individual architecture knobs into measured performance wins. The final lesson asks the harder question: given a production system with real traffic, SLAs, a team, and a deployment target, how do you own the entire rendering and caching model as a *defensible architecture* — and when should you reach for something other than Next.js altogether?
