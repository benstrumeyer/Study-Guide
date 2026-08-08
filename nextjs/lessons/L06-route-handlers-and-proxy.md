# Route Handlers and the Proxy Boundary
> **The network edge of your app**: Route handlers own everything that isn't a page; proxy.ts owns every request before it reaches anything.

**Tier:** Advanced  ·  **Lesson handle:** Build a route handler that serves JSON and a webhook receiver, then add a proxy.ts that protects a route group by checking a session cookie and redirecting unauthenticated users — with a matcher that excludes static assets.

---

## Intuition

Imagine your Next.js app as a building. Pages are rooms — visitors walk in and see what's inside. But a building also needs things that aren't rooms: a mailroom that accepts packages from couriers, a security desk that checks IDs before anyone goes upstairs, and a loading dock for bulk deliveries.

Route handlers are the mailroom and loading dock. They accept HTTP requests from the outside world — webhook payloads from Stripe, JSON requests from a mobile app, health-check pings from a load balancer — and respond in kind. They are not pages. They render no UI. They speak raw HTTP.

`proxy.ts` is the security desk. It runs before every request that matches its configuration. Before a visitor reaches any room — any page, any route handler, any static file — the security desk can inspect them, turn them away, redirect them elsewhere, or quietly rewrite where they're actually going. The security desk doesn't know what's in the rooms; it only decides whether you're allowed to proceed.

The critical insight: **proxy.ts is not where you authenticate users. It's where you route traffic based on a lightweight signal** — typically the presence or absence of a session cookie. The real authentication check, the one that touches your database and verifies your JWT, belongs in your layouts, Server Components, or route handlers. The proxy desk checks for a building pass; the room decides whether your specific credentials grant access.

This distinction matters enormously and we'll return to it.

---

## What's Actually Happening

### Route Handlers: `app/api/.../route.ts`

Route handlers live in the `app` directory alongside pages, following the same folder-as-route convention. The file must be named `route.ts` (or `route.js`). A route handler file and a `page.tsx` file **cannot coexist in the same directory segment** — they'd both claim the same URL.

```
app/
  api/
    health/
      route.ts      → GET /api/health
    webhooks/
      stripe/
        route.ts    → POST /api/webhooks/stripe
```

Route handlers export named functions corresponding to HTTP methods:

```typescript
export async function GET(request: Request) { ... }
export async function POST(request: Request) { ... }
export async function PUT(request: Request) { ... }
export async function PATCH(request: Request) { ... }
export async function DELETE(request: Request) { ... }
export async function HEAD(request: Request) { ... }
export async function OPTIONS(request: Request) { ... }
```

The `request` object is a standard Web API `Request` — not Express's `req`, not Node's `IncomingMessage`. You read the body with `await request.json()`, query params with `new URL(request.url).searchParams`, and headers with `request.headers.get('x-signature')`. You return a standard Web API `Response` — or Next.js's `NextResponse`, which extends it.

This is intentional: Next.js is betting on the Web Platform API as the common lingua franca across runtimes. The same `Request`/`Response` code runs on Node.js, the V8 Isolate edge runtime, and in tests without a server.

**Accessing route parameters** (dynamic segments) requires the second argument Next.js passes:

```typescript
// app/api/posts/[id]/route.ts
export async function GET(
  request: Request,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params
  // ...
}
```

Note: in Next.js 15+, `params` is a Promise — you must `await` it.

**Runtime selection** is opt-in. By default, route handlers run on the Node.js runtime. To opt into the edge runtime:

```typescript
export const runtime = 'edge'
```

The edge runtime is a constrained V8 isolate: no `fs`, no native Node modules, a limited subset of Node APIs. The trade-off is cold-start latency — edge functions start in milliseconds vs. potentially hundreds of milliseconds for a Node.js function. Use edge when you need low-latency globally-distributed responses for simple logic; use Node.js when you need the full ecosystem.

### Webhooks: The Idempotency and Verification Problem

A webhook endpoint is a route handler that receives POST requests from third-party services (Stripe, GitHub, Clerk, etc.). Two things matter above all else:

1. **Signature verification.** Every major webhook provider sends a signature header (e.g., `Stripe-Signature`). You must verify it using the provider's library before trusting the payload. An unverified webhook endpoint is an unauthenticated write endpoint exposed to the internet.

2. **Raw body access.** Signature verification is done against the raw, unparsed bytes of the request body. If you parse JSON first and re-serialize, the signature check will fail. In Next.js route handlers, call `await request.text()` (not `request.json()`) and pass the string to the verification function.

