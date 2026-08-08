# Vercel Functions, Runtimes, and Fluid Compute
> **Concurrent, not isolated**: Fluid Compute lets one function instance handle many requests at once — and that changes everything about how you reason about performance and cost.

**Tier:** Novice  ·  **Lesson handle:** Deploy a function that does I/O (an external API call), confirm it runs under Fluid Compute, and explain why concurrent in-instance execution makes I/O-bound workloads cheaper than the old one-instance-per-request model.

---

## Intuition

Picture a restaurant kitchen under the old serverless model. Every single diner who walks in triggers the hiring of a brand-new cook, who then spends 90% of their shift standing at the stove *waiting* for water to boil. The moment the dish is served, that cook is let go — permanently. The next diner? Another fresh hire.

That is exactly how classic serverless functions worked. One request in, one instance spun up. Most of the wall-clock time was spent waiting on I/O: a database query, a downstream API, an AI model generating tokens. But you were billed for the entire duration, even the idle stretches. And every incoming request that arrived while that instance was busy would trigger *another* cold start, another fresh cook.

**Fluid Compute scraps this model.** Instead of one cook per diner, you have a small team of experienced cooks who stay on shift. When a new order arrives while they're waiting for something to boil, one of them picks it up. No new hire. No onboarding lag. The kitchen scales out only when every cook is genuinely occupied — and even then, Vercel pre-warms a spare cook in the background so the next burst arrives to a warm kitchen.

The key insight: **I/O time is free time for the CPU.** Under Fluid Compute, that free time can be used to serve another concurrent request on the same instance. This is the entire reason I/O-heavy workloads — database queries, AI inference, third-party API calls — see dramatic cost reductions (Vercel reports up to 85–90% lower compute costs in high-idle workloads). The CPU actually works less than you thought; you were just paying for its idle time before.

---

## What's actually happening

### The function execution model, then and now

Before Fluid Compute, Vercel's serverless functions operated on a strict one-instance-per-in-flight-request rule. Each function invocation ran in full isolation: separate process, separate memory, separate lifecycle. Concurrency was achieved *horizontally* — by spinning up more instances, each fully independent.

Fluid Compute relaxes this. A single running function instance can now accept **multiple concurrent requests**. The Node.js runtime is naturally well-suited to this: it has a non-blocking event loop, so while one request's promise is awaiting a database response, the event loop is free to begin processing the next incoming request. Fluid Compute simply opens the door for Vercel's infrastructure to route additional requests to an already-warm instance instead of always spawning a new one.

### Runtimes available today

Vercel Functions support three runtimes. Understanding which one to reach for — and which one to avoid — is a core skill.

