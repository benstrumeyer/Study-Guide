# Static Assets vs. Functions: The Two Halves of a Deploy
> **The most important line on the platform**: every route in your app is either a file Vercel hands out instantly or a function Vercel spins up on demand — and that choice determines cost, latency, and caching for everything downstream.

**Tier:** Novice  ·  **Lesson handle:** Build an app with both a statically generated page and a server-rendered/API route, then inspect the build output and correctly predict which routes become files and which spin up a function.

---

## Intuition

Imagine a bookstore with two kinds of products. The first kind — bestsellers, classics, reference books — is stacked on open shelves near the front door. You walk in, pick one up, and leave in thirty seconds. No staff involvement. The second kind — custom orders, rare editions, anything printed with your name in it — requires someone in the back room to actually do work before they can hand it to you. You wait; it costs more; it can fail if the printer breaks.

Vercel works the same way. When your framework runs its build process, it sorts every route your app exposes into one of two bins:

- **Static assets** — HTML, CSS, JavaScript, images, fonts, JSON data files. These are manufactured once at build time and stored on a globally distributed edge network. Every request for `/about` that maps to a static file is answered directly from whichever CDN node sits closest to the visitor. No code runs per request.

- **Functions** — Server-side logic that must execute per request (or on a schedule, but ignore that for now). An API endpoint that looks up a user, a page rendered with live session data, a webhook handler. Vercel packages these as Vercel Functions and invokes them on demand.

The build process is the moment this sorting happens. Once a deployment is frozen (see L02 on immutability), the assignment is fixed. Understanding the assignment is the lens through which every subsequent platform capability — caching, ISR, streaming, cost — makes sense.

---

## What's Actually Happening

### The Build Output API: the contract underneath everything

When you push code to Vercel, the platform runs your build command (`next build`, `vite build`, `astro build`, etc.) and then inspects what the framework produced. The framework's adapter writes its output to a single well-defined location: the **`.vercel/output/`** directory. Everything inside that directory is governed by the **Build Output API** — Vercel's framework-agnostic file-system specification for what a deployment contains.