3. **Respond fast, process asynchronously.** Webhook providers expect a `200` response within a few seconds or they'll retry. Acknowledge receipt immediately; do the heavy work asynchronously (queue it, use `waitUntil`, etc.).

### `proxy.ts`: The Request Boundary

In Next.js 16, `middleware.ts` was renamed to `proxy.ts`. The exported function changed from `middleware` to `proxy`. A codemod handles the mechanical rename:

```bash
npx @next/codemod@latest middleware-to-proxy
```

`proxy.ts` lives at the root of your project (alongside `next.config.ts`). It exports:
- A `proxy` function that receives a `NextRequest` and returns a `NextResponse` (or `void` to pass through).
- An optional `config` object with a `matcher` array that controls which paths invoke the proxy.

**What the proxy can do:**
- Redirect (`NextResponse.redirect(...)`)
- Rewrite the URL (`NextResponse.rewrite(...)`) — the browser sees one URL, the server renders another
- Set or modify request/response headers (`response.headers.set(...)`)
- Read cookies (`request.cookies.get('name')`)
- Return early with a response (e.g., `401 Unauthorized` for an API gateway pattern)

**What the proxy cannot do (as of Next.js 16):**
- Run on the edge runtime. `proxy.ts` is Node.js only. (If you need edge-runtime logic at this layer, `middleware.ts` still works but is deprecated — check current docs for the roadmap.)
- Execute arbitrary database queries or complex business logic. The proxy runs on every matched request; it must be fast. Keep it to cookie reads, header inspection, and routing decisions.
- Be your sole auth check. Cookies can be forged if your signing secret is compromised. The proxy is a UX optimization (redirect users to `/login` instead of showing a broken page), not a security gate.

**The runtime note in detail:** The edge runtime, which was previously the default for `middleware.ts`, is not available for `proxy.ts`. This is a deliberate architectural decision — Node.js gives you more capabilities (full crypto, more npm packages, consistent behavior) and the rename was partly about making this explicit. If you maintained edge middleware that used only cookie reads and redirects, the migration to proxy.ts is nearly mechanical.

### The Matcher

Without a `matcher`, the proxy function runs on **every single request** — pages, API routes, `/_next/static/**`, image optimization requests, `favicon.ico`. This includes thousands of requests per page load for static assets. You almost never want this.

The matcher is a string or array of strings using path-to-regexp syntax:

```typescript
export const config = {
  matcher: [
    /*
     * Match everything EXCEPT:
     * - _next/static (Next.js static files)
     * - _next/image (image optimization)
     * - favicon.ico
     * - Files with extensions (images, fonts, etc.)
     */
    '/((?!_next/static|_next/image|favicon\\.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp|ico|css|js|woff2?)$).*)',
  ],
}
```

This negative lookahead regex is the standard pattern. Read it as: "match every path, unless it starts with `_next/static`, `_next/image`, or is a file with a known static extension."

For protecting a specific route group, you can be more targeted:

```typescript
export const config = {
  matcher: ['/dashboard/:path*', '/settings/:path*', '/api/private/:path*'],
}
```

The two approaches compose: you can use the broad negative-lookahead for most cases, or enumerate the protected paths precisely.

```mermaid
sequenceDiagram
    participant Browser
    participant Proxy as proxy.ts
    participant Page as (dashboard)/layout.tsx

    Browser->>Proxy: GET /settings
    Proxy->>Proxy: matcher hit, read session cookie
    alt cookie missing
        Proxy-->>Browser: redirect to /login
    else cookie present
        Proxy->>Page: NextResponse.next(), forward request
        Page->>Page: real check, getSession() against auth store
        Page-->>Browser: render settings HTML
    end
```
*The proxy checks for a cookie's presence; the layout is the layer that actually verifies identity.*

---

## The Workflow (Copy This)

**Step 1: Create a JSON API route handler**

1. Create `app/api/health/route.ts`.
2. Export a `GET` function that returns a `Response` with JSON.
3. Run `next dev`, visit `/api/health` in the browser, confirm the JSON response.

**Step 2: Create a webhook receiver**

