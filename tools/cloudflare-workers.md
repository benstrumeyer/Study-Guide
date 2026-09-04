# Cloudflare Workers

> Code that runs in Cloudflare's edge network on V8 isolates, with static files served free alongside it. **Concept guide:** [serverless-architecture](../serverless-architecture/_index.md) in the study-guides workspace.

## Edge Compute Platform Comparison

| | **Cloudflare Workers** | **Vercel** | **Netlify Edge Functions** | **Deno Deploy** | **AWS Lambda@Edge** | **Fastly Compute** |
|---|---|---|---|---|---|---|
| **Isolation primitive** (decides cold start) | V8 isolate | Node.js on Fluid compute (Edge runtime deprecated) | V8 isolate (Deno runtime) | V8 isolate (Deno 2.0) | microVM (Node.js / Python) | Wasm sandbox (Wasmtime) |
| **Cold start** | "around a hundred times faster than a Node process on a container or virtual machine" | Container-class; Fluid keeps instances warm across invocations | Isolate-class | Isolate-class | Container-class; AWS publishes no figure | "microseconds"; 35.4 µs claimed at 2019 launch, not restated in current docs |
| **Where it executes** | Every location in Cloudflare's network | Regional (function regions), not per-PoP | Deno edge network | Deno edge network | Regional edge caches, 10,000 req/s **per Region** | Fastly PoPs |
| **What you're billed for** | CPU time only — *"No charge or limit for duration"* | Active CPU + provisioned memory GB-hrs + invocations | Credits: web requests 2 per 10,000, bandwidth 20/GB | Requests + egress + active CPU-hrs + GB-hrs | Requests + GB-seconds (wall clock) | Requests + vCPU-ms (idle excluded) |
| **Free tier** | 100,000 req/day, 10 ms CPU/req | Hobby: 1M invocations, 4 active CPU-hrs, 360 GB-hrs (non-commercial only) | 300 credits/mo, hard stop | 1M req, 20 GiB egress, 10 CPU-hrs | **None** — *"There is no free tier for Lambda@Edge at this time"* | 10M req/mo + 100M vCPU-ms/mo |
| **Paid entry** | $5/mo → 10M req + 30M CPU-ms; $0.30/M req after | Pro $20/seat/mo; iad1 $0.128/CPU-hr, $0.60/M invocations | Personal $9/mo → 1,000 credits | Pro $20/mo | $0.60/M req + $0.00005001/GB-s (~3× standard Lambda) | $0.50/M req + $0.05/M vCPU-ms |
| **Static assets** | Free and unlimited, no storage cost, no Worker invocation | Billed as bandwidth/requests | 20 credits/GB bandwidth | Counts against egress quota | N/A (CloudFront bills separately) | Billed as requests |
| **Memory ceiling** | 128 MB per isolate | Provisioned, billed by GB-hr | 512 MB per deployed set | 512 MB | 128 MB viewer / 10,240 MB origin | 128 MB minimum billing unit |
| **Max execution** | 10 ms CPU free; 30 s CPU paid, raisable to 5 min | 300 s Hobby; 800 s Pro | 50 ms CPU per request | — | 30 s | — |
| **Outbound network from the function** | Yes (50 subrequests free / 10,000 paid) | Yes | Yes | Yes | Yes | Yes |

The lightweight AWS option, **CloudFront Functions**, is a different animal from Lambda@Edge: $0.10/M invocations with 2M free per month, but ECMAScript 5.1 only, 2 MB memory, 10 KB max code size, submillisecond duration, and **no network access, no file system, no request body**. It is a header-rewriter, not a place to put an application.

## Cache Edge vs Isolate Edge vs Wasm Edge vs microVM Serverless