**Node.js (the default and recommended runtime)**
Vercel currently supports Node.js 20.x, 22.x, and 24.x. As of early 2026, **Node.js 24.x is the default** for new projects. Vercel automatically applies minor and patch updates within a version (e.g., security patches). Node.js 18 was deprecated for builds and functions in September 2025; Node.js 16 in January 2025. Always check [the supported versions page](https://vercel.com/docs/functions/runtimes/node-js/node-js-versions) before locking a version.

Node.js is the runtime that gets **all of Fluid Compute's features**: concurrency, bytecode caching, warm reuse, `waitUntil`, and Active CPU pricing. It has access to the full Node.js standard library and native modules.

**Edge Runtime (use sparingly, migrate to Node.js)**
The Edge Runtime runs on V8 isolates — the same engine that powers Cloudflare Workers. It does *not* use containers or VMs. It boots in microseconds, runs globally close to the user, and has an extremely small API surface (no `fs`, no full Node.js stdlib, no native modules). It uses ES Modules.

Crucially: **standalone Edge Functions are deprecated.** Vercel now recommends migrating Edge Function logic to the Node.js runtime for improved performance and full API access. The Edge Runtime *still exists* but in a narrower role: it powers **Vercel Routing Middleware** (formerly Edge Middleware), which runs *before the cache* and is the right place for lightweight routing decisions — geolocation redirects, A/B assignment, auth token inspection. For any route that does real work, use Node.js.

Both runtimes now run on Fluid Compute with Active CPU pricing.

**Python (Fluid Compute supported)**
Python is available as an additional runtime for functions. It supports Fluid Compute and Active CPU pricing. This lesson focuses on Node.js since it is the default and most fully featured.

### Fluid Compute: the three mechanisms

There are three distinct mechanisms that make Fluid Compute meaningfully different from the old serverless model. Understanding each separately prevents confusion.

**1. Optimized Concurrency (concurrent requests per instance)**
When a request arrives and a warm instance already exists with idle CPU capacity, Vercel routes the new request to that instance rather than spawning a fresh one. Inside the Node.js runtime, the event loop handles both requests concurrently. This is the core of Fluid Compute's efficiency for I/O-bound workloads. The instance is not running requests *in parallel* on multiple CPU cores (JavaScript is still single-threaded); it is *interleaving* them during the I/O wait periods, which is exactly where the savings come from.

```mermaid
sequenceDiagram
    participant A as Client A
    participant B as Client B
    participant I as Warm Instance
    participant DB as Database
    A->>I: GET /api/data
    I->>DB: query (await)
    Note over I: event loop free during the wait
    B->>I: GET /api/data
    I->>DB: query (await)
    DB-->>I: rows for A
    I-->>A: response
    DB-->>I: rows for B
    I-->>B: response
```
*Two concurrent requests interleaved on one warm instance during I/O wait — not two separate instances.*

**2. Warm Reuse and Proactive Pre-warming**
When a request finishes, the instance is not immediately killed. Vercel keeps it alive ("warm") and eligible to accept the next request. Additionally, Fluid Compute proactively pre-warms idle instances in the background so that the next invocation hits a warm path even after a quiet period. This is what Vercel calls "scale to one": the goal is to always have at least one pre-warmed instance ready rather than scaling to zero and suffering a cold start.

**3. Bytecode Caching (Node.js 20+)**
On Node.js 20 and above, Vercel compiles your function's JavaScript to V8 bytecode on the *first* cold start and then caches that bytecode. Subsequent cold starts skip recompilation entirely. For functions with large dependency trees — anything pulling in an ORM, a validation library, or an AI SDK — this produces a measurable reduction in cold start latency, since JavaScript parsing and compilation is often a significant fraction of initialization time.

### Active CPU pricing: you pay for work, not waiting

The old serverless pricing model charged for the entire wall-clock duration of a function invocation — including every millisecond spent waiting on a database. Fluid Compute introduces **Active CPU pricing**, which decouples billing into two dimensions:

- **Active CPU time**: milliseconds during which your code is *actually executing on the CPU* (processing request, transforming data, building a response). Priced per vCPU-hour.
- **Provisioned Memory**: the memory footprint of your function while it is alive, even during I/O waits. Priced at a much lower rate per GB-hour.

In practice: if your function takes 500ms wall-clock time but 450ms of that is waiting on a database query, you are billed for ~50ms of Active CPU plus 500ms of provisioned memory. On the old model you were billed for 500ms of compute. The savings compound dramatically for AI inference workloads where a single function invocation might spend 5–10 seconds waiting for a model to generate tokens.

Check [Vercel's current pricing page](https://vercel.com/docs/functions/usage-and-pricing) for exact figures; they update these numbers as the platform matures.

### Regions and execution location

Vercel Functions using the **Node.js runtime default to Washington D.C., USA (iad1)**. This default exists because most external data sources (managed databases, third-party APIs) tend to be hosted on AWS us-east-1, which is geographically close. Co-locating your function with your data reduces the latency of every database round-trip inside your function.

You can override this:
- In `vercel.json` via the `regions` field
- In your project's dashboard under Settings → Functions
- Per-function via the `functions` configuration block

Pro plans allow up to three regions. Enterprise allows unlimited. Multi-region functions run an independent instance per region — Fluid Compute's concurrency benefits apply within each region independently.

If you need low-latency *response* to users globally (not data proximity), consider whether Routing Middleware handles your use case, since Middleware still runs at the edge closest to the user.

### `waitUntil` and after-response work

Vercel Functions support a `waitUntil` API (imported from `@vercel/functions`) that lets you register a promise that should complete *after the response has been sent to the client*. The function instance stays alive until that promise resolves, but the user's browser already received the response.

```ts
import { waitUntil } from '@vercel/functions';

export async function GET(request: Request) {
  const data = await fetchData();
  const response = new Response(JSON.stringify(data));

  // This runs after the response is sent — doesn't block the user
  waitUntil(logAnalytics(request, data));

  return response;
}
```

Typical uses:
- Sending analytics events to a third-party service
- Writing to a slow logging sink
- Warming a cache entry for a related resource
- Triggering a webhook without delaying the response

Important constraints: the promise passed to `waitUntil` shares the function's **maximum duration** limit. If your function's max duration is 30 seconds, the background work must complete within that wall-clock window from when the function was invoked — not 30 seconds after the response was sent. If the function times out, background promises are cancelled.

If you are on **Next.js 15.1 or above**, use `after()` from `next/server` instead. It is the framework-native equivalent.

### The `@vercel/functions` package

The `@vercel/functions` package is the runtime helper library for Vercel Functions. It provides:
- `waitUntil(promise)` — post-response background tasks
- Typed request/response helpers
- IP geolocation utilities
- Other runtime introspection utilities

Install it in any project that deploys Vercel Functions:

```bash
npm install @vercel/functions
```

---

## The workflow (copy this)

This is the sequence to go from zero to a deployed I/O-bound function running on Fluid Compute.

1. **Create the API route file.** In a Next.js App Router project, create `app/api/quote/route.ts`. In a plain Vercel project, create `api/quote.ts`.

2. **Write a function that does real I/O.** Fetch from a public JSON API — this makes the I/O-bound nature concrete and observable. See the artifact below.

3. **Add `@vercel/functions` to your project.** Run `npm install @vercel/functions`. Import `waitUntil` in your handler.

4. **Confirm Fluid Compute is active.** In your Vercel project dashboard, navigate to Settings → Functions. Fluid Compute is enabled by default for all new projects. You will see "Fluid Compute" listed as the compute model. If you are on an older project, the toggle may need to be turned on.

5. **Deploy.** Push to your connected Git branch. Vercel builds and deploys.

6. **Invoke the function and read the logs.** In the Vercel dashboard, open the deployment → Functions tab → click your function → view real-time logs. You should see your `console.log` entries and the duration of the invocation.

7. **Invoke it concurrently.** From your terminal, fire two requests at once:
   ```bash
   curl https://your-project.vercel.app/api/quote &
   curl https://your-project.vercel.app/api/quote &
   wait
   ```
   Check the Function logs. Both requests may log from the *same instance ID* — that is Fluid Compute's concurrency in action.

8. **Check the region.** The response headers will include `x-vercel-id` which encodes the region (e.g., `iad1::` prefix). Confirm it matches your configured region or the default `iad1`.

---

## Produce the artifact

Below is a complete, working Next.js App Router API route. Deploy this, invoke it, and you have proven the lesson.

**`app/api/quote/route.ts`**

```typescript
import { waitUntil } from '@vercel/functions';
import { NextRequest, NextResponse } from 'next/server';

// This function is intentionally I/O-bound:
// it calls an external API and waits for the response.
// Under Fluid Compute, the waiting time is cheap —
// the instance can serve other requests during the await.

export async function GET(request: NextRequest) {
  const start = Date.now();

  // --- I/O: external API call ---
  // Using a public quotes API as a simple, dependency-free example.
  // In production this would be your database query or internal service.
  const res = await fetch('https://dummyjson.com/quotes/random', {
    // Tell Vercel's cache NOT to cache this fetch, so every invocation
    // hits the network and we actually do I/O every time.
    cache: 'no-store',
  });

  if (!res.ok) {
    return NextResponse.json({ error: 'upstream failed' }, { status: 502 });
  }

  const quote = await res.json();
  const ioMs = Date.now() - start;

  // --- After-response work via waitUntil ---
  // This runs AFTER the response is sent. The user isn't waiting for it.
  waitUntil(
    logRequest({
      path: request.nextUrl.pathname,
      ioMs,
      quote: quote.quote,
    })
  );

  return NextResponse.json({
    quote: quote.quote,
    author: quote.author,
    meta: {
      ioMs,
      note: 'Active CPU billed only during processing, not during the fetch await.',
    },
  });
}

// Simulates a slow analytics write — e.g., to a logging service.
// Because it runs inside waitUntil, the user never waits for this.
async function logRequest(data: {
  path: string;
  ioMs: number;
  quote: string;
}) {
  // In production: await analyticsClient.track(data);
  // Here: simulate 200ms write latency
  await new Promise((resolve) => setTimeout(resolve, 200));
  console.log('[analytics] logged request:', JSON.stringify(data));
}
```

**`vercel.json`** (optional — shows explicit region and max duration)

```json
{
  "functions": {
    "app/api/quote/route.ts": {
      "maxDuration": 30
    }
  },
  "regions": ["iad1"]
}
```

**What to observe after deploying:**
- The response arrives quickly — the client is not waiting for the 200ms analytics write.
- The Vercel function logs show the `[analytics] logged request:` line appearing *after* the request completed from the client's perspective.
- The `ioMs` field in the response tells you how long the external fetch took. Under Active CPU pricing, that wait time costs only the (much cheaper) provisioned memory rate, not active CPU.
- If you send concurrent requests, check the `x-vercel-id` response header on both — you may see the same region prefix, indicating reuse of a warm instance.

---

## Pitfalls

**Pitfall 1: Assuming one request = one instance, always**
Old mental model: "each request is isolated, so I can freely mutate module-level variables." Under Fluid Compute, two concurrent requests on the same instance *share* module-level state. If your function caches something in a module-level `let` variable and modifies it per-request, concurrent requests will race over it.

Fix: treat module-level variables as shared, read-only after initialization. Use them for things that are safe to share: database connection pools, initialized SDK clients, pre-parsed config. Never store per-request state at module scope.

**Pitfall 2: Expecting `waitUntil` work to complete after the function's max duration**
A common misconception: "I responded to the user, so now I have another 30 seconds for background work." Wrong. The max duration clock starts when the function is *invoked*, not when the response is sent. If your function's max duration is 30 seconds and the response goes out at second 25, background work has 5 seconds remaining.

Fix: keep background work fast and bounded. For genuinely long background jobs (minutes), use a queue or an external job runner — not `waitUntil`.

**Pitfall 3: Using the Edge Runtime for logic that needs Node.js APIs**
Edge Runtime does not have `fs`, `crypto` (full), `net`, or most native modules. Teams sometimes start with Edge for its "fast cold start" reputation and then hit a wall when they need a database driver or a cryptography library.

Fix: start with the Node.js runtime by default. Bytecode caching (Node.js 20+) closes most of the cold-start gap. Only reach for Edge Runtime if you need the request-inspection semantics of Routing Middleware.

**Pitfall 4: Forgetting that Edge Functions (standalone) are deprecated**
If you find tutorials or older Vercel docs describing standalone Edge Functions as the low-latency choice, those docs are outdated. The current guidance is to use the Node.js runtime for functions and the Edge Runtime only inside Routing Middleware.

Fix: when you see `export const runtime = 'edge'` on a route that isn't middleware, evaluate migrating it to the Node.js runtime. Remove the export entirely — Node.js is the default.

**Pitfall 5: Pinning to a deprecated Node.js version**
Node.js 16 was deprecated in January 2025 and Node.js 18 in September 2025. If your `package.json` or Vercel project settings pin to these versions, your builds will eventually break or lose support.

Fix: check your project's Node.js version in Vercel dashboard → Settings → General → Node.js Version. Pin to 20.x, 22.x, or 24.x. Run `node --version` locally and keep it in sync.

**Pitfall 6: Deploying a function to the wrong region relative to your database**
A function in `sfo1` (San Francisco) making queries to a Postgres database in `us-east-1` (Virginia) adds ~70ms of round-trip latency to *every single database call* inside your function. If a single page request triggers 10 queries, that is 700ms added purely by geography.

Fix: co-locate your function region with your database's region. The Vercel default of `iad1` (Washington D.C.) is chosen precisely because it is close to AWS us-east-1. Only change the region if you have a specific reason — and when you do, move your database too.

**Pitfall 7: Expecting Fluid Compute to help CPU-bound functions**
Fluid Compute's concurrency wins come from I/O wait time. If your function is doing heavy CPU work — image processing, cryptographic computation, large data transformations — there is no wait time to fill with another request. CPU-bound functions see little benefit from Fluid Compute's concurrency; they will still scale horizontally.

Fix: for genuinely CPU-bound work, consider whether a different architecture is appropriate — offloading to a background job, using a specialized worker, or caching the result so the CPU work happens less often.

---

## Terms used

**Vercel Function**
The current unified name for server-side compute on Vercel. Previously split into "Serverless Functions" and "Edge Functions." All Vercel Functions now run on Fluid Compute with Active CPU pricing.

**Node.js Runtime**
The default execution environment for Vercel Functions. Runs in a container/VM with full access to the Node.js standard library, native modules, and npm packages. Supports Fluid Compute in full.

**Edge Runtime**
A V8-isolate-based execution environment with a minimal API surface (no full Node.js stdlib). Boots faster but has fewer capabilities. Standalone Edge Functions are deprecated; the Edge Runtime now lives primarily inside Routing Middleware.

**Routing Middleware (formerly Edge Middleware)**
A special function type that runs *before the cache* at the edge, close to the user. Used for routing decisions: redirects, rewrites, auth checks, geolocation. Distinct from regular Vercel Functions. Still uses the Edge Runtime by default.

**Fluid Compute**
Vercel's current compute model (generally available as of 2024–2025, now the default). Allows a single function instance to handle multiple concurrent requests, reuse warm instances, and use bytecode caching. Replaces the strict one-instance-per-request serverless model.

**Optimized Concurrency**
The specific Fluid Compute behavior where multiple in-flight requests share a single warm function instance, interleaved during I/O wait periods by Node.js's event loop.

**Cold Start**
The latency incurred when a function request arrives and no warm instance exists. A new instance must be initialized: container boot, runtime startup, module evaluation, and bytecode compilation. Fluid Compute reduces cold starts through warm reuse and pre-warming.

**Warm Instance**
A function instance that has already been initialized and is kept alive between requests. Subsequent requests to a warm instance skip initialization entirely.

**Bytecode Caching**
A Node.js 20+ optimization where Vercel compiles your function's JavaScript to V8 bytecode on the first cold start and caches it. Subsequent cold starts skip parsing and compilation.

**Active CPU Pricing**
Vercel's billing model for Fluid Compute functions. Charges separately for CPU-active time (at a higher rate) and provisioned memory (at a lower rate), so I/O wait time is no longer billed at full compute rates.

**Provisioned Memory**
The memory allocated to keep a function instance alive. Billed at a much lower rate than Active CPU time. Incurred during both active execution and I/O wait.

**`waitUntil(promise)`**
An API from `@vercel/functions` that registers a promise to run after the response has been sent. The function instance stays alive to complete the promise. Does not block the client. Shares the function's overall max duration.

**`after()` (Next.js 15.1+)**
The Next.js-native equivalent of `waitUntil`. Import from `next/server`. Prefer this over `waitUntil` in Next.js 15.1+ projects.

**Max Duration**
A per-function configuration setting (in seconds) that caps total function execution time. For Pro and Enterprise plans with Fluid Compute, this can be set up to 30 minutes. Free/Hobby plans have a lower limit — check current docs for exact figures.

**`x-vercel-id` header**
A response header set by Vercel that encodes the deployment ID, region, and instance information. Useful for debugging: you can read the region prefix (e.g., `iad1::`) and confirm which instance served the request.

**iad1**
Vercel's identifier for the Washington D.C., USA region. The default region for Node.js runtime functions, chosen for proximity to AWS us-east-1 where most managed databases are hosted.

---

## Going deeper

With this lesson you can reason about *how* a function executes: which runtime, which region, whether it is warm, whether I/O is cheap under Active CPU pricing. The next layer is understanding what happens *before* the function runs — specifically, the CDN and caching model that sits in front of your functions and serves a large fraction of traffic without touching your function at all.

**Next rung (L05): The CDN and Caching Model.** You will learn to read cache headers as a diagnostic surface, understand the multi-layer cache topology (CDN edge → regional → origin), and reason about when your function actually runs versus when a cached response is served. This is the bridge between "my function ran" and the ISR and streaming machinery built directly on top of it.

Before moving on, make sure you can answer these from memory:
- Why does concurrent in-instance execution save money specifically for I/O-bound functions but not CPU-bound ones?
- What is the difference between Routing Middleware and a Vercel Function using the Edge Runtime?
- Where does the `waitUntil` clock start — at function invocation or at response send?
- Why does co-locating your function region with your database matter more than co-locating it with your users?