1. Create `app/api/webhooks/stripe/route.ts`.
2. Export a `POST` function.
3. Read the raw body with `await request.text()`.
4. Read the signature header with `request.headers.get('stripe-signature')`.
5. Verify the signature before doing anything else (use the Stripe SDK's `constructEvent`).
6. Return `new Response('OK', { status: 200 })` immediately.
7. Test with the Stripe CLI's `stripe listen --forward-to localhost:3000/api/webhooks/stripe`.

**Step 3: Add a protected route group**

1. Create `app/(dashboard)/` as a route group.
2. Move (or create) `app/(dashboard)/settings/page.tsx` inside it.
3. Verify the route still works at `/settings`.

**Step 4: Create `proxy.ts`**

1. Create `proxy.ts` at the project root.
2. Export a `proxy` function that reads `request.cookies.get('session')`.
3. If the cookie is absent and the path is under `/settings`, redirect to `/login`.
4. Otherwise, return `NextResponse.next()`.
5. Add a `config` with a matcher that excludes static assets.

**Step 5: Test the proxy**

1. Visit `/settings` without a session cookie — confirm you're redirected to `/login`.
2. Set a session cookie (DevTools → Application → Cookies) and visit `/settings` again — confirm you pass through.
3. Visit `/_next/static/some-file.js` and confirm the proxy doesn't log or intercept it (add a `console.log` in the proxy to verify).

**Step 6: Verify the proxy is not your only guard**

1. Add a server-side session check in `app/(dashboard)/layout.tsx` that calls your real auth library and redirects if the session is invalid.
2. Confirm that even if someone bypasses the proxy (impossible in production, but makes the logic clear), the page itself still redirects.

---

## Produce the Artifact

### `app/api/health/route.ts` — JSON API endpoint

```typescript
export async function GET() {
  return Response.json({
    status: 'ok',
    timestamp: new Date().toISOString(),
  })
}
```

No `request` argument needed when you don't inspect the request. `Response.json()` is the Web Platform static method — no import needed in modern Node.js and Next.js.

### `app/api/webhooks/stripe/route.ts` — Webhook receiver

```typescript
import Stripe from 'stripe'

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!)

export async function POST(request: Request) {
  const rawBody = await request.text()
  const signature = request.headers.get('stripe-signature')

  if (!signature) {
    return new Response('Missing signature', { status: 400 })
  }

  let event: Stripe.Event

  try {
    event = stripe.webhooks.constructEvent(
      rawBody,
      signature,
      process.env.STRIPE_WEBHOOK_SECRET!,
    )
  } catch (err) {
    console.error('Webhook signature verification failed:', err)
    return new Response('Invalid signature', { status: 400 })
  }

  // Acknowledge receipt immediately — do work asynchronously
  switch (event.type) {
    case 'checkout.session.completed':
      // Queue for async processing, or use waitUntil
      console.log('Checkout completed:', event.data.object.id)
      break
    default:
      // Unhandled event types are fine — just ack them
      break
  }

  return new Response('OK', { status: 200 })
}
```

### `app/api/posts/[id]/route.ts` — Dynamic route handler

```typescript
export async function GET(
  request: Request,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params

  // In a real app: fetch from your database
  const post = { id, title: `Post ${id}`, body: 'Hello world' }

  if (!post) {
    return new Response('Not found', { status: 404 })
  }

  return Response.json(post)
}

export async function DELETE(
  request: Request,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params
  // Delete logic here
  return new Response(null, { status: 204 })
}
```

### `proxy.ts` — Session gating with matcher

```typescript
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

// The paths that require authentication
const PROTECTED_PATHS = ['/dashboard', '/settings', '/account']

function isProtectedPath(pathname: string): boolean {
  return PROTECTED_PATHS.some((path) => pathname.startsWith(path))
}

export function proxy(request: NextRequest) {
  const { pathname } = request.nextUrl

  if (isProtectedPath(pathname)) {
    const session = request.cookies.get('session')

    if (!session) {
      // Preserve the intended destination so we can redirect back after login
      const loginUrl = new URL('/login', request.url)
      loginUrl.searchParams.set('next', pathname)
      return NextResponse.redirect(loginUrl)
    }
  }

  return NextResponse.next()
}

export const config = {
  matcher: [
    /*
     * Run on all paths EXCEPT:
     * - Next.js internals (_next/static, _next/image)
     * - favicon.ico
     * - Static file extensions
     */
    '/((?!_next/static|_next/image|favicon\\.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp|ico|css|js|woff2?)$).*)',
  ],
}
```

### `app/(dashboard)/layout.tsx` — The real auth guard

```typescript
import { redirect } from 'next/navigation'
import { getSession } from '@/lib/auth' // Your actual auth library

export default async function DashboardLayout({
  children,
}: {
  children: React.ReactNode
}) {
  // This is the real check — proxy.ts is just a UX optimization
  const session = await getSession()

  if (!session) {
    redirect('/login')
  }

  return (
    <div>
      {/* dashboard chrome */}
      {children}
    </div>
  )
}
```

### File structure summary

```
project-root/
  proxy.ts                              ← request boundary (auth gating, redirects)
  app/
    api/
      health/
        route.ts                        ← GET /api/health
      posts/
        [id]/
          route.ts                      ← GET/DELETE /api/posts/:id
      webhooks/
        stripe/
          route.ts                      ← POST /api/webhooks/stripe
    (dashboard)/
      layout.tsx                        ← real auth guard
      settings/
        page.tsx                        ← /settings
      page.tsx                          ← /dashboard
    login/
      page.tsx                          ← /login
```

---

## Pitfalls

### 1. Parsing JSON before verifying a webhook signature

**Mistake:** Calling `await request.json()` in a webhook handler, then passing the resulting object to the signature verifier.

**Why it fails:** The signature is computed over the raw request body bytes. Once you parse and re-serialize, byte-level details (whitespace, key ordering) may differ, and the hash won't match.

**Fix:** Always use `await request.text()` in webhook handlers. Pass the raw string to the verification function. Only parse as JSON after the signature check passes.

---

### 2. Treating proxy.ts as a security boundary

**Mistake:** Putting your only auth check in `proxy.ts`. Relying on the cookie presence check to secure data.

**Why it fails:** `proxy.ts` checks cookie presence, not validity. A cookie exists, but the session might be expired, revoked, or forged (if your secret leaked). Proxy redirects unauthenticated-looking requests; it cannot verify actual identity.

**Fix:** Always add a real auth check in your layout or page — one that calls your auth library, validates the session token against your store, and redirects if invalid. Think of proxy as a UX layer: it prevents logged-out users from seeing a flash of protected content. Your layout is the actual lock.

---

### 3. No matcher — proxy runs on every static asset

**Mistake:** Exporting a proxy function with no `config.matcher`.

**Why it fails:** Next.js invokes your proxy function for every `_next/static/...` request, every image optimization request, every font file. This adds latency to every byte your app serves.

**Fix:** Always export a `config` with a matcher. At minimum, exclude `_next/static`, `_next/image`, and files with static extensions. The negative lookahead regex in the artifact section is the standard starting point.

---

### 4. Trying to run complex logic in proxy.ts

**Mistake:** Importing your Prisma client or calling your database in `proxy.ts` to check if a user is banned, look up their permissions, etc.

**Why it fails:** Proxy runs on every matched request. A database query per request is catastrophic for latency and DB connection limits. Additionally, since proxy.ts runs in Node.js, heavy imports increase cold start time.

**Fix:** Move permission checks to your layouts and Server Components. If you truly need per-request data (e.g., rate limiting), use a lightweight store like Redis/Upstash that's designed for sub-millisecond reads, not a relational database.

---

### 5. Putting a `route.ts` and `page.tsx` in the same directory

**Mistake:** Creating `app/dashboard/route.ts` and `app/dashboard/page.tsx` side by side.

**Why it fails:** Both files would claim the same URL segment (`/dashboard`). Next.js will throw a build error.

**Fix:** If you need both a UI page and a JSON endpoint under the same conceptual path, use a subdirectory for the API: `app/api/dashboard/route.ts` for the endpoint, `app/dashboard/page.tsx` for the page.

---

### 6. Forgetting to `await params` in dynamic route handlers

**Mistake:** Writing `const { id } = params` instead of `const { id } = await params`.

**Why it fails:** As of Next.js 15, the `params` argument to route handlers (and page components) is a Promise. Accessing it synchronously returns a Promise object, not the value.

**Fix:** Always `await params`. TypeScript will catch this if you type the second argument correctly as `{ params: Promise<{ id: string }> }`.

---

### 7. Using edge runtime in proxy.ts

**Mistake:** Adding `export const runtime = 'edge'` to `proxy.ts` expecting edge deployment.

**Why it fails:** As of Next.js 16, `proxy.ts` runs on the Node.js runtime only. The `runtime` export is ignored or will produce a warning. Edge runtime is no longer supported in the proxy layer.

**Fix:** If you need edge-runtime request interception (e.g., Vercel edge network, Cloudflare Workers), evaluate whether `middleware.ts` (deprecated but still functional for edge) meets your needs while you track Next.js's roadmap for this capability. For most apps, Node.js proxy is fast enough — check current docs for exact runtime support per version.

---

## Terms Used

**Route Handler** — A file named `route.ts` inside the `app` directory that exports HTTP method functions (`GET`, `POST`, etc.) and handles non-page HTTP requests using the Web Platform `Request`/`Response` API.

**Web Platform Request/Response** — The standard browser and server APIs (`Request`, `Response`, `Headers`, `URL`) that Next.js route handlers and proxy use in place of Node.js-specific `http.IncomingMessage`/`http.ServerResponse` objects.

**`proxy.ts`** — The Next.js 16 replacement for `middleware.ts`. A root-level file that exports a `proxy` function and optional `config`. Runs before requests reach any page or route handler. Node.js runtime only.

**`middleware.ts`** — The predecessor to `proxy.ts`. Still functional in Next.js 16 for edge-runtime use cases but deprecated. Will be removed in a future version.

**Matcher** — The `config.matcher` array exported from `proxy.ts` (or `middleware.ts`) that restricts which paths invoke the proxy function. Uses path-to-regexp syntax with support for negative lookaheads.

**Edge Runtime** — A V8 isolate-based execution environment with minimal API surface and very low cold-start latency. Available for route handlers via `export const runtime = 'edge'`. No longer available for `proxy.ts` as of Next.js 16.

**Node.js Runtime** — The default execution environment for route handlers and proxy.ts. Full Node.js API access, npm ecosystem, higher cold-start potential, no geographic distribution by default (varies by platform).

**Webhook** — An HTTP POST request sent by a third-party service (Stripe, GitHub, etc.) to notify your app of an event. Must be verified via a signature header before the payload is trusted.

**Signature Verification** — The process of computing an HMAC over the raw request body using a shared secret and comparing it to the signature the provider sent in a header. Must be done before parsing the body as JSON.

**Route Group** — A directory in the `app` folder wrapped in parentheses, e.g., `(dashboard)`, that organizes routes without contributing to the URL path. Used to apply shared layouts to a subset of routes.

**`NextResponse.redirect()`** — Returns a response that tells the browser to navigate to a new URL (3xx redirect). Used in proxy.ts to send unauthenticated users to the login page.

**`NextResponse.rewrite()`** — Returns a response that instructs Next.js to render a different URL while keeping the browser's address bar unchanged. Used for A/B testing, path aliasing, and feature flags.

**`NextResponse.next()`** — Passes the request through to the next handler unchanged. The proxy equivalent of "no action — proceed normally."

**BFF (Backend for Frontend)** — A pattern where a route handler acts as an adapter between your frontend and one or more external APIs, allowing the browser to make one simple request while the server orchestrates multiple calls, handles auth, and shapes the response.

---

## Going Deeper

### What to study next

**Caching behavior of route handlers** — Route handlers that use only `GET` and don't access dynamic data can be statically generated at build time, just like pages. Understanding when Next.js caches route handler responses (and when it doesn't) is essential before you move to Lesson 7's deep dive on the full caching model. The behavior changed meaningfully between Next.js 14 and 15, so verify against current docs.