| | Definition | Example |
|---|---|---|
| **Cache edge** | The PoP stores and replays bytes your origin produced. It has no ability to execute your logic; every dynamic decision is a trip to the origin. | Plain CloudFront or Cloudflare CDN in front of an origin server. |
| **Isolate edge** | Each request gets a V8 isolate — a fresh JS context inside an already-running process. No process to fork, so startup is sub-millisecond and memory overhead is "an order of magnitude less" than a container. Cost: you get a JS/Wasm sandbox, not Node, so native modules and raw sockets are constrained. | Cloudflare Workers, Deno Deploy, Netlify Edge Functions. |
| **Wasm edge** | Your code is compiled ahead of time to WebAssembly and instantiated per request. Same "no process boot" property as isolates, plus you can ship Rust/Go/C. Cost: a compile step and a narrower ecosystem. | Fastly Compute (Wasmtime). |
| **microVM serverless** | Each concurrent execution gets a real VM with a real kernel and a real Node/Python process. You get the full runtime and full filesystem. Cost: the boot is the cold start, and you are billed for wall-clock time including time spent waiting on I/O. | AWS Lambda / Lambda@Edge; Vercel's Node.js runtime on Fluid compute. |

**Synthesis:** the question is never "is it at the edge" — it is *what has to be constructed before your first line runs*, because that construction is the cold start, and whether the meter runs while you wait on I/O.

## Gotchas & Mental Model Traps

1. **"I'll point the DNS at the Worker after I add the custom domain."** — Backwards. Adding a Custom Domain *auto-creates* the DNS record and issues the certificate for you: *"Cloudflare will create DNS records and issue necessary certificates on your behalf."* If a conflicting record already exists it fails outright — *"You cannot create a Custom Domain on a hostname with an existing CNAME DNS record."* Delete the stale record first, then add the domain; do not hand-write the record afterward.
2. **"Custom Domains and Routes are the same thing with different UI."** — A Route matches a pattern including paths (`example.com/api/*`). A Custom Domain points *all* paths of the hostname at the Worker and makes the Worker an origin, so other Workers can reach it with `fetch()` instead of needing a service binding.
3. **"My Worker is slow because a request took 8 seconds."** — Wall-clock time is neither billed nor limited on the Standard model: *"No charge or limit for duration."* The 10 ms free / 30 s paid ceiling is **CPU** time, and waiting on a subrequest does not count. A slow Worker is usually a slow dependency, not a Worker problem — and it is not costing you extra.
4. **"Static files will eat my request quota."** — They will not. *"Requests to static assets are free and unlimited"* and *"There is no additional cost for storing Assets."* Only requests that actually execute your script are billed.
5. **`run_worker_first` turns free-tier overage into a 429, not a fallback.** — Normally exceeding the free request limit still leaves assets servable. With `run_worker_first`, matching requests always invoke the script, so overage returns 429 instead of quietly serving the file.
6. **128 MB is per isolate, and it includes Wasm.** — Both the JS heap and any WebAssembly allocation live in the same 128 MB. Large model files, big in-memory indexes, and "just buffer the whole upload" patterns do not fit; stream, or push the state into R2/KV/D1.
7. **Free-tier requests reset at midnight UTC, not at your local midnight or your signup anniversary.** — Plan burst tests accordingly.

## Common Misconceptions