You rarely interact with `.vercel/output/` directly. But reading its structure is the clearest way to see exactly what classification your build made. The spec is public and versioned; the current version is v3. You can read it at [vercel.com/docs/build-output-api](https://vercel.com/docs/build-output-api).

The directory has three relevant sub-trees:

```
.vercel/output/
  config.json              ← top-level routing + deployment metadata
  static/                  ← everything that becomes a static asset
  functions/               ← everything that becomes a Vercel Function
```

### The `static/` directory

Any file placed under `.vercel/output/static/` is uploaded to Vercel's global edge network and served directly. The path on disk maps directly to the URL path. If `static/about.html` exists, a request to `/about` (or `/about.html` depending on routing config) is served from the edge without invoking any compute.

Your framework puts things here by pre-rendering pages at build time — what Next.js calls **Static Site Generation (SSG)**, what Astro calls **static output**, what plain HTML/CSS projects naturally are in their entirety.

### The `functions/` directory

Any route that requires server execution becomes a **Vercel Function** represented on disk as a directory with a `.func` suffix:

```
.vercel/output/functions/
  api/
    hello.func/
      .vc-config.json      ← runtime config (Node.js vs. Edge, memory, regions)
      index.js             ← the bundled function entrypoint
  pages/
    dashboard.func/
      .vc-config.json
      index.js
```

Each `.func` directory is essentially a self-contained bundle. It has a `.vc-config.json` that tells Vercel which runtime to use (Node.js or Edge), and one or more JavaScript files that form the function's code. Vercel reads this structure and provisions the function accordingly when a matching request arrives.

The key insight: a `.func` directory is not a running process. It is a blueprint. Vercel instantiates it on demand when a matching request hits the routing layer. This is the core of the serverless model — and L04 will go deep on how Fluid Compute changes what "on demand" means.

### The `config.json` routing table

The top-level `.vercel/output/config.json` is the brain of the deployment. It contains a `routes` array that tells Vercel's proxy how to dispatch each incoming request — which paths map to static files, which map to functions, which are redirects, which check middleware. Your framework generates this automatically from its own routing conventions.

A simplified excerpt from a Next.js build output looks like:

```json
{
  "version": 3,
  "routes": [
    { "src": "^/api/(.*)$", "dest": "/api/$1.func" },
    { "src": "^/dashboard$", "dest": "/dashboard.func" },
    { "handle": "filesystem" },
    { "src": "^/about$", "dest": "/about.html" }
  ]
}
```

The `"handle": "filesystem"` directive is a sentinel: "if no earlier rule matched, try to serve a static file at this path." Routes listed before it (functions, redirects) take precedence. Routes listed after it are only reached when the filesystem check fails.

### SSG, SSR, and API routes: three expressions of the same split

In Next.js terms:

| Route type | How it's built | Build Output API result |
|---|---|---|
| Static page (no `getServerSideProps`, no `use server`) | Pre-rendered to HTML at `next build` time | `.vercel/output/static/page.html` |
| SSR page (`getServerSideProps` or Server Component with dynamic data) | Bundled as a function, rendered per request | `.vercel/output/functions/page.func/` |
| API Route (`/app/api/route.ts` or `/pages/api/handler.ts`) | Always bundled as a function | `.vercel/output/functions/api/handler.func/` |
| Static asset (`/public/logo.png`) | Copied as-is | `.vercel/output/static/logo.png` |

Other frameworks follow the same logic with different vocabulary. Astro calls it "server" vs. "static" output modes. SvelteKit distinguishes prerendered pages from server routes. Nuxt separates static generation from server routes. In every case the framework adapter translates to the same Build Output API primitives.

```mermaid
flowchart TD
    A["Route reaches the build step"] --> B{"Is it an API route<br/>(/api/*)?"}
    B -->|"Yes"| E["functions/ — always compute"]
    B -->|"No"| C{"Calls fetch() with no-store,<br/>or reads cookies()/headers()?"}
    C -->|"Yes"| E
    C -->|"No"| D["static/ — pre-rendered HTML"]
```
*What decides whether a route lands as a file or a function during the build.*

### Edge Functions vs. Node.js Functions: a second split within functions

Within the functions side of the split, there is a sub-classification: **Node.js Functions** (the default, run in a full Node.js environment, higher cold-start ceiling) vs. **Edge Functions** (run in a V8 isolate close to the user, sub-millisecond cold start, smaller API surface, tighter bundle size limits).

The `.vc-config.json` inside each `.func` directory specifies which runtime applies:

```json
{ "runtime": "edge", "entrypoint": "index.js" }
```

vs.

```json
{ "runtime": "nodejs20.x", "entrypoint": "index.js", "memory": 1024 }
```

You generally choose this via your framework's configuration (`export const runtime = 'edge'` in Next.js App Router) rather than by editing `.vc-config.json` directly. But knowing the file is there helps you verify the build did what you intended.

### Size limits to know (verify current numbers in docs)

Vercel enforces maximum bundle sizes for functions. As of the time of writing, Node.js serverless functions have an uncompressed maximum of 250 MB (approximately 50 MB compressed); Edge Functions are significantly smaller (single-digit megabytes — check [vercel.com/docs/functions/limitations](https://vercel.com/docs/functions/limitations) for current numbers). Static assets have no individual file size limit worth worrying about in normal use, but extremely large public directories will affect build times. These numbers can change; always check current documentation before architecting around them.

---

## The Workflow (copy this)

This workflow creates a minimal Next.js App Router project with one static page, one SSR page, and one API route, then inspects the build output to verify the classification.

**Prerequisites:** Node.js 18+, a Vercel account, Git.

### Step 1: Scaffold the project

```bash
npx create-next-app@latest vercel-split-demo --typescript --app --no-tailwind --no-eslint --no-src-dir
cd vercel-split-demo
```

### Step 2: Create the three routes

**Static page** — no server dependencies, will be pre-rendered at build time.

`app/about/page.tsx`:
```tsx
export default function AboutPage() {
  return (
    <main>
      <h1>About</h1>
      <p>Built at: {new Date().toISOString()}</p>
    </main>
  );
}
```

**SSR page** — uses `dynamic = 'force-dynamic'` to prevent static generation.

`app/dashboard/page.tsx`:
```tsx
export const dynamic = 'force-dynamic';

export default function DashboardPage() {
  return (
    <main>
      <h1>Dashboard</h1>
      <p>Rendered at: {new Date().toISOString()}</p>
    </main>
  );
}
```

**API route** — always becomes a function.

`app/api/time/route.ts`:
```ts
export const runtime = 'nodejs'; // explicit, but this is the default

export async function GET() {
  return Response.json({ time: new Date().toISOString() });
}
```

### Step 3: Build locally with the Vercel CLI

The `vercel build` command runs your framework build and produces the full `.vercel/output/` directory locally, without deploying anything. This is the fastest way to inspect what Vercel would create.

```bash
npm install -g vercel   # if not installed
vercel build
```

### Step 4: Inspect the output

```bash
# List the top-level structure
ls .vercel/output/

# See what landed as static files
find .vercel/output/static -type f | head -40

# See what became functions
find .vercel/output/functions -name ".vc-config.json" | while read f; do
  echo "--- $f ---"
  cat "$f"
done

# Read the routing table
cat .vercel/output/config.json | python3 -m json.tool | head -80
```

**What you should see:**
- `.vercel/output/static/about.html` (or similar) — the about page was pre-rendered
- `.vercel/output/functions/dashboard.func/` — a function directory for the SSR page
- `.vercel/output/functions/api/time.func/` — a function directory for the API route
- `config.json` routing entries pointing the first two paths to functions and the about path to the filesystem

### Step 5: Verify on the deployed URL

```bash
vercel deploy --prebuilt   # deploy from the local .vercel/output without rebuilding
```

Open the Vercel dashboard for the resulting deployment. Under the **Functions** tab you will see `dashboard` and `api/time` listed but **not** `about`. The about page appears only in the deployment's static file listing.

---

## Produce the Artifact

Complete the table below for your own app. Fill in every route you have (or plan to have), and predict its classification before running `vercel build`. Then run the build and verify.

```
Route                  | Framework type          | Expected output     | Actual output
-----------------------|-------------------------|---------------------|------------------
/                      | SSG (no dynamic data)   | static file         |
/about                 | SSG                     | static file         |
/dashboard             | SSR (force-dynamic)     | function            |
/blog/[slug]           | SSG with generateStaticParams | static files (one per slug) |
/api/time              | API Route               | function            |
/api/webhook           | API Route               | function            |
```

The goal: after running `vercel build`, every row in the "Actual output" column should match your prediction. Mismatches are the most valuable thing — they reveal hidden dynamic dependencies or misconfigured export modes.

A correct prediction table is the artifact for this lesson. Keep it; you will refer back to it when reasoning about caching in L05.

---

## Pitfalls

### Pitfall 1: Assuming SSG when data fetching makes a page dynamic

**What happens:** You write a page that calls `fetch()` inside the component. You expect it to be static, but `vercel build` shows it landing in `.vercel/output/functions/`.

**Why:** In Next.js App Router, Server Components that call `fetch()` with default (no-store) cache semantics, or that call `cookies()` or `headers()`, opt the page into dynamic rendering. The framework marks it as SSR, not SSG.

**Fix:** Audit what each page-level component calls. If you want static generation, either move the data fetch to build time using `generateStaticParams` / `export const revalidate`, or explicitly audit that your `fetch()` calls use caching (`{ cache: 'force-cache' }` or `{ next: { revalidate: N } }`). The `next build` output summary and the `next.config.js` `output: 'export'` flag are useful diagnostic tools.

### Pitfall 2: Large dependencies bundled into functions

**What happens:** Your function fails to deploy with "Serverless Function has exceeded the unzipped maximum size of 250 MB."

**Why:** Node.js functions are bundles — Vercel packages your code and all its `node_modules` dependencies into the `.func` directory. A dependency like `aws-sdk` (which bundles every AWS service) or an unoptimized PDF library can easily push a function over the limit.

**Fix:** Use tree-shakeable imports (`import { S3Client } from '@aws-sdk/client-s3'` not `import AWS from 'aws-sdk'`), externalize large dependencies that are available as platform-provided modules, or move heavy processing to static build time if possible. Check bundle size with `@next/bundle-analyzer` or by inspecting the `.func` directory directly.

### Pitfall 3: Putting a large binary into `public/` and assuming it stays cheap

**What happens:** You add a 400 MB video to `public/`. The build succeeds. But every deploy now uploads that 400 MB to Vercel's static storage, and serving it from the CDN is not free.

**Why:** Static does not mean free or unlimited. Bandwidth and storage have costs, especially on paid plans at scale.

**Fix:** Large media assets belong in dedicated object storage (S3, Cloudflare R2, Vercel Blob if it fits your use case) and should be referenced by URL, not co-located with the app's deploy artifact. Vercel's CDN is excellent for the assets that come from your build — HTML, CSS, JS, small images. It is not a media host.

### Pitfall 4: Confusing "Edge Function" with "CDN caching"

**What happens:** You set `export const runtime = 'edge'` on an API route expecting it to be fast because it's "at the edge." You then add dynamic database queries and are surprised when latency is still high.

**Why:** Edge Functions run geographically close to the user, but if the function makes a round-trip to a database in a single US region, the network savings from the edge runtime are partially or fully offset by the long-haul database trip.

**Fix:** Edge Functions shine for logic that is computation-heavy but data-light (auth token verification, A/B routing, geo-based redirects, request transformation). For data-heavy operations, a Node.js function colocated with your database is often faster end-to-end. The edge/Node distinction is about runtime environment and cold start, not about caching. Caching is separate (covered in L05).

### Pitfall 5: Expecting `vercel.json` rewrites to change function vs. static classification

**What happens:** You add a rewrite in `vercel.json` thinking it will make a function route "serve as a static file."

**Why:** Rewrites change *how requests are routed*, not *what the build produced*. A rewrite from `/legacy/path` to `/dashboard` proxies the request to the dashboard function — it does not make the dashboard static.

**Fix:** Classification happens at build time and is determined entirely by what the framework writes into `.vercel/output/`. If you want a path to be static, the framework must pre-render its content to a file. Routing config can redirect, rewrite, and alias, but it cannot reclassify a function as a static file after the fact.

---

## Terms Used

**Build Output API** — Vercel's versioned file-system specification (currently v3) that defines the contract between any framework's build process and the Vercel deployment platform. Located at `.vercel/output/`. Frameworks write to this directory; Vercel reads it to provision the deployment.

**`.vercel/output/static/`** — The directory where static assets land. Files here are uploaded to Vercel's global edge network and served without compute per request.

**`.vercel/output/functions/`** — The directory where Vercel Functions land. Each function is a `.func` subdirectory containing a `.vc-config.json` and a bundled entrypoint.

**`.vc-config.json`** — The per-function configuration file that specifies runtime (Node.js version or Edge), memory, regions, and other function-level settings.

**`.vercel/output/config.json`** — The top-level deployment manifest: routing rules, image optimization config, framework metadata. Tells Vercel's proxy how to dispatch each incoming request.

**Static Site Generation (SSG)** — A rendering strategy where pages are pre-rendered to HTML during the build. The resulting HTML files land in `.vercel/output/static/`. Zero compute per request.

**Server-Side Rendering (SSR)** — A rendering strategy where pages are rendered per request by a function. The page logic lands in `.vercel/output/functions/`. Compute runs on every uncached request.

**API Route** — A non-page HTTP handler (e.g., `/api/time`). Always becomes a Vercel Function regardless of rendering strategy.

**Node.js Function** — A Vercel Function that runs in a full Node.js environment. Supports the complete Node.js API. Has a higher cold-start overhead than Edge Functions. Maximum uncompressed bundle size approximately 250 MB (check current docs).

**Edge Function** — A Vercel Function that runs in a V8 isolate, geographically distributed close to the user. Sub-millisecond cold start. Restricted Web API surface (no `fs`, limited `node:*` modules). Smaller bundle size limit than Node.js functions (check current docs).

**`vercel build`** — The CLI command that runs your framework's build locally and produces the `.vercel/output/` directory without deploying. The fastest way to inspect build classification.

**`vercel deploy --prebuilt`** — Deploys from an existing `.vercel/output/` directory without re-running the build. Useful for inspecting locally and then deploying the same artifact.

**`handle: filesystem`** — A sentinel route in `config.json` that tells Vercel's proxy to try serving a static file from `.vercel/output/static/` if no earlier routing rule matched.

---

## Going Deeper

This lesson gave you the vocabulary to read a build: static file or function, and why. The next three rungs build on this split directly.

**Immediately useful:** Study the [Build Output API primitives docs](https://vercel.com/docs/build-output-api/primitives) to see prerender functions (the bridge between static and dynamic used by ISR) and how the routing system handles middleware. The spec is short and precise.

**For Next.js users:** Run `next build` and read the terminal output carefully. The build summary prints a route table annotated with `○` (static), `ƒ` (function), and `●` (ISR). Learning to read this table quickly is the single highest-leverage debugging skill for production Next.js on Vercel.

**Next rung — L04: Vercel Functions, Runtimes, and Fluid Compute** — takes the function side of the split and explains exactly how a function executes: cold starts, the Fluid Compute concurrency model that replaced one-request-per-instance serverless, and the runtime differences between Node.js and Edge in practical terms. You now know *what* becomes a function; L04 tells you *how* that function behaves once a request arrives.