**`waitUntil` for fire-and-forget** — Serverless and edge functions terminate when they return a response. If you want to kick off async work (logging, analytics, queue publishing) after responding to a webhook, look into the `waitUntil` API available on some runtimes and platforms. Without it, your async work is killed the moment you return `200 OK`.

**Header manipulation in proxy.ts** — You can set request headers in proxy.ts that your Server Components and route handlers can read via `headers()`. This is a clean way to pass lightweight, pre-computed signals (geo, experiment bucket, session ID) to your app without re-computing them on every render.

**Secure cookie patterns** — The session cookie approach in this lesson checks for presence only. Production apps use signed, HttpOnly, Secure cookies (set by your auth library on login) and verify the signature on the server. Explore how libraries like Auth.js (formerly NextAuth), Lucia, or Better Auth set and validate session cookies in the context of proxy.ts.

### Bridge to Lesson 7

You've now built all the entry points into your app: pages, route handlers, and the proxy boundary. Every one of these has a caching story that Next.js manages on your behalf — and the rules are subtler than they look. Lesson 7 maps out the full layered caching model: what runs at the CDN edge, what lives in the server's in-memory cache, what goes in the fetch cache, and how these layers interact. Once you understand that model precisely, the "why is my data stale?" question finally has a definitive answer.