1. **"Cloudflare Pages is the product for static sites; Workers is for APIs."** — Not anymore. The Pages docs now carry a banner directing new work elsewhere: *"Workers supports most Pages use cases and offers a broader feature set. It is Cloudflare's primary platform for building applications. Start new projects with Workers."* Pages still runs and is still supported, but new static work belongs on Workers Static Assets. (Note: "maintenance mode" is community shorthand — Cloudflare's own wording is the banner above, so quote the banner, not the slang.) A few Pages features still lag on Workers: custom branch aliases are "coming soon", Early Hints needs manual zone config, and Workers custom domains require Cloudflare-managed nameservers.
2. **"Edge functions are always the fastest option."** — Only if your data is also at the edge. An isolate in Sydney that makes three round trips to a Postgres box in us-east-1 is slower than a regional function sitting next to that database. Edge compute pays off when the work is self-contained or the data is replicated.
3. **"Vercel's Edge Runtime is the modern choice."** — It is being wound down. Vercel's own docs say *"We recommend migrating from edge to Node.js for improved performance and reliability"* and *"Starting in Next.js 16.3, setting `runtime = 'edge'` is no longer supported."* Both runtimes now sit on Fluid compute with Active CPU pricing, so the historical "edge is cheaper" reasoning no longer holds there.
4. **"Lambda@Edge is covered by the Lambda free tier."** — It is not. AWS states plainly: *"There is no free tier for Lambda@Edge at this time."* At $0.60 per million requests it is roughly 3× the price of standard Lambda, and it bills GB-seconds of wall clock, so a function that waits on a slow origin costs more than one that does not.
5. **"Serving assets from a Worker means every asset request boots my code."** — No. The asset router serves matched files without invoking the script at all, which is exactly why those requests are free.
6. **"Blocking AI crawlers requires an Enterprise plan."** — AI Crawl Control is available on all plans including Free, and lets you set allow or block rules for individual crawlers by name rather than an all-or-nothing robots.txt gesture.

## Further Reading

1. **[Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/)** — the CPU-time billing model, free/paid tiers, and the "no charge or limit for duration" statement.
2. **[Workers limits](https://developers.cloudflare.com/workers/platform/limits/)** — 100k req/day free, CPU ceilings, 128 MB memory, subrequest and script-size caps, static-asset file limits.
3. **[How Workers works](https://developers.cloudflare.com/workers/reference/how-workers-works/)** — the V8 isolate model and why startup beats a container process.
4. **[Static Assets: billing and limitations](https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/)** — "free and unlimited" asset requests, no storage cost, and the `run_worker_first` 429 caveat.
5. **[Workers Custom Domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/)** — automatic DNS record and certificate creation, the CNAME-conflict restriction, and Custom Domains vs Routes.
6. **[Cloudflare Pages docs](https://developers.cloudflare.com/pages/)** — carries the "Start new projects with Workers" banner.
7. **[Migrate from Pages to Workers](https://developers.cloudflare.com/workers/static-assets/migrate-from-pages/)** — the feature-parity matrix, including what Workers still lacks.
8. **[Vercel Functions usage and pricing](https://vercel.com/docs/functions/usage-and-pricing)** — Active CPU, provisioned memory, invocation pricing, and Hobby allowances.
9. **[Vercel Edge runtime](https://vercel.com/docs/functions/runtimes/edge)** — the deprecation notice recommending migration to Node.js.
10. **[Netlify Edge Functions overview](https://docs.netlify.com/build/edge-functions/overview/)** — confirms the Deno runtime; the [limits page](https://docs.netlify.com/build/edge-functions/limits/) has the 50 ms CPU cap.
11. **[How Netlify credits work](https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/how-credits-work/)** — the credit-based model that replaced per-invocation billing.
12. **[Deno Deploy pricing](https://deno.com/deploy/pricing)** — free/Pro/Builder quotas and overage rates.
13. **[AWS CloudFront pay-as-you-go pricing](https://aws.amazon.com/cloudfront/pricing/pay-as-you-go/)** — Lambda@Edge rates, the explicit "no free tier" note, and CloudFront Functions pricing.
14. **[Choosing between CloudFront Functions and Lambda@Edge](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/edge-functions-choosing.html)** — the capability matrix (memory, code size, network access, event types).
15. **[Fastly Compute](https://docs.fastly.com/products/compute)** — the Wasm/Wasmtime runtime and the requests + vCPU-ms billing metrics.
16. **[Fastly pricing](https://www.fastly.com/pricing)** — free tier and per-request/per-vCPU-ms rates.
17. **[Cloudflare AI Crawl Control](https://developers.cloudflare.com/ai-crawl-control/)** — per-crawler allow/block rules, available on all plans.
