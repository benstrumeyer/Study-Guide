Vercel. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/vercel/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/vercel/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/vercel/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/vercel/high-level-lesson.md)
5. [First Deploy Git Connected](https://github.com/benstrumeyer/Study-Guide/blob/main/vercel/lessons/L01-first-deploy-git-connected.md)
6. [Preview Deploys And Immutability](https://github.com/benstrumeyer/Study-Guide/blob/main/vercel/lessons/L02-preview-deploys-and-immutability.md)
7. [Static Vs Functions Rendering](https://github.com/benstrumeyer/Study-Guide/blob/main/vercel/lessons/L03-static-vs-functions-rendering.md)
8. [Functions Fluid Compute Runtimes](https://github.com/benstrumeyer/Study-Guide/blob/main/vercel/lessons/L04-functions-fluid-compute-runtimes.md)
9. [Cdn Caching Headers](https://github.com/benstrumeyer/Study-Guide/blob/main/vercel/lessons/L05-cdn-caching-headers.md)
10. [Isr Streaming Revalidation](https://github.com/benstrumeyer/Study-Guide/blob/main/vercel/lessons/L06-isr-streaming-revalidation.md)
11. [Environments Config Secrets](https://github.com/benstrumeyer/Study-Guide/blob/main/vercel/lessons/L07-environments-config-secrets.md)
12. [Domains Promotion Rollbacks Protection](https://github.com/benstrumeyer/Study-Guide/blob/main/vercel/lessons/L08-domains-promotion-rollbacks-protection.md)
13. [Observability Logs Traces Drains](https://github.com/benstrumeyer/Study-Guide/blob/main/vercel/lessons/L09-observability-logs-traces-drains.md)
14. [Cost Model Limits Self Host Tradeoffs](https://github.com/benstrumeyer/Study-Guide/blob/main/vercel/lessons/L10-cost-model-limits-self-host-tradeoffs.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/vercel/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/vercel/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/vercel/dictionary.md)


Part 1. Index.

Vercel, Frontend Cloud Platform.
From "I deployed a site" to "I architect deployments and reason about the edge/serverless model."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: first deploy git connected
L02: preview deploys and immutability
L03: static vs functions rendering
L04: functions fluid compute runtimes
L05: cdn caching headers
L06: isr streaming revalidation
L07: environments config secrets
L08: domains promotion rollbacks protection
L09: observability logs traces drains
L10: cost model limits self host tradeoffs


Part 2. Rubric.

Vercel, Frontend Cloud Platform: 1, 10 Self Assessment Rubric.

Vercel is a managed frontend cloud that sits between your git repository and your users. Its surface area is deceptively wide: the happy path (push code, get URL) is a few clicks, but the platform's caching model, compute primitives, and operational tooling reward deep study. Use this rubric to locate yourself honestly, then work the next rung before claiming it.
Factual note on precision: Function duration limits, memory ceilings, exact pricing rates, and plan tier feature boundaries change frequently. Specific numbers in this rubric are deliberately omitted or described qualitatively. Always verify exact figures against the Vercel docs and pricing page before making architectural or cost decisions.

Rubric Table.

How to Use This Rubric.
Read each level honestly. The capability anchor at the end of each row is the test. If you cannot do the thing described, you have not cleared that rung, regardless of familiarity with the concepts.
Work the next rung before claiming it. Knowing a concept and being able to execute it under time pressure are different skills.
Revisit periodically. Vercel ships fast. Fluid Compute became the default in April 2025; ISR's storage model changed in 2024, 2025; Edge Functions were deprecated as a standalone primitive. What was true 18 months ago may not be true today.
Always check current docs for numbers. Pricing rates, function duration limits, memory maximums, drain billing rates, and plan tier feature boundaries are not stable enough to memorize from a rubric.


Part 3. Concepts.

Vercel, Frontend Cloud Platform: CONCEPTS Ladder.

Vercel is a managed frontend cloud that abstracts away infrastructure so teams can ship from a git push to a global URL without touching servers. The platform handles builds, CDN distribution, serverless compute, caching, and observability, all wired together around the git workflow. This ladder climbs from the core mental model up through cost architecture and build vs buy reasoning.
Beginner Your First Deploy: Git In, URL Out.

Cluster: What Vercel is and the core mental model, a frontend cloud that turns a git push into a live URL.

Vercel connects to a GitHub, GitLab, or Bitbucket repository, auto detects the framework (Next.js, SvelteKit, Astro, Remix, and many more), runs the configured build command, and publishes the output to a globally distributed network, all within a minute of pushing code. A project is the long lived entity that links a repo to Vercel settings; a deployment is a single immutable build artifact created from a specific commit. Domains are separate from both: they are movable pointers that can be reassigned to any deployment. The Vercel dashboard and the vercel CLI are two interfaces to the same underlying API, both can trigger deploys, inspect logs, and manage env vars.

Handle: Connect a repo, deploy a static or framework app to production, and explain out loud the path from to the URL, naming what a "project" and a "deployment" each are.
Beginner Preview Deploys and the Immutable Deployment Model.

Cluster: The branch/PR workflow: every push to a non production branch yields a unique Preview Deployment with its own URL; production is one branch.

When you open a pull request or push to any branch that isn't the production branch, Vercel automatically creates a Preview Deployment at a unique, stable URL (e.g. ). The deep idea underpinning the whole platform is immutability: every deployment is a frozen, content addressed artifact, once built, nothing about it changes. Domains (including the production domain) are just pointers that can be moved between deployments, which is what makes instant rollback and promotion possible without a rebuild. Preview Deployments support inline comments from stakeholders and let teams test branch specific behavior in a production equivalent environment before merge.

Handle: Open a PR, get its preview URL, and articulate why two deployments built from the same commit are interchangeable and why nothing about a deployment can mutate after it's built.
Novice Static Assets vs. Functions: The Two Halves of a Deploy.

Cluster: What actually lands on the platform after a build: static files served from the CDN versus server side code packaged as Vercel Functions.

After a build runs, the output resolves into two categories. Static files (HTML, CSS, JS, images, fonts) land in globally replicated CDN storage and are served with zero compute cost on every subsequent request. Vercel Functions package route handlers, API routes, and server rendered pages as on demand serverless compute, invoked only when a matching request arrives. Under the hood, the Build Output API (the directory spec) is the contract between any framework and the Vercel platform: static files go into, function bundles go into, and routing config maps incoming URLs to one or the other. SSG routes become static files; SSR and API routes become functions, and the framework's build step makes that determination automatically.

Handle: Build an app with both a statically generated page and a server rendered/API route, then inspect the build output and correctly predict which routes are served as files and which spin up a function.
Novice Vercel Functions, Runtimes, and Fluid Compute.

Cluster: How server code actually runs: Vercel Functions, the Node.js runtime, and the Fluid Compute execution model.

Fluid Compute, the default for all new projects as of April 2025, replaces the old one instance per request serverless model. Under Fluid Compute a single function instance handles multiple concurrent requests simultaneously; in production, instances routinely serve dozens of requests concurrently, peaking above 250 per instance. Warm instances are reused before new ones are spun up, and compiled JavaScript is retained via bytecode caching across invocations on the same instance. For I/O bound workloads (AI inference, database calls), the function thread is free to pick up other requests while waiting, reducing active CPU time and therefore cost. waitUntil enables post response background work (logging, cache warming) without blocking the client. The deprecated standalone Edge Runtime has been folded in: low latency, globally distributed execution now lives inside the standard Function model rather than a separate product. Always check current Vercel docs for exact Node.js version defaults and runtime flags.

Handle: Deploy a function that does I/O (e.g. a DB or API call), confirm it runs under Fluid Compute, and explain why concurrent in instance execution makes I/O bound workloads cheaper than the old one instance per request model. (Check current docs for exact runtime versions and defaults.)
Intermediate The CDN and Caching Model.

Cluster: Vercel's global Edge Network as the front door: layered caching, Cache Control semantics, and the header.

Every request hits Vercel's Edge Network first. Static assets deployed via the Build Output API are automatically distributed to CDN nodes globally and served as cache HITs with no origin round trip. Function responses can be cached too, by returning appropriate (or ) headers from the function. The response header tells you exactly what happened: HIT means the edge served a cached copy; MISS means the request reached the origin (typically the first request to a region, or after eviction); STALE means the edge served a stale copy while fetching a fresh one from origin in the background. A regional cache exists per PoP; durable origin storage sits behind it. Caching static assets is automatic and free; caching function responses requires you to explicitly set headers. lets you control CDN caching independently of browser caching, and is supported for resilience during origin failures. Check current docs for eviction rules and cache control header precedence.

Handle: Read the cache status response headers on your own routes, deliberately produce a HIT and a MISS, and explain in one paragraph what gets cached where and why a given route did or didn't cache.
Intermediate ISR, Revalidation, and Streaming.

Cluster: Incremental Static Regeneration as a caching strategy: stale while revalidate for dynamic content, on demand invalidation, and streaming responses.

ISR (Incremental Static Regeneration) lets a page be served instantly from cache (like a static file) while being regenerated in the background after a configurable time interval, the stale while revalidate pattern. As of the 2025 ISR architecture, cache entries are persisted to durable storage in a single region co located with your function, and served ephemerally from the CDN in every region. On demand revalidation lets you invalidate specific paths or cache tags programmatically (e.g. on a CMS publish event) without waiting for a time interval to expire; Vercel reports global purge propagation in the hundreds of milliseconds range. Cache scope is per deployment, so a new deployment starts with a fresh cache. Streaming responses (chunked HTTP, React Server Component streaming) change perceived latency without changing the compute model: the browser renders the first bytes while the server is still computing the rest, which pairs naturally with ISR's instant first byte for cached segments. Check current docs for ISR storage pricing and regional cost behavior.

Handle: Ship a page using ISR with both a revalidation interval and an on demand tag based invalidation, demonstrate stale while revalidate behavior, and stream a partial response, explaining how each interacts with the cache layers from rung 5.
Advanced Environments, Configuration, and Secrets.

Cluster: The environment topology, production, preview, development, and custom, and how variable scoping intersects with deployment immutability.

Vercel defines three built in environments: Production (the main branch), Preview (all other branches/PRs), and Development (local ). Pro and Enterprise teams can create additional Custom Environments (e.g. staging, QA) mapped to specific branches with their own variable sets. Environment variables are scoped per environment, and the distinction between build time and runtime values is critical: variables inlined at build time (e.g. NEXT PUBLIC prefixed vars in Next.js) are baked into the immutable deployment artifact and cannot change without a rebuild. Runtime variables are read by function code at invocation time and can be updated without rebuilding. Vercel also provides System Environment Variables (deployment URL, git commit SHA, etc.) automatically. Sensitive values are encrypted and never exposed in logs. The immutability consequence: rolling back to an old deployment restores old code and build time variables, but runtime variables reflect whatever is currently set, a common source of rollback surprises.

Handle: Configure variables that differ across production and preview, prove a build time value is baked into the artifact while a runtime value is read live, and explain why a rollback restores old code but not necessarily old env vars.
Advanced Domains, Promotion, Rollbacks, and Deployment Protection.

Cluster: Production as an operational surface: domain aliasing, instant rollback as an atomic pointer swap, and access control for non production URLs.

Custom domains are assigned at the project level and point to the current production deployment via DNS (Vercel can manage DNS or you can CNAME to ). A domain is an alias, a mutable pointer to an immutable deployment. Promoting a preview to production is an alias swap: Vercel moves the production domain pointer to the new deployment atomically, with no rebuild. Instant Rollback is the same operation in reverse: the production alias is moved back to any prior deployment in seconds, with zero downtime and no rebuild required. The limit of rollback is rung 7's lesson: code and build time variables revert; runtime variables do not unless you manually restore them. Deployment Protection controls access to preview and production URLs: Standard Protection restricts automatically generated domains (including ) to authenticated Vercel team members; Vercel Authentication gates any URL behind SSO; password protection and Protection Bypass tokens allow selective access for automated testing or external stakeholders. Enterprise plans add IP allowlisting. Check current docs for plan level feature availability.

Handle: Attach a custom domain, promote a deployment, perform an instant rollback, and protect preview URLs, then explain why rollback is instantaneous and what it does and does not restore.
Expert Observability: Logs, Traces, Insights, and Drains.

Cluster: Seeing into a running deployment, runtime logs, distributed traces, Speed Insights, Web Analytics, and exporting everything via Vercel Drains.

Vercel's Observability dashboard provides queryable traffic, error, and performance data across functions and environments. Runtime logs capture function stdout/stderr per invocation; build logs capture the build pipeline. Distributed traces are automatically enriched with traceId and spanId on every function invocation, linking log entries to their trace without additional instrumentation, because Vercel controls the full request path from client to execution. Speed Insights captures real user Web Vitals (LCP, FID/INP, CLS, etc.) from actual browser sessions; Web Analytics provides privacy friendly page view and event data. Vercel Drains (announced late 2025) unify all observability signals, logs, traces, Speed Insights metrics, and Web Analytics events, into a single streaming export mechanism, replacing the older Log Drains product. Drain destinations include custom HTTP endpoints and marketplace integrations for Datadog, Honeycomb, Grafana, New Relic, and others; the trace data is OpenTelemetry compatible. Pro and Enterprise plans can configure drains; check current docs for plan limits and drain data volume pricing.

Handle: Diagnose a real latency or error problem using runtime logs and traces, capture Web Vitals via Speed Insights, and configure a drain to export observability data to an external sink, explaining how a log entry links to its trace.
Master The Cost Model, Platform Limits, and Architecting Build vs Buy.

Cluster: Reasoning about money and boundaries, Active CPU pricing, platform limits, and when Vercel's managed premium is worth it versus when you self host.

Vercel's Fluid Compute pricing charges on two axes: Active CPU time (vCPU milliseconds when your code is actually computing, not waiting on I/O) and Provisioned Memory (GB hours for the memory footprint of live instances, billed at a fraction of CPU cost). I/O wait time, the dominant cost in AI inference, database queries, and external API calls, does not accrue Active CPU charges, making the model favorable for I/O heavy workloads. ISR incurs separate storage read/write costs; fast origin transfer fees apply when function responses are fetched by the CDN rather than served from cache. Platform limits exist on function duration (maximum wall clock time per invocation), memory ceiling, request payload size, and response size, always check current Vercel docs for exact figures, as they change by plan and are regularly raised. The architectural judgment synthesizes every prior rung: Vercel earns its premium when the team values zero ops infrastructure, instant previews, and tight framework integration (especially Next.js, where Vercel owns both sides). Self hosting wins when workloads are CPU heavy and long running (containers fit better), when vendor lock in surface is a hard constraint, or when data residency requirements conflict with Vercel's regional model. The lock in surface is real but bounded: the Build Output API, ISR storage format, and Deployment Protection are Vercel specific; everything else (functions, CDN caching semantics, observability exports via drains) has reasonable exit ramps to commodity infrastructure.

Handle: Produce a written architecture decision for a realistic app: estimate cost drivers qualitatively, identify which limits you'd hit first, and make a defensible recommendation on Vercel vs. self host (or hybrid) citing concrete platform mechanics from earlier rungs.


Part 4. High Level Lesson.

Vercel, Frontend Cloud Platform: A Complete Mini Course.

Vercel is a managed "frontend cloud": a platform that turns a into a globally distributed, live URL without you touching a server. Under the hood it wires together git triggered CI/CD, a global CDN, serverless compute (Vercel Functions), caching and incremental regeneration, environment/config management, domain and rollback tooling, and observability, all built around one architectural idea that recurs at every level: deployments are immutable artifacts, and everything operational (domains, promotion, rollback) is just moving a pointer between artifacts.

By the end of this lesson you will be able to: deploy a real app from git; explain exactly what a "deployment" is and why two builds of the same commit are interchangeable; predict which routes become static files versus serverless functions; reason about Fluid Compute's concurrency and pricing model; read cache headers like a diagnostic tool; ship ISR pages with on demand invalidation and streaming; manage environment variables safely across environments; run domains, promotions, and rollbacks as production operations; observe a live deployment via logs/traces/Web Vitals and export that telemetry; and make a defensible, cost literate build vs buy call between Vercel and self hosting.

How to use this lesson: it's organized as ten levels, each building on the last. Read them in order the first time, level N leans on vocabulary and mental models from level N 1. After that, treat it as a reference: jump to any level, or ask questions out loud about anything here, this file is meant to be a complete, standalone conversation partner, so don't hesitate to push back, ask "why," or request an example.

A standing caveat that applies throughout: Vercel ships fast. Exact numbers, pricing rates, duration limits, memory ceilings, retention windows, plan tier boundaries, are stated here as of the source material's snapshot (roughly mid 2026) but are called out explicitly as things to verify against current Vercel docs before making a real architectural or financial decision. The concepts and mechanisms are stable; the numbers are not.

The 10 Level Map.

Level 1, Your First Deploy: Git In, URL Out.

Capability: Deploy a brand new framework project to Vercel in under five minutes from a fresh repo, with zero manual configuration, and name what a project, deployment, and domain each are.

Teaching.

Think of Vercel as an automated printing press for web apps. You connect a GitHub/GitLab/Bitbucket repo once; from then on, every is like clicking "print", Vercel reads your code, runs your build, and hands back a live URL. No servers, no SSH, no deploy scripts.

Three entities matter, and keeping them distinct is the single highest leverage piece of vocabulary in this whole course:
Project, the long lived container. Created once at import. Holds the git connection (which repo, which branch is production), build configuration, environment variables, domain assignments, and the full deployment history. You never recreate it; you just keep pushing to it.
Deployment, the immutable result of one successful build, tied to one exact git commit SHA. It has a permanent, unique URL  and a status (Building, Ready, Error, Canceled). Once created, its content never changes, push a new commit and you get a new deployment with a new URL; the old one still exists.
Domain, a human readable pointer (yourapp.com or the default yourapp.vercel.app) assigned to point at a deployment. It is not a server; it is an address that can be reassigned.

Framework auto detection: on import, Vercel inspects the repo for framework markers (next.config.js, vite.config.ts, etc.) and pre fills the build command, output directory, and install command. It supports dozens of frameworks out of the box; you can always override the defaults.

What happens on a push: Vercel clones the exact commit, runs the install command, runs the build command in an isolated ephemeral container, and uploads the output. That output splits into static files and function bundles (the subject of Level 3). The build container is then destroyed, nothing "stays running." What persists is the deployment artifact.

Three environments exist from day one: Production (pushes to your designated production branch, commonly main), Preview (every other branch/PR), and Development (your local machine via ). A production deployment automatically gets the production domain pointed at it. A preview deployment gets its own unique URL and never touches production.

Two doors, one system: the Vercel dashboard (GUI) and the vercel CLI both operate on the same underlying API. You can create projects, trigger deploys, inspect logs, and manage env vars from either. The CLI creates a local directory (containing project.json) that links your working directory to the Vercel project, this should always be gitignored; it's machine local linking state, not something to share.

Two distinct URLs to keep straight: (the production domain, always shows the latest production deployment) versus (the deployment URL, permanently tied to one specific build, never changes). Share the production domain when you mean "the current live site." Share a deployment URL when you mean "this exact frozen version, forever."

Common pitfalls: builds that work locally but fail on Vercel are usually case sensitive import mismatches (macOS/Windows are case insensitive, Vercel's Linux containers are not), a dependency missing from package.json, or a missing build time env var. A blank page or 404 after a successful build usually means the output directory setting doesn't match what your framework actually produces. And the biggest mental model trap: don't think of a deployment as an FTP upload that overwrites a running server, nothing is ever overwritten; a new artifact is created and the domain pointer moves.

Prove it: Connect a repo, deploy a static or framework app to production, and explain out loud the path from to the URL, naming what a "project" and a "deployment" each are.

Level 2, Preview Deploys and the Immutable Deployment Model.

Capability: Given a PR, share its unique Preview URL with a stakeholder for review before it touches production, and explain why that URL will never silently change.

Teaching.

This level makes the "artifact vs. pointer" idea from Level 1 rigorous, because everything downstream in this course, rollback, promotion, caching, ISR, is a direct consequence of it.

The book edition analogy: once a print run rolls off the press, those copies don't change; a typo gets fixed in a new edition, not by editing existing copies. Vercel deployments are book editions. A library (your domain) can swap which edition sits on the shelf, but old editions remain, unchanged, on their own shelf forever.

Three URL types, three different lifespans:
Unique deployment URL (immutable). Permanently tied to one build. Bookmark this when stability matters, e.g. for a QA engineer who needs to verify a fix is still there next week, even after more commits land.
Branch alias URL (mutable pointer). Always shows the latest commit on that branch. Useful for "whatever's newest," dangerous for stable references, if you share this and then push a last minute fix, whoever's looking sees the new thing, not what you meant them to review.
Production domain (mutable pointer), your custom domain or project.vercel.app. Points at whichever deployment is currently production.

What "immutable" precisely means: the build output is frozen and content addressed, the identity of the artifact is derived from its contents. Build from the same source twice and you get, from Vercel's perspective, the same artifact; two deployments built from an identical commit are genuinely interchangeable, not just similar. This rules out an entire class of operational failure modes common with mutable server deployments: partial rollouts, staging/production drift, mystery servers nobody remembers configuring.

How previews get created: opening a PR (or pushing to any non production branch) triggers a webhook, a build, and a bot comment on the PR containing both the branch alias and the specific commit's unique URL. Every new push to that branch produces a new immutable URL while the branch alias updates to point at it, but the old unique URL still works and still shows the old content. That's immutability, empirically observable.

Fork PRs require manual authorization, Vercel will not auto build a PR from an external fork without a repo member explicitly approving it, because doing so would risk exposing your environment variables to an untrusted build script.

Deployment Protection can gate preview URLs behind Vercel login even though they're public by default, more on this in Level 8.

The rollback preview: rolling back production is not a rebuild. It's a pointer move to an already built artifact, which is why it's nearly instant, and why environment variable changes made after that old artifact was built are not reflected when you roll back to it (a subtlety Levels 7, 8 explore fully).

Prove it: Open a PR, get its preview URL, and articulate why two deployments built from the same commit are interchangeable and why nothing about a deployment can mutate after it's built.

Level 3, Static Assets vs. Functions: The Two Halves of a Deploy.

Capability: Look at a project and correctly predict, before deploying, which routes produce static HTML files and which produce serverless function bundles.

Teaching.

Every route in your app resolves, at build time, into exactly one of two categories, and that categorization determines cost, latency, and cacheability for everything downstream.

Static files, HTML, CSS, JS, images, fonts, are pre manufactured once at build time and stored in globally replicated storage. Every subsequent request is answered directly from the nearest CDN node with zero per request compute cost.

Vercel Functions, API routes, server rendered pages, anything requiring live server logic, are packaged as on demand serverless compute and invoked only when a matching request arrives.

The Build Output API is the contract underneath this split. When your framework's build finishes, it writes a standardized directory (currently spec v3) that any framework can produce and Vercel can ingest without knowing which framework made it. This decouples framework authors from needing Vercel specific SDKs. The directory has three parts, files here map directly to URL paths and get served straight from the edge., each route needing server execution becomes a directory containing a (declares the runtime, Node.js or Edge, plus memory/region) and a bundled entrypoint. Crucially, a directory is a blueprint, not a running process, Vercel instantiates it on demand.
config.json, the routing table. A routes array maps incoming URL patterns to functions, redirects, or (via the sentinel) falls through to the static directory if no earlier rule matched.

Framework vocabulary maps onto this split predictably: Static Site Generation (SSG, pre rendered HTML with no per request server work) becomes static files. Server Side Rendering (SSR, the page or route needs live data per request) becomes a function. API routes are always functions, regardless of rendering strategy. Every framework (Astro's "static" vs "server" mode, SvelteKit's prerendered vs server routes, Nuxt's static generation vs server routes) reduces to this same primitive split under the hood.

A sub split within functions: Node.js Functions (the default, full Node.js API, higher cold start ceiling, larger size limits) versus Edge Functions (V8 isolate, sub millisecond cold start, restricted API surface, no fs, limited native modules, tighter bundle size cap). You choose this through framework config  rather than editing by hand.

Size limits exist and matter: Node.js functions have a bundle size ceiling in the low hundreds of MB uncompressed; Edge Functions are far smaller. Large dependencies (an unoptimized SDK that bundles everything) can blow past this, the fix is tree shakeable imports and moving heavy processing to build time where possible. Static output isn't a free for all either: a 400 MB video in still costs storage and bandwidth on every deploy and serve; large binaries belong in dedicated object storage (Vercel Blob, S3, R2), referenced by URL.

Common traps: a page you expect to be static lands as a function because a Server Component called fetch with default (no store) caching, or called cookies/headers, any of these opt a route into dynamic rendering automatically. Routing rewrites in vercel.json change how a request is dispatched, never what the build produced, they cannot turn a function into a static file after the fact. And "Edge Function" is about runtime environment and cold start behavior, not caching, those are separate systems (caching is Level 5).

Prove it: Build an app with both a statically generated page and a server rendered/API route, then inspect the build output and correctly predict which routes are served as files and which spin up a function.

Level 4, Vercel Functions, Runtimes, and Fluid Compute.

Capability: Configure a function to run under Fluid Compute, write a waitUntil call for post response background work, and explain why concurrent execution makes I/O bound workloads cheaper.

Teaching.

The old model, and why it was expensive for I/O heavy work: classic serverless spun up one isolated instance per in flight request. Picture a kitchen where every single diner triggers hiring a brand new cook who spends 90% of their shift just standing there waiting for water to boil, and you pay for the whole shift, boiling time included.

Fluid Compute, the default since April 2025, scraps this. A single warm instance can now serve multiple concurrent requests. This works because Node.js has a non blocking event loop: while one request awaits a database call, the event loop is free to start processing another request on the same instance. It's not true parallel execution (JavaScript is single threaded), it's interleaving during I/O wait, and that interleaving is exactly where the savings come from. This is why I/O bound workloads (AI inference, database calls, third party API fan out) see dramatic cost reductions, while CPU bound work (image processing, crypto, heavy transforms) sees little Fluid Compute benefit, because there's no idle time to fill.

Three specific mechanisms make this work:
Optimized Concurrency, new requests route to an already warm instance with idle capacity rather than spawning a fresh one.
Warm Reuse and Proactive Pre warming, instances aren't killed the instant a request finishes; Vercel also proactively pre warms idle instances so the "scale to one" goal (always have a warm instance ready) holds even after quiet periods, sidestepping cold starts.
Bytecode Caching (Node.js 20+), your function's JS is compiled to V8 bytecode on the first cold start and cached, so subsequent cold starts skip parsing/compilation entirely, a real win for functions with heavy dependency trees (ORMs, validation libraries, AI SDKs).

Runtimes: Node.js is the default and recommended runtime, gets the full Fluid Compute feature set, and has the complete Node.js standard library. The Edge Runtime (V8 isolates, microsecond boot, tiny API surface, no fs/full stdlib) still exists but standalone Edge Functions are deprecated, its remaining role is powering Routing Middleware (formerly Edge Middleware), which runs before the cache, close to the user, for lightweight routing decisions (geolocation, A/B assignment, auth token inspection). For anything doing real work, default to Node.js. Python is also available with full Fluid Compute support.

Active CPU pricing decouples billing into two axes: Active CPU time (milliseconds your code is genuinely executing, priced per vCPU hour) and Provisioned Memory (the memory footprint kept alive during the whole invocation, including I/O wait, priced much lower per GB hour). A function that takes 500ms wall clock but spends 450ms waiting on a DB is billed for roughly 50ms of Active CPU plus the full 500ms of provisioned memory, versus the old model, which billed the whole 500ms as compute. The savings compound hardest for AI workloads with multi second generation waits.

waitUntil (from, or after from on Next.js 15.1+) registers a promise that keeps the instance alive after the response has already been sent to the client, perfect for analytics writes, cache warming, or fire and forget webhook calls that shouldn't block the user. Critically, the background work's clock starts at function invocation, not at response send, if your max duration is 30 seconds and the response goes out at second 25, the background work only has 5 seconds left, not a fresh 30.

Regions: Node.js functions default to iad1 (Washington D.C.), chosen because most managed databases live on AWS us east 1 nearby, co locating function and data matters more than co locating function and user, since a function in sfo1 querying a database in adds 70ms per query, and a page issuing 10 queries pays that penalty ten times over.

Common pitfalls: treating module level variables as per request isolated is now wrong, concurrent requests on the same warm instance share module scope, so mutable per request state at module level will race; only cache safe, read only, shared things there (connection pools, initialized SDK clients). Pinning to a deprecated Node version (16, 18) will eventually break. And don't reach for Edge Runtime hoping for speed on routes that need real Node APIs, you'll hit a wall needing a database driver or crypto library that Edge doesn't support.

Prove it: Deploy a function that does I/O (e.g. a DB or API call), confirm it runs under Fluid Compute, and explain why concurrent in instance execution makes I/O bound workloads cheaper than the old one instance per request model.

Level 5, The CDN and Caching Model.

Capability: Diagnose a caching problem by reading response headers, identify whether a route is hitting the CDN or the function, and add the correct header to make a previously uncached route cache at the edge.

Teaching.

Every request to a Vercel deployment travels: browser becomes nearest PoP (Point of Presence, 100+ globally, handles TLS termination and route lookup) becomes Regional Edge Cache (per region store) becomes on a miss only, origin (either durable static storage or a live Function invocation).

Static assets live permanently in durable storage and get served from the regional edge cache after first access, and because filenames are content hashed, they can be cached essentially forever without staleness risk: if the content changes, the filename changes.

Function responses cache nothing by default. Every request invokes compute unless the function explicitly sets a (or variant) header telling the CDN to store the response.

Three headers, layered by specificity: (read by both browsers and Vercel's CDN, specifically the directive for the CDN layer), (RFC 9213, any intermediary CDN obeys this, browsers ignore it), and (Vercel only, highest precedence, ignored by everyone else). If is present it wins outright; otherwise Vercel falls back to, then to inside plain. Vercel strips and before forwarding to the browser, those directives are meant for shared caches, so a browser receiving sees a header effectively saying "not cacheable by me," even though Vercel's CDN did cache it.

Key directives: (browser cache duration when in plain ), (shared/CDN cache duration), (serve stale for up to N seconds while refreshing in the background, the mechanism underneath ISR), (serve stale if origin errors), (never cache anywhere), (may store, but must always revalidate first, different from, a common confusion), private (don't cache in shared caches; browser may still cache).

Caching criteria, all must hold for Vercel's CDN to cache a response at all: GET/HEAD method, no Authorization header on the request, no Range header, status in 200, 301, 302, 307, 308, 404, 410, body under 10 MB, and a positive duration cache directive present. Miss any one and the response is uncached regardless of what headers say, which is exactly why authenticated API routes never cache: the Authorization header alone disqualifies them.

is your primary diagnostic tool, present on every CDN response: HIT (served from regional edge cache, origin untouched), MISS (not cached; origin was hit, response now cached if eligible), STALE (expired cached copy served immediately while a background refresh runs, stale while revalidate in action), BYPASS (caching intentionally skipped, cookies, Authorization, /), PRERENDER (served from durable prerender/ISR storage, not the live edge cache), REVALIDATED (an invalidated entry got a fresh fetch and re cache).

Each region maintains its own cache independently, a HIT in London tells you nothing about Tokyo's cache state, and the first request from any region always MISSes.

Fast Origin Transfer: when a MISS forces the CDN to reach origin, it travels over Vercel's own backbone rather than the public internet, faster and more reliable, but also a distinct cost line, which is why maximizing HIT rate is both a performance and an economic lever (this returns hard in Level 10).

Common pitfalls: setting when you meant (browsers cache, CDN doesn't, perpetual MISS on the CDN side while browsers behave fine); caching personalized content publicly (a serious data leak, user A's response gets served to user B for the TTL window; use for anything user specific); confusing (stores but always revalidates) with (never stores); forgetting Authorization unconditionally forces BYPASS; and cache poisoning via unkeyed inputs, if your response varies by a query param or cookie but you cache it publicly without a Vary header or separate cache key, the first variant served gets stuck in the cache for everyone.

Prove it: Read the cache status response headers on your own routes, deliberately produce a HIT and a MISS, and explain in one paragraph what gets cached where and why a given route did or didn't cache.

Level 6, ISR, Revalidation, and Streaming.

Capability: Ship a page using ISR with both a revalidation interval and on demand tag based invalidation, demonstrate stale while revalidate behavior, and stream a partial response.

Teaching.

Picture a bakery display case: the case is filled fresh each morning, a customer at 9:05 gets a loaf instantly, and when the case timer expires at 10am the next customer still gets a loaf immediately (never an empty case), while the baker starts a fresh batch in the background. Nobody ever waits for bread to bake. That is Incremental Static Regeneration (ISR): serve a cached page instantly, regenerate it in the background after a time interval, following the stale while revalidate pattern already introduced in Level 5, but now applied to whole rendered pages, with an on demand invalidation escape hatch and a real storage architecture underneath.

Two storage layers, and the distinction matters for reasoning about freshness and cost:
Ephemeral CDN cache (edge), the Level 5 CDN, distributed across PoPs, no durability guarantee; can be evicted anytime under capacity pressure.
Durable ISR storage (single region), a persistent object store co located with your function's region, retained for a generous window (documented around 31 days or until revalidated, verify current figures). This is the source of truth: when an edge PoP misses, Vercel reads from durable storage and repopulates the edge cache rather than hitting your function directly. This behavior is called cache shielding, your origin function only runs on a genuine first render, explicit revalidation, or full expiry from durable storage.

Per deployment scoping: ISR cache is namespaced to the deployment that generated it, a direct consequence of the immutability model from Level 2. A new deploy starts with an empty ISR cache, pages warm lazily on first request unless you pre render them via generateStaticParams.

Time based revalidation emits headers: fresh for N seconds, then stale but served immediately while one background regeneration runs. Vercel implements request collapsing, if 500 users simultaneously hit a stale path, exactly one regeneration function fires; the other 499 get the stale response while it completes. Note the platform specific nuance: Vercel's own edge routing layer orchestrates the actual regeneration by tracking cache entry age internally; the HTTP headers are what get propagated to other intermediaries (browsers, upstream proxies), not the sole mechanism driving Vercel's own behavior.

On demand revalidation handles "must be fresh right now" events, a CMS publish, a price change. invalidates one URL. invalidates every cache entry carrying that tag, the more powerful primitive, since a single tag can span many pages (tag every fetch reading products data, then one call purges all of them regardless of how many URLs that touches). Under the hood, revalidateTag writes an invalidation record to the durable ISR store; the next request to an affected path sees the entry is stale and triggers regeneration, and the edge cache entry is purged too, this is why on demand invalidation works even before a time based window has expired.

The current Next.js caching API (stabilized in Next.js 16, building on 15): the directive marks an async function or component as cached, same inputs produce the same cached output until invalidated. attaches tags from inside a scope. sets the lifetime, built in profiles (, etc.) or a precise object with stale (serve without checking), revalidate (trigger background regen after), and expire (hard force expire) fields. A newer updateTag complements revalidateTag: revalidateTag gives the current visitor the stale response while regenerating in the background (minimal latency impact); updateTag expires immediately with read your writes semantics, so the very next request waits synchronously for a fresh render. Use revalidateTag by default; reach for updateTag only when the next request must be guaranteed fresh.

Streaming is an orthogonal third idea: decoupling time to first byte from total render time. Without streaming, a page is a waterfall, nothing reaches the browser until every data fetch resolves, so your slowest data source sets your TTFB. With streaming (React Suspense + RSC), the static shell (layout, nav, above the fold structure) is sent immediately and parseable; each boundary wraps a slow component and streams its real content in as it resolves, swapping out the fallback. Total render time doesn't necessarily improve, but perceived latency drops sharply, Vercel cites TTFB improvements from 350, 550ms down to 40, 90ms on well structured Partial Prerendering (PPR) pages, because the static shell serves from edge cache instantly while dynamic holes stream in behind it.

How streaming and caching compose: a fully static page can be cached as a complete response. A PPR page pre renders its static shell at build time (cacheable at the CDN) while Suspense boundaries containing dynamic data are live compute on every request, not cached at the CDN level, though a function inside a Suspense boundary can still cache that boundary's output in the ISR data cache, giving you cached shell plus cached fragments composition.

Common pitfalls: assuming revalidateTag is instantaneous everywhere, the durable store invalidates immediately but edge PoP propagation isn't instant, so the very next request to a given PoP might briefly still see stale content (use updateTag if you need guaranteed freshness on the next hit). Putting a third party CDN in front of Vercel and expecting revalidateTag to purge it too, it doesn't; that CDN needs its own invalidation call. Assuming a new deploy magically fixes stale ISR content from the previous deployment that some users still see via Skew Protection, each deployment's ISR cache is independently scoped. Marking a function that reads per request context (headers, cookies), Next.js will either throw or, worse, leak one user's data to another; dynamic reads must live outside the cache boundary. Wrapping the entire page in one top level instead of granular per component boundaries, which forfeits the streaming benefit entirely. And over granular tags ("more specific is better") leading to invalidation amnesia, you forget which of forty tags a new page depends on; prefer a hierarchical tagging scheme (resource type + specific entity).

Prove it: Ship a page using ISR with both a revalidation interval and an on demand tag based invalidation, demonstrate stale while revalidate behavior, and stream a partial response, explaining how each interacts with the cache layers from Level 5.

Level 7, Environments, Configuration, and Secrets.

Capability: Explain why updating a build time env var without redeploying will silently fail, and correctly scope config so the API base URL differs between production and preview without hardcoding.

Teaching.

This is the load bearing distinction of the entire lesson: Vercel's immutability applies to the code artifact, not to runtime configuration, and that asymmetry is the source of most production config incidents.

Picture printing a book: once the press runs, the text is frozen forever, that's your NEXT PUBLIC API URL, substituted directly into the compiled bundle at build time. Changing it in the dashboard afterward does nothing to that already printed book. Now picture a companion website that looks up live pricing from a database on every visit, nobody printed the price anywhere; it's fetched fresh at request time. That's a server side runtime variable.

Environment topology: Production (your live domain, driven by pushes to the production branch, exactly one active deployment at a time), Preview (every other push/PR, unique URL per deployment, isolated from live traffic), Development (not actually deployed, the scope and read from), and Custom Environments (Pro: one; Enterprise: up to twelve), named lanes like staging bound to specific branches with their own variable sets and domains.

Scoping: when you create a variable in the dashboard you tick which environment(s) it applies to. A build triggered on main gets production scoped variables injected; a PR build gets preview scoped ones. Same key, different value, different scope, this is how you give production a real database URL and preview a test one.

Build time vs. runtime, the core mechanic: build time values (in Next.js, anything prefixed NEXT PUBLIC ) get text substituted directly into the compiled JS bundle during the build; after that, the variable name is gone and only the frozen value remains. Consequences: changing it post deploy has zero effect on that deployment; two builds with different values of the same build time variable are genuinely different artifacts even with identical source code; and build time values are as frozen as the JavaScript itself. Runtime values, by contrast, are read via process.env when a function actually executes, an update in the dashboard is live on the very next request, no redeploy needed, and the value never ships to the browser. Rule of thumb: anything that must reach the browser needs the public prefix (and therefore is build time and inherently exposed); anything secret must never carry that prefix and should only be read server side.

The 64 KB ceiling: total size of all env var names+values combined is capped per deployment (verify the current figure), watch this if you're embedding large blobs like full PEM certs.

System environment variables are injected automatically with no configuration: VERCEL (always ), VERCEL ENV (///custom name, the standard way to branch logic per environment), VERCEL URL (the current deployment's generated URL, changes every deploy, so never use it as a stable base URL for emails/webhooks; use your own APP URL for those), VERCEL GIT COMMIT SHA, VERCEL GIT COMMIT REF, VERCEL REGION (runtime only).

Sensitive variables: marking a variable "Sensitive" encrypts it at rest and masks it in the dashboard permanently, once saved you can only overwrite it, never view it again. Non sensitive variables are plain text, readable by anyone with dashboard access. Every credential that would cause harm if leaked should be Sensitive. For the very highest stakes secrets (payment processor keys, signing keys), consider an external secret manager (AWS Secrets Manager, Doppler, Infisical) and have your function pull the real secret at runtime using only a single "master key" stored in Vercel, this bounds the blast radius if Vercel's own variable store were ever compromised, which is not a hypothetical concern given documented supply chain incidents affecting environment variable exposure.

The rollback caveat, arguably the single most important idea in this level: rolling back re points your production domain at a previous frozen artifact. Code and build time baked values revert to whatever they were then. Environment variables stored in the dashboard live in a separate mutable store and do not roll back with the deployment. If you deployed v1 with, updated it to true, deployed v2, then rolled back to v1, the code is v1, but FEATURE FLAG is still true. Old code is now running against new configuration it was never tested with. This is not a bug; it's the direct architectural consequence of the artifact/config separation, but it means rollback is not a guaranteed full reversion unless you deliberately revert env vars in lockstep.

Common pitfalls: putting a secret behind a public prefix (NEXT PUBLIC /PUBLIC /VITE ), instantly visible in DevTools; changing a build time variable and expecting live effect without a redeploy; rolling back code and assuming config reverted with it; committing (created by ) to git; using VERCEL URL as a stable link base; forgetting to mark a credential Sensitive; and, a particularly dangerous default, leaving "all environments" checked when creating a variable, accidentally exposing a live Stripe secret key to preview deployments where a test build could charge a real customer.

Prove it: Configure variables that differ across production and preview, prove a build time value is baked into the artifact while a runtime value is read live, and explain why a rollback restores old code but not necessarily old env vars.

Level 8, Domains, Promotion, Rollbacks, and Deployment Protection.

Capability: Execute an instant rollback for a production incident in under two minutes, explain exactly what did and didn't revert, and configure protection so a preview branch requires auth while one specific domain stays public for external QA.

Teaching.

The museum catalog analogy: every printed catalog is frozen at press time and stored in a vault, numbered by print run. What changes is which catalog sits in the display case at the front desk. Swapping catalog number 47 for number 48 is instant; if number 48 has an error, the curator just walks back to the vault and re displays number 47. Every production operation on Vercel, deploying, promoting, rolling back, is an alias operation over already built, frozen artifacts. Nothing is ever rebuilt for these actions.

How domain assignment actually works: adding a domain tells Vercel's routing layer "traffic for this hostname belongs to this project." For an apex domain (example.com), your registrar's DNS zone needs an A record to a Vercel anycast IP (the same IP announced from many edge locations; whichever is nearest answers). For subdomains, a CNAME record to a project specific Vercel hostname. Apex domains can't use CNAMEs, DNS RFC 1034 forbids CNAMEs at the zone apex because that node must also carry NS/MX records; anycast IPs are Vercel's workaround. Wildcard domains require full nameserver delegation. DNS propagation is the one operation on this whole platform that is not instant, up to 24, 48 hours for full global propagation, but once it's done, every subsequent alias swap (promotion, rollback) happens purely at the routing layer with no further DNS involvement.

Promotion: by default, a merge to your production branch auto builds and auto promotes. Manual promotion  re points the production alias at any prior deployment in the project's history regardless of branch, useful for shipping a feature branch build before merge, or for incident recovery by promoting a known good artifact directly.

Instant Rollback: reassigns the production domain to an earlier already built deployment. No build runs; the routing table update propagates across the edge in seconds. What it restores: the exact compiled output, all static assets, all function code, all routing config, and thus the exact behavior users experienced when that deployment was previously live. What it does not restore (this is Level 7's lesson landing at the operational layer): environment variable values (they live in a separate mutable store); external state (database writes, sent emails, cache entries created by the newer deployment, rollback is an alias swap, not a time machine); rotated secrets in an external secrets manager. Plan depth varies, Hobby allows rollback one step back; Pro/Enterprise allow rollback to any deployment that previously served production traffic.

The pinned state: after an instant rollback, Vercel disables auto assignment, a safety mechanism preventing the very next ordinary push from silently overwriting your deliberate rollback target before you've diagnosed the incident. You resume normal deploys by clicking "Undo Rollback" or explicitly promoting a specific fixed deployment.

Deployment Protection gates who can view non production URLs. Vercel Authentication (all plans, the recommended default for previews) redirects unauthenticated visitors to a Vercel login wall, team members already logged in pass through frictionlessly. Password Protection (Enterprise or Pro add on) is simpler but coarser, one shared password, manually rotated. Trusted IPs (Enterprise) allowlists specific IPv4/CIDR ranges. Passport delegates auth to an external OIDC identity provider. Trusted Sources lets other Vercel projects access a protected deployment via short lived OIDC tokens for service to service calls.

Legitimate bypass mechanisms exist because blocking your own CI/CD is counterproductive: Protection Bypass for Automation (a per project token, treat it exactly like a secret; leaking it grants full unauthenticated access), Shareable Links (signed, deployment scoped URLs letting a non Vercel account external stakeholder view and comment on one specific deployment), and Deployment Protection Exceptions (a whitelist of specific preview domains that stay public despite project wide protection, useful when one branch needs to be a genuinely public staging site while everything else stays gated).

Common pitfalls: expecting rollback to revert env vars (the single most common post rollback incident, you must revert config manually, and for build time variables you need an actual rebuild, not just a rollback, to bake the reverted value in); pushing to the production branch right after a rollback and being confused when it doesn't go live (auto assignment is paused, check for the banner); using a CNAME at an apex domain (unpredictable, MX/NS records get shadowed; always use an A record, or an ALIAS/ANAME if your registrar supports it); expecting DNS changes to be instant (they aren't, query directly rather than trusting your locally cached resolver); leaking a Protection Bypass token (rotate immediately if suspected, the old token invalidates the moment you generate a new one); forgetting rollback depth is plan limited on Hobby (one step only, use to a specific older deployment as a workaround, since promotion isn't technically "rollback" and isn't depth limited the same way); and, a genuinely damaging mistake, accidentally enabling Vercel Authentication on the Production environment, locking out your actual users who don't have Vercel accounts.

Prove it: Attach a custom domain, promote a deployment, perform an instant rollback, and protect preview URLs, then explain why rollback is instantaneous and what it does and does not restore.

Level 9, Observability: Logs, Traces, Insights, and Drains.

Capability: Diagnose a real latency or error problem using logs and traces, capture Web Vitals via Speed Insights, and configure a drain that exports data to an external sink, explaining how a log entry links to its trace.

Teaching.

Think of a large airport: the departures board is your runtime logs (which flight left, when, whether it landed, but not where a delay came from); air traffic control radar is your distributed traces (the full path, tower handoffs, exactly where a delay appeared); the passenger satisfaction survey is Speed Insights (how the experience felt from the seat, not the cockpit); and Drains are the telemetry feeds piping all of it out to a central operations center that aggregates data across your whole infrastructure, not just Vercel's corner of it.

Runtime logs capture every console.log, unhandled exception, and request/response record per invocation, arriving near real time and filterable in a structured search bar, typing or converts to removable filter chips. Retention depends on plan and whether Observability Plus (Pro/Enterprise add on) is enabled, as of mid 2025, Observability Plus gives 30 day retention with 14 consecutive days viewable at once; without it the window is shorter (verify current figures, Pro teams created before a certain 2026 date don't get it automatically and must opt in). Build logs are separate entirely, captured during the build phase, viewable from the deployment tile, never mixed into the runtime log stream (a common source of "why can't I find this build error" confusion).

Distributed traces link causally related work across service boundaries. Every hop, Edge Network node, Function invocation, database call, third party API, is a span; spans sharing one traceId form a trace. Vercel auto instruments the infrastructure layer for you; your own application code opts in via in an instrumentation.ts file (which, for Next.js, also requires in next.config.ts, a very common thing to forget, silently leaving instrumentation.ts unexecuted). Once traced, every log line during that request gets enriched with traceId/spanId, giving you the crucial link: you see an error in a log line, click its traceId, and land in the trace waterfall showing exactly which span, a slow database call, an uninstrumented downstream fetch, accounted for the latency. The tracing implementation is OpenTelemetry native end to end, using the standard OTLP wire format, meaning any OTLP compatible backend can receive it without a custom exporter.

Speed Insights is real user monitoring for the browser side, collecting the three Core Web Vitals directly from actual visitor sessions (not synthetic lab tests): LCP (Largest Contentful Paint, good under 2.5s), INP (Interaction to Next Paint, good under 200ms), CLS (Cumulative Layout Shift, good at 0.1 or under). It reports at p75, the 75th percentile, which is the exact threshold Google uses for search ranking signals, so you're measuring what Google measures.

Web Analytics is a fourth, distinct layer: cookie free, privacy first page view and referrer analytics, no consent banner needed, counts visitors/paths/referrers/rough device data without fingerprinting. It runs alongside Speed Insights, not instead of it.

Drains are how you escape Vercel's own UI once you have an SRE team, an enterprise Datadog/Grafana contract, or a compliance mandate for centralized log storage. Since a 2025 unification, one Drains surface supports four data types, Logs, Traces (OTLP), Speed Insights metrics, and Web Analytics events, sent either to a custom HTTP endpoint you control (Vercel POSTs, expects; you attach auth headers) or a Marketplace integration (Datadog, Honeycomb, Grafana, New Relic, and others) that handles configuration automatically. Trace drains specifically ship OTLP/HTTP payloads on port 4318 at, plugging directly into any OTLP native APM. Sampling rules let you export only a fraction of trace volume, necessary at scale, since 100% sampling on high traffic services generates a large egress bill; 1, 10% is often sufficient for baseline visibility, reserving 100% for active debugging.

Common pitfalls: forgetting the Next.js instrumentation hook flag (traces never initialize, logs never get traceId); pointing a trace drain at the wrong port/path (OTLP/HTTP is 4318 +, not the gRPC port 4317); a slow drain receiver getting hammered with retries because it didn't return immediately (respond fast, process the payload asynchronously afterward); exporting 100% of trace data at high volume and getting an unpleasant egress bill; conflating build logs with runtime logs when searching for a build time error; assuming 30 day retention when your team hasn't actually opted into Observability Plus; and hand rolling a custom traceId string in console.log instead of going through, Vercel's UI only recognizes traces it actually propagated through its own tracing infrastructure, so a hand rolled ID won't be clickable.

Prove it: Diagnose a real latency or error problem using runtime logs and traces, capture Web Vitals via Speed Insights, and configure a drain to export observability data to an external sink, explaining how a log entry links to its trace.

Level 10, The Cost Model, Platform Limits, and Architecting Build vs Buy.

Capability: Given a startup's traffic profile, budget, and team size, produce a written recommendation, with concrete cost levers and a rollback plan, for Vercel fully managed, Vercel with self hosted compute for heavy routes, or a fully different platform.

Teaching.

Renting a fully staffed professional kitchen versus building your own: the rental (trained cooks = CDN, stocked walk in fridge = ISR cache, fast citywide delivery = edge network, fire suppression = DDoS protection) looks expensive until you price the alternative, chef salaries, refrigeration contracts, permits, an on call roster. But the analogy breaks at volume: a catering operation doing ten thousand meal preps a day paying per meal gets expensive fast, and buying your own kitchen can pencil out. The question is never "which is cheaper per unit" in the abstract, it's "given our specific workload shape, team size, and operational maturity, which total cost of ownership is lower."

The billing model, synthesizing Level 4: Active CPU (milliseconds your code genuinely executes on a processor, priced per vCPU hour; the meter pauses during I/O wait) and Provisioned Memory (the memory allocation of a live instance, billed on wall clock time including I/O wait, the "idle tax" that never pauses). An AI route that waits 8 seconds on an LLM pays for a few tens of milliseconds of real CPU, not the 8 seconds, but it does pay Provisioned Memory for the full duration, a cost that's easy to under model if you only look at how cheap the Active CPU line looks.

The rest of the bill: Fast Data Transfer (CDN to user bandwidth, cache hits are cheap since they never touch a function; cache misses are expensive because they pull from origin, incur compute, then stream out, directly tying your Level 5 cache hit rate to your bandwidth bill). Fast Origin Transfer (function to edge cache traffic on misses and ISR revalidations, lower volume than Fast Data Transfer but a separate line, and every ISR revalidation across thousands of frequently revalidating pages adds up). ISR reads/writes (metered cache operations, negligible at low page counts, real at scale). Edge Requests (raw request count against your edge infrastructure, the binding constraint for high traffic, heavily cached marketing sites where compute cost is nearly zero but request volume is enormous). Build minutes (compilation time, remote caching via Turborepo is the primary lever for monorepos).

Platform limits, qualitative ceilings you hit before cost becomes binding (always verify current figures): function duration maxes around 300 seconds (5 min) for standard Fluid Compute functions, with Vercel Workflows raising this for genuinely long running work; payload size caps around 4.5 MB per request/response for standard functions, a hard wall for file uploads, solved architecturally by having the client POST directly to Vercel Blob/S3/R2 via a presigned URL rather than routing bytes through a function at all; memory/CPU defaults around 2 GB / 1 vCPU per instance, configurable per function at higher cost; concurrent builds and build duration caps (roughly 45 minutes) that mostly bite growing engineering teams running per PR previews without remote build caching; and deployment per day caps that can matter for very high frequency CI on large teams.

The lock in surface, in three layers: Layer 1 (medium), Next.js itself is portable open source, but capabilities like zero config global ISR (revalidated pages served from edge caches in every region simultaneously) are genuinely hard to replicate outside Vercel's specific CDN infrastructure; the framework is portable, the full capability set is not. Layer 2 (higher), first party primitives (, Edge Config, Vercel Blob, the Analytics SDK) import Vercel specific packages; each has a real but doable migration path to an equivalent (Cloudflare R2, Upstash, a custom satori setup). Layer 3 (soft), the operational muscle memory of preview per PR, the promotion/rollback model, the Logs/Traces UI: not technically hard to replicate elsewhere, but genuinely costly to retrain a team on.

Exit ramps that actually work: because with a Node target produces a standard portable Node.js server, containerizing onto any Kubernetes cluster or cloud run service is real. SST is the most polished AWS native exit ramp (Lambda + CloudFront, an experience close to Vercel's at AWS rates). Coolify, Dokku, Railway serve smaller teams at lower cost. None of these replicate zero config global ISR out of the box, but most applications never actually need that.

The decision process (the six step workflow from the source lesson, worth internalizing as a repeatable habit): (1) characterize your workload shape (cached vs. dynamic ratio, I/O bound vs. CPU bound, peak/P95 traffic, geographic spread, payload sizes); (2) identify your primary cost driver from the menu above; (3) map your limits exposure, walk every hard limit and ask whether you'd hit it under normal or peak load; (4) estimate the bill qualitatively as negligible / material but predictable / large and scaling, never chase a precise number pricing changes too often for that; (5) assess your team's actual operational maturity, because self hosting isn't free, it trades the managed premium for DevOps headcount, on call rotations, and replicating everything Vercel gives you for free (observability, preview deploys, rollback UX, security patching); (6) write the recommendation in the explicit form "we recommend X because specific cost driver + specific platform mechanic; the limits we'd hit first are Y; our exit ramp is Z."

The synthesis point, and the actual measure of mastery at this level: every one of the prior nine levels is an input to this judgment. The immutable deployment model (Level 2) and instant rollback (Level 8) reduce deployment risk for teams without dedicated release engineering. The static/function split (Level 3) and CDN caching (Level 5) determine whether your incremental user is nearly free or genuinely metered. Fluid Compute's Active CPU pricing (Level 4) is precisely favorable for I/O heavy workloads and unremarkable for CPU bound ones. Environment/config management (Level 7) replaces a secrets manager for many teams. Observability (Level 9) is the visibility layer any self hosted alternative has to rebuild by hand. Mastery isn't reciting the pricing model, it's sitting across from an engineering team, hearing their workload description, and producing a defensible recommendation with specific cited mechanics, while knowing exactly where your confidence ends and where you'd need to check current docs.

Common pitfalls: treating Provisioned Memory as negligible just because Active CPU looks tiny for an I/O heavy workload, the idle tax is real and doesn't pause; setting aggressive blanket revalidation intervals across thousands of ISR routes because "caching is free", ISR writes and Fast Origin Transfer cost per operation, and on demand revalidation (pay once per actual content change) beats time based polling (pay on a timer regardless of whether content changed) for unpredictable content; designing a file upload endpoint that routes bytes through a Function and immediately hitting the 4.5 MB wall, use presigned direct to storage uploads instead; comparing a Vercel bill to a bare metal self host number without accounting for the fully loaded engineering cost of replicating preview deploys, rollback, CDN config, and on call, "self hosting is free" and "self hosting is cheap" are very different claims; ignoring regional pricing variance if your traffic is heavily non US; and choosing self host "because we can migrate later" without ever building migration readiness, deep, casual use of Vercel Blob/KV/Analytics/Edge Config accumulates into real migration projects if you never abstracted behind an interface.

Prove it: Produce a written architecture decision for a realistic app: estimate cost drivers qualitatively, identify which limits you'd hit first, and make a defensible recommendation on Vercel vs. self host (or hybrid) citing concrete platform mechanics from earlier rungs.

Glossary.

Active CPU pricing, Fluid Compute's billing model: charged only for vCPU milliseconds your code is actively executing; I/O wait is free. Contrast with Provisioned Memory, billed continuously.

Alias, A human readable URL pointed at a specific deployment. The underlying deployment URL never changes; promoting/rolling back is mechanically reassigning aliases.

Anycast IP, A single IP announced from multiple geographic locations; routers direct traffic to the nearest announcing node. Used for apex domain A records.

Apex domain, A domain at the root of a zone (example.com, no subdomain). Requires an A record because DNS forbids CNAMEs at the zone apex.

Atomic swap, The no downtime mechanism by which Vercel reassigns all production aliases to a new deployment in one operation.

Auto assignment, Automatic promotion of a successful production branch build to production. Disabled after an instant rollback until manually re enabled.

Background task / waitUntil, Work continuing after the HTTP response is sent, registered via; the instance stays alive until the promise settles, still bound by the function's overall max duration.

Build logs, Streamed console output from the build phase, separate from runtime logs.

Build Output API, The file system spec (v3) that any framework can produce and Vercel can ingest, config.json.

Build time variable, A variable inlined into the compiled artifact at build (e.g. ). Frozen once built; cannot change without a rebuild.

Bytecode caching, Fluid Compute pre compiles function JS to V8 bytecode on first cold start and caches it, speeding subsequent cold starts.

Cache Control, Standard header governing browser and shared cache behavior; Vercel reads from it for CDN caching decisions.

Cache HIT / MISS / STALE / BYPASS / PRERENDER / REVALIDATED, The response states: served from cache, not cached now cached, expired served while refreshing, deliberately skipped, served from durable prerender storage, invalidated then refetched.

Cache shielding, Vercel consulting durable ISR storage on an edge miss before invoking the origin function, protecting origin from thundering herd traffic.

Cache tag, A label attached to cached responses enabling group invalidation via a single call, regardless of individual TTLs.

CDN (Content Delivery Network), Vercel's own globally distributed PoP network serving static assets and cached responses from the nearest location.

CDN Cache Control, RFC 9213 header targeted at intermediary CDNs (Vercel included); ignored by browsers.

Cold start, Latency overhead when a new function instance must initialize before serving its first request. Reduced by warm reuse, bytecode caching, pre warming.

Concurrent execution / Optimized Concurrency, Fluid Compute's core capability: one instance serves multiple in flight requests, interleaved during I/O wait via the event loop.

Custom domain, A user owned domain assigned to a project; Vercel auto provisions TLS via Let's Encrypt.

Custom Environment, A named environment beyond Production/Preview/Development (Pro: one, Enterprise: up to twelve), with its own branch binding and variables.

Deployment, A single immutable snapshot of a project at a specific commit, served at a unique URL. Never mutated after creation.

Deployment Protection, Access controls on deployment URLs: Vercel Authentication, Password Protection, Trusted IPs, Passport, with bypass mechanisms for legitimate automated access.

Deployment Protection Exceptions, A whitelist of specific preview domains exempted from project wide protection.

Distributed trace, An end to end record of a request's journey as a tree of spans, sharing a traceId.

DNS configuration, Linking a custom domain via nameserver delegation, CNAME (subdomains), or A record (apex).

Drains, The unified export mechanism streaming Logs, Traces, Speed Insights, and Web Analytics to an external HTTP endpoint or Marketplace integration.

Durable storage / Durable ISR storage, Persistent, single region object stores (Vercel Blob, Edge Config, the ISR data store) that outlive individual function executions and CDN cache evictions.

Edge Config, A Vercel managed global key value store for ultra low latency reads (feature flags, A/B config), not general purpose caching.

Edge Function (deprecated), The former standalone low latency runtime product; folded into the standard Function model with, living on primarily inside Routing Middleware.

Edge network, Vercel's globally distributed PoPs, routing layer, and compute nodes intercepting all requests.

Environment variable, A key value pair scoped to Production/Preview/Development/custom environments, injected at build or runtime.

Fast origin transfer, The internal backbone path used when a CDN miss reaches origin; faster than the public internet, a distinct cost line.

Fluid Compute, Vercel's current compute model (default since April 2025): concurrent execution per instance, warm reuse, bytecode caching, Active CPU pricing.

Frontend cloud, Vercel's positioning: CDN + git CI/CD + serverless/edge compute + observability + storage, purpose built for frontend/full stack web apps.

Function duration, The max wall clock time a function may run before forced termination ( 300s default as of 2026 for standard functions; check current docs).

Git integration, Vercel's native connection to GitHub/GitLab/Bitbucket triggering builds on push/PR and posting deployment status/URLs.

Immutable build / Immutability, A deployment artifact is sealed at creation and never modified; the foundation for safe rollback, reproducibility, and auditability.

Incremental Static Regeneration (ISR), Serving a pre built response from cache while regenerating it in the background per stale while revalidate semantics.

Instant Rollback, Reassigning production aliases to a prior deployment without rebuilding; a pure pointer swap, typically seconds.

Monorepo, A single repo with multiple Vercel projects, each with its own Root Directory setting and independent build/deploy lifecycle.

Node.js runtime, The default, fully featured Vercel Function runtime with the complete Node.js API surface and full Fluid Compute support.

Observability, Vercel's umbrella for runtime logs, build logs, Speed Insights, Web Analytics, and distributed traces.

On demand revalidation, Programmatic cache invalidation (revalidatePath/revalidateTag) before a TTL expires, independent of any timer.

OpenTelemetry (OTel) / OTLP, The open observability standard and its wire format; Vercel's trace export is OTel native, compatible with any OTLP backend.

Platform limits, Hard resource ceilings (duration, payload size, concurrency, build duration) varying by plan tier; always verify current figures.

Preview deployment, A deployment from any non production branch/PR push, with its own unique URL, isolated from production traffic.

Production branch / Production deployment, The single designated branch (commonly main) whose pushes go live, and the deployment currently serving that live traffic.

Project, The persistent top level container: git connection, env vars, domains, deployment history, settings.

Promote deployment, Assigning any deployment (preview or historical) to production aliases via an atomic swap.

Provisioned memory, Memory allocated to a live function instance, billed continuously (including I/O wait) at a low rate relative to Active CPU.

React Server Components (RSC), Server rendered components sending serialized UI rather than raw HTML, enabling streaming and fine grained server/client splitting.

Region, The geographic location where function compute runs (e.g. iad1); static assets and CDN logic run globally regardless.

Revalidation, Refreshing a stale cached resource, time based or on demand.

Routing Middleware (formerly Edge Middleware), Runs before the cache on every request for rewrites/redirects/header modification/access gating; Edge Runtime powered, Fluid Compute integrated.

Runtime logs, Real time function console output, filterable, enriched with traceId/spanId.

Secret, A sensitive env var encrypted at rest, never displayed in plaintext after creation.

Speed Insights, Real user Core Web Vitals (LCP, INP, CLS) collected via, reported at p75.

SSG (Static Site Generation), Pages pre built to static HTML at build time, served with zero per request compute.

SSR (Server Side Rendering), Pages rendered per request by a function; always fresh, higher TTFB, consumes compute per request.

Stale while revalidate, Serve a stale cached response immediately while fetching a fresh copy in the background; the mechanism underneath ISR.

Static asset, A build produced file served identically to every request directly from the CDN, no function invoked.

Streaming, Sending a response in chunks as produced rather than buffering the whole thing; essential for RSC, AI token streaming, and reducing perceived TTFB.

System environment variable, Auto injected values like VERCEL ENV, VERCEL URL, VERCEL REGION, VERCEL GIT COMMIT SHA, requiring no configuration.

Time to First Byte (TTFB), Time from request sent to first response byte received; reduced by CDN hits, streaming, and edge execution.

traceId / spanId, Identifiers linking a distributed trace end to end (traceId) and a single unit of work within it (spanId); the mechanism connecting a log line to its full trace.

Vendor lock in, The degree an app depends on Vercel specific APIs; varies by layer from portable (static hosting, generic Node functions) to proprietary (Build Output API artifacts, ISR storage format, Vercel specific headers).

Vercel Authentication, Deployment Protection requiring a Vercel team login; the default recommended preview protection method.

Vercel Blob, Vercel's managed object storage for files/media, served via CDN with globally unique URLs.

Vercel Drains, See Drains.

Vercel Function, The current unified name for all Vercel serverless compute (Node.js, Python, Bun, Rust, Edge Runtime), replacing the old "Serverless Functions"/"Edge Functions" split.

Web Analytics, Cookie free, privacy first page view and event analytics, distinct from Speed Insights (performance).

Web Vitals, Google's UX metrics: LCP (loading), INP (interactivity), CLS (visual stability), plus FCP/TTFB, surfaced via Speed Insights.


Part 5. First Deploy Git Connected.

Your First Deploy: Git In, URL Out.
The foundational loop: push code to a git branch, Vercel builds it, you get a live URL in seconds, no servers to provision, no SSH, no scp.

Tier: Beginner Lesson handle: Connect a repo, deploy a static or framework app to production, and explain out loud the path from to the URL, naming what a "project" and a "deployment" each are.

Intuition.

Think about what happens when you send a file to a modern printer. You don't configure the print head, load the ink, or manage the paper feed manually. You click Print, and the machine handles everything. The output, a physical page, is then handed to you with a unique tracking number you can reference later.

Vercel is that printer, but for web applications.

You connect your GitHub, GitLab, or Bitbucket repository to Vercel once. After that, every is equivalent to clicking Print. Vercel reads your code, executes your build (whatever or or produces), and hands you back a live URL, an immutable, uniquely addressable artifact that represents that exact version of your code. No servers. No deployment scripts. No SSH keys to juggle.

That URL, something like, is not a pointer to a server running your code. It is a permanent address for that specific build output, served from Vercel's global network. You can share it with a teammate, a client, or a QA tester immediately. It will not change. It will not disappear when you push the next commit.

This is the core mental model: Vercel turns a git push into a permanent, live URL. Everything else on the platform, preview deployments, rollbacks, caching, edge functions, is built on top of this single idea.

What's Actually Happening.

Let's trace the exact sequence from to, naming each component precisely.
The Project.

A project on Vercel is the long lived container for your application. It holds:
The connection to your git repository (which provider, which repo, which branch is "production")
Your environment variables
Your build configuration (build command, output directory, install command)
Your domain assignments
The history of every deployment ever made

A project is created once, when you first import a repository, and lives indefinitely. You never recreate it. You just keep pushing code to it.

Think of the project as the file on Vercel's side that says: "whenever code shows up from this repository, here's how to build it and where to send the result."
Framework Auto Detection.

When you first import a repository, Vercel inspects its contents to detect which framework you're using. It looks for framework specific markers: a next.config.js for Next.js, a vite.config.ts for Vite projects, a svelte.config.js for SvelteKit, a nuxt.config.ts for Nuxt, and so on.

Vercel has first class, pre configured support for dozens of frameworks including Next.js, Nuxt, SvelteKit, Astro, Remix, Gatsby, Create React App, Vue.js, Angular, and plain static sites. When it detects a known framework, it automatically sets three things:
Build command, e.g., for Next.js, for Vite
Output directory, where the build artifacts land ( for Next.js, dist for Vite, etc.)
Install command, or, detected from lockfile presence

You can override any of these in the project settings, but for most frameworks, the defaults just work.
The Build Step.

Once Vercel has your settings, it executes the build inside an isolated, ephemeral build container. The sequence is:
Clone, Vercel clones the exact commit SHA that triggered the build
Install, runs the install command to populate node modules
Build, runs the build command to produce output artifacts
Upload, the build output (HTML, JS, CSS, images, serverless function code) is uploaded to Vercel's infrastructure

The build output is divided into two categories, static assets and function code, but that distinction is the subject of Lesson 3. For now, understand that the build container is destroyed after the upload. Nothing "stays running." What matters is the output.
The Deployment.

A deployment is the immutable result of a successful build. Each deployment has:
A unique deployment URL, this URL is permanent and never reassigned
An immutable build artifact: the exact files that were produced from that exact commit
A status (Building, Ready, Error, Canceled)
Metadata: commit SHA, branch name, build logs, timestamps

Deployments are never mutated. If you push another commit, you get a new deployment with a new URL. The old deployment and its URL remain accessible forever (subject to your plan limits, check current docs for exact retention policies). This immutability is what makes rollbacks, previews, and promotion safe, as you will see in later lessons.
Environments and Domain Assignment.

Vercel maintains three environments:
Production, the live, user facing site. Triggered by pushes/merges to your production branch (typically main or master). Vercel points your production domain(s) at this deployment automatically.
Preview, triggered by any other branch push or pull request. Gets a unique URL; does not affect production domains.
Development, your local machine, accessed via.

A domain is a human readable name, your own (yourapp.com) or Vercel's default (yourapp.vercel.app), that is assigned to point at a specific deployment. When a production deployment succeeds, Vercel atomically re points your production domains to the new deployment. Users visiting yourapp.vercel.app immediately see the new version.

The domain is just a pointer. The deployment it points at is immutable. This distinction, pointer vs. artifact, is the foundation of rollbacks and promotion, which you will explore in Lesson 8.
The.vercel.app Domain.

Every project gets a default production domain. Every deployment also gets a unique deployment URL in the form. These are distinct, the production domain, always points to the latest production deployment, a permanent URL for one specific deployment, never changes

You can add a custom domain (e.g., yourcompany.com) at any time. Until then, is your production URL and is fully functional.

The Workflow (Copy This).

This is the git connected path, the standard way to deploy and the one you should default to.

Option A: Dashboard (GUI).

Step 1, Create an account and install the GitHub app

Go to vercel.com and sign up with your GitHub, GitLab, or Bitbucket account. Vercel will prompt you to install the Vercel GitHub App (or equivalent for other providers) on your account or organization. This is what gives Vercel permission to read your repositories and receive webhook events on push.

Step 2, Import a repository

From the Vercel dashboard, click Add New Project. Vercel shows your accessible repositories. Find the one you want and click Import.

Step 3, Review auto detected settings

Vercel shows you what it detected:
Framework (e.g., "Next.js detected")
Build command (e.g., )
Output directory (e.g., Next.js default)
Root directory (usually unless you have a monorepo)

If the detection is correct, leave everything as is. If your project is a plain static site or uses an unusual setup, override the fields manually.

Step 4, Click Deploy

Vercel clones your repository, runs the build, and within 30, 90 seconds (typical for small projects; larger projects take longer) shows you a "Congratulations" screen with your deployment URL.

Step 5, Verify the deployment

Click the deployment URL. Your site is live. Copy the URL and open it in an incognito window to confirm it's publicly accessible.

Step 6, Push a change and watch the loop

Make a trivial change to your code, edit the title in index.html or change a heading in a React component. Commit and push to your production branch:

Go to the Vercel dashboard and watch your project. Within seconds, a new build starts. When it finishes, refresh your production URL, the change is live. That is the loop.

Option B: Vercel CLI.

The CLI gives you the same capability without leaving the terminal.

Step 1, Install the CLI

Step 2, Log in

This opens a browser for OAuth. After authenticating, the CLI stores a token locally.

Step 3, Deploy from your project directory

Navigate to your project root and run:

The CLI will ask:
Which team (if you're on multiple teams)
Whether to link to an existing project or create a new one
The project name
Whether to customize build settings (usually no, accept the detected defaults)

The first run creates the project on Vercel and creates a directory in your local project containing a project.json that links this local directory to the Vercel project.

Step 4, Deploy a preview

This creates a preview deployment (not production) and prints the deployment URL.

Step 5, Promote to production

This creates a production deployment and updates your domain to point at it.

Step 6, Link future git pushes

Once you've used the CLI to create the project, git connected deploys work automatically. Future to your connected repository will trigger builds just as if you had imported via the dashboard. The CLI and the dashboard are two doors into the same system.

Produce the Artifact.

Work through this exercise end to end. When you finish, you should be able to answer the questions at the bottom without looking anything up.

The project: a Vite + React app.

Now import into Vercel via the dashboard (Option A, steps 1, 5 above).

After the deploy succeeds:
Visit your deployment URL. Note that it ends in and that there are actually two URLs in the dashboard: the permanent deployment URL (with the hash) and the production domain (without the hash).
Edit, change the text to something unique, e.g. Commit and push.
Watch the Vercel dashboard. A new deployment appears, transitions from "Building" to "Ready." Click your production domain URL, the new heading is live.
Click into the new deployment in the dashboard. Note the commit SHA displayed there. It matches the git commit you just pushed. The deployment is pinned to that exact SHA.
Check the old deployment URL (the previous hash based URL). It still works. It still shows the old heading. Two live deployments, two different URLs, two different build artifacts.

Self check questions.

Answer these out loud (or in writing) before moving on:
What is a Vercel project? What does it contain?
What is a Vercel deployment? What makes it immutable?
What is the difference between and?
How does Vercel know what build command to run for a Vite project?
What triggers a production deployment vs. a preview deployment?
If you push a broken commit to main and the build fails, what happens to your live site?

Pitfalls.
The build works locally but fails on Vercel.

Symptom: succeeds on your machine, but Vercel reports a build error.

Common causes and fixes:
Case sensitive imports. macOS and Windows filesystems are case insensitive by default; Vercel's Linux build containers are not. will fail if the file is named Button.jsx. Fix: match case exactly in all imports.
Missing node modules dependency. A package installed locally but not in package.json (accidentally installed globally) will not be available in Vercel's isolated build container. Fix: ensure every dependency is listed in package.json.
Wrong Node.js version. Vercel uses a default Node.js version. If your code requires a specific version, set it explicitly in package.json under the engines field or in your project settings under "Node.js Version." Check current Vercel docs for the available versions and current default.
Environment variable missing at build time. If your build reads an env var (e.g., import.meta.env.VITE API URL), that variable must be set in Vercel project settings under "Environment Variables" for the Build environment. More on this in Lesson 7.
The site deploys but shows a 404 or blank page.

Symptom: Build succeeds, URL resolves, but the page is blank or returns 404.

Common cause: The output directory setting is wrong. For example, a plain Vite project outputs to, but if Vercel is configured to serve from (another common convention), it will serve an empty or nonexistent directory.

Fix: In your project settings, confirm that the Output Directory matches where your framework actually puts the built files. For most frameworks, auto detection handles this correctly. The problem usually arises when you override the default manually and get it wrong, or when you have a custom build setup.
Changes don't appear on the production URL.

Symptom: You pushed to main, the build completed, but the old content is still showing.

Common causes:
You pushed to a non production branch. Only pushes to your configured production branch trigger production deployments. Check your project settings under "Git" to confirm which branch is the production branch.
Browser cache. Hard refresh with (Mac) or (Windows/Linux). Vercel's infrastructure updates immediately; stale browser cache is usually the culprit when nothing else is wrong.
Build failed silently. Check the Vercel dashboard, look at the deployment list. If the latest deployment shows a non Ready status, click it and read the build logs.
directory committed to git.

Symptom: You committed the file and now teammates get unexpected project linking behavior.

Fix: Add to your:

The directory is machine local state that links your local directory to a specific Vercel project. It does not belong in source control. Each developer should run themselves (or let the git integration handle deploys server side, which requires no local linking at all).
Treating the deployment URL as the "real" URL.

Symptom: You share as your production link. Next deployment, you share a different URL. Stakeholders are confused.

Fix: Always share the production domain ( or your custom domain) for production links. Share the deployment URL (with the hash) only when you specifically want to link to one frozen version, for review, QA, or debugging. This distinction, domain vs. deployment URL, is covered in depth in Lesson 8.
Expecting Vercel to update an existing server.

Symptom: You think of a Vercel deployment like an FTP upload that overwrites files on a running server. You're confused about why the old URL still works.

Fix: Discard the server mental model entirely. Each deployment is a new, independent artifact. Your production domain is a pointer that gets updated. Nothing is "overwritten." This is covered more deeply in Lesson 2 (the immutable deployment model).

Terms Used.

Project
The long lived container on Vercel for your application. Holds repository connection, build configuration, environment variables, domain assignments, and the full history of deployments. Created once at import; never recreated.

Deployment
The immutable result of a successful build. Identified by a unique hash based URL. Once created, a deployment's content never changes. All builds, even failed ones, produce a deployment record (with a status of "Error").

Production deployment
The deployment designated as the "live" version of your application. Triggered by pushes to your configured production branch. Vercel automatically updates your production domain(s) to point at the latest successful production deployment.

Preview deployment
A deployment created from a non production branch push or pull request. Gets its own unique URL; does not affect production domains. Safe to share for review and testing. Covered in depth in Lesson 2.

Domain
A human readable address mapped to a deployment. The default production domain is. Custom domains (e.g., yourcompany.com) can be added in project settings. A domain is a pointer; the deployment it points at is the immutable artifact.

Deployment URL
The unique, permanent URL generated for each deployment, in the form. Distinct from the production domain. Never changes or gets reassigned.

Production branch
The git branch whose pushes trigger production deployments. Typically main or master. Configured per project in Vercel's git settings.

Build command
The shell command Vercel runs to produce build output from your source code. Auto detected per framework. Examples.

Output directory
The local directory the build command writes its output to. Vercel uploads this directory's contents after the build. Auto detected per framework. Examples: for Next.js, dist for Vite, out for static Next.js export.

Framework auto detection
Vercel's process of inspecting a repository's files to identify the framework in use and pre fill appropriate build settings. Runs once at project import and can be overridden manually.

Vercel CLI
The vercel command line tool. An alternative to the dashboard for creating projects, triggering deployments, managing environment variables, and inspecting logs. Installs via. The CLI and dashboard operate on the same underlying system.vercel/ directory
A local directory created by or the first vercel invocation. Contains project.json, which maps your local directory to a Vercel project and team. Should be added to.

Going Deeper.

You now understand the foundational loop: git push becomes build becomes immutable deployment becomes domain pointer. This is enough to deploy and iterate on a real project.

The next natural question is: "If every deployment is a separate artifact and the domain is just a pointer, what exactly does that mean for production safety, rollbacks, and sharing work in progress?" That question is what Lesson 2 answers.

Lesson 2, Preview Deploys and the Immutable Deployment Model goes deeper on the immutability idea: why every deployment being frozen is not just an implementation detail but an architectural property that makes the platform safe. You will learn why preview deployments are genuinely isolated from production, why "rollback" on Vercel is instantaneous (it is a pointer reassignment, not a re deploy), and what it means to "promote" a deployment. The mental model you established in this lesson, deployment as artifact, domain as pointer, is exactly the frame you need for that rung.

To study before Lesson 2: Think about what it would mean to share a preview deployment URL with a client. Does it affect production? Can it? Why or why not? Forming your own answer now will make Lesson 2's explanation land harder.

Sources used in this lesson: Deploying Git Repositories with Vercel Deploying to Vercel Accessing Deployments through Generated URLs Frameworks on Vercel Vercel CLI Overview Deploying a project from the CLI Working with Domains


Part 6. Preview Deploys And Immutability.

Preview Deploys and the Immutable Deployment Model.
Deployments are artifacts, not servers: every push produces a frozen, permanent URL, your domain is just a pointer you move between them.

Tier: Beginner Lesson handle: Open a PR, get its preview URL, and articulate why two deployments built from the same commit are interchangeable and why nothing about a deployment can mutate after it's built.

Intuition.

Think about how a book is published. Once the printing press runs and 10,000 copies roll off the line, those books are done. They do not change. If the author finds a typo, the publisher does not reach into every home and edit page 47, they print a new edition. The old edition still exists, unchanged, sitting on shelves. Libraries might swap their copy for the new one, but the old copy is still perfectly readable, still the same book it was the day it was printed.

Vercel deployments work exactly like book editions.

Every time you push a commit, Vercel runs a build and produces a frozen artifact, the compiled HTML, CSS, JavaScript, and serverless function bundles that represent your app at that exact moment in code history. That artifact gets a permanent URL. It will never change. It cannot be patched, hot fixed, or updated in place. If you want different behavior, you push a new commit, Vercel builds a new artifact, and you get a new URL.

Your production domain  is not "the server." It is a sticky note pointing to whichever artifact you have designated as current. Rollback is not rebuilding, it is moving the sticky note back to an older edition. Preview deployments are simply fresh editions that nobody has pointed a sticky note at yet, sitting there fully functional, perfectly readable, shareable by their own permanent URL.

This mental model, artifacts plus movable pointers, is the foundation for everything else on the platform. Atomic rollbacks, zero downtime promotion, safe A/B testing, and the caching model you will study in later lessons all follow directly from it. If the model clicks here, the rest of the curriculum is refinement.

What's Actually Happening.

The three URL types Vercel generates.

When you push a commit, Vercel creates up to three distinct URLs, each with a different purpose and lifespan. Understanding the difference between them is essential.

1. The unique deployment URL (immutable)

Format:

Example:

This URL is generated once, at build time, and is permanently tied to that specific build artifact. It will always serve exactly what was built from that commit. It does not change when you push new code. It does not expire (unless you explicitly delete the deployment). If you share this URL with a QA engineer today and they open it three months from now, they will see the same thing. This is the "book edition" URL.

2. The branch alias URL (mutable pointer)

Format:

Example:

This URL exists for the lifetime of the branch and always points to the most recent deployment on that branch. Every time you push a new commit to, this URL silently updates to point at the new artifact. It is useful for sharing with a teammate who wants to see "whatever is latest on this branch", but it is not stable. Yesterday's behavior may be gone.

3. Your production domain (mutable pointer)

Example: or

This points to whichever deployment has been designated production. By default, every merge to your production branch (commonly main) triggers a new build and automatically re points this domain at the resulting artifact. Rollback moves this pointer backward. Nothing about the artifacts themselves changes.

What "immutable" means precisely.

Immutability means the artifact cannot be modified after it is built. The files that came out of the build process, the HTML, the compiled JS bundles, the function code, are frozen. Vercel stores them in a content addressed way: the contents determine the identity. If you build from the same source twice, the resulting artifact will be byte for byte identical and Vercel will recognize it as the same artifact, potentially reusing it rather than storing a duplicate.

This content addressing is why "two deployments built from the same commit are interchangeable." They are not just similar, they are, from Vercel's perspective, the same artifact. Swapping a domain between two URLs built from identical source code is a no op from the user's perspective.

Immutability also rules out a class of operational mistakes that plague mutable deployment models:
No partial deployments (some servers updated, some not)
No "I deployed a hotfix to production but staging still has the old code" drift
No mystery state where a server has been running for 18 months and you are not sure what was manually changed on it

How a preview deployment is created.

When you open a pull request against your repository (GitHub, GitLab, or Bitbucket, Vercel's Git integration supports all three), Vercel receives a webhook, spins up a build, produces the artifact, and posts a comment on the PR with the unique deployment URL and the branch alias URL. This happens automatically with no extra configuration for most Git providers.

The key behaviors:
Every subsequent push to that PR branch triggers a new build and a new immutable URL; the branch alias updates to point at the newest one.
Each individual commit's artifact remains accessible at its unique URL forever.
The PR comment from Vercel updates to reflect the latest deployment, but historical deployment URLs in older comments still work.
Preview deployments run in an environment where they can access environment variables tagged for the "Preview" environment (distinct from Production, more on this in Lesson 7).

Deployment protection on previews.

By default, preview deployments are accessible to anyone with the URL, which is what makes them useful for sharing with clients, reviewers, or external QA. However, Vercel also offers Deployment Protection, which can require authentication before a preview deployment is accessible. For fork based pull requests (contributions from outside collaborators), Vercel additionally requires explicit authorization from a repository member before building, to avoid leaking your environment variables to an untrusted build. This is worth knowing about when you start accepting outside contributions.

Why previews are safe to test in isolation.

Because each preview deployment is a frozen artifact with its own URL:
Testing it cannot affect production. The production pointer has not moved.
Testing it cannot affect other previews. Each is an independent artifact.
Breaking changes can be reviewed before they ever touch main.
If the preview looks wrong, you push a new commit to fix it. The old artifact is still sitting there, unchanged, as evidence of what was wrong.

The isolation is total. A preview URL is not "production with a feature flag toggled." It is a completely separate build that happens to share the same project configuration.

The Workflow (copy this).

This is the canonical flow to internalize. Walk through it once, deliberately, and name each step as you go.

1. Create a branch and make a change

2. Open a pull request

Go to GitHub (or GitLab/Bitbucket) and open a PR from against main. Within a minute or two, Vercel's bot will post a comment on the PR. It will contain:
A "Visit Preview" button, this is the branch alias URL, which always shows the latest commit on this branch.
Individual deployment links, these are the unique deployment URLs for each commit pushed to this branch.

3. Copy and share the unique deployment URL

Find the specific commit's URL (format: ). Share it with your designer or QA reviewer. Tell them: "This URL is frozen. It will show exactly what you see now, even if I push more commits."

4. Push a second commit

Vercel builds again. A new unique URL is generated. The branch alias now points at this newer artifact. But the URL from step 3 still works and still shows the old version. This is immutability in practice.

5. Verify immutability by comparing URLs

Open both URLs side by side. The first URL shows the original headline. The second shows the font size fix. Both are live. Neither affected the other. Production (main) has not changed at all.

6. Merge the PR

Vercel builds the merged main, produces a new artifact, and automatically moves the production domain pointer to it. Your custom domain  now serves the new artifact. The previous production artifact is still accessible at its unique URL if you ever need to reference or rollback to it.

7. Confirm the production URL updated

Visit. You should see the merged changes. If something is wrong, rollback is moving the pointer, not a rebuild. (This is covered in depth in Lesson 8.)

Produce the Artifact.

Work through the following exercise and fill in the blanks. Writing these answers by hand forces the mental model to land.

The scenario: You have a Vercel project called connected to a GitHub repo. Your team's Vercel slug is. You push two commits to a branch called.

Fill in the URLs:

After the first commit (abc111), Vercel builds. Write the two URLs you expect to see:

After the second commit (abc222), Vercel builds again. Answer:

The reasoning exercise:

A QA engineer says: "I need a URL I can bookmark for this PR and come back to next week to verify the fix is still there, even after you push more commits."

Which URL type do you give them, and why?

The immutability proof:

Your colleague claims: "If we push a hotfix commit to the branch right now, it will update the preview I'm currently testing."

Is this true or false? Explain precisely which URL type they are using, what will happen to it, and what they would need to do to see the hotfix.

Expected answers (cover these until you have filled in the above):
The unique deployment URL for abc111 contains abc111 (or a hash Vercel generates for it) and remains live and unchanged after abc222 is pushed.
The branch alias always points to the latest artifact on the branch, after abc222 it serves abc222's artifact.
The production domain is unchanged because no merge to main has happened.
For the QA engineer: give the unique deployment URL. It is immutable; no future push can change what it serves.
The colleague is false if they bookmarked the unique deployment URL. The unique URL will never change. They would need to visit the updated branch alias URL or the new commit's unique URL to see the hotfix.

Pitfalls.

Pitfall 1: Sharing the branch alias URL when you meant to share a stable reference

The branch alias  updates every time you push. If you share it with a client for sign off and then push a last minute change before they look, they will see the newer version, not what you intended them to review. Always share the unique deployment URL when stability matters.

The fix: find the specific commit's URL in the Vercel dashboard (under Deployments, click a specific build) or in the Vercel bot's PR comment (look for the deployment ID in the URL, not the branch name).

Pitfall 2: Treating preview environment variables as the same as production

Preview deployments use environment variables tagged "Preview" in your project settings, not "Production." If your preview is hitting the wrong database or using a test API key, this is why. This is intentional and correct, but new users are often confused when behavior differs between preview and production in ways that are not in the code. Check your environment variable configuration in Project Settings Environment Variables.

Pitfall 3: Assuming rollback rebuilds the app

When you rollback production on Vercel, no build runs. The production domain pointer moves to a previous artifact that is already sitting there. This means rollback is nearly instant (seconds, not minutes). It also means environment variable changes made after the old deployment was built are not reflected in the rolled back version, the artifact is frozen with whatever config it was built with. This is a subtle but important distinction (covered fully in Lesson 7 and Lesson 8).

Pitfall 4: Assuming preview deployments from forks are automatic

If someone forks your repository and opens a PR, Vercel will not automatically deploy it. It will wait for authorization from a repository member. This protects your environment variables from being exposed to a malicious build script. Don't be surprised when a contributor's PR shows no preview, you need to authorize it first in the Vercel dashboard.

Pitfall 5: Expecting two builds from the same commit to produce different behavior

Because artifacts are content addressed and immutable, two builds from the identical source will produce functionally identical results (given the same environment variables at build time). If someone asks "but what if we rebuild, maybe the bug will go away?" the answer is almost certainly no, unless there is a non deterministic build step or a dependency that resolved differently. Immutability means repeatability. This is a feature.

Pitfall 6: Confusing "deleting a deployment" with "taking down production"

You can delete a specific deployment from the Vercel dashboard. This removes that artifact. If you delete a deployment that your production domain is currently pointing at, production goes down. Vercel does warn you before this happens, but the pitfall is deleting old deployments in bulk without checking whether any domain aliases still point at them. Be deliberate when cleaning up old builds.

Terms Used.

Deployment artifact
The frozen output of a build: HTML files, compiled JavaScript bundles, serverless function packages, and any other static assets. Produced once, never modified.

Unique deployment URL
An immutable URL tied to a specific build artifact. Format. Will always serve exactly that artifact, regardless of future pushes.

Branch alias URL
A mutable URL that always points at the most recent deployment on a given branch. Format. Updated automatically on each push.

Production domain
Your custom domain  or your project's Vercel subdomain. A pointer that can be moved between artifacts via promotion or rollback.

Immutability
The property that an artifact, once built, cannot be changed. Its contents are fixed at build time and will not differ between two requests served from the same artifact.

Preview deployment
Any deployment that is not assigned to the production domain. Created automatically when you push to a non production branch or open a PR. Fully functional and accessible via its own URLs.

Production deployment
The deployment currently designated as live for your production domain. Automatically updated on merge to the production branch (unless auto promotion is disabled).

Deployment promotion
The act of manually moving the production domain pointer to point at a specific deployment, for example, promoting a preview that has been tested to become the new production.

Instant rollback
Moving the production domain pointer back to a previous deployment. No rebuild occurs. Takes seconds because the old artifact is already stored.

Deployment protection
An optional feature that restricts who can access a preview deployment URL, requiring authentication or team membership before serving the preview.

Content addressing
The internal storage model where the identity of an artifact is derived from its contents. Two builds from identical source produce the same content address and can be treated as the same artifact.

Git integration
Vercel's connection to your Git provider (GitHub, GitLab, Bitbucket) that automatically triggers builds on push and PR events and posts deployment URLs as comments.

Going Deeper.

In the Vercel docs:
Accessing Deployments through Generated URLs, the official reference for URL formats and their semantics.
Promoting a Deployment, how to manually move the production pointer.
Instant Rollback, confirms that rollback is a pointer move, not a rebuild.
Deployment Protection, authentication options for preview URLs.
Vercel for GitHub, the Git integration that drives the PR workflow.

The conceptual bridge to Lesson 3:

You now understand that a deployment is a frozen artifact. The next question is: what is inside that artifact? A Vercel deployment has two fundamentally different kinds of content, static files that live on the CDN and function bundles that run as compute. These two halves behave completely differently in terms of latency, cost, and caching. Lesson 3 draws that line precisely, teaches you to read a build output as "these bytes became files, these bytes became functions," and introduces the Build Output API as the framework agnostic contract that governs what ends up in each half.

Once you understand the two halves of a deployment, the caching model (Lesson 5) and the ISR/streaming story (Lesson 6) will read as natural consequences rather than arbitrary platform features.


Part 7. Static Vs Functions Rendering.

Static Assets vs. Functions: The Two Halves of a Deploy.
The most important line on the platform: every route in your app is either a file Vercel hands out instantly or a function Vercel spins up on demand, and that choice determines cost, latency, and caching for everything downstream.

Tier: Novice Lesson handle: Build an app with both a statically generated page and a server rendered/API route, then inspect the build output and correctly predict which routes become files and which spin up a function.

Intuition.

Imagine a bookstore with two kinds of products. The first kind, bestsellers, classics, reference books, is stacked on open shelves near the front door. You walk in, pick one up, and leave in thirty seconds. No staff involvement. The second kind, custom orders, rare editions, anything printed with your name in it, requires someone in the back room to actually do work before they can hand it to you. You wait; it costs more; it can fail if the printer breaks.

Vercel works the same way. When your framework runs its build process, it sorts every route your app exposes into one of two bins:
Static assets, HTML, CSS, JavaScript, images, fonts, JSON data files. These are manufactured once at build time and stored on a globally distributed edge network. Every request for that maps to a static file is answered directly from whichever CDN node sits closest to the visitor. No code runs per request.
Functions, Server side logic that must execute per request (or on a schedule, but ignore that for now). An API endpoint that looks up a user, a page rendered with live session data, a webhook handler. Vercel packages these as Vercel Functions and invokes them on demand.

The build process is the moment this sorting happens. Once a deployment is frozen (see L02 on immutability), the assignment is fixed. Understanding the assignment is the lens through which every subsequent platform capability, caching, ISR, streaming, cost, makes sense.

What's Actually Happening.

The Build Output API: the contract underneath everything.

When you push code to Vercel, the platform runs your build command (, etc.) and then inspects what the framework produced. The framework's adapter writes its output to a single well defined location: the directory. Everything inside that directory is governed by the Build Output API, Vercel's framework agnostic file system specification for what a deployment contains.

You rarely interact with directly. But reading its structure is the clearest way to see exactly what classification your build made. The spec is public and versioned; the current version is v3. You can read it at vercel.com/docs/build output api.

The directory has three relevant sub trees:

The directory.

Any file placed under is uploaded to Vercel's global edge network and served directly. The path on disk maps directly to the URL path. If exists, a request to (or depending on routing config) is served from the edge without invoking any compute.

Your framework puts things here by pre rendering pages at build time, what Next.js calls Static Site Generation (SSG), what Astro calls static output, what plain HTML/CSS projects naturally are in their entirety.

The directory.

Any route that requires server execution becomes a Vercel Function represented on disk as a directory with a suffix:

Each directory is essentially a self contained bundle. It has a that tells Vercel which runtime to use (Node.js or Edge), and one or more JavaScript files that form the function's code. Vercel reads this structure and provisions the function accordingly when a matching request arrives.

The key insight: a directory is not a running process. It is a blueprint. Vercel instantiates it on demand when a matching request hits the routing layer. This is the core of the serverless model, and L04 will go deep on how Fluid Compute changes what "on demand" means.

The config.json routing table.

The top level is the brain of the deployment. It contains a routes array that tells Vercel's proxy how to dispatch each incoming request, which paths map to static files, which map to functions, which are redirects, which check middleware. Your framework generates this automatically from its own routing conventions.

A simplified excerpt from a Next.js build output looks like:

The directive is a sentinel: "if no earlier rule matched, try to serve a static file at this path." Routes listed before it (functions, redirects) take precedence. Routes listed after it are only reached when the filesystem check fails.

SSG, SSR, and API routes: three expressions of the same split.

In Next.js terms:

Other frameworks follow the same logic with different vocabulary. Astro calls it "server" vs. "static" output modes. SvelteKit distinguishes prerendered pages from server routes. Nuxt separates static generation from server routes. In every case the framework adapter translates to the same Build Output API primitives.

What decides whether a route lands as a file or a function during the build.

Edge Functions vs. Node.js Functions: a second split within functions.

Within the functions side of the split, there is a sub classification: Node.js Functions (the default, run in a full Node.js environment, higher cold start ceiling) vs. Edge Functions (run in a V8 isolate close to the user, sub millisecond cold start, smaller API surface, tighter bundle size limits).

The inside each directory specifies which runtime applies:

vs.

You generally choose this via your framework's configuration ( in Next.js App Router) rather than by editing directly. But knowing the file is there helps you verify the build did what you intended.

Size limits to know (verify current numbers in docs).

Vercel enforces maximum bundle sizes for functions. As of the time of writing, Node.js serverless functions have an uncompressed maximum of 250 MB (approximately 50 MB compressed); Edge Functions are significantly smaller (single digit megabytes, check vercel.com/docs/functions/limitations for current numbers). Static assets have no individual file size limit worth worrying about in normal use, but extremely large public directories will affect build times. These numbers can change; always check current documentation before architecting around them.

The Workflow (copy this).

This workflow creates a minimal Next.js App Router project with one static page, one SSR page, and one API route, then inspects the build output to verify the classification.

Prerequisites: Node.js 18+, a Vercel account, Git.

Step 1: Scaffold the project.

Step 2: Create the three routes.

Static page, no server dependencies, will be pre rendered at build time.:

SSR page, uses to prevent static generation.:

API route, always becomes a function.:

Step 3: Build locally with the Vercel CLI.

The command runs your framework build and produces the full directory locally, without deploying anything. This is the fastest way to inspect what Vercel would create.

Step 4: Inspect the output.

What you should see:
(or similar), the about page was pre rendered, a function directory for the SSR page, a function directory for the API route
config.json routing entries pointing the first two paths to functions and the about path to the filesystem

Step 5: Verify on the deployed URL.

Open the Vercel dashboard for the resulting deployment. Under the Functions tab you will see dashboard and listed but not about. The about page appears only in the deployment's static file listing.

Produce the Artifact.

Complete the table below for your own app. Fill in every route you have (or plan to have), and predict its classification before running. Then run the build and verify.

The goal: after running, every row in the "Actual output" column should match your prediction. Mismatches are the most valuable thing, they reveal hidden dynamic dependencies or misconfigured export modes.

A correct prediction table is the artifact for this lesson. Keep it; you will refer back to it when reasoning about caching in L05.

Pitfalls.

Pitfall 1: Assuming SSG when data fetching makes a page dynamic.

What happens: You write a page that calls fetch inside the component. You expect it to be static, but shows it landing in.

Why: In Next.js App Router, Server Components that call fetch with default (no store) cache semantics, or that call cookies or headers, opt the page into dynamic rendering. The framework marks it as SSR, not SSG.

Fix: Audit what each page level component calls. If you want static generation, either move the data fetch to build time using generateStaticParams /, or explicitly audit that your fetch calls use caching ( or ). The output summary and the next.config.js flag are useful diagnostic tools.

Pitfall 2: Large dependencies bundled into functions.

What happens: Your function fails to deploy with "Serverless Function has exceeded the unzipped maximum size of 250 MB."

Why: Node.js functions are bundles, Vercel packages your code and all its node modules dependencies into the directory. A dependency like (which bundles every AWS service) or an unoptimized PDF library can easily push a function over the limit.

Fix: Use tree shakeable imports ( not ), externalize large dependencies that are available as platform provided modules, or move heavy processing to static build time if possible. Check bundle size with or by inspecting the directory directly.

Pitfall 3: Putting a large binary into and assuming it stays cheap.

What happens: You add a 400 MB video to. The build succeeds. But every deploy now uploads that 400 MB to Vercel's static storage, and serving it from the CDN is not free.

Why: Static does not mean free or unlimited. Bandwidth and storage have costs, especially on paid plans at scale.

Fix: Large media assets belong in dedicated object storage (S3, Cloudflare R2, Vercel Blob if it fits your use case) and should be referenced by URL, not co located with the app's deploy artifact. Vercel's CDN is excellent for the assets that come from your build, HTML, CSS, JS, small images. It is not a media host.

Pitfall 4: Confusing "Edge Function" with "CDN caching".

What happens: You set on an API route expecting it to be fast because it's "at the edge." You then add dynamic database queries and are surprised when latency is still high.

Why: Edge Functions run geographically close to the user, but if the function makes a round trip to a database in a single US region, the network savings from the edge runtime are partially or fully offset by the long haul database trip.

Fix: Edge Functions shine for logic that is computation heavy but data light (auth token verification, A/B routing, geo based redirects, request transformation). For data heavy operations, a Node.js function colocated with your database is often faster end to end. The edge/Node distinction is about runtime environment and cold start, not about caching. Caching is separate (covered in L05).

Pitfall 5: Expecting vercel.json rewrites to change function vs. static classification.

What happens: You add a rewrite in vercel.json thinking it will make a function route "serve as a static file."

Why: Rewrites change how requests are routed, not what the build produced. A rewrite from to proxies the request to the dashboard function, it does not make the dashboard static.

Fix: Classification happens at build time and is determined entirely by what the framework writes into. If you want a path to be static, the framework must pre render its content to a file. Routing config can redirect, rewrite, and alias, but it cannot reclassify a function as a static file after the fact.

Terms Used.

Build Output API, Vercel's versioned file system specification (currently v3) that defines the contract between any framework's build process and the Vercel deployment platform. Located at. Frameworks write to this directory; Vercel reads it to provision the deployment., The directory where static assets land. Files here are uploaded to Vercel's global edge network and served without compute per request., The directory where Vercel Functions land. Each function is a subdirectory containing a and a bundled entrypoint., The per function configuration file that specifies runtime (Node.js version or Edge), memory, regions, and other function level settings., The top level deployment manifest: routing rules, image optimization config, framework metadata. Tells Vercel's proxy how to dispatch each incoming request.

Static Site Generation (SSG), A rendering strategy where pages are pre rendered to HTML during the build. The resulting HTML files land in. Zero compute per request.

Server Side Rendering (SSR), A rendering strategy where pages are rendered per request by a function. The page logic lands in. Compute runs on every uncached request.

API Route, A non page HTTP handler (e.g., ). Always becomes a Vercel Function regardless of rendering strategy.

Node.js Function, A Vercel Function that runs in a full Node.js environment. Supports the complete Node.js API. Has a higher cold start overhead than Edge Functions. Maximum uncompressed bundle size approximately 250 MB (check current docs).

Edge Function, A Vercel Function that runs in a V8 isolate, geographically distributed close to the user. Sub millisecond cold start. Restricted Web API surface (no fs, limited modules). Smaller bundle size limit than Node.js functions (check current docs)., The CLI command that runs your framework's build locally and produces the directory without deploying. The fastest way to inspect build classification., Deploys from an existing directory without re running the build. Useful for inspecting locally and then deploying the same artifact., A sentinel route in config.json that tells Vercel's proxy to try serving a static file from if no earlier routing rule matched.

Going Deeper.

This lesson gave you the vocabulary to read a build: static file or function, and why. The next three rungs build on this split directly.

Immediately useful: Study the Build Output API primitives docs to see prerender functions (the bridge between static and dynamic used by ISR) and how the routing system handles middleware. The spec is short and precise.

For Next.js users: Run and read the terminal output carefully. The build summary prints a route table annotated with (static), (function), and (ISR). Learning to read this table quickly is the single highest leverage debugging skill for production Next.js on Vercel.

Next rung, L04: Vercel Functions, Runtimes, and Fluid Compute, takes the function side of the split and explains exactly how a function executes: cold starts, the Fluid Compute concurrency model that replaced one request per instance serverless, and the runtime differences between Node.js and Edge in practical terms. You now know what becomes a function; L04 tells you how that function behaves once a request arrives.


Part 8. Functions Fluid Compute Runtimes.

Vercel Functions, Runtimes, and Fluid Compute.
Concurrent, not isolated: Fluid Compute lets one function instance handle many requests at once, and that changes everything about how you reason about performance and cost.

Tier: Novice Lesson handle: Deploy a function that does I/O (an external API call), confirm it runs under Fluid Compute, and explain why concurrent in instance execution makes I/O bound workloads cheaper than the old one instance per request model.

Intuition.

Picture a restaurant kitchen under the old serverless model. Every single diner who walks in triggers the hiring of a brand new cook, who then spends 90% of their shift standing at the stove waiting for water to boil. The moment the dish is served, that cook is let go, permanently. The next diner? Another fresh hire.

That is exactly how classic serverless functions worked. One request in, one instance spun up. Most of the wall clock time was spent waiting on I/O: a database query, a downstream API, an AI model generating tokens. But you were billed for the entire duration, even the idle stretches. And every incoming request that arrived while that instance was busy would trigger another cold start, another fresh cook.

Fluid Compute scraps this model. Instead of one cook per diner, you have a small team of experienced cooks who stay on shift. When a new order arrives while they're waiting for something to boil, one of them picks it up. No new hire. No onboarding lag. The kitchen scales out only when every cook is genuinely occupied, and even then, Vercel pre warms a spare cook in the background so the next burst arrives to a warm kitchen.

The key insight: I/O time is free time for the CPU. Under Fluid Compute, that free time can be used to serve another concurrent request on the same instance. This is the entire reason I/O heavy workloads, database queries, AI inference, third party API calls, see dramatic cost reductions (Vercel reports up to 85, 90% lower compute costs in high idle workloads). The CPU actually works less than you thought; you were just paying for its idle time before.

What's actually happening.

The function execution model, then and now.

Before Fluid Compute, Vercel's serverless functions operated on a strict one instance per in flight request rule. Each function invocation ran in full isolation: separate process, separate memory, separate lifecycle. Concurrency was achieved horizontally, by spinning up more instances, each fully independent.

Fluid Compute relaxes this. A single running function instance can now accept multiple concurrent requests. The Node.js runtime is naturally well suited to this: it has a non blocking event loop, so while one request's promise is awaiting a database response, the event loop is free to begin processing the next incoming request. Fluid Compute simply opens the door for Vercel's infrastructure to route additional requests to an already warm instance instead of always spawning a new one.

Runtimes available today.

Vercel Functions support three runtimes. Understanding which one to reach for, and which one to avoid, is a core skill.

Node.js (the default and recommended runtime)
Vercel currently supports Node.js 20.x, 22.x, and 24.x. As of early 2026, Node.js 24.x is the default for new projects. Vercel automatically applies minor and patch updates within a version (e.g., security patches). Node.js 18 was deprecated for builds and functions in September 2025; Node.js 16 in January 2025. Always check the supported versions page before locking a version.

Node.js is the runtime that gets all of Fluid Compute's features: concurrency, bytecode caching, warm reuse, waitUntil, and Active CPU pricing. It has access to the full Node.js standard library and native modules.

Edge Runtime (use sparingly, migrate to Node.js)
The Edge Runtime runs on V8 isolates, the same engine that powers Cloudflare Workers. It does not use containers or VMs. It boots in microseconds, runs globally close to the user, and has an extremely small API surface (no fs, no full Node.js stdlib, no native modules). It uses ES Modules.

Crucially: standalone Edge Functions are deprecated. Vercel now recommends migrating Edge Function logic to the Node.js runtime for improved performance and full API access. The Edge Runtime still exists but in a narrower role: it powers Vercel Routing Middleware (formerly Edge Middleware), which runs before the cache and is the right place for lightweight routing decisions, geolocation redirects, A/B assignment, auth token inspection. For any route that does real work, use Node.js.

Both runtimes now run on Fluid Compute with Active CPU pricing.

Python (Fluid Compute supported)
Python is available as an additional runtime for functions. It supports Fluid Compute and Active CPU pricing. This lesson focuses on Node.js since it is the default and most fully featured.

Fluid Compute: the three mechanisms.

There are three distinct mechanisms that make Fluid Compute meaningfully different from the old serverless model. Understanding each separately prevents confusion.

1. Optimized Concurrency (concurrent requests per instance)
When a request arrives and a warm instance already exists with idle CPU capacity, Vercel routes the new request to that instance rather than spawning a fresh one. Inside the Node.js runtime, the event loop handles both requests concurrently. This is the core of Fluid Compute's efficiency for I/O bound workloads. The instance is not running requests in parallel on multiple CPU cores (JavaScript is still single threaded); it is interleaving them during the I/O wait periods, which is exactly where the savings come from.

Two concurrent requests interleaved on one warm instance during I/O wait, not two separate instances.

2. Warm Reuse and Proactive Pre warming
When a request finishes, the instance is not immediately killed. Vercel keeps it alive ("warm") and eligible to accept the next request. Additionally, Fluid Compute proactively pre warms idle instances in the background so that the next invocation hits a warm path even after a quiet period. This is what Vercel calls "scale to one": the goal is to always have at least one pre warmed instance ready rather than scaling to zero and suffering a cold start.

3. Bytecode Caching (Node.js 20+)
On Node.js 20 and above, Vercel compiles your function's JavaScript to V8 bytecode on the first cold start and then caches that bytecode. Subsequent cold starts skip recompilation entirely. For functions with large dependency trees, anything pulling in an ORM, a validation library, or an AI SDK, this produces a measurable reduction in cold start latency, since JavaScript parsing and compilation is often a significant fraction of initialization time.

Active CPU pricing: you pay for work, not waiting.

The old serverless pricing model charged for the entire wall clock duration of a function invocation, including every millisecond spent waiting on a database. Fluid Compute introduces Active CPU pricing, which decouples billing into two dimensions:
Active CPU time: milliseconds during which your code is actually executing on the CPU (processing request, transforming data, building a response). Priced per vCPU hour.
Provisioned Memory: the memory footprint of your function while it is alive, even during I/O waits. Priced at a much lower rate per GB hour.

In practice: if your function takes 500ms wall clock time but 450ms of that is waiting on a database query, you are billed for 50ms of Active CPU plus 500ms of provisioned memory. On the old model you were billed for 500ms of compute. The savings compound dramatically for AI inference workloads where a single function invocation might spend 5, 10 seconds waiting for a model to generate tokens.

Check Vercel's current pricing page for exact figures; they update these numbers as the platform matures.

Regions and execution location.

Vercel Functions using the Node.js runtime default to Washington D.C., USA (iad1). This default exists because most external data sources (managed databases, third party APIs) tend to be hosted on AWS us east 1, which is geographically close. Co locating your function with your data reduces the latency of every database round trip inside your function.

You can override this:
In vercel.json via the regions field
In your project's dashboard under Settings becomes Functions
Per function via the functions configuration block

Pro plans allow up to three regions. Enterprise allows unlimited. Multi region functions run an independent instance per region, Fluid Compute's concurrency benefits apply within each region independently.

If you need low latency response to users globally (not data proximity), consider whether Routing Middleware handles your use case, since Middleware still runs at the edge closest to the user.

waitUntil and after response work.

Vercel Functions support a waitUntil API (imported from ) that lets you register a promise that should complete after the response has been sent to the client. The function instance stays alive until that promise resolves, but the user's browser already received the response.

Typical uses:
Sending analytics events to a third party service
Writing to a slow logging sink
Warming a cache entry for a related resource
Triggering a webhook without delaying the response

Important constraints: the promise passed to waitUntil shares the function's maximum duration limit. If your function's max duration is 30 seconds, the background work must complete within that wall clock window from when the function was invoked, not 30 seconds after the response was sent. If the function times out, background promises are cancelled.

If you are on Next.js 15.1 or above, use after from instead. It is the framework native equivalent.

The package.

The package is the runtime helper library for Vercel Functions. It provides, post response background tasks
Typed request/response helpers
IP geolocation utilities
Other runtime introspection utilities

Install it in any project that deploys Vercel Functions:

The workflow (copy this).

This is the sequence to go from zero to a deployed I/O bound function running on Fluid Compute.
Create the API route file. In a Next.js App Router project, create. In a plain Vercel project, create.
Write a function that does real I/O. Fetch from a public JSON API, this makes the I/O bound nature concrete and observable. See the artifact below.
Add to your project. Run. Import waitUntil in your handler.
Confirm Fluid Compute is active. In your Vercel project dashboard, navigate to Settings becomes Functions. Fluid Compute is enabled by default for all new projects. You will see "Fluid Compute" listed as the compute model. If you are on an older project, the toggle may need to be turned on.
Deploy. Push to your connected Git branch. Vercel builds and deploys.
Invoke the function and read the logs. In the Vercel dashboard, open the deployment becomes Functions tab becomes click your function becomes view real time logs. You should see your console.log entries and the duration of the invocation.
Invoke it concurrently. From your terminal, fire two requests at once:

Check the Function logs. Both requests may log from the same instance ID, that is Fluid Compute's concurrency in action.
Check the region. The response headers will include which encodes the region (e.g., prefix). Confirm it matches your configured region or the default iad1.

Produce the artifact.

Below is a complete, working Next.js App Router API route. Deploy this, invoke it, and you have proven the lesson.

vercel.json (optional, shows explicit region and max duration)

What to observe after deploying:
The response arrives quickly, the client is not waiting for the 200ms analytics write.
The Vercel function logs show the line appearing after the request completed from the client's perspective.
The ioMs field in the response tells you how long the external fetch took. Under Active CPU pricing, that wait time costs only the (much cheaper) provisioned memory rate, not active CPU.
If you send concurrent requests, check the response header on both, you may see the same region prefix, indicating reuse of a warm instance.

Pitfalls.

Pitfall 1: Assuming one request = one instance, always
Old mental model: "each request is isolated, so I can freely mutate module level variables." Under Fluid Compute, two concurrent requests on the same instance share module level state. If your function caches something in a module level let variable and modifies it per request, concurrent requests will race over it.

Fix: treat module level variables as shared, read only after initialization. Use them for things that are safe to share: database connection pools, initialized SDK clients, pre parsed config. Never store per request state at module scope.

Pitfall 2: Expecting waitUntil work to complete after the function's max duration
A common misconception: "I responded to the user, so now I have another 30 seconds for background work." Wrong. The max duration clock starts when the function is invoked, not when the response is sent. If your function's max duration is 30 seconds and the response goes out at second 25, background work has 5 seconds remaining.

Fix: keep background work fast and bounded. For genuinely long background jobs (minutes), use a queue or an external job runner, not waitUntil.

Pitfall 3: Using the Edge Runtime for logic that needs Node.js APIs
Edge Runtime does not have fs, crypto (full), net, or most native modules. Teams sometimes start with Edge for its "fast cold start" reputation and then hit a wall when they need a database driver or a cryptography library.

Fix: start with the Node.js runtime by default. Bytecode caching (Node.js 20+) closes most of the cold start gap. Only reach for Edge Runtime if you need the request inspection semantics of Routing Middleware.

Pitfall 4: Forgetting that Edge Functions (standalone) are deprecated
If you find tutorials or older Vercel docs describing standalone Edge Functions as the low latency choice, those docs are outdated. The current guidance is to use the Node.js runtime for functions and the Edge Runtime only inside Routing Middleware.

Fix: when you see on a route that isn't middleware, evaluate migrating it to the Node.js runtime. Remove the export entirely, Node.js is the default.

Pitfall 5: Pinning to a deprecated Node.js version
Node.js 16 was deprecated in January 2025 and Node.js 18 in September 2025. If your package.json or Vercel project settings pin to these versions, your builds will eventually break or lose support.

Fix: check your project's Node.js version in Vercel dashboard becomes Settings becomes General becomes Node.js Version. Pin to 20.x, 22.x, or 24.x. Run locally and keep it in sync.

Pitfall 6: Deploying a function to the wrong region relative to your database
A function in sfo1 (San Francisco) making queries to a Postgres database in (Virginia) adds 70ms of round trip latency to every single database call inside your function. If a single page request triggers 10 queries, that is 700ms added purely by geography.

Fix: co locate your function region with your database's region. The Vercel default of iad1 (Washington D.C.) is chosen precisely because it is close to AWS us east 1. Only change the region if you have a specific reason, and when you do, move your database too.

Pitfall 7: Expecting Fluid Compute to help CPU bound functions
Fluid Compute's concurrency wins come from I/O wait time. If your function is doing heavy CPU work, image processing, cryptographic computation, large data transformations, there is no wait time to fill with another request. CPU bound functions see little benefit from Fluid Compute's concurrency; they will still scale horizontally.

Fix: for genuinely CPU bound work, consider whether a different architecture is appropriate, offloading to a background job, using a specialized worker, or caching the result so the CPU work happens less often.

Terms used.

Vercel Function
The current unified name for server side compute on Vercel. Previously split into "Serverless Functions" and "Edge Functions." All Vercel Functions now run on Fluid Compute with Active CPU pricing.

Node.js Runtime
The default execution environment for Vercel Functions. Runs in a container/VM with full access to the Node.js standard library, native modules, and npm packages. Supports Fluid Compute in full.

Edge Runtime
A V8 isolate based execution environment with a minimal API surface (no full Node.js stdlib). Boots faster but has fewer capabilities. Standalone Edge Functions are deprecated; the Edge Runtime now lives primarily inside Routing Middleware.

Routing Middleware (formerly Edge Middleware)
A special function type that runs before the cache at the edge, close to the user. Used for routing decisions: redirects, rewrites, auth checks, geolocation. Distinct from regular Vercel Functions. Still uses the Edge Runtime by default.

Fluid Compute
Vercel's current compute model (generally available as of 2024, 2025, now the default). Allows a single function instance to handle multiple concurrent requests, reuse warm instances, and use bytecode caching. Replaces the strict one instance per request serverless model.

Optimized Concurrency
The specific Fluid Compute behavior where multiple in flight requests share a single warm function instance, interleaved during I/O wait periods by Node.js's event loop.

Cold Start
The latency incurred when a function request arrives and no warm instance exists. A new instance must be initialized: container boot, runtime startup, module evaluation, and bytecode compilation. Fluid Compute reduces cold starts through warm reuse and pre warming.

Warm Instance
A function instance that has already been initialized and is kept alive between requests. Subsequent requests to a warm instance skip initialization entirely.

Bytecode Caching
A Node.js 20+ optimization where Vercel compiles your function's JavaScript to V8 bytecode on the first cold start and caches it. Subsequent cold starts skip parsing and compilation.

Active CPU Pricing
Vercel's billing model for Fluid Compute functions. Charges separately for CPU active time (at a higher rate) and provisioned memory (at a lower rate), so I/O wait time is no longer billed at full compute rates.

Provisioned Memory
The memory allocated to keep a function instance alive. Billed at a much lower rate than Active CPU time. Incurred during both active execution and I/O wait.

An API from that registers a promise to run after the response has been sent. The function instance stays alive to complete the promise. Does not block the client. Shares the function's overall max duration.

after (Next.js 15.1+)
The Next.js native equivalent of waitUntil. Import from. Prefer this over waitUntil in Next.js 15.1+ projects.

Max Duration
A per function configuration setting (in seconds) that caps total function execution time. For Pro and Enterprise plans with Fluid Compute, this can be set up to 30 minutes. Free/Hobby plans have a lower limit, check current docs for exact figures.

header
A response header set by Vercel that encodes the deployment ID, region, and instance information. Useful for debugging: you can read the region prefix (e.g., ) and confirm which instance served the request.

iad1
Vercel's identifier for the Washington D.C., USA region. The default region for Node.js runtime functions, chosen for proximity to AWS us east 1 where most managed databases are hosted.

Going deeper.

With this lesson you can reason about how a function executes: which runtime, which region, whether it is warm, whether I/O is cheap under Active CPU pricing. The next layer is understanding what happens before the function runs, specifically, the CDN and caching model that sits in front of your functions and serves a large fraction of traffic without touching your function at all.

Next rung (L05): The CDN and Caching Model. You will learn to read cache headers as a diagnostic surface, understand the multi layer cache topology (CDN edge becomes regional becomes origin), and reason about when your function actually runs versus when a cached response is served. This is the bridge between "my function ran" and the ISR and streaming machinery built directly on top of it.

Before moving on, make sure you can answer these from memory:
Why does concurrent in instance execution save money specifically for I/O bound functions but not CPU bound ones?
What is the difference between Routing Middleware and a Vercel Function using the Edge Runtime?
Where does the waitUntil clock start, at function invocation or at response send?
Why does co locating your function region with your database matter more than co locating it with your users?


Part 9. Cdn Caching Headers.

The CDN and Caching Model.
Cache headers are a diagnostic surface, not a black box: learn to read them and you can predict, and control, exactly what Vercel serves from where.

Tier: Intermediate Lesson handle: Read the cache status response headers on your own routes, deliberately produce a HIT and a MISS, and explain in one paragraph what gets cached where and why a given route did or didn't cache.

Intuition.

Imagine a library system with thousands of branches worldwide. When you request a book, the branch nearest you checks its own shelf first. If the book is there (HIT), you get it in seconds. If not (MISS), the branch calls the central archive, gets a copy, keeps one for its shelf, and hands one to you. Next person who asks at that branch gets an instant answer. Rarley requested books eventually get pulled from branch shelves to free space, so the next person triggers a MISS again, but the central archive always has the master copy.

Vercel's CDN works precisely like this. The "branches" are Points of Presence (PoPs) and regional edges distributed across more than 100 locations worldwide. The "central archive" is the origin, either Vercel's durable storage (for static assets and ISR content) or your Function compute region. The "book catalog entry" is the (and its variants) header your response carries, which tells every layer in the chain how long to keep its copy and when to phone home.

The key insight: caching is a layered, header driven system. The headers your code emits are not suggestions; they are the contract that governs whether 1 person or 1,000,000 people hit your origin.

What's actually happening.

The request path.

Every inbound request to a Vercel deployment travels this path:

There are effectively two meaningful cache layers on Vercel's side:
Regional Edge Cache, a per region in memory/SSD store. Responses cached here are served with single digit millisecond latency to users in that region. This cache is volatile: low traffic assets can be evicted before they expire. It is populated on the first MISS from that region and reused for all subsequent requests in that region until eviction or expiry.
Durable Origin Storage, where static build output and ISR generated pages live. This is not "the CDN"; it's Vercel's own storage tier that sits behind the regional edge cache. A cache MISS at the regional layer routes to this tier (for static/ISR content) or to a running Function (for dynamic routes).

Static assets (anything emitted as a file during the build, JS bundles, images in, CSS) live permanently in durable storage. They are served from the regional edge cache after first access, and because they have content hash filenames (e.g., ), they can be cached essentially forever.

Function responses live nowhere by default. Every request triggers compute unless you explicitly tell the CDN to cache the response via a header. When a function sets appropriate headers, the response is stored in the regional edge cache for subsequent requests in the same region.

Cache Control and the three header system.

Vercel recognizes three response headers that control caching, each with a different scope:

Specificity wins. If is present, Vercel ignores and for its own caching decision. If is present but is not, Vercel uses. If neither is present, Vercel falls back to, specifically the directive (which targets shared/proxy caches rather than browsers).

This layering lets you write headers like:

Reading this: the browser is told not to cache at all (always revalidate), any intermediary CDN caches for 60 seconds, and Vercel specifically caches for an hour with a 24 hour stale while revalidate window. This pattern is extremely common for pages that change infrequently but must never serve stale content to individual users directly.

Important behavior: Vercel strips and from before forwarding the response to the browser. This is intentional, those directives are meant for shared caches, not browsers. If you rely solely on, browsers will receive a header without, which in practice means the browser treats the response as not cacheable by a shared cache. The Vercel CDN will still have cached it.

Key directives., Cache for N seconds. In, this targets the browser. In, it targets Vercel's CDN., Cache for N seconds in shared (proxy) caches. When used in plain, Vercel honors this for its CDN layer., Serve the stale cached response for up to N seconds while fetching a fresh copy from origin in the background. This is the foundation of ISR style behavior., If the origin returns an error, serve the stale cached response for up to N seconds instead of propagating the error. Vercel supports this directive., Do not cache anywhere. Not in the CDN, not in the browser., Always revalidate before serving (but can still store the response). Useful when freshness matters but bandwidth efficiency doesn't.
private, Do not cache in shared caches (including Vercel's CDN). Browser may cache.

Caching criteria.

For a response to be cached by Vercel's CDN at all, it must meet all of these conditions (verify current list in Vercel docs, as this evolves):
Request method is GET or HEAD
Request does not include an Authorization header
Request does not include a Range header
Response status is one of,
Response body is not larger than 10 MB
Response headers include a positive cache duration directive

If any condition fails, the response goes uncached regardless of headers. This is why authenticated API routes are never cached: the Authorization header in the request disqualifies them.

The response header.

Every response from Vercel's CDN carries an header. This is your primary diagnostic tool. Its possible values:

You will see MISS on the first request to any region. Subsequent requests from the same region will show HIT if the response was cached and hasn't expired. Move to a different region (use a VPN or ask a colleague in another country to request the same URL) and you'll see a fresh MISS, each region maintains its own cache independently.

Static assets vs. functions: the default difference.

Static assets are automatically cached after first access. Vercel sets a default on most static output. This looks like "don't cache" but is actually a CDN cache forever pattern: prevents browser caching (so users always get fresh content), while Vercel's CDN caches aggressively because the file content is immutable (content hashed filenames). The CDN knows it can serve the same file forever because the filename itself changes when the content changes.

Functions are not cached by default. A function response with no cache headers will always show MISS and always invoke compute. To cache a function response:

This caches the response in Vercel's CDN for 60 seconds, then serves stale for up to 5 more minutes while revalidating in the background.

Fast Origin Transfer.

When a MISS occurs and the CDN must contact origin, the data travels over Vercel's internal backbone network rather than the public internet. Vercel calls this Fast Origin Transfer. It's faster and more reliable than a cold public internet hop, and it appears as a separate line item in CDN pricing. The implication: a cache MISS is more expensive than a HIT not just in latency but in cost. Maximizing HIT rates is both a performance and an economic concern, covered in depth in L10.

The workflow (copy this).

Goal: Produce a deliberate HIT and a deliberate MISS, read the headers, and understand why each happened.
Deploy a project with at least one API route. If you don't have one, add a simple route that returns JSON and sets a cache header:
Make the first request and capture headers. Use curl with (headers only) or (verbose):

Look for in the output. Also note the header that comes back, remember Vercel strips before forwarding, so the browser facing header will differ from what you set.
Make a second request immediately:

You should now see. The ts value in the body will be the same as the first request, proof that origin was not re invoked.
Inspect a static asset. Find a hashed JS or CSS file in your deployment (look at the HTML source for a path like ):

Note (after first access) and the value, likely for hashed static assets in Next.js builds.
Produce a BYPASS. Make a request with an Authorization header:

You should see, the presence of the Authorization header disqualifies the request from caching entirely, regardless of what Cache Control says.
Wait for expiry and observe STALE. If you set with, wait 31+ seconds after your HIT, then make another request. You may catch, the CDN served your expired cached response while simultaneously fetching a fresh one from origin in the background.
Check a different CDN region. Use a VPN to a different country, or use a tool like curl via a remote server in another region. Your first request will show MISS, each regional cache is independent.

Produce the artifact.

Write a one paragraph cache diagnosis for one of your routes. The paragraph should answer:
What is the route? (path and type, static asset, SSR function, API route)
What value did you observe on first request? On second?
What header (or variant) governs caching for this route, and who set it (you explicitly, or Vercel automatically)?
At which layer is the response cached? (regional edge cache, durable storage, or neither)
Why does this route cache (or not cache)? Name the specific header directive or missing condition that explains the behavior.

Example paragraph (fill in with your actual data):
My route returns JSON from a third party API. On first request I saw, the function ran and Vercel fetched a fresh response. I set in my handler, so on second request I saw with the same body, the regional edge cache stored the response for 5 minutes. The response is cached in the regional edge cache only (not durable storage, which is for ISR/prerender content). It cached because: the request was a GET with no Authorization header, the status was 200, and the directive gave the CDN a positive TTL to store against.

Pitfalls.

Pitfall 1: Setting without understanding who reads what directive.

on a function response tells the browser to cache for an hour, but does nothing to Vercel's CDN, which looks for (for shared caches) in plain. Your CDN will show perpetual MISSes while browsers cache aggressively.

Fix: Use when you want CDN caching, or use to address Vercel specifically.

Pitfall 2: Expecting the same cache behavior in all regions simultaneously.

A colleague in Tokyo sees a MISS while you in London see a HIT. This is expected, regional caches are independent. Do not assume a HIT anywhere means everyone gets a HIT.

Fix: Understand that the first request per region always MISSes. For truly global cache warming, some teams use synthetic monitoring that pings every major region after a deploy.

Pitfall 3: Caching responses that contain user specific data.

If a function returns personalized content and you add, Vercel will cache the first user's response and serve it to every subsequent user for 60 seconds. This is a data leak.

Fix: Use for any response containing user specific data. Or use Vary headers carefully (e.g., ), though Vercel's behavior with Vary can be nuanced; prefer private for simplicity.

Pitfall 4: Confusing with.

means "you may store this but always revalidate before serving it." means "don't store it at all." A common mistake is using intending to prevent all caching, it doesn't. The CDN stores the response and makes a conditional request (with or ) on every subsequent access. This still hits origin every time but uses a 304 fast path.

Fix: If you genuinely want no caching anywhere, use. If you want storage but freshness guaranteed, use.

Pitfall 5: Forgetting that the Authorization header always causes BYPASS.

A common pattern: add an API key header to a request expecting it to still be cached. The presence of Authorization in the request unconditionally bypasses the cache.

Fix: For semi public endpoints that need lightweight auth, consider moving credentials to query parameters or a custom header (not Authorization) that your function validates manually, this allows caching while still providing access control. Evaluate the security tradeoff carefully.

Pitfall 6: Assuming means caching is broken.

A MISS is the correct and expected response on first request to a region. It only indicates a problem if you see MISS on every request even after the first, which would mean your response isn't meeting the caching criteria.

Fix: Check all caching criteria, method, status code, body size, Authorization header, and a positive TTL directive. Use to inspect exact response headers and identify the missing condition.

Pitfall 7: Cache poisoning via unkeyed inputs.

If your function returns different content based on a query parameter, cookie, or header, but you cache the response publicly, the first variant gets cached and served to everyone. Example: a route that reads and returns localized content, if the CDN caches the first response, all subsequent users get English regardless of their parameter.

Fix: Either make the response identical regardless of variant (move personalization to the client), or add appropriate Vary headers, or use separate routes per variant, or don't cache the response at all. Vercel recommends understanding the request key, what inputs affect the response, and ensuring all of them are reflected in the cache key.

Terms used.

PoP (Point of Presence), A physical network location where Vercel terminates TLS and performs initial request routing. There are 100+ PoPs globally.

Regional Edge Cache, Vercel's per region cache store that holds responses eligible for caching. Independent per region; a HIT in one region tells you nothing about cache state in another.

Durable Origin Storage, Vercel's persistent storage tier where static build output and ISR generated pages are stored. Distinct from the edge cache; survives cache eviction.

Fast Origin Transfer, Vercel's internal network path used when the CDN contacts origin (durable storage or a Function compute region) on a cache MISS. Faster and more reliable than a public internet hop; a separate cost line item., Standard HTTP response header controlling caching behavior for both browsers and shared caches (CDNs). Vercel reads from this header for its CDN layer., A targeted cache control header (RFC 9213) that proxies and CDNs obey, but browsers ignore. Vercel uses this when present, superseding from plain., Vercel specific header that controls only Vercel's CDN. Takes highest precedence; ignored by all other systems., Cache Control directive targeting shared/proxy caches (not browsers). The primary directive Vercel looks for in plain to decide whether to cache a function response., Directive permitting the CDN to serve an expired cached response while simultaneously refreshing from origin in the background. Allows freshness without latency penalty., Directive permitting the CDN to serve a stale cached response when origin returns an error, up to a specified number of seconds., Response header Vercel adds to every CDN response indicating the cache outcome: HIT, MISS, STALE, BYPASS, PRERENDER, or REVALIDATED.

HIT, The response was served from the regional edge cache; origin was not contacted.

MISS, The response was not in the regional edge cache; origin was contacted. The response is now cached (if eligible).

STALE, The cached response had expired but was served immediately while a background revalidation ran. Produced by.

BYPASS, Caching was skipped. Common causes: Authorization header in request, Range header, or a / directive.

PRERENDER, The response came from Vercel's durable prerender/ISR storage rather than the in flight regional edge cache.

Cache TTL (Time To Live), How long a cached response is considered fresh before expiry or revalidation is triggered.

Cache Key, The set of inputs that identify a unique cached entry. By default: method + URL. Adding Vary headers expands the key to include request headers.

Going deeper.

This lesson gave you the vocabulary and the diagnostic tool  for understanding Vercel's caching system in isolation. The natural next step is to see caching compose with rendering strategy, specifically Incremental Static Regeneration (ISR) and streaming, which are both built directly on top of the model you just learned.

L06, ISR, Revalidation, and Streaming picks up exactly here: ISR is applied to page level rendering, and streaming is a mechanism for decoupling time to first byte from total render time when a cached response cannot fully satisfy a request. Everything in L06 will make more sense now that you can read the headers and predict which cache layer a given response hits.

Before moving on, confirm you can do the following without looking up: given a function response with, describe what value you'd expect on the 1st, 2nd, and 61st request to that route from the same region, and explain what happens at the origin for each.


Part 10. Isr Streaming Revalidation.

ISR, Revalidation, and Streaming.
Dynamic content at cached speeds: serve a cached page instantly, regenerate it in the background, invalidate it surgically by tag, and stream the expensive parts so the browser never stares at a blank screen.

Tier: Intermediate Lesson handle: Ship a page using ISR with both a revalidation interval and on demand tag based invalidation, demonstrate stale while revalidate behavior, and stream a partial response, explaining how each mechanism interacts with the CDN cache layers from rung 5.

Intuition.

Picture a busy bakery with a display case.

Every morning the baker fills the case with fresh loaves. A customer walks in at 9:05 AM, grabs a loaf immediately, no waiting. At 10 AM the timer on the case expires. The next customer who walks in still gets a loaf from the case (it is not empty; that would be cruel), but while they are paying, the baker is already pulling a fresh batch from the oven. By the time the fourth customer arrives, the fresh batch is in the case. No customer ever waited for bread to bake.

That is Incremental Static Regeneration. The display case is the CDN cache. The loaf is a rendered HTML response. The timer is your revalidate interval. The baker in the background is a single serverless function invocation regenerating the page.

Now add one more feature: a QR code on each loaf that links to its supplier. When the supplier recalls a batch, a product is discontinued, the bakery can pull every loaf carrying that supplier's QR code from the case immediately, regardless of when the timer was set to expire. That is on demand tag based invalidation.

Streaming is a third, orthogonal idea. Imagine the bakery also sells made to order sandwiches. The bread is ready immediately from the case, so the counterperson hands it across right away. The avocado is still being sliced. You receive your sandwich plate in two stages: bread first, toppings a few seconds later. You are eating sooner than if you had waited for everything to be assembled. The plate arrival time (time to first byte) is decoupled from assembly completion time (time to full render). Nothing about the avocado changed, it still takes the same time to slice, but your perceived wait is shorter.

These three ideas compose: a page can be ISR cached, stream its shell immediately, and be invalidated on demand when data changes.

What's Actually Happening.

The two layer ISR cache.

When Vercel serves an ISR response it uses two distinct storage layers, and understanding the distinction is essential for reasoning about freshness and cost.

Ephemeral CDN cache (edge). This is the Vercel CDN described in rung 5. It is distributed across dozens of global Points of Presence (PoPs). When a cached ISR response exists at the PoP closest to the user, it is served directly from there with sub millisecond overhead. This cache is ephemeral: Vercel makes no durability guarantee. A PoP can evict an entry at any time due to capacity pressure. If a PoP misses, it does not immediately invoke your function, it first consults durable storage.

Durable ISR storage (single region). This is a persistent object store that lives in the same region as your configured serverless function. Its retention window is generous, check current Vercel docs for the exact figure, but at the time of writing it is 31 days or until revalidation occurs, whichever comes first. This store is the source of truth for the ISR cache. When a CDN edge PoP misses, Vercel reads from the durable store and repopulates the edge cache. This is called cache shielding: your origin function is only invoked if the page is genuinely absent from both layers (first ever render, revalidation triggered, or entry expired from durable storage).

Per deployment scoping. The ISR cache is scoped to the deployment that generated it. A new deploy does not inherit ISR cache entries from the previous deploy. This is a direct consequence of the immutability model from rung 2: each deployment is a self contained artifact. When you promote a new deployment to production, ISR pages are cold in cache and will warm lazily on first request. Existing visitors pinned to the previous deployment (via Skew Protection) continue to see that deployment's cache.

Region alignment. The durable store's region is pinned at build time based on your project's default function region. If you configure multiple regions, Vercel selects one durable store location for cost optimization. Every edge PoP in every region reads from this single durable store on a miss, then caches the result locally. This means a cache miss in Tokyo may briefly incur latency from a cross region durable store read before the Tokyo edge entry is populated. For most traffic shapes this matters only on the first request to a cold path; subsequent requests within the edge TTL are served locally.

Time based revalidation: stale while revalidate.

When you declare a revalidation interval on a route, say 60 seconds, Next.js emits headers that encode the stale while revalidate contract:

Where expire defaults to a very large number (effectively one year) unless you override it. This tells caches:
Treat the response as fresh for 60 seconds. Serve it without asking anyone.
After 60 seconds, the response is stale. But do not block the next request. Serve the stale response immediately, and in the background regenerate.
After expire, the response is too old to serve stale. Force a synchronous regeneration.

The background regeneration is a single invocation of your server function. Vercel implements request collapsing: if 500 users hit a stale path simultaneously, only one regeneration function runs. The other 499 receive the stale cached response while that one function completes. When it finishes, the new response is written to durable storage, the edge PoP cache is updated, and all subsequent requests see the fresh version.

Request collapsing: many concurrent stale hits, one regeneration, everyone else served the stale copy.

Important nuance for Vercel specifically: stale while revalidate at the pure CDN level is not what drives ISR regeneration on Vercel. The platform intercepts ISR logic at the edge routing layer, reads the cache entry's age and revalidation timestamp, and triggers background regeneration through its own mechanism. The and headers are what Vercel propagates to other intermediaries (browsers, upstream proxies), but Vercel's own edge logic handles the regeneration orchestration internally.

On demand revalidation: revalidateTag and revalidatePath.

Time based revalidation is appropriate when "eventually consistent within N seconds" is acceptable. But many scenarios demand immediate invalidation: a CMS editor publishes a new article, a price changes in a product database, a moderation team removes a comment. For these cases you need on demand revalidation.

marks a specific URL path as invalid. The next request to that path triggers synchronous or background regeneration depending on your setup.

marks every cache entry that carries a given tag as invalid. This is the more powerful primitive because a single tag can span many pages. If you tag every fetch that reads from products, calling invalidates every page that rendered with product data, regardless of how many URLs that is.

Tags are attached at the data fetching level:

In Next.js 15+ you can also attach tags using the newer cacheTag function inside scopes (see the newer APIs section below). The invalidation call then lives in a Route Handler or Server Action:

Your CMS webhook calls this endpoint with the tag name when content changes. The invalidation takes effect on the next request to any path that used that tag.

What revalidateTag actually does at the storage level. It writes an invalidation record to the durable ISR store. When the edge receives the next request for a path affected by that tag, it checks the invalidation log, sees the entry is stale, and triggers regeneration. The edge CDN cache entry is also purged. This is why on demand revalidation works even before the window expires: the invalidation happens at Vercel's own layer, not at the HTTP cache header level.

The newer Next.js caching API, cacheTag, cacheLife.

Next.js 15 introduced and Next.js 16 stabilized a revised caching API that replaces the older route segment config and unstable cache. The key primitives:

directive. Applied to an async function or component, it opts that function's return value into the cache. Functions marked behave like memoized server operations: the same inputs produce the same cached output until invalidated.

attaches tags to the current cache entry from within a scope. These tags are then targetable by revalidateTag.

sets the cache lifetime profile. Built in profiles include. You can also pass a custom object with stale, revalidate, and expire fields for precise control:

updateTag vs revalidateTag. A newer updateTag function appeared in recent Next.js versions. The distinction: revalidateTag uses stale while revalidate semantics, the current visitor still gets the stale response, and the next render happens in the background. updateTag uses read your writes semantics, it expires the entry immediately and the next request will synchronously wait for a fresh render. Use revalidateTag when you want minimal latency impact on current visitors; use updateTag when you need the very next request to be guaranteed fresh (at the cost of that request's latency).

In Next.js 16 with Cache Components / PPR stable, is the idiomatic path. The older pattern continues to work but is legacy. Verify the current state of these APIs in the Next.js docs before reaching for unstable cache, which is being retired.

Streaming: decoupling TTFB from total render time.

Streaming is a separate dimension from caching, but it interacts importantly with ISR.

Without streaming, a server rendered page is a waterfall: fetch all data, render everything, send the complete HTML. The browser receives nothing until the last data fetch resolves. If you have three independent data sources and the slowest takes 800ms, your TTFB is 800ms regardless of how fast the others were.

With streaming (React Suspense + RSC streaming in Next.js), the server sends HTML in chunks:
The static shell, layout, navigation, above the fold structure, is sent immediately. The browser can parse and paint it. TTFB reflects this first chunk, not the slowest data source.
Each boundary wraps a slow component. As each component's data resolves on the server, its rendered HTML is flushed into the stream and the browser swaps the fallback for the real content.

The total render time is the same (or slightly better due to parallelism), but the perceived latency, the time until the user sees something meaningful, is dramatically reduced. Vercel cites figures like TTFB improving from 350 550ms to 40 90ms with a properly structured PPR page, because the static shell is served from the edge cache instantly while dynamic holes stream in.

How streaming interacts with caching. A fully static page can be cached at the CDN as a complete response. A streaming page is more nuanced:
The static shell (synchronous parts of the page) can be cached. In Partial Prerendering (PPR), the static shell is literally pre rendered at build time and served from the CDN edge cache.
Suspense boundaries that contain dynamic data are NOT cached at the CDN level, they are live compute executed on each request. The stream delivers the cached shell first, then hydrates the dynamic holes via server rendered HTML chunks.
inside a Suspense boundary caches that boundary's rendered output in the ISR data cache, so repeated requests can serve the boundary's content from cache rather than re executing the data fetch.

This is why PPR and compose powerfully: the CDN handles the shell, and the ISR data cache handles the Suspense boundaries, with regeneration happening in the background per tag or per interval.

RSC payload vs. HTML streaming. When Next.js renders RSC (React Server Components), it produces two things in parallel: an HTML stream (for initial paint and SEO) and an RSC payload (a compact JSON like format the React runtime uses to hydrate the client). Both are streamed. CDN level caching of RSC payloads is possible but tricky because they contain component level data. In practice, the CDN caches at the HTTP response level; internal RSC format details are opaque to the cache layer.

The Workflow (Copy This).

This is the procedure to ship a page with all three capabilities: time based ISR, on demand tag invalidation, and streaming.

Prerequisites: Next.js 15+ (App Router), Vercel project with a deployment. Use + cacheTag / cacheLife if on Next.js 16; use fetch with if on Next.js 15 for compatibility.
Identify the freshness requirement.

Before writing code, answer two questions:
How stale is tolerable in the normal case? (Time based revalidation interval)
What events require immediate invalidation? (On demand tags)

Example: a news article page. Normal: acceptable to be 5 minutes stale (moderate traffic). Events: editorial publish/update action triggers immediate invalidation via.
Identify streaming boundaries.

Look at the page and split components into two groups:
Static / cacheable shell: layout, navigation, hero image, article body (once fetched). These should be in the synchronous render path or wrapped in a function.
Dynamic / per user content: comment counts, user specific recommendations, live view counters. These go inside with a fallback. They will stream in after the shell.
Build the data layer.
Build the page.
Build the revalidation endpoint.

Set REVALIDATION SECRET in your Vercel environment variables (Settings becomes Environment Variables). Configure your CMS webhook to POST to with the header and body on publish.
Add generateStaticParams for known paths.

For a content site, pre render your most important paths at build time so the cache is warm from the first visitor:

Paths not in this list will still work, they are rendered on first request and then cached. The static params list just ensures the CDN is warm immediately after deploy.
Verify the behavior in the Vercel dashboard.

After deploying:
Navigate to the article page. Note the response time (cold ISR read from durable store, may be 200 400ms or more on first hit).
Reload immediately. Note the response time (should be dramatically faster, served from edge cache).
Wait for your revalidation interval to elapse. Reload. You should receive the cached stale page immediately; the background regeneration fires asynchronously. A subsequent reload shows the fresh content.
POST to your revalidation endpoint with a tag. Reload the article page immediately, it should trigger synchronous or background regeneration (depending on your setup) and serve fresh content on the next request.
Open Vercel dashboard becomes Functions to see the ISR regeneration invocations. Each background revalidation appears as a function invocation.

Produce the Artifact.

Assemble this skeleton into a working page. Fill every before deploying.

Skeleton checklist:
getArticle uses with cacheTag and cacheLife
CommentsSection fetches with or equivalent
ArticlePage renders article synchronously, wraps CommentsSection in
Route handler validates secret before calling revalidateTag
REVALIDATION SECRET set in Vercel environment variables
generateStaticParams pre renders the top N articles at build time
CMS webhook configured to POST tag on publish

Manual verification script (run from your terminal after deploying):

Pitfalls.
Thinking revalidation is instantaneous everywhere.

Mistake: calling revalidateTag and expecting the next request 10ms later to be fresh everywhere.

Reality: revalidateTag invalidates the Vercel ISR durable store immediately. The edge CDN cache entry for each PoP must be flushed too, Vercel handles this, but propagation to every PoP is not instantaneous. In practice, the first request to a given PoP after revalidation may serve a slightly stale version while that PoP's cache is purged. For most applications this is acceptable. If you need read your writes semantics (guaranteed fresh on the next request), use updateTag instead of revalidateTag.
Expecting revalidateTag to work on a third party CDN in front of Vercel.

Mistake: putting Cloudflare or another CDN in front of your Vercel deployment, then wondering why on demand revalidation does not clear the cache.

Reality: revalidateTag invalidates Vercel's internal ISR cache. If a third party CDN is caching the same URLs, it knows nothing about Vercel's invalidation. You must also purge that CDN's cache via its own API. This is a common source of "I invalidated but still see stale content" incidents. Either use Vercel's CDN only, or build a dual invalidation mechanism.
Stale ISR cache surviving a deploy.

Mistake: deploying a breaking change and expecting all pages to immediately show the new version.

Reality: each deployment has its own ISR cache, so newly generated pages under the new deployment will be correct. But if you rely on the new deploy to "fix" ISR cache entries from the previous deployment that existing users are being served (e.g., via Skew Protection or a slow CDN flush), those entries are scoped to the previous deployment. The fix: if you need a clean slate, trigger a revalidation sweep after deploy, or set a short revalidation interval so staleness is bounded.
Caching things that should not be cached.

Mistake: marking a function that reads from a user session, request header, or other per request context.

Reality: serializes the inputs as the cache key and serves the same output to all callers with matching inputs. If the function reads headers, cookies, or any per request context without threading it through the function arguments, you will either see errors (Next.js detects dynamic reads inside cache functions and throws) or, worse, serve one user's data to another. Dynamic reads must live outside the boundary, in the uncached caller.
Suspense boundaries in the wrong place.

Mistake: wrapping the entire page in a single with the slowest component inside.

Reality: a single top level Suspense means the user sees the fallback until everything resolves. You lose the streaming benefit. The right pattern is granular boundaries: each independently slow component gets its own. The rest of the page renders and streams immediately, and each slow section resolves and streams in independently.
Over granular cache tags leading to invalidation amnesia.

Mistake: using very specific tags like because "more specific is better."

Reality: if you ever update the data model or add a new page that depends on article 123, you must remember to invalidate every tag that page uses. Too many tags means too much coordination. The recommended pattern is hierarchical: tag by resource type (articles) and by specific entity. Invalidate the specific tag when one article changes; invalidate the type tag (sparingly) when schema level changes happen.
Not accounting for cold ISR on new deploys.

Mistake: deploying and then load testing immediately, seeing high latency, concluding ISR is slow.

Reality: after a new deploy, the ISR cache for the new deployment is empty. Every first request to every path hits the durable store (if it has a previous entry) or invokes your function cold. Performance normalizes as the edge cache warms. Account for a warm up period in your deployment runbook. For critical pages, use generateStaticParams to pre render them at build time so the cache is warm from minute zero.
Forgetting that streaming requires no header.

Mistake: adding middleware or a proxy that buffers the full response before forwarding (to calculate ), eliminating the streaming benefit.

Reality: streaming depends on chunked transfer encoding, which is incompatible with a pre computed. Any layer in the network path that buffers the full response before forwarding it effectively disables streaming for the user, even if Next.js streamed correctly. This is a common problem with reverse proxies and some WAF configurations.

Terms Used.

ISR (Incremental Static Regeneration). A rendering strategy that pre generates static HTML for a route and serves it from cache, while regenerating updated HTML in the background after a configurable revalidation interval.

stale while revalidate. An HTTP caching directive (and a broader pattern) where a cache serves a stale response immediately to the current request while asynchronously fetching a fresh copy for subsequent requests.

revalidation interval. The age at which a cached ISR entry is considered stale enough to trigger background regeneration. Configured via cacheLife, the revalidate property on a fetch call, or the route segment config (legacy).

Time based revalidation. Triggering ISR regeneration automatically after a fixed time interval. Every path with a matching revalidation interval will regenerate on its next request after the interval elapses.

On demand revalidation. Triggering ISR regeneration explicitly by calling revalidateTag or revalidatePath, typically from a webhook handler or Server Action. Regeneration occurs on the next request after the invalidation call. A Next.js function that marks all cached entries tagged with the given string as stale. The stale entries are served to the current in flight requests; fresh entries are generated in the background (stale while revalidate semantics). A Next.js function similar to revalidateTag but with read your writes semantics: the tagged entries are expired synchronously, so the next request will wait for a fresh render rather than receiving the stale copy. A Next.js function that marks a specific URL path's cache entries as stale, triggering regeneration on the next request.

directive. A Next.js 15/16 function level directive that opts an async function or component's return value into the cache layer. Replaces unstable cache and the legacy route segment config. A Next.js function used inside a scope to attach string tags to the current cache entry for later invalidation. A Next.js function used inside a scope to set the cache lifetime profile (stale, revalidate, expire).

Durable ISR storage. A persistent, single region object store maintained by Vercel that holds ISR cache entries for a configured retention period. The authoritative source when the edge CDN cache misses.

Ephemeral CDN cache. The per PoP edge cache on Vercel's CDN. Fast, globally distributed, but with no durability guarantee. On a miss, falls back to durable storage before invoking the origin function.

Per deployment cache scoping. The property that each Vercel deployment has its own ISR cache namespace. A new deploy starts with an empty cache; entries do not migrate from the previous deployment.

Cache shielding. Vercel's behavior of consulting the durable ISR store on a CDN miss before invoking the origin function. Protects the origin from thundering herd traffic on cache miss.

Request collapsing. Vercel's behavior of consolidating multiple simultaneous requests to a stale or uncached path into a single origin function invocation, serving the stale or loading response to all concurrent requestors while the single invocation completes.

Streaming (chunked SSR / RSC streaming). A rendering mode where the server sends HTML (and RSC payload) in chunks as it becomes available, rather than waiting for all data to resolve before sending anything. Implemented via React Suspense and HTTP chunked transfer encoding.

Suspense boundary. A React component  that declares a point where rendering can be deferred. The fallback is shown while the boundary's content loads; when resolved, the content streams in.

Partial Prerendering (PPR). A Next.js 16 (stable) rendering strategy that pre renders a page's static shell at build time and serves it from the CDN edge, while dynamic boundaries stream in live content after the shell arrives.

TTFB (Time to First Byte). The time from the browser sending a request to receiving the first byte of the response. Streaming reduces TTFB by sending the shell before all data is ready; ISR reduces TTFB by serving cached pages.

RSC payload. The React Server Components wire format, a compact JSON like representation of the component tree that the React client runtime uses to hydrate the page without re fetching data.

generateStaticParams. A Next.js App Router export that returns a list of parameter combinations to pre render at build time, warming the ISR cache before the first user request.

Going Deeper.

Study the CDN headers directly. After deploying, run and read the, and age headers in the response. means the edge PoP served the cached copy. means you received stale content while a background revalidation was triggered. means neither edge nor durable store had it, your function ran synchronously. This is the fastest diagnostic loop for ISR behavior.

Read the Vercel ISR docs on limits and pricing. The ISR Limits and Pricing page documents how ISR reads, writes, and revalidations are counted and billed. The interaction between ISR storage cost and the number of unique paths you cache is the dominant cost driver on high path count content sites, which sets up the cost model discussion in rung 10.

Study Partial Prerendering in depth. PPR is the synthesis of everything in this rung: a static shell served from the CDN edge at zero compute cost, combined with streaming dynamic content and fine grained ISR data caches. The Next.js PPR docs explain the cacheComponents config (Next.js 16 stable) and how to migrate from experimental.ppr.

Bridge to rung 7, Environments, Configuration, and Secrets. Everything you configured in this lesson, REVALIDATION SECRET, the cacheLife profile, the function region, is per environment configuration. The next rung examines the Vercel configuration model precisely: which values are frozen at build time (and thus baked into the ISR cache artifact), which are read at runtime, and how that distinction interacts with the immutability model. If you call process.env.CMS API URL inside a function, the value used in the cached entry may be the one from the build environment, not the one you set later in the Vercel dashboard. That is the class of incident rung 7 is designed to prevent.


Part 11. Environments Config Secrets.

Environments, Configuration, and Secrets.
Config is part of the artifact: understand which values are frozen at build time, which are read at runtime, and why that distinction is the source of most production config incidents.

Tier: Advanced Lesson handle: Configure variables that differ across production and preview, prove a build time value is baked into the artifact while a runtime value is read live, and explain why a rollback restores old code but not necessarily old env vars.

Intuition.

Imagine you're printing a book. Before the press runs, the typesetter locks in every word on every page. Once it's printed, the text is frozen, you can't sneak in a correction after the fact without reprinting. That's what happens to your NEXT PUBLIC API URL when Vercel builds your Next.js app: the build process reads the value, substitutes it directly into the JavaScript bundle, and the resulting artifact carries a hard coded string. Changing the variable in the Vercel dashboard afterwards does nothing to that book. It's already been printed.

Now imagine the book has a companion website that the reader visits to get live pricing. The website looks up the current price from a database every time someone requests the page. Nobody printed the price into the book, the book just has an address. The price is always fresh because it's always fetched at the moment of the request. That's how server side environment variables work: your function reads process.env.DATABASE URL when it actually executes, so the value is whatever Vercel has stored right now, not whatever it had when you deployed.

The key insight: Vercel's deployment model is immutable, but "immutable" applies to the code artifact, not to runtime configuration. This asymmetry is the source of most config related incidents teams hit in production. The goal of this lesson is to make that asymmetry legible so you can architect around it deliberately.

What's actually happening.

The environment topology.

Vercel organizes deployments into environments. Every project gets three by default:

Production is the environment that serves your live domain (e.g., yourdomain.com). Deployments are triggered by pushes to your production branch (typically main or master). There is exactly one active production deployment at any time, the one your domain points at.

Preview catches every other push and every pull request. Each preview deployment gets a unique generated URL (e.g., ). Preview environments exist to let you test and share a branch before it lands in production without any risk to live traffic.

Development is not a deployed environment at all, it's the configuration scope that and pull from. It represents the variables you want available when running locally.

Custom Environments (Pro plan: one; Enterprise: up to twelve) let you define named environments beyond this trinity. The canonical use case is a staging environment that tracks a staging branch, has its own domain, and carries its own set of variables distinct from both preview and production. Custom environments can be bound to branch rules that automatically assign any matching branch to that environment.

How variables are scoped.

When you create an environment variable in the Vercel dashboard, you choose which environments it applies to. You can check all three, or just one. This scoping is how you give production a real database URL while giving preview deployments a test database URL, same key name, different values, different scope.

When a build runs, Vercel injects the variables scoped to the triggering environment. A push to main gets production variables. A pull request gets preview variables. gets development variables.

The build time / runtime split.

This is the load bearing distinction of the entire lesson.

Build time values are consumed by the build process itself. The canonical example is Next.js's prefix convention. When the Next.js compiler encounters process.env.NEXT PUBLIC STRIPE KEY in your code, it performs a text substitution: the actual value of the variable is written directly into the compiled JavaScript bundle as a string literal. After the build, the variable name is gone, only its value remains, frozen in the artifact. This is what makes public client side values possible: the browser has no way to read server side environment variables, so they must be baked in before the code reaches the browser.

The consequences follow directly from this mechanism:
Changing a build time variable after a deploy has zero effect on that deployment.
Two builds with different values of NEXT PUBLIC API URL produce two different artifacts, even if every line of source code is identical.
Build time values are inherently part of the immutable artifact, they are as frozen as the JavaScript itself.

Runtime values are read when your function executes. A Vercel Function, whether Node.js, Python, Go, or any other supported runtime, can read process.env.DATABASE URL inside its handler body. That call happens at request time, against the current state of Vercel's environment variable store. This means:
You can update a runtime variable and the very next request to your function will see the new value, without a redeploy.
The variable is never shipped to the browser or baked into any bundle.
Server side secrets belong here.

The 64 KB ceiling: The total size of all environment variable names and values combined is capped at 64 KB per deployment for standard runtimes (Node.js, Python, Go, Ruby, etc.). Edge Functions share this expanded limit as well. If you are embedding large blobs (like full PEM certificates or serialized configuration objects) into environment variables, watch this limit, check the current Vercel docs for exact figures as they have been updated before.

System / automatic environment variables.

Vercel injects a set of variables into every deployment automatically, without you doing anything. The most useful ones are:

These are available without any configuration. You do need to enable the "Expose System Environment Variables" toggle in your project settings to make them accessible to your build step, it defaults to on for new projects, but older projects may have it off.

VERCEL ENV is particularly useful for runtime branching logic: you can write code that behaves differently in production versus preview without duplicating deployments or adding framework specific magic.

VERCEL URL is the generated deployment URL, not your custom domain. It changes with every deployment. Do not use it as a stable base URL for links in emails or webhooks, use your custom domain for those. It is correct to use it for server side absolute URLs that only need to work for the lifetime of one deployment, like internal API calls within the same deployment.

Sensitive variables.

Marking a variable "Sensitive" in the Vercel dashboard changes how it is stored. Sensitive values are encrypted at rest and masked in the dashboard UI, once saved, you cannot view the raw value again; you can only overwrite it. They are never exposed in logs or error messages.

Non sensitive variables (the default) are stored in plain text in Vercel's internal storage and are readable by anyone with dashboard access to the project.

Practically: every secret that would cause harm if leaked (database credentials, private API keys, signing keys, OAuth secrets) should be marked Sensitive. Public configuration (analytics IDs, feature flag names, non secret service URLs) does not need to be. The discipline to mark secrets at creation time prevents plain text leakage to collaborators who should not see them.

A note from 2026 reality: Vercel experienced a security incident in early 2026 where OAuth supply chain compromises exposed environment variables that were not marked sensitive. The industry takeaway is that Vercel's sensitive flag is a meaningful control, but for highest stakes secrets (payment processor keys, private signing keys), consider external secret managers (AWS Secrets Manager, HashiCorp Vault, Doppler, Infisical) and pull the value into your function at runtime rather than storing it in Vercel's variable store at all.

The rollback caveat, the most important paragraph in this lesson.

Vercel's rollback feature (covered fully in L08) re points your production domain at a previous immutable deployment artifact. The code and build time baked values revert to whatever they were when that artifact was created.

Environment variables stored in the dashboard do not roll back. They live in a separate store that is not part of the deployment artifact. If you deployed v1 with, then updated it to and deployed v2, then rolled back to v1's artifact, the code is v1, but FEATURE FLAG is still true. Your v1 code is now running against v2's configuration.

This is not a bug; it's a direct consequence of the architectural separation between the frozen artifact and the mutable config store. But it means a rollback is not a guaranteed full reversion unless you also manually revert your environment variables to their previous values.

The practical implication: treat environment variable changes in production with the same deliberateness as code changes. If a new variable is required for new code, add it before you deploy the code. If removing a variable would break old code, keep it until you're confident no old artifact is still in service.

The workflow (copy this).

This procedure walks you through setting up per environment config, proving the build time/runtime split, and experiencing the rollback gap firsthand (safely, in preview).

Prerequisites: A Vercel project linked to a Git repository. The examples use Next.js but the concepts apply to any framework.

Step 1, Add per environment variables in the dashboard.
Open your project in the Vercel dashboard.
Go to Settings becomes Environment Variables.
Add a variable named API BASE URL:
For Production: set the value to your real API (e.g., ).
For Preview: set the value to your staging API (e.g., ).
For Development: set the value to (or your local mock server).
To do this in one pass: create the variable once, tick only "Production", save. Then add it again with the preview value, tick only "Preview", save. Repeat for Development.
Add a second variable named NEXT PUBLIC ANALYTICS ID:
Production: your real analytics write key.
Preview: a sandbox analytics key (or a dummy value like ).
Tick both scopes for the appropriate values.

Step 2, Pull variables for local development.

Your now contains the development scoped values. Verify it looks right:

Add to if it isn't already, never commit this file.

Step 3, Consume the variables in code.

In your Next.js app:

In a server component or API route:

In a client component:

Step 4, Deploy to preview and prove the build time freeze.

Push the changes to a feature branch (not main). Vercel creates a preview deployment with preview scoped variables.
Open the preview URL in your browser.
Open DevTools becomes Sources (or Network tab becomes any JS bundle).
Search the bundle for. You will find it as a literal string.
Now go to the Vercel dashboard and change the Preview value of NEXT PUBLIC ANALYTICS ID to. Do not redeploy.
Refresh the preview URL. Open DevTools again. The bundle still contains. The change has no effect on the existing deployment.
Now trigger a new preview build (push an empty commit: ). After the build completes, inspect the new bundle. It now contains.

This is the build time freeze, proven empirically.

Step 5, Prove the runtime variable is live.
Still on the preview deployment from before (the one with the old NEXT PUBLIC ANALYTICS ID).
Add a new runtime variable: RUNTIME TIMESTAMP = the current date (e.g., ). Scope to Preview.
In your API route, temporarily log process.env.RUNTIME TIMESTAMP and return it in the response.
Deploy. Call the API route. Observe in the response.
In the dashboard, change RUNTIME TIMESTAMP to. No redeploy.
Call the API route again. Observe, updated without a new build.

This proves the runtime read is live against the current variable store.

Step 6, Check system variables.

Add a route that returns system variables:

Call on both a preview deployment and on production. Observe how VERCEL ENV differs ( vs ) and how VERCEL URL changes per deployment while the region stays consistent.

Remove this route before merging to main, it is a diagnostic tool, not a production endpoint.

Produce the artifact.

The deliverable is an environment variable strategy document for a real or hypothetical project. Fill in the table for your project:

The goal of this artifact is to make the build time/runtime distinction and the sensitive flag explicit and reviewable, so it doesn't live only in one engineer's head.

Pitfalls.

Pitfall 1: Putting a secret in a NEXT PUBLIC variable.

Symptom: Your API key or database credential is visible in the browser's DevTools source panel.

Why it happens: Any variable prefixed NEXT PUBLIC (or the equivalent for your framework, Nuxt uses NUXT PUBLIC, SvelteKit uses PUBLIC, Vite uses VITE ) is inlined into the client bundle at build time. It is then publicly readable by anyone who visits your site.

Fix: Never use the public prefix for secrets. Private API keys, database URLs, signing secrets, and OAuth credentials go in unprefixed variables, consumed only in server components, API routes, or serverless functions, never in client side code.

Pitfall 2: Updating a build time variable and expecting it to take effect immediately.

Symptom: You changed NEXT PUBLIC API URL in the dashboard, refreshed the production site, and the old URL is still being used. You assume there's a bug.

Why it happens: The value was baked into the bundle during the last build. The dashboard change only affects the next build.

Fix: After changing any build time variable, you must trigger a new deployment. In the dashboard, use the "Redeploy" button on the latest deployment (or push a new commit). Verify by checking the new deployment's build logs, you'll see the variable printed during the build step.

Pitfall 3: Rolling back code without reverting config.

Symptom: You rolled back to a previous deployment because of a bug in new code. The rollback completes, but production is still broken, the old code is now running against new config it wasn't designed for.

Why it happens: As described in the architecture section, environment variables live in a separate, mutable store. Rolling back the artifact does not roll back the config.

Fix: Before any production change that involves both code and config, document the "before" state of the relevant variables. If you roll back, roll back the config manually in lockstep. If you use a secret manager (AWS Secrets Manager, Doppler, etc.), you can version the config there and have a clear audit trail to restore from.

Pitfall 4: Committing to git.

Symptom: Your secret API keys are in your git history. Anyone with repository access (or anyone if it's a public repo) can read them.

Why it happens: creates a file with real credentials. If doesn't exclude it, it gets committed.

Fix: Ensure is in before running. Many scaffolding tools (create next app, etc.) include this by default, but verify. Audit your git history with to confirm it was never committed.

Pitfall 5: Using VERCEL URL as a stable base URL.

Symptom: Emails sent from your app contain links like. After a new deployment, those links still work (Vercel keeps all deployment URLs alive), but after a rollback or redeployment the team is confused about which URL is "real."

Why it happens: VERCEL URL is the generated URL for the specific deployment, it changes every deploy.

Fix: Set your own APP URL environment variable to your custom domain  and use that for any links, webhooks, or OG image base URLs. Use VERCEL URL only for within deployment internal references (like SSR calls to your own API routes from a server component) where the current deployment's URL is exactly what you want.

Pitfall 6: Not marking secrets as Sensitive.

Symptom: A new team member with project dashboard access can view your production DATABASE URL in plain text.

Why it happens: Non sensitive variables are stored and displayed in plain text. The "Sensitive" flag must be set explicitly at creation time.

Fix: As a team policy: any variable containing a credential, private key, or token must be created as Sensitive. Audit existing variables in the dashboard and migrate any that should be sensitive. For highly regulated environments, consider using Vercel's integration with external secret managers and pulling values at runtime to avoid storing them in the variable store at all.

Pitfall 7: Scoping a secret to the wrong environment.

Symptom: Your STRIPE SECRET KEY for live payments is accidentally available in preview environments. A preview deployment charges a real customer.

Why it happens: When creating a variable, the "all environments" checkbox is selected by default. It's easy to miss and add a production secret to all scopes.

Fix: Explicitly scope every sensitive variable. Create the production key scoped only to Production. Create a separate test key (e.g., Stripe's sk test.) scoped to Preview. Never use the "all environments" option for secrets.

Terms used.

Environment, A named scope (Production, Preview, Development, or a custom name) that determines which set of variables is injected into a build or function execution. In Vercel, each environment can have its own variable values, domain, and branch binding.

Custom Environment, A user defined environment beyond the three defaults. Available on Pro (one) and Enterprise (up to twelve) plans. Used for staging, QA, or other pre production lanes that need isolation from preview.

Build time variable, An environment variable whose value is read by the build process and substituted directly into the compiled artifact. In Next.js, any variable prefixed NEXT PUBLIC is build time. Changing it has no effect without a new build.

Runtime variable, An environment variable read when a function executes, not during the build. The current value in the dashboard is what the function sees. No redeploy needed to update it (for server side code only).

NEXT PUBLIC prefix, Next.js's convention for marking a variable as build time / client visible. The build compiler replaces process.env.NEXT PUBLIC FOO with the literal value. Other frameworks use different conventions (PUBLIC in SvelteKit, VITE in Vite, NUXT PUBLIC in Nuxt).

Sensitive variable, A Vercel variable marked as encrypted at rest. The value is masked in the dashboard UI and encrypted in storage. Once saved, it cannot be viewed, only overwritten.

System environment variables, Variables automatically injected by Vercel into every deployment. Includes VERCEL ENV, VERCEL URL, VERCEL GIT COMMIT SHA, VERCEL REGION, and others. No user configuration required.

VERCEL ENV, System variable with value, or a custom environment name. The primary way to branch runtime logic by environment.

VERCEL URL, System variable containing the generated URL of the current deployment (e.g., ). Changes with every deployment; not stable across deploys., CLI command that writes the Development scoped environment variables to a local file ( by default). Used to sync the Vercel dashboard config to your local machine.

Variable store, The mutable, per project store in Vercel's infrastructure where environment variable values live. Distinct from the immutable deployment artifact. Changes here are not rolled back when you roll back a deployment.

64 KB limit, The maximum total size of all environment variable names and values for a deployment across standard runtimes. Check current Vercel docs for exact figures; the limit has been expanded historically.

Going deeper.

Immediate next study: The Vercel documentation pages for Environment Variables, Sensitive Environment Variables, System Environment Variables, and Custom Environments. Read the "Managing Across Environments" page to understand the dashboard UX for scoping.

For secrets management at scale: Investigate Doppler, Infisical, or AWS Secrets Manager as external secret stores. The pattern is: Vercel receives only a single "master key" or API token as a Sensitive variable; your function uses that token to fetch the real secrets at startup from the external store. This avoids Vercel's variable store being a single point of credential exposure.

Bridge to L08: Now that you understand which parts of a deployment are frozen (the artifact and build time values) versus mutable (runtime variables), you have the conceptual tools to reason precisely about what Vercel's rollback actually guarantees and what it does not. L08, Domains, Promotion, Rollbacks, and Deployment Protection, works through the operational mechanics of production: how promotion, instant rollback, and access gating all operate as pointer manipulations over the artifact model, and exactly which incident scenarios the rollback without config reversion gap creates.


Part 12. Domains Promotion Rollbacks Protection.

Domains, Promotion, Rollbacks, and Deployment Protection.
Production is just a pointer: shipping, reverting, and gating access are all alias operations over frozen artifacts, not mutations to a running server.

Tier: Advanced Lesson handle: Attach a custom domain, promote a deployment, perform an instant rollback, and protect preview URLs, then explain why rollback is instantaneous and what it does and does not restore.

Intuition.

Imagine a museum that prints exhibition catalogs. Each catalog is frozen the moment it goes to press, you cannot go back and change a word. The museum keeps every printed catalog in a vault, numbered by print run. What changes is which catalog sits in the display case at the front desk.

When the front desk swaps catalog number 47 for catalog number 48, visitors see new content instantly. If number 48 has an error, the curator walks back to the vault, pulls number 47, and puts it back in the display case. The swap takes seconds. No new printing required.

Vercel works exactly this way. Every deployment is a frozen artifact in the vault. Your domain name, example.com, is the display case. "Deploying to production" means pointing the display case at a new artifact. "Rolling back" means pointing it at an older one. The vault never changes; only the pointer does.

This is why the entire lesson reduces to one idea: production operations on Vercel are alias operations. Understand that, and custom domains, instant rollback, promotion, and deployment protection all fall out as natural consequences.

What's Actually Happening.

The alias layer.

Every Vercel deployment gets an immutable URL, something like. That URL is permanent. It refers to exactly one frozen artifact and will keep working forever (or until you explicitly delete the deployment). It is not production; it is merely a deployment.

Production is a named alias, your custom domain, that the Vercel routing layer maps to whichever deployment is currently designated as live. The routing layer maintains this mapping in its global edge network. When you "deploy to production," Vercel updates that mapping. When you "roll back," Vercel updates that same mapping again, this time to a different target. Nothing about the underlying artifacts changes.

How domain assignment works under the hood.

When you add a domain to a Vercel project, you are telling Vercel's routing infrastructure: "traffic arriving for this hostname belongs to this project." From that point on, every time a deployment in that project is promoted to production, Vercel automatically updates the routing table to point the domain at the new artifact.

DNS makes this concrete. For an apex domain (example.com), your registrar's DNS zone holds an A record pointing to a Vercel anycast IP address. Anycast means the same IP is announced from dozens of edge locations; whoever is closest answers. For subdomains (www.example.com, api.example.com), you use a CNAME record pointing to a project specific Vercel hostname (Vercel's infrastructure generates one per project, in the form, the exact value is shown in the dashboard). Wildcard domains  must use the nameserver method, which delegates your entire zone to Vercel's DNS, giving the platform full control.

Why can't apex domains use CNAMEs? DNS RFC 1034 forbids CNAME records at the zone apex because that node must also carry NS records (and usually MX records for email). Vercel works around this with anycast IPs, the IP is stable from your perspective, and Vercel routes behind it.

DNS propagation takes time, up to 24 hours for record changes to be visible globally, 24, 48 hours for nameserver delegation. This is the one operation in Vercel that is not instantaneous. Once propagation is complete, however, all subsequent alias swaps (promotion, rollback) take effect at the routing layer without any DNS change.

Promotion: raising a preview to production.

By default, every merge to your production branch triggers a build and automatically promotes the result to production. This is the standard loop from Lesson 1. But promotion can also be done manually, pointing the production alias at any deployment in the project's history, regardless of branch.

Manual promotion is useful when:
A deployment was built from a feature branch and you want to ship it before merging.
You want to test a specific build in production (perhaps from a deploy hook or the Vercel CLI) without changing the Git state.
You are recovering from an incident and promoting a known good artifact directly.

CLI command. This promotes the target deployment to production and re enables auto assignment, so subsequent pushes to the production branch go live normally.

Instant Rollback: alias swap, not rebuild.

Instant Rollback reassigns your production domain to an earlier deployment. Because the target deployment is already built and sitting in Vercel's artifact store, no build happens. The routing table update propagates across the edge in seconds. From a user's perspective, they immediately start hitting the older artifact.

What rollback restores:
The exact compiled output of the older build: all static assets, all function code, all routing configuration.
The behavior your users experienced when that deployment was previously live.

What rollback does not restore:
Environment variable values. Environment variables are baked into a deployment at build time (for build time variables like ) or read from project settings at runtime. If you changed an environment variable between the original deployment and now, rolling back does not revert those variable values to what they were then. The old code runs, but it may read different configuration than it originally did. This is the most common source of post rollback incidents. (See Lesson 7 for a deep treatment of build time versus runtime env vars.)
External state: database rows written, emails sent, cache entries set by the newer deployment. Rollback is an alias swap, not a time machine.
Secrets rotated in your secrets manager. If you rotated an API key between deployments, the old code will use whatever the current value is in your secrets store.

Plan depth: On the Hobby plan, you can roll back to the immediately previous production deployment. On Pro and Enterprise plans, all deployments that have previously served production traffic are eligible, there is no fixed cap on how far back you can go, only the depth of your deployment history. Check current documentation for any plan specific limits.

The "pinned" state: After an instant rollback, Vercel disables automatic promotion of new production branch deployments. This is intentional, it prevents a new push from overwriting your carefully chosen rollback target before you have diagnosed and fixed the problem. Your project enters a pinned state. You can see this in the dashboard as a banner indicating auto assignment is disabled. To restore normal behavior, either click "Undo Rollback" (which promotes the most recent deployment and re enables auto assignment) or run, which promotes that specific deployment and also re enables auto assignment.

A rollback doesn't just move the pointer, it also pauses auto assignment until you explicitly resume it.

Deployment Protection: gating access to non production URLs.

By default, every preview URL  is publicly accessible. This is fine for many teams, but production workflows often require restricting who can see a preview, for QA, compliance, or simply to prevent search engines from indexing staging content.

Vercel offers several protection methods, which can be layered:

Vercel Authentication (all plans): Redirects unauthenticated visitors to a Vercel login page. Only users who are logged into Vercel and have access to your team can view the deployment. If a visitor is already logged in, Vercel authenticates them automatically, no friction for the team, a hard wall for everyone else. This is the recommended default for preview protection.

Password Protection (Enterprise, or with Advanced Deployment Protection add on on Pro): Presents a password prompt. Visitors enter a shared password to gain access. Simpler than SSO, but the password must be rotated manually and cannot be scoped per user.

Trusted IPs (Enterprise only): Returns a 404 for requests from IP addresses outside an allowlist of IPv4 addresses and CIDR ranges. Useful for environments accessed only through a corporate VPN or a known proxy.

Passport (newer feature, check current plan availability): Delegates authentication to an OpenID Connect compatible identity provider (Okta, Auth0, etc.). Visitors authenticate through your IdP rather than through Vercel directly. Useful when you already operate an IdP and want a single authentication surface.

Trusted Sources: Allows other Vercel projects or external services to access protected deployments by presenting a short lived OIDC token. Useful for service to service access in a microservices deployment where one project needs to call another's protected preview URL.

Bypassing protection legitimately.

Protection that blocks your own CI/CD pipeline is counterproductive. Vercel provides structured bypass mechanisms:

Protection Bypass for Automation: A special token you generate per project. When a request includes this token (as a header or query parameter), Vercel skips all protection checks. Treat this token as a secret, rotate it if it leaks.

Shareable Links: Generate a signed URL for a specific branch deployment. Users with this link can view the deployment and leave comments (if team feedback is enabled) without needing a Vercel account. The link is scoped to a specific deployment or branch and does not grant broader access.

Deployment Protection Exceptions: Whitelist specific preview domains so that they are permanently public despite project wide protection being enabled. Useful if one branch deployment (e.g., a public staging site) needs to be openly accessible while all others remain gated.

OPTIONS Allowlist: Allows CORS preflight requests to bypass protection, so external clients can make cross origin requests to protected deployments during development without full authentication.

The Workflow (copy this).

Part A, Attach a custom domain.
Go to your project in the Vercel dashboard becomes Settings becomes Domains.
Type your domain (e.g., example.com or www.example.com) and click Add.
Vercel displays the DNS record you need to create:
Apex domain becomes A record pointing to the provided anycast IP.
Subdomain becomes CNAME record pointing to your project's unique Vercel hostname.
Log in to your domain registrar's DNS management console and create the record exactly as shown.
Return to the Vercel dashboard. The domain card shows a pending state while Vercel polls for propagation. This typically resolves within minutes to a few hours; full global propagation can take up to 24 hours.
Once verified, Vercel automatically provisions a TLS certificate (via Let's Encrypt) and HTTPS is live.

To assign the same domain to a specific environment (e.g., staging.example.com becomes Preview, example.com becomes Production): go to Settings becomes Domains, click the gear icon on the domain, and choose the target environment.

CLI path: adds the domain to the team; then assigns it to a specific deployment.

Part B, Promote a preview to production.

Via dashboard:
Open Deployments in your project.
Find the preview deployment you want to promote.
Click the three dot menu becomes Promote to Production.
Confirm the dialog. Vercel swaps the production alias instantly.

Via CLI:

The flag skips the confirmation prompt (useful in scripts). The flag (default: 3 minutes) controls how long the command waits for confirmation that the promotion completed.

Check promotion status:

Part C, Perform an instant rollback.

Via dashboard:
Open Deployments.
Find the deployment you want to revert to (it must have previously served production traffic).
Click the three dot menu becomes Instant Rollback.
Confirm. The production domain is immediately re aliased.
Note the banner: "Auto assignment is disabled." Do not push new code yet; investigate the incident first.
When ready to resume normal deploys, click Undo Rollback or run.

Via CLI:

Part D, Protect preview deployments.
Go to Settings becomes Deployment Protection.
Toggle on Vercel Authentication for preview deployments. All preview URLs now require Vercel login.
(Optional) Enable Password Protection if you need external stakeholders (non Vercel users) to access previews via a shared password.
To allow CI/CD to still access protected deployments: go to the Protection Bypass for Automation section, generate a token, and store it as a secret in your CI environment. Pass it as the header or vercel skip protection query parameter in automated requests.
To share a specific preview with an external stakeholder: go to the deployment detail page becomes Share becomes generate a Shareable Link. Send the link; the recipient can view the deployment without a Vercel account.

Produce the Artifact.

Domain checklist (fill in for your project).

Rollback decision tree (annotate and save with your runbook).

Deployment protection matrix (fill in per project).

Pitfalls.

Pitfall 1: Expecting rollback to revert environment variables.
The most common post rollback incident. You changed an env var between deployments. You roll back the code. The old code runs with the new env var value. Fix: if an env var change was part of the incident, revert it manually in Settings becomes Environment Variables before or immediately after rolling back. For build time variables, you will need a rebuild to bake the reverted value into the artifact, a rollback alone is not sufficient.

Pitfall 2: Pushing to the production branch immediately after rollback.
Auto assignment is disabled after a rollback. That push will build successfully and appear in the Deployments list, but it will not go live automatically. You may think the rollback "wore off" and push again, accumulating deployments that are silently not promoted. Fix: always check for the auto assignment banner before pushing after an incident. Resume deliberately with or "Undo Rollback."

Pitfall 3: Using a CNAME for an apex domain.
Some registrars will accept this configuration but produce unpredictable behavior (no MX records work, NS records may be shadowed). Fix: always use an A record for apex domains. If your registrar supports ALIAS or ANAME records (a registrar specific extension that resolves CNAME semantics at the apex), those also work. When in doubt, switch to the Vercel nameserver method.

Pitfall 4: Expecting DNS changes to be instant.
You updated the A record, came back 30 seconds later, and the domain is still hitting your old host. Fix: DNS propagation is a protocol reality, not a Vercel limitation. The Vercel dashboard accurately shows verification status; use it as your ground truth rather than testing from your local machine (which may have the old value cached). Use a tool like to query Google's resolver directly and bypass your local cache.

Pitfall 5: Sharing the Protection Bypass token publicly.
The bypass token grants full unauthenticated access to protected deployments. If it ends up in a public repo, a build log, or a Slack message, anyone can use it. Fix: treat the token as a secret. Store it in your CI's secret vault (not in environment variables that might be echoed). Regenerate it immediately if you suspect leakage; the old token is invalidated when a new one is generated.

Pitfall 6: Forgetting that rollback depth depends on plan.
On Hobby, you can only roll back one step, to the immediately previous production deployment. If you need to roll back two or three releases, you are out of options on Hobby. Fix: either upgrade to Pro, or use to manually promote a specific older deployment URL (which you have to find in the Deployments list). The promotion path works regardless of plan because it is not technically a "rollback", it is a fresh promotion.

Pitfall 7: Protecting production with Vercel Authentication accidentally.
Vercel Authentication gates access to users with Vercel accounts. If you enable it on the Production environment, your actual users, who are not on your Vercel team, will hit a login wall. Fix: in Settings becomes Deployment Protection, scope protection to Preview (and optionally Development) only. Production should almost always be public.

Terms Used.

Alias: A mapping in Vercel's routing layer from a hostname (your domain) to a specific deployment artifact. Creating, updating, and deleting aliases are the fundamental operations behind domains, promotion, and rollback.

Apex domain: A domain at the root of a zone, example.com without any subdomain prefix. Requires an A record (or ANAME/ALIAS at supporting registrars) because DNS forbids CNAMEs at zone apexes.

Anycast IP: A single IP address announced from multiple geographic locations. Routers direct each packet to the nearest announcing node. Vercel uses anycast for its apex A records so that DNS resolved IPs automatically route users to the nearest edge.

Auto assignment: The behavior where a successful production branch deployment is automatically promoted to production (i.e., the production alias is updated). Disabled after an instant rollback, re enabled by promotion or "Undo Rollback."

Instant Rollback: A Vercel feature that reassigns the production domain alias to a previously live deployment without triggering a rebuild. Instantaneous at the routing layer; does not revert external state or environment variable values.

Pinned state: The condition a project enters after an instant rollback. Auto assignment is off; new production branch builds will not go live until you explicitly promote a deployment.

Promote: The act of assigning the production alias to a specific deployment. Can be done via the dashboard, CLI, or automatically by Git triggered builds. Synonymous with "making a deployment live."

Deployment Protection: The suite of access control mechanisms Vercel applies to deployment URLs. Distinct from your application's own authentication, Deployment Protection is at the infrastructure layer, before your app code runs.

Vercel Authentication: A Deployment Protection method that gates access to team members logged into Vercel. Available on all plans; the recommended default for preview protection.

Password Protection: A Deployment Protection method requiring a shared password. Available on Enterprise or as an add on; simpler than IdP based auth but less granular.

Trusted IPs: An Enterprise only Deployment Protection method that allowlists specific IPv4 addresses and CIDR ranges.

Passport: A Deployment Protection method that delegates authentication to an OpenID Connect provider (Okta, Auth0, etc.).

Protection Bypass for Automation: A per project token that allows automated systems (CI, monitoring, test runners) to access protected deployments without triggering authentication. Must be treated as a secret.

Shareable Link: A signed URL for a specific preview deployment or branch that grants view access to external parties without requiring a Vercel account.

CNAME record: A DNS record type that aliases one hostname to another. Used for subdomain to Vercel mapping. Cannot be used at the zone apex.

A record: A DNS record type that maps a hostname directly to an IPv4 address. Required for apex domains on Vercel.

Nameserver (NS) delegation: A DNS configuration where your domain's authoritative nameservers are set to Vercel's nameservers, giving Vercel full DNS management. Required for wildcard domains.

Going Deeper.

Read next in this series, Lesson 9: Observability: Logs, Traces, Insights, and Drains. You now know how to ship, revert, and gate access to deployments. The next question is: once something is live, how do you know if it is working? Lesson 9 covers Vercel's native observability surface, runtime logs, trace IDs, Web Analytics, Speed Insights, and, critically, how to pipe that telemetry into your existing observability stack via Log and Event Drains so that Vercel does not become an observability silo.

Also worth studying:
Vercel Domains documentation: the canonical reference for DNS configuration, nameserver delegation, wildcard setup, and SSL certificate management.
Performing an Instant Rollback: covers plan eligibility, the pinned state, and the exact steps for rollback and recovery.
Deployment Protection: the full taxonomy of protection methods and bypass mechanisms, including Trusted Sources and the OPTIONS Allowlist.
Rolling Releases: a more graduated alternative to instant promotion, gradually shifts production traffic from one deployment to another, which can reduce blast radius for risky changes.
The config model (Lesson 7) is the prerequisite for understanding rollback's env var caveat. If you have not internalized the build time versus runtime distinction, the rollback incident pattern will keep catching you.


Part 13. Observability Logs Traces Drains.

Observability: Logs, Traces, Insights, and Drains.
Seeing the inside of a running deployment: query logs, follow a request through a distributed trace, capture real user Web Vitals, and route all of it to the external sink your team already uses.

Tier: Expert Lesson handle: Diagnose a real latency or error problem using runtime logs and traces, capture Web Vitals via Speed Insights, and configure a drain to export observability data to an external sink, explaining how a log entry links to its trace.

Intuition.

Imagine you manage a large airport and planes are the requests passing through your system. The departures board is your logs, it tells you which flights left, when, and whether they landed. The air traffic control radar is your distributed traces, it shows each plane's full path, handoffs between towers, and exactly where a delay appeared. The passenger satisfaction survey is your Speed Insights, it captures how the experience felt from the seat, not the cockpit. And Drains are the telemetry feeds you pipe out to a central airline operations center that aggregates data from every airport in your network.

Any one of these in isolation gives you a partial picture. A departure board entry that says "flight delayed" tells you something went wrong but not where. The radar trace shows the full journey. Without the survey you never know whether a 200ms taxi delay actually bothered anyone. Without the central ops center each airport is flying blind relative to the network. Vercel's observability surface gives you all four layers. This lesson teaches you to use them together and, critically, to route them out of Vercel's walled garden into the enterprise observability stack that your SRE team actually lives in.

What's actually happening.

The four observability layers.

Vercel's observability offering decomposes into four distinct subsystems. They are related but not the same thing.

Runtime logs are the raw text stream your functions emit: every console.log, every unhandled exception, every request/response record Vercel captures automatically. They arrive in near real time in the dashboard and are queryable through a structured filter interface. As of mid 2025, teams on Pro or Enterprise with Observability Plus enabled have 30 days of retention and can view up to 14 consecutive days within that window. Without Observability Plus the default window is much shorter, check current docs for exact figures because this has changed across plan generations.

Build logs live separately. They are captured during the build phase and accessible from the deployment tile in the dashboard. They are not streamed into the runtime log view.

Distributed traces are the mechanism that links causally related work across service boundaries. When a browser request hits an Edge Network node, triggers a Vercel Function, which calls an upstream database or third party API, each hop is a span. The collection of spans sharing a traceId is the trace. Vercel auto instruments the infrastructure layer; your application code opts into the same trace by initializing in an instrumentation.ts file. When a request is traced, Vercel enriches the corresponding log lines with traceId and spanId fields. This is the key link: from a log line showing an error you can pivot directly into the trace that shows you which span introduced the latency or threw the exception.

Under the hood, Vercel's tracing implementation is OpenTelemetry native. Spans follow the OTLP wire format. This matters because it means you do not need a custom exporter, any OTLP/HTTP compatible backend can receive them.

Speed Insights is real user monitoring (RUM) for the browser side performance story. It collects the three Core Web Vitals:
LCP (Largest Contentful Paint), how long until the main content renders. Good: under 2.5 seconds.
INP (Interaction to Next Paint), how quickly the page responds to user interaction. Good: under 200 milliseconds.
CLS (Cumulative Layout Shift), how much the layout jumps around unexpectedly. Good: 0.1 or lower.

These numbers are captured in actual user browsers, not synthetic lab tests. The package injects a small script that fires a beacon back to Vercel when a page load concludes. Crucially, it reports at the p75, the 75th percentile of real users, which is the same threshold Google uses for CWV ranking signals. You are measuring what Google measures.

Web Analytics is the fourth layer: privacy first page view and referrer analytics. It does not use cookies or fingerprinting. It counts visitors, top paths, referrers, and rough location/device breakdowns without requiring a consent banner. It is distinct from Speed Insights (performance), they can both be enabled simultaneously.

The Observability dashboard.

The project level Observability dashboard in the Vercel UI surfaces pre built and queryable views across traffic, function invocations, error rates, cache behavior, and bandwidth. You can write custom queries to filter by route pattern, HTTP method, status code, cache outcome, and more. The filter syntax in the Runtime Logs search bar parses structured pills, typing or converts into a removable filter chip, making iterative narrowing fast. A Vercel Request ID in a log line becomes a direct filter when you click it.

The Vercel Functions tab shows invocation count and error rate per function. The Edge Requests tab breaks down traffic by route across the global network, including per region data and cache hit ratios. These views are the starting point for any performance investigation before you reach for a trace.

Drains: escaping the walled garden.

Vercel's native UI is designed for individuals and small teams. The moment you have an SRE team, an enterprise observability contract with Datadog or Grafana, or a compliance requirement for centralized log storage, you need to get data out. That is what Drains do.

A Drain is a configured export pipeline. As of September 2025, Vercel unified what were previously separate "log drains" under a single Drains surface that supports four data types:
Logs, runtime, build, and static logs from all deployments
Traces, distributed trace data in OTLP format
Speed Insights, Web Vitals metrics
Web Analytics, page view events

Each drain sends data to either a custom HTTP endpoint you control (Vercel POSTs HTTPS, expects a ) or a native integration from the Vercel Marketplace (Datadog, Honeycomb, Grafana, New Relic, Logflare, Dash0, Statsig, and others). For custom HTTP endpoints you can add authentication headers, Bearer tokens or API keys, as custom headers on the drain configuration.

Trace drains send OTLP/HTTP payloads to your endpoint on port 4318 at. This plugs directly into Datadog APM, Honeycomb, Grafana Tempo, or any OTLP native backend.

Sampling rules let you control what fraction of trace data each drain forwards. At high traffic volumes you typically do not want to export every span; sampling rules let you balance observability depth against egress cost.

Drains are available on Pro and Enterprise plans. Data exported via Drains is billed per GB of egress, check current pricing docs for the exact rate as it can change.

How a log entry links to its trace.

This is worth stating explicitly because it is the mechanism that makes Vercel's observability actually useful rather than a collection of disconnected dashboards.

When a request is processed by a traced function, Vercel injects traceId and spanId into every log line emitted during that request's lifetime. The traceId is the stable identifier for the entire end to end request across all services. The spanId identifies which specific unit of work (span) that log line belongs to.

So the workflow looks like this:
You see a log line with and a traceId.
You click the traceId or paste it into the trace viewer.
The trace shows every span in the request: Edge middleware, function cold start, database call, third party fetch. Each span has its own duration.
You find the span with the 2.3 second duration. That is your database call that didn't have a query timeout.

Without traceId correlation you are reading a log line in isolation and guessing. With it you have a causal chain.

If you are exporting via a Log Drain with OTel support, those same traceId/spanId fields appear in the log payload and your external backend can correlate them against the trace data exported by your Trace Drain, giving you the same jump to trace experience in Datadog, Honeycomb, or Grafana as you get natively in Vercel's UI.

The workflow (copy this).

Phase 1: Set up runtime log access and filters.
Open your project in the Vercel dashboard. Navigate to Observability becomes Logs in the left sidebar.
Confirm you are on the Runtime tab (not Build). You should see a live stream of log lines.
In the search bar, type and press Enter. This filters to error and fatal level logs only. Observe that the input converts to a pill filter you can remove.
Add a second filter. Now you are seeing only requests that resulted in a 5xx and emitted an error log.
Click any log line to expand it. Note the fields: timestamp, deployment ID, region, request path, status, duration, and, if tracing is enabled, traceId and spanId.
Copy a traceId from an error line. Keep it for Phase 2.

Phase 2: Enable tracing and follow a request end to end.
Install the OTel package:
Create instrumentation.ts in your project root (or in if you are using Next.js with a src directory):

For Next.js, also add to next.config.ts:
Deploy the change. Then trigger a real request (or wait for organic traffic).
Return to Observability becomes Logs, filter to an error log line, expand it, and click the traceId. This opens the trace view showing every span.
Look for spans with anomalous duration (the wide bars). That is where your time is going.
Add a custom span to pinpoint a specific operation in your code:
Redeploy. Your custom span now appears in the trace waterfall alongside Vercel's auto instrumented spans.

Phase 3: Enable Speed Insights for real user Web Vitals.
Install the package:
Add the component to your app root. For Next.js App Router:

For other frameworks, import from (not the sub path).
Deploy. Navigate to Observability becomes Speed Insights in the dashboard.
After a few page loads (real or synthetic), you will see LCP, INP, and CLS scores by page, broken down by device type and percentile. The p75 column is the number that matters for Google's ranking signals.
Sort by LCP descending to find your slowest pages. Click into a page to see per route breakdown.

Phase 4: Configure a Drain to export to an external sink.
In the Vercel dashboard, navigate to Settings becomes Drains (at the team or project level).
Click Add Drain.
Choose Custom HTTP Endpoint (or pick a Marketplace integration if you use Datadog, Honeycomb, etc., those handle configuration automatically).
For a custom endpoint:
Delivery URL: your receiver, e.g.
Data types: select Logs for now. You can add Traces, Speed Insights, Analytics later.
Headers: add an header so your receiver can authenticate Vercel's POSTs.
Sampling (for Trace drains): set an appropriate rate, 100% for low traffic apps, lower for high volume production.
Save. Vercel immediately begins POSTing log payloads to your endpoint as logs arrive.
To add a Trace Drain to an OTLP backend (e.g. Grafana Tempo):
Add a second drain, data type Traces.
Delivery URL: your OTLP/HTTP collector endpoint, typically on port 4318 path.
Vercel will send OTLP protobuf payloads. Your collector ingests them as standard OTel spans.
Verify delivery: trigger a request to your app, wait 30 seconds, and confirm the log/trace appears in your external sink.

Produce the artifact.

Instrumentation file (instrumentation.ts).

Speed Insights integration (, Next.js App Router).

Custom span with attribute tagging.

Drain receiver (minimal Express example).

Drain configuration checklist.

Pitfalls.

Pitfall: You added but logs still have no traceId.
The instrumentation hook must be activated in your framework config. In Next.js, must be set in next.config.ts. Without it, the instrumentation.ts file is never executed and OTel is never initialized. After enabling the flag, redeploy and confirm the hook fires by adding a inside register.

Pitfall: Your trace drain is sending data but Grafana/Honeycomb shows nothing.
Most OTLP backends expect the Content Type and the path. Double check that your drain's delivery URL includes the full path, not just the host. Also confirm your collector is listening on the right port, OTLP/HTTP defaults to 4318 for HTTP (not 4317 which is gRPC).

Pitfall: Speed Insights shows data for production but not preview.
By default Speed Insights tracks all deployed environments when enabled, but check that you have not accidentally scoped the package initialization to. The component should be unconditional unless you have a specific reason to exclude previews.

Pitfall: Log drain receiver keeps getting retried.
Vercel retries drain POSTs if your endpoint does not return a within a reasonable timeout. If your receiver is slow (because it is synchronously writing to a database), it will get hammered with retries. Fix: respond immediately, then process the payload asynchronously. Queue it to a background worker or write to a fast buffer (Redis, SQS) before doing anything slow.

Pitfall: You are exporting all trace data and your drain bill is large.
At high traffic volumes, 100% trace sampling produces a lot of egress. Set a sampling rate on trace drains, 10% or 1% is often sufficient for performance baselines; reserve 100% for debug periods or low traffic services. Sampling rules are configured per drain in the Vercel dashboard. Head based sampling (deciding at the root span) is simpler; tail based sampling (deciding after you see the full trace) requires a collector in the middle.

Pitfall: Build logs appear in runtime log searches.
Build logs and runtime logs are separate. Build logs live on the deployment detail page, not in the runtime log stream. If you are searching runtime logs for a build time error, you will not find it. Navigate to the deployment tile and open the build log there.

Pitfall: Observability Plus is not enabled for your team, retention is shorter than expected.
For Pro teams created before April 3, 2026, Observability Plus is not automatically enabled, you must opt in through Settings. Teams created or upgraded after that date have it on by default. The difference in retention is significant. Check your team settings before assuming you have 30 day retention.

Pitfall: traceId appears in the log but clicking it does nothing.
The Vercel UI's trace pivot only works if the trace was exported through Vercel's own tracing infrastructure. If your function emits a custom traceId to console.log as plain text (rather than through OTel context propagation), Vercel does not recognize it as a trace correlation field. Use; do not hand roll trace ID logging.

Terms used.

Runtime logs, The stream of log output emitted by Vercel Functions and captured by the platform during request execution. Includes console output, unhandled errors, and platform level request metadata.

Build logs, Log output from the build phase (the npm run build step). Separate from runtime logs; accessed from the deployment tile.

Distributed trace, A record of a request's journey across multiple services or components, composed of causally linked spans sharing a common traceId.

Span, A single named, timed unit of work within a trace. A trace is a tree of spans.

traceId, A 128 bit identifier shared by every span in one end to end request. The field that links a log line to its trace.

spanId, A 64 bit identifier for a specific span. The field that links a log line to the exact unit of work that emitted it.

OpenTelemetry (OTel), The open source observability framework that standardizes how traces, metrics, and logs are collected and exported. Vercel's tracing is OTel native.

OTLP (OpenTelemetry Protocol), The wire format used to export OTel data. OTLP/HTTP uses port 4318; OTLP/gRPC uses 4317. Vercel's trace drains produce OTLP., Vercel's thin wrapper over the OpenTelemetry SDK. Initializes the tracer, wires up Vercel specific context propagation, and reduces boilerplate.

instrumentation.ts, A special file recognized by Next.js (and other supported frameworks) that runs once per cold start on the server side, used to initialize OTel.

Speed Insights, Vercel's real user monitoring product. Collects Core Web Vitals (LCP, INP, CLS) from real browsers via the package.

Core Web Vitals (CWV), Google's three browser performance metrics: Largest Contentful Paint (LCP), Interaction to Next Paint (INP), and Cumulative Layout Shift (CLS). The p75 of these across real users is what matters for SEO and UX.

p75, The 75th percentile. 75% of users experience this value or better. The threshold Google uses for CWV assessment.

Web Analytics, Vercel's cookie free, privacy first page view analytics. Counts visits, referrers, and demographics without requiring a consent banner.

Drains, Vercel's export mechanism that streams observability data (logs, traces, Speed Insights, Web Analytics) to an external HTTP endpoint or Marketplace integration.

Log Drain, A drain configured for the Logs data type. Renamed from "log drain" to "drain" in September 2025 when the system was unified to support all four data types.

Trace Drain, A drain configured for the Traces data type. Sends OTLP/HTTP payloads to an external OTLP backend.

Sampling rule, A configuration on a trace drain that controls what fraction of spans are exported. Used to manage egress cost at high traffic volumes.

Observability Plus, A Vercel add on (available on Pro and Enterprise) that extends log retention to 30 days and unlocks more granular data exploration. Enabled by default for teams on Pro created or upgraded after April 3, 2026.

Head based sampling, A sampling strategy that decides whether to record a trace at the start (root span). Simple to implement; the decision is made before you know whether the trace will be interesting.

Tail based sampling, A sampling strategy that defers the recording decision until the trace is complete, allowing you to always capture traces with errors or high latency. Requires a collector tier between your app and the export backend.

Going deeper.

This lesson covered the full observability surface: runtime logs with structured filters, distributed traces linked by traceId/spanId, Speed Insights for real user Web Vitals, Web Analytics for privacy first traffic data, and Drains for exporting everything to your existing enterprise stack. The key insight is that these layers are designed to be used together, a log anomaly becomes a pivot to a trace; a slow p75 LCP becomes a search for slow Edge Function responses; everything drains out to a system that aggregates signal from your whole infrastructure, not just Vercel.

What to study next: The topics in this lesson, compute cost, egress cost for drains, log retention tiers, sampling trade offs, all feed directly into the final rung. Rung 10 takes every system you have learned (static vs. functions, CDN, ISR, config, domains, observability) and asks the hard question: given what you now know about costs, limits, and operational complexity, when does Vercel's model actually make sense, and when does it not? Build vs buy reasoning with specifics rather than vibes.


Part 14. Cost Model Limits Self Host Tradeoffs.

The Cost Model, Platform Limits, and Architecting Build vs Buy.
Platform knowledge becomes money: understand what Vercel actually bills, where the ceilings are, and when the managed premium is worth it, and when it isn't.

Tier: Master Lesson handle: Produce a written architecture decision for a realistic app: estimate cost drivers qualitatively, identify which limits you'd hit first, and make a defensible recommendation on Vercel vs. self host (or hybrid) citing concrete platform mechanics from earlier rungs.

Intuition.

Imagine you're renting a fully staffed professional kitchen instead of building your own. The rental comes with trained cooks (CDN), a walk in fridge already stocked (ISR cache), fast delivery to every neighborhood (edge network), and a fire suppression system (DDoS protection), all included in the monthly fee. That fee looks high until you price out the alternative: the chef salaries, the refrigeration contracts, the building permits, the 24/7 on call roster.

But the analogy breaks the moment your business model depends on volume. If you're running a catering operation that executes ten thousand meal preps a day, paying per meal gets expensive fast, even if each meal is cheap. At scale, buying your own kitchen and hiring your own team can pencil out. The question is never "which is cheaper per unit?" in the abstract. It is always: "given our workload shape, our team size, and our operational maturity, which total cost of ownership is lower?"

That is exactly the exercise this lesson makes you do, not in the abstract, but for a concrete application, with the platform mechanics you have spent nine rungs building.

What's Actually Happening.

The billing model: Active CPU + Provisioned Memory.

Prior to Fluid Compute (covered in L4), Vercel billed on wall clock duration, every millisecond your function was alive cost money, even if it was simply waiting for a Postgres query to return. That was expensive for anything I/O heavy: LLM calls, external API fans, database reads.

Fluid Compute changed the execution model: multiple concurrent requests share a single function instance rather than each spinning up an isolated container. Active CPU pricing then went one layer further, you are now billed on CPU time actually consumed, not wall clock time. When your function is blocked waiting for an HTTP response or a database round trip, the meter pauses.

In practice this means:
An AI route that fires a prompt to an LLM and waits 8 seconds for the response pays for perhaps a few tens of milliseconds of actual CPU (the request parsing, the response streaming, the JSON serialization), not the 8 seconds of waiting.
A CPU bound image processing function that runs a sharp transform for 500 ms pays for all 500 ms, because the CPU is never idle.
A traditional read from DB and render function pays for a small fraction of its wall clock time, the DB wait is free.

The two billing levers (check current docs for exact figures, they shift):

Provisioned Memory accrues on wall clock time, it is the "idle tax." A function waiting on I/O still holds its memory allocation. This is the one cost that does not pause. For I/O heavy workloads the Active CPU savings dwarf the Provisioned Memory cost, which is why Vercel quotes up to 90% savings for LLM heavy workloads. For CPU bound workloads the gap is smaller.

The other bill lines.

Active CPU and Provisioned Memory are the compute story, but the full bill has more chapters:

Fast Data Transfer, data flowing from Vercel's CDN edge to end users. This is bandwidth in the traditional sense. Each plan includes a generous included quota (check current docs); beyond it you pay per GB. Cache hits are cheap because the edge serves them without touching your functions. Cache misses are expensive because they pull from your origin, incur function compute, and then stream the response outward. This is why the CDN and caching lesson (L5) directly determines your bandwidth bill.

Fast Origin Transfer, data flowing from your function to the edge cache layer (cache misses, ISR revalidation responses). This is typically lower volume than Fast Data Transfer but charged separately. Every ISR revalidation that triggers a function invocation generates Fast Origin Transfer. If you have thousands of pages revalidating frequently, this adds up. Check current docs for the per GB rate.

ISR reads and writes, Vercel charges separately for incremental static regeneration cache operations: reads when edge nodes pull a cached page, writes when a revalidation produces a new cached artifact. At low page counts and moderate traffic these are negligible. At tens of millions of edge requests against thousands of ISR cached routes, this becomes a real budget line.

Edge Requests, the count of requests hitting your edge infrastructure, both for static assets and for function invocations. Plans include a large monthly allocation; beyond it you pay per million. High traffic marketing sites with aggressive caching generate enormous request counts but low compute costs, making this the binding constraint rather than CPU.

Build minutes, compilation time. Every deployment burns build minutes. Large monorepos with frequent merges can exhaust plan allocations. Remote caching (via Turborepo integration) is the primary lever here; without it, every CI run re compiles everything.

Platform limits (qualitative, always verify in current docs).

Limits are the ceilings you bump into before cost becomes the binding constraint. They are not symmetric across plan tiers and they change as Vercel evolves the platform.

Function duration: The default maximum execution duration for Fluid Compute functions is 300 seconds (5 minutes) as of 2026. For most API routes this is irrelevant. For long running data pipelines, video transcoding, or complex report generation it is an immediate constraint. Vercel Workflows (the durable execution primitive) raise this ceiling substantially with different semantics.

Payload size: 4.5 MB maximum request or response body for standard functions. This is the hard wall that surprises teams building file upload handlers or large JSON export endpoints. You cannot route a large file through a Vercel Function, you must generate a signed upload URL to Vercel Blob (or S3 / R2) and have the client POST directly to storage. This architectural consequence is worth designing around before you build the feature.

Memory and CPU per instance: Default is 2 GB RAM / 1 vCPU on Pro and Enterprise. Higher tiers are configurable but at higher cost. Memory hungry workloads, large in memory caches, ML inference with sizable models, heavy image processing, may find this ceiling uncomfortable. The configuration is per function, not per project.

Concurrent builds: Hobby allows one build at a time. Pro allows up to 12 simultaneous builds. Enterprise is negotiable. Teams with aggressive preview deploy strategies (every PR branch, every commit) can saturate the Pro build concurrency with large enough engineering teams.

Build duration cap: 45 minutes per deployment across all plans (Enterprise negotiable). A monorepo with deep dependency graphs and no remote caching can approach this. Turborepo remote cache hits are the primary mitigation.

Concurrent function executions: Fluid Compute's concurrency model means a single instance handles multiple requests, raising effective concurrency significantly versus the old one request per instance model. Platform wide concurrency limits exist (in the tens of thousands for Pro, higher for Enterprise) but are rarely the first constraint in practice.

Edge Config size: The low latency key value store has strict size limits per item and per store. It is designed for feature flags, A/B experiment assignments, and routing rules, not for arbitrary data. Teams that reach for Edge Config as a general purpose cache will hit these limits.

Deployments per day: Approximately 100 deployments per day on Pro. High frequency CI pipelines that deploy on every push can exhaust this on active engineering days with large teams.

The lock in surface.

Understanding what ties you to Vercel is prerequisite to an honest build vs buy conversation. The lock in surface has three layers:

Layer 1, Framework level (medium lock in): Next.js is open source and runs anywhere Node.js runs. However, several Next.js capabilities work significantly better on Vercel because Vercel built the infrastructure to support the Build Output API contract. Global ISR, revalidated pages served from edge caches in every region simultaneously, is very difficult to replicate outside Vercel without equivalent CDN infrastructure. Streaming SSR and React Server Components work on other platforms but require careful runtime configuration. The framework is portable; the full capability set is not.

Layer 2, Platform primitives (higher lock in): (OG image generation at the edge), Edge Config, Vercel Blob, Vercel KV, Vercel Postgres, and the Analytics SDK all import Vercel specific packages and depend on Vercel injected environment variables. Replacing them requires swapping to equivalent primitives from a different provider, Cloudflare R2 for Blob, Upstash for KV, Neon or Supabase for Postgres, a custom satori setup for OG images. These are doable but non trivial migrations.

Layer 3, Operational muscle memory (soft lock in): Preview deploys per PR, the deployment promotion model (L8), the Logs and Traces UI (L9), the git driven deploy loop (L1), none of these are technically impossible elsewhere, but they require deliberate investment to replicate. Teams internalize these workflows and the cost of retraining is real even when the technical migration is straightforward.

Exit ramps that actually work: Because Next.js outputs a standard Node.js server when you run with a Node target, containerizing and running on any Kubernetes cluster or cloud run service is real. SST (Serverless Stack) is the most polished exit ramp for AWS native teams, it deploys Next.js onto Lambda + CloudFront with an experience close to Vercel's, at AWS rates. Coolify, Dokku, and Railway are lower cost managed options for smaller teams. None of them replicate global ISR with zero configuration, but most apps do not need that.

The Workflow (copy this).

This is the architecture decision process. Run through it for any real application before committing to a deployment strategy.

1. Characterize your workload shape.

Answer each question in one sentence:
What fraction of your routes are static or ISR cacheable vs. fully dynamic per request?
What does a typical function invocation do, is it I/O bound (database, LLM, external API) or CPU bound (computation, transformation, rendering)?
What is your expected peak requests per second and your P95 request rate?
What is your geographic distribution of users?
How large are typical request and response payloads?

2. Identify your primary cost driver from the menu.

Based on workload shape, one of these will dominate:
High request volume, mostly cached becomes Edge Requests is your binding metric. Cache hit rate is your lever.
High compute, I/O heavy (LLM, external APIs) becomes Provisioned Memory is the steady cost; Active CPU is low. Fluid Compute is very favorable here.
High compute, CPU bound becomes Active CPU dominates. Self hosting on reserved compute may be cheaper.
High revalidation frequency across many ISR routes becomes ISR writes + Fast Origin Transfer add up.
Large binary payloads becomes Fast Data Transfer dominates; also check the 4.5 MB payload limit.

3. Map your limits exposure.

Walk through each hard limit and check whether your application would hit it under normal or peak conditions:
Function duration: would any route ever need more than 5 minutes?
Payload size: does any route send or receive more than 4.5 MB in a single request/response?
Memory: does any route hold large in memory structures?
Build concurrency and duration: how many developers push how often?
Deployments per day: is your CI strategy compatible with the daily deployment cap?

4. Estimate the Vercel bill qualitatively.

Do not try to produce an exact number, pricing changes and depends on negotiated terms. Instead, identify whether the bill is likely to be:
Negligible (well within plan inclusions, no on demand charges): Vercel is the obvious choice.
Material but predictable (moderate on demand charges, calculable): Vercel is likely still worth it; run a 30 day trial at production representative load to validate.
Large and scaling linearly with traffic: Do the self host math. At what traffic level does renting equivalent infrastructure (EC2 + CloudFront, GCP Cloud Run + CDN, Fly.io + Bunny CDN) cost less than the Vercel bill?

5. Assess your team's operational maturity.

Self hosting is not free. It trades Vercel's managed premium for:
DevOps headcount or contractor time to provision, monitor, and patch infrastructure.
On call rotations for infrastructure incidents.
The absence of Vercel's built in observability, preview deploys, and rollback UX, all of which must be replicated.
Security patching for the runtime, the container, the orchestrator.

A team of three with no dedicated infrastructure engineer is paying for Vercel's operational leverage whether they intend to or not. A platform team of eight with deep AWS expertise can likely replicate the critical pieces.

6. Make the recommendation with cited mechanics.

Write it in the form: "We recommend Vercel / self host / hybrid because specific cost driver + specific platform mechanic. The limits we'd hit first are X. Our exit ramp if we change this decision is Y."

Produce the Artifact.

Below is a worked architecture decision for a realistic application. Use this as a template by substituting your own application's details.

Architecture Decision Record: Deployment Platform for "NovaSched".

Application description: NovaSched is a SaaS scheduling platform. It has a Next.js 15 frontend with a mix of route types: a marketing site (fully static), a dashboard (authenticated, data heavy, server rendered per request), a REST API consumed by mobile clients, and an AI scheduling assistant that calls an LLM and streams the response back.

Team: 6 engineers, no dedicated DevOps, one senior full stack engineer with AWS experience.

Step 1: Workload shape.
Marketing site ( 40% of traffic): Fully static, built at deploy time, served from CDN. ISR for blog posts, moderate number of pages (a few hundred), revalidation every hour.
Dashboard ( 45% of traffic): Authenticated, cannot be cached at the edge (user specific data). Each request hits the database. Median latency dominated by Postgres round trip ( 80 ms). CPU usage per request is minimal, mostly serializing JSON. Function execution is almost entirely I/O wait.
REST API ( 10% of traffic): Mix of reads (cacheable with short TTLs using ) and writes (uncacheable). Similar I/O profile to dashboard.
AI assistant ( 5% of traffic): Each invocation calls an LLM with a 3, 10 second wait time, then streams the response. CPU usage is negligible during the wait; minimal during token streaming. High Provisioned Memory accrual during wait time, very low Active CPU.
Payload sizes: All under 100 KB. No file uploads through functions (they go direct to S3 via presigned URLs). Well within the 4.5 MB payload ceiling.

Step 2: Primary cost driver.

The dashboard and API are I/O bound. Under Active CPU pricing, the 80 ms Postgres wait is not billed as CPU, only the JSON work around it is. This is extremely favorable: what looks like a compute heavy route is actually nearly free on Active CPU. The primary cost accumulator is Provisioned Memory during request processing, which accrues on wall clock time and cannot be paused.

The AI assistant is the clearest Fluid Compute beneficiary: 5 seconds of LLM wait time that would have been billed as 5 seconds of compute under legacy pricing is now nearly zero in Active CPU terms. The Provisioned Memory cost during the wait exists but is small at the expected request volume.

For the marketing site, Edge Requests and Fast Data Transfer will dominate. Cache hit rate is the lever, the static pages are served from CDN without ever touching a function, so the incremental cost per additional user is nearly zero until the CDN quota is exceeded.

Verdict: The cost driver on this workload is bandwidth (data transfer for marketing traffic) and Provisioned Memory for API workloads. Neither is particularly high at early to mid startup scale.

Step 3: Limits exposure.

First limit we'd hit: Build concurrency, not compute or bandwidth.

Step 4: Qualitative cost estimate.

At projected launch year traffic (tens of thousands of monthly active users, moderate API volume):
Marketing site bandwidth: comfortably within Pro plan Fast Data Transfer inclusion.
Dashboard and API compute: I/O bound profile means Active CPU charges are a fraction of what legacy pricing would have been. Likely within or close to the $20 seat credit included with each Pro seat.
AI assistant: small volume, very low Active CPU under Fluid Compute pricing.
ISR reads/writes: a few hundred blog pages at hourly revalidation is negligible.

Assessment: Vercel Pro at $20/developer/seat per month is likely close to all in cost at this scale, possibly with minor on demand charges. The bill is Material but Predictable. Self hosting would save perhaps $50, 100/month but would require meaningful ongoing operational investment that is not justified at this stage.

Step 5: Operational maturity.

The team has no dedicated DevOps engineer. Replicating Vercel's preview deploy system, global CDN, ISR cache invalidation, and deployment rollback model on AWS would require weeks of initial setup and ongoing maintenance. The AI assistant's streaming response requires careful configuration on any platform that is not natively streaming aware, Vercel handles this transparently.

The senior full stack engineer with AWS experience is an asset for a future migration but not a reason to self host today.

Step 6: Recommendation.

Recommendation: Deploy on Vercel Pro. Revisit at 50+ engineers or $5,000/month Vercel spend.

Rationale citing platform mechanics:
The I/O heavy dashboard and AI assistant workloads are precisely the workload profile that Fluid Compute's Active CPU pricing was designed for. Billing pauses during Postgres waits and LLM calls means the effective compute cost is a fraction of wall clock duration (L4).
The static marketing site exploits the CDN's cache serve path (L5), additional users are nearly free until bandwidth quotas are exceeded.
The immutable deployment model (L2) with instant rollback (L8) reduces deployment risk for a team without a dedicated QA or release engineer.
The per PR preview deploy workflow (L2) gives the team production equivalent environments without managing staging infrastructure.
Secrets and per environment config (L7) are managed without an additional secrets manager.

Limits to monitor: Build concurrency as the team grows. Set up Turborepo remote caching immediately to stay within the build duration limit as the codebase scales.

Lock in surface: Vercel Blob for file references and are the two platform specific dependencies. Neither is architecturally deep, Blob can be swapped to Cloudflare R2, analytics to PostHog, with a day's work.

Exit ramp: Next.js outputs a portable Node.js server. If the Vercel bill exceeds $5,000/month, run an SST evaluation: it would port the Next.js deployment to Lambda + CloudFront at AWS rates, preserving most of the developer experience. The global ISR behavior would require custom CDN configuration, acceptable at the scale where the migration makes financial sense.

Pitfalls.

Pitfall 1: Treating Provisioned Memory as negligible because Active CPU is low.

The mistake: you see that Active CPU charges are tiny for your I/O heavy workload and assume the bill is negligible. You miss that Provisioned Memory accrues on wall clock time, including during I/O wait.

The fix: calculate Provisioned Memory cost separately. For a long running LLM call that waits 10 seconds, the function holds 2 GB of provisioned memory for 10 seconds. At significant request volume this adds up. The mitigation is reducing function memory allocation where possible (for routes that don't need 2 GB) and ensuring Fluid Compute instance reuse is actually happening (concurrent requests share an instance, amortizing the allocation).

Pitfall 2: Ignoring ISR write costs when designing revalidation strategy.

The mistake: you set aggressive revalidation intervals  across thousands of routes because "caching is free." ISR writes (each revalidation producing a new cached artifact) and Fast Origin Transfer (the function response traveling to the edge cache) both cost money per operation.

The fix: segment your ISR strategy by route importance and staleness tolerance. High traffic, rarely changing routes should have long revalidation windows. On demand revalidation (triggered by a CMS webhook) is cheaper than time based revalidation for content that changes unpredictably, you pay exactly once per content change rather than on a timer that often produces a cache write with no actual content change (L6).

Pitfall 3: Designing file upload through a Vercel Function.

The mistake: building a file upload endpoint that reads the multipart body in a function, processes it, and writes it to storage. This hits the 4.5 MB payload limit immediately for any real world file.

The fix: generate a presigned upload URL server side (a tiny function call) and have the client POST directly to Vercel Blob, S3, or R2. The function never sees the file bytes. This pattern sidesteps the payload limit entirely and is faster for the user because the file travels directly to storage rather than through your compute tier.

Pitfall 4: Confusing "self hosting is free" with "self hosting is cheap."

The mistake: computing that your Vercel bill at scale would be, say, $3,000/month and concluding that a $500/month EC2 cluster is obviously better.

The fix: the full self hosting cost includes: engineering time to build and maintain the deployment pipeline (preview deploys, rollback automation, CDN configuration, ISR equivalents); on call rotations for infrastructure incidents; security patching; monitoring and alerting setup. These are real costs that do not appear on the infrastructure invoice. At small to medium team sizes, the Vercel premium is routinely cheaper than the fully loaded engineering cost of replicating it. The crossover point is highly team dependent; do not assume it is lower than it is.

Pitfall 5: Not accounting for regional cost variance.

The mistake: estimating costs using baseline US regional pricing without considering that your users are distributed across Europe, Asia, or South America, where compute costs have regional multipliers.

The fix: check current Vercel docs for regional pricing. If a significant fraction of your traffic runs functions in high cost regions, the effective blended rate is higher than the US baseline. This is also an argument for maximizing cache hit rate, cached responses are served from the edge at the same cost regardless of origin region.

Pitfall 6: Underestimating the operational cost of the exit ramp.

The mistake: choosing self hosting because "we can always migrate if Vercel gets expensive" without building the migration readiness in. Teams accumulate deep use of Vercel Blob, Vercel KV, and Edge Config over time. Each is a real migration project.

The fix: if exit ramp optionality matters to you (for cost or strategic reasons), be deliberate about which Vercel specific primitives you adopt. Abstract storage behind an interface, keep analytics behind a thin wrapper, and prefer open standards where they exist. This is a real engineering cost, weigh it against the convenience of the native integrations.

Terms Used.

Active CPU, The time your function code is actually executing on a processor, excluding I/O wait. The primary compute billing dimension under Fluid Compute's current pricing model. Measured in CPU hours per vCPU.

Provisioned Memory, The memory allocated to a function instance while it is live, billed on wall clock time (not just Active CPU time). The "idle tax", it accrues even when the function is waiting on I/O.

Fast Data Transfer, Bandwidth from Vercel's edge CDN to end users. Cache hits are cheap; cache misses add origin pull cost on top of the data transfer charge.

Fast Origin Transfer, Data flowing from your function (the origin) to Vercel's edge cache layer, typically on cache misses and ISR revalidations.

ISR reads/writes, Metered operations against the Vercel ISR cache: reads when edge nodes retrieve a cached artifact, writes when a revalidation produces a new one.

Build concurrency, The number of simultaneous deployment builds a plan tier allows. A common operational constraint for larger teams with per PR preview deploy strategies.

Payload size limit, The maximum size of a function's request or response body (4.5 MB for standard functions). A hard architectural constraint affecting file upload and large export designs.

Lock in surface, The set of platform specific dependencies in your codebase that would require migration effort if you moved off the platform: specific packages, environment variable contracts, and operational workflows.

Exit ramp, A concrete, tested path for migrating off a platform without requiring a rewrite. For Vercel, the primary exit ramp is the portable Next.js Node.js server, with SST as the highest fidelity AWS equivalent.

Architecture Decision Record (ADR), A short structured document capturing the context, options considered, decision made, and rationale. The artifact produced in this lesson.

Total Cost of Ownership (TCO), The full cost of a system including licensing/subscription, infrastructure, engineering time for setup and maintenance, and on call operational burden. The correct frame for build vs buy comparisons.

Going Deeper.

The most valuable next study after this lesson is reading actual self hosted Next.js deployments in production, both the SST documentation for the AWS path and the Coolify/Railway documentation for the simpler managed path. Compare their ISR implementation notes carefully: this is where the capability gaps versus Vercel are most explicit and where you can decide, for your specific application, whether those gaps matter.

Beyond the platform mechanics, the discipline of writing Architecture Decision Records, one per major infrastructure choice, compounds over time. A team with a written ADR for their deployment platform, their database, and their observability stack can re evaluate each decision independently and with full context when circumstances change.

This lesson is the capstone of the Vercel curriculum. All nine prior rungs, the git driven deploy loop, the immutable deployment model, the static/function divide, Fluid Compute execution semantics, the CDN and caching topology, ISR and streaming, environment configuration, production operations, and observability, are inputs to the judgment this lesson asks you to exercise. The measure of mastery is not that you can recite the pricing model. It is that you can sit across from an engineering team, hear their workload description, and produce a defensible recommendation with specific, cited mechanics, and know, precisely, where your confidence ends and where you need to check the current docs.


Part 15. Debug.

Vercel: Debugging at Staff Level.
How deployments on a managed frontend cloud actually break, the order you look in the first fifteen minutes, and when a staff engineer stops root causing and just moves the pointer back.

Debugging Vercel is unusual because the platform is mostly reliable, the failures you chase are rarely "Vercel is down." They're the seams: the gap between what the build produced and what you assumed, between the cache and the origin, between build time config and runtime config, between your function and whatever it called. Almost every hard bug here lives at a boundary the platform draws for you. The whole discipline is learning where those boundaries are and interrogating them in the right order. Ground yourself in concepts first; this page assumes that model.

How this layer fails, a taxonomy.

The characteristic failure modes of a Vercel deployment cluster into a handful of families, each tied to a specific boundary in the platform:
Wrong artifact failures. The build succeeded but produced something other than what you intended: a route you expected to be static shipped as a function (or vice versa), an asset didn't land in CDN storage, a page baked in the wrong data at build time. The deploy is green; the output is wrong. This is the boundary between your mental model and the framework's Build Output decisions.
Cache coherence failures. The code is correct, but users see the wrong bytes: stale content served long after a publish, an invalidation that didn't propagate, a route caching when it shouldn't (leaking one user's data to another) or not caching when it should (hammering origin). This is the boundary between the Edge Network and your origin.
Config divergence failures. Works in preview, breaks in production, or vice versa. The code is byte identical (same immutable artifact possible), but an environment variable differs, or a build time value got baked while you assumed it was runtime. This is the boundary between environments and the immutability model.
Rollback surprises. You rolled back to a known good deployment and it's still broken, or broke differently. Code and build time variables reverted; runtime variables and downstream state did not. This is the boundary between the immutable artifact and the mutable world around it.
Downstream opacity failures. The function itself is fine but slow or erroring because of something past its boundary, a database, a third party API, an AI inference call. Vercel's traces point at the door but can't see through it.
Cold start and concurrency failures. Latency or errors that appear only under specific load shapes, a cold instance spinning up, or Fluid Compute's in instance concurrency surfacing a shared state bug that never shows under single request testing.
Limit failures. You hit a platform ceiling, function wall clock duration, memory, payload or response size. These masquerade as application bugs (a timeout looks like a hang) until you recognize the signature.

The triage sequence, the first fifteen minutes.

Order matters because each step is cheaper than the next and each one cuts the search space for the ones after. Do not skip ahead to reading code.
What changed, and what's actually live? First question, always: was there a deployment? Because every deployment is immutable and timestamped, "did this start when that deploy went live?" is answerable in seconds and is the single highest yield question in the whole sequence. Confirm which artifact production is actually pointing at (the git SHA), not which one you assume. A shocking fraction of incidents end here, the fix is a rollback to the previous pointer.
Read the cache verdict. the affected route and read. This instantly tells you whether you're even reaching origin. A stale content complaint with a HIT is a cache problem, not a code problem, you'd waste an hour in the codebase otherwise. This step is second because it's nearly free and eliminates an entire failure family.
Classify: build time or runtime? Is the route wrong (renders as the wrong type, missing, wrong baked data) or does it fail at request time (500, timeout, bad live data)? Wrong becomes build log and Build Output. Fails becomes runtime log and traces. Getting this fork right is what separates a fifteen minute fix from an afternoon in the wrong pane.
Find the shape before the instance. If it's a runtime failure, go to the Observability dashboard before individual logs, is it this one route or the whole fleet, this region or global, 100% or 4%? The shape tells you whether you're chasing a code bug, a config divergence, a downstream dependency, or a load dependent effect. Only now, with the shape known, do you drop into a specific trace and its linked logs.

The logic of the order: steps 1, 2 are seconds and each can end the investigation; step 3 routes you to the correct toolset; step 4 stops you from reading random log lines by giving you the pattern first. Reversing this order, starting in the code, is the canonical junior mistake.

Localizing the fault, bisection strategies.

The recurring question is how do I cut this search space in half here? Vercel gives you unusually clean cut points because so much is immutable and pointer based.
Bisect across deployments. Every deployment is a frozen artifact you can point production at (or open its preview URL). If v50 is broken and v40 was fine, you don't read ten diffs, you binary search the deployments, opening each artifact's URL until you find the first bad one. Immutability makes this a reliable bisection: each artifact behaves identically every time you hit it.
Bisect the request path with the cache header. cleaves the whole problem into "before origin" vs "at origin." A HIT means the edge served it, your function never ran, so the bug is in cached content or invalidation. A MISS/dynamic response means you reached compute, now the fault is in the function or downstream. One header collapses half the possibility space.
Bisect with a trace. A distributed trace is itself a bisection of time: it shows you whether the latency lived in edge routing, cold start, function compute, or a downstream span. You don't guess where the 900ms went, the waterfall shows you, and you focus only on the fat segment.
Bisect across environments. When preview works and production doesn't, hold the code constant (potentially the identical artifact) and vary only configuration. Diff env vars per environment; the difference is the bug, or names it. This turns "somewhere in the app" into "in the delta between two config sets."
Bisect build vs runtime with a version marker. Surface the git SHA and env values the running app actually sees (via Vercel's system environment variables). If the live app reports a SHA or a value you didn't expect, you've localized to a promotion/config fault without touching application logic.

The hard bugs, the classic nightmares and how to corner each.

1. The stale cache after publish heisenbug. Content was updated, most users see the new version, some still see the old, and it "fixes itself" on refresh, which makes it feel intermittent and unreproducible. It isn't random: it's cache state varying by region/PoP and by ISR revalidation timing. Corner it by reading from multiple regions and repeated requests, the HIT/STALE/MISS pattern reveals whether invalidation propagated everywhere. The fix is almost always on demand revalidation (path or tag invalidation) rather than waiting on a time interval, and the bug is usually that the publish event never triggered that invalidation (L06).

2. The cross user cache leak. A per user route (dashboard, account page) accidentally becomes cacheable, a stray, a function that should have stayed dynamic, and now user A's cached response is served to user B. This is a security bug wearing a performance costume, and it's terrifying because it may only surface for the specific pair of a warm cache and a second user. Corner it by auditing which routes return cacheable headers and confirming that anything user specific returns a HIT proof response; the cache header on a route that should be private returning HIT is the smoking gun. This one you mitigate immediately (see below) before root causing.

3. The rollback that didn't roll back. Production breaks, you Instant Rollback to yesterday's known good deployment, and it's still broken, or breaks in a new way. The trap: rollback is an atomic pointer swap that restores code and build time variables only. Runtime environment variables reflect whatever is currently set, and downstream data/schema state is entirely outside the artifact. Corner it by explicitly checking what changed outside the deployment, a runtime env var edited since yesterday, a database migration, a third party change. The immutable artifact reverted perfectly; the mutable world around it did not (L07, L08).

4. The Fluid Compute shared state bug. Under the old one instance per request model, module level state was effectively per request. Under Fluid Compute a single instance serves many concurrent requests, so a variable you cache at module scope, or a client you mutate mid request, is now silently shared across simultaneous users. It passes every single request test and every local run, then corrupts data only under real concurrency. Corner it by treating any mutable state outside a request handler's own scope as suspect, and by reproducing under genuine concurrent load rather than sequential calls. The tell is a bug whose rate scales with traffic (L04).

5. The limit masquerading as a hang. A function that "sometimes just hangs" or returns an opaque error under certain inputs is often hitting a platform ceiling, wall clock duration on a slow downstream call, memory on a large payload, response size on a big export. It looks like an application bug because the symptom is generic. Corner it by checking the invocation against current platform limits for your plan (durations, memory, payload/response size all have ceilings that change and are regularly raised, check current docs) and correlating the failures with input size or downstream latency rather than code path (L10).

False trails, symptoms that point at the wrong cause.
"Vercel is slow" becomes blame the platform. Almost always it's a downstream call inside your function (database, third party API) that the trace will expose in one glance. The edge and function time are usually milliseconds; the fat trace segment is your dependency.
A MISS that looks like a caching bug. The first request to a region, or a request after eviction, is a legitimate MISS. Don't chase it as a misconfiguration until you've confirmed the route MISSes repeatedly, a one off cold MISS is the cache working normally.
"It broke after my deploy" becomes blame the code diff. Frequently the code is fine and the real change was a runtime environment variable edited around the same time, invisible in the git diff. Check config divergence before spelunking the diff.
Green build, wrong behavior becomes assume the build failed. A successful build can still produce the wrong output (wrong static/function split, stale baked data). The build log being green rules out build failure, not build correctness, inspect the actual output.
Intermittent errors becomes assume a heisenbug in the code. Under Fluid Compute, "intermittent" often means "concurrency dependent" or "cold start dependent," which is deterministic once you reproduce it under the right load shape. The randomness is in the traffic pattern, not the logic.
Speed Insights regression becomes assume a code regression. Field Web Vitals shift with user population and network conditions too; confirm the regression correlates with a deployment on the timeline before assuming the code changed.

When to stop debugging, mitigate first, preserve evidence.

The staff level judgment is knowing that root cause is a luxury and user impact is the emergency. Vercel is built for mitigate first because its safest action is nearly free: Instant Rollback is an atomic, seconds long pointer swap with no rebuild and zero downtime. That changes the calculus entirely, you almost never need to debug a live incident under pressure, because you can restore service first and investigate the frozen broken artifact at your leisure.

Stop root causing and stabilize when any of these are true:
Users are actively harmed and a known good deployment exists. Roll the production pointer back now. The broken artifact is immutable, it will still be there, byte identical, to debug afterward. Every minute spent root causing a live incident is a minute of user harm you could have ended with one pointer swap.
It's a data exposure bug (the cross user cache leak). Mitigate immediately, pull the leaky route out of cache or roll back, because the cost of continued exposure dwarfs the value of understanding it this instant.
The cause is downstream and outside your control. If a trace shows the fault is a third party or database issue, your job shifts from "fix" to "shield", serve stale ( / ), degrade gracefully, and stop trying to root cause someone else's outage in your logs.

Preserving evidence while you stabilize is what separates a clean mitigation from one that destroys the crime scene. Vercel makes this easy if you're deliberate:
The broken deployment is immutable, do not delete it. Note its deployment ID/URL before you roll away from it. You can open its preview URL and debug the exact failing artifact after service is restored; that's a luxury most platforms don't give you.
Capture the volatile stuff the artifact doesn't hold: the current runtime environment variable values, the headers you observed, a representative traceId, and the timeline of what deployed and what config changed when. These are the mutable facts that a rollback changes, if you don't record them first, the rollback erases your evidence of why it broke.
If you have a Drain configured, the logs and traces are already exported and safe in your external backend regardless of platform retention, which is exactly why you wire drains up on a calm day, not during the incident (see tools).

The discipline: restore the users, preserve the frozen artifact and the volatile context, then root cause against evidence instead of against a burning production system.

See also.
Tools, the instrument panel
Concepts ladder, the model these failures live in./serverless architecture/ index.md, the execution model underneath Vercel Functions./caching/ index.md, cache coherence reasoning beyond the edge./incident response/ index.md, mitigate first judgment and evidence preservation as a general discipline


Part 16. Tools.

Vercel: Tools.
The staff engineer's instrument panel for a Vercel deployment, what each surface tells you, how to read it under pressure, and what to wire up before the incident starts.

The thing to internalize first: on Vercel you rarely lack information, you lack the habit of looking in the right pane. The platform owns the entire request path from the client's TCP handshake to your function's return statement, so almost every question you'll ask has an authoritative answer somewhere on the dashboard or in a response header. The skill is knowing which instrument answers which question, and configuring the expensive ones (drains, Speed Insights, custom environments) before you need them. See concepts for the model these tools observe.

The toolbox at a glance.

Core tools, deeply.

The header, your cheapest, fastest oracle.

What it is: a response header Vercel sets on every request describing what the Edge Network did, HIT (served from cache, no origin round trip), MISS (reached origin), STALE (served a cached copy while revalidating in the background), and related states. It is free, always present, and requires zero setup.

How a staff engineer actually uses it: not by clicking around a dashboard but by hitting the route directly, a against the production URL, or the Network tab's response headers in devtools, and reading the cache verdict before forming any theory. Half of all "Vercel is slow" and "my content is stale" reports collapse the moment you see the header: a MISS on a route you thought was static means the build didn't produce a static file (go to build output); a HIT serving old content means the cache hasn't been invalidated (go to ISR revalidation); a STALE is usually working as designed. You compare the header across regions and across a few repeated requests to distinguish a cold first request MISS from a route that never caches.

Power move: hit the same route twice in quick succession and watch the header transition. MISS then HIT is a healthy cacheable route warming up. MISS then MISS means the route is genuinely uncacheable, now the question is why (missing/blocking, a, a dynamic function that never opted in), and you've cut the search space enormously without opening a single dashboard.

Blind spot: it tells you what the edge did, not why. It won't show you the logic your function chose, the downstream call that made the origin slow, or whether a MISS was caused by eviction versus a first ever request. It's the entry point to an investigation, never the conclusion. See L05.

The vercel CLI, the whole platform, scriptable.

What it is: the command line interface that mirrors the dashboard against the same API, it can create deployments, run the platform build locally, stream logs, manage environment variables, promote a deployment to production, and roll back.

How a staff engineer actually uses it: as the fast path and the reproducible path. When the dashboard is three clicks and a page load away from an answer, an inspect or logs command is one line. More importantly, anything you'll want to do again, seeding env vars across environments, wiring a promote/rollback into a runbook, reproducing a broken production build on your laptop, belongs in the CLI because it's scriptable and diffable. The tutorial uses it to deploy; you use it to encode operational procedures so a 3am rollback is a known command, not an improvised dashboard hunt.

Power move: reproduce the exact production build locally instead of guessing why CI differs, the CLI's local dev/build path runs the same Build Output contract the platform runs, so "works on my machine, breaks on Vercel" becomes debuggable on your machine. Exact subcommands and flags change; check current Vercel CLI docs rather than trusting memory.

Blind spot: the CLI is a control and inspection surface, not an analytics one. It won't give you the aggregate latency distributions, Web Vitals, or trace waterfalls that live in the Observability dashboard. For "which route regressed across the whole fleet," you want the dashboard, not a terminal.

Build logs vs. runtime logs, two different crime scenes.

What they are: build logs capture the pipeline that turns your commit into a deployment (install, framework build, Build Output generation). Runtime logs capture stdout/stderr from a function per invocation, after the deploy is live.

How a staff engineer actually uses them: by refusing to confuse the two. A route that renders wrong, caches wrong, or is missing entirely is almost always a build time decision, read the build log to see what the framework emitted. A route that exists but 500s, times out, or returns bad data at request time is a runtime problem, read the runtime log for that invocation. Reaching for the wrong log is the single most common way engineers burn twenty minutes going nowhere. The staff move is to first classify the failure as build time or runtime (rung 3's static vs function split is exactly this axis), then open the matching log.

Power move: when a route behaves differently in preview than production, diff the two build logs. Because every deployment is immutable and content addressed, the build log is a permanent record of exactly how that artifact was produced, the divergence (a different dependency version, an env var present at build in one environment and not the other) is usually visible by comparison.

Blind spot: logs are per invocation and unaggregated. They'll tell you this one request failed, but not that 4% of requests to this route have failed since Tuesday. For rates and trends you need Observability. And build time secrets are encrypted and never printed, you cannot confirm a value from a log, only its presence or absence.

The Observability dashboard + distributed traces, from "something's wrong" to "here's where".

What they are: the Observability dashboard gives queryable traffic, error, and latency data across functions and environments. Distributed traces automatically stamp every function invocation with traceId and spanId, linking each log line to the trace it belongs to, Vercel can do this without you instrumenting anything because it controls the full request path.

How a staff engineer actually uses them: top down. You start at the dashboard to find the shape of the problem, which route, which region, what error rate, what latency percentile moved, then drop into a specific trace to see where the time or failure lives in the request path (edge, function cold start, downstream call). This is the opposite of the log first instinct, and it's faster: the dashboard tells you where to point the microscope so you're not reading random log lines hoping to spot a pattern.

Power move: pivot from an aggregate latency spike straight into a representative slow trace, then from that trace's traceId into the exact runtime log lines for that invocation. Because the linkage is automatic, you traverse aggregate becomes trace becomes log in seconds instead of manually correlating timestamps across tools. See L09.

Blind spot: the dashboard sees Vercel's slice of the world. A trace can show you that your function spent 900ms in a downstream database call, but it cannot see inside that database. The moment the fault is past your function's boundary, Vercel's tracing points at the door but can't open it, that's where your own downstream instrumentation (exported via drains) takes over.

Speed Insights & Web Analytics, the field, not the lab.

What they are: Speed Insights captures real user Web Vitals (LCP, INP, CLS.) from actual browser sessions; Web Analytics provides privacy friendly page view and event data.

How a staff engineer actually uses them: as the reality check against synthetic benchmarks. Lab tools (Lighthouse on your fast laptop) routinely disagree with what a user on a mid tier phone over spotty mobile data experiences. When a stakeholder says "the site feels slow," Speed Insights field data is the arbiter, it segments by route and often by device/geography so you can tell a real regression from a vibe. Web Analytics lets you correlate a behavior change with a deploy by lining the traffic timeline up against your deployment history.

Power move: correlate a Web Vitals regression against the deployment timeline. Because deployments are immutable and timestamped, "INP got worse" plus "this deployment went live at that moment" is often the entire root cause diagnosis before you've read a line of code.

Blind spot: these are sampled, real user, aggregate signals, they tell you that users are hurting and roughly where, not the deterministic why of a single request. They can't reproduce a bug; they point you at which route to go reproduce it on.

Vercel Drains, when the platform's walls are too small.

What it is: the unified export mechanism (introduced late 2025, superseding the older Log Drains) that streams logs, traces, Speed Insights metrics, and Web Analytics events out to external destinations, custom HTTP endpoints and integrations for Datadog, Honeycomb, Grafana, New Relic, and others. The trace data is OpenTelemetry compatible.

How a staff engineer actually uses it: to escape two limits, retention (platform history is finite; your SIEM or observability backend keeps more) and correlation (your Vercel functions are one hop in a larger system, and you need their signals sitting next to your database, queue, and downstream service telemetry in one place). Drains are the seam between "Vercel's view of the request" and "your organization's view of the whole system."

Power move: send OpenTelemetry compatible traces into the same backend that receives your downstream services' spans, so a single trace stitches the CDN edge, the Vercel function, and the database call it made into one waterfall, closing the blind spot every other tool on this list has.

Blind spot: a drain is only as good as its destination and its coverage, it exports what you configured, to a place you must maintain, with its own volume based cost. It doesn't retroactively capture what happened before you set it up, which is exactly why it belongs in the "configure before you need it" section below.

Choosing under pressure, which tool first.

"A page is serving stale content." Header first, always. the route and read. A HIT on old content is an invalidation problem becomes ISR revalidation (L06). Only if the header surprises you do you go deeper.

"A route is slow." Header first to rule out an unexpected MISS; if the cache verdict is expected, go to the Observability dashboard to see whether it's this route or everything, then into a representative trace to find where the latency lives. Logs last, and only for the specific slow invocation the trace points you at.

"The deploy is broken / a route renders wrong." This is build time until proven otherwise. Open the build log; if the log is clean but the output is wrong, inspect the Build Output  to see what the framework actually decided (L03).

"It works in preview but not production." Diff the two immutable artifacts: compare build logs, then compare environment variables per environment, especially the build time vs runtime split, the classic culprit (L07). Don't debug the code until you've ruled out configuration divergence.

Setup that pays rent, instrument before you need it.

The incident is not the time to add logging. These are the things a staff engineer wires up on a calm day so the tools above actually have data when the pager fires:
Turn on Speed Insights and Web Analytics before launch, not after the first "it feels slow" complaint. Field data is only useful if it was already collecting when the regression landed, you cannot retroactively measure a week you weren't watching.
Configure a Drain to your long term observability backend early. Platform retention is finite and drains capture nothing before they exist. Wiring it up while healthy means that when an incident spans Vercel and your downstream systems, the correlated trace is already there.
Adopt structured, greppable logging in your functions, consistent, machine parseable log lines (rather than ad hoc console.log prose) so that when you're in runtime logs at 3am, you can actually filter to the request that matters. Vercel enriches every line with traceId/spanId for free; make your content worth reading.
Emit a build/version marker your app can surface (Vercel provides system environment variables like the deployment URL and git commit SHA automatically). Being able to confirm "production is running commit X" in one glance turns rollback decisions from guesswork into fact.
Define custom environments (staging/QA) and their variable sets deliberately, up front if you're on a plan that supports them, retrofitting environment topology mid incident is how build time vs runtime surprises bite (L07).
Set up Deployment Protection on preview URLs before you share them, so access control isn't an afterthought the first time an external stakeholder needs a link (L08).
Rehearse the rollback path once, on purpose. Instant Rollback is an atomic pointer swap that takes seconds, but the muscle memory of which command and what it does and doesn't restore (code and build time vars revert; runtime vars don't) is something you want to have practiced before a real incident.

Exact CLI flags, dashboard layouts, header states, and plan level availability all change, treat the current Vercel docs as the source of truth for syntax, and this page as the source of truth for judgment.

See also: concepts ladder debugging playbook dictionary.


Part 17. Dictionary.

Vercel, Frontend Cloud Platform: Dictionary.

Exhaustive, alphabetically sorted glossary of Vercel terms of art. Definitions reflect the platform state as of mid 2026; always cross check exact limits and pricing against the official docs.

A.

Active CPU pricing
The billing model introduced June 2025 for Fluid Compute. You are charged only for the wall clock milliseconds during which your code is actively executing on a vCPU, I/O wait time (database calls, fetch, etc.) is free. Pricing is expressed in vCPU hours; check current docs for the exact rate. Contrast with Provisioned memory, which is billed separately and continuously.

Alias
A human readable URL (e.g., or a custom domain) that is pointed at a specific deployment. Aliases are what make a deployment reachable; the underlying deployment URL (a unique URL) never changes. Promoting or rolling back a deployment is mechanically just reassigning aliases.

Atomic swap
The mechanism by which Vercel redirects all traffic from one deployment to another without downtime. When a new production deployment succeeds, Vercel atomically reassigns all production aliases to the new deployment in a single operation, so no request sees a partial state.

B.

Background task
Work that continues executing after the HTTP response has been sent to the client. In Vercel Functions you schedule background tasks via, which registers a Promise that the runtime must settle before the function instance is torn down. Useful for logging, cache warming, or fire and forget analytics.

Build logs
The streamed console output produced during the build phase of a deployment, framework install, compilation, and static generation steps. Viewable in the Vercel dashboard under the deployment detail page and separately from Runtime logs.

Build Output API
A file system based specification (the directory layout) that defines how any framework or tool can produce deployable artifacts for Vercel. A conforming build tool emits static files, function bundles, edge middleware config, prerender configs, and route definitions in a standard structure; Vercel then ingests and deploys that structure without needing to know which framework produced it. This decouples framework authors from Vercel specific SDK dependencies.

Build time variable
An environment variable that is inlined into the static build output at compile time (e.g., prefixed NEXT PUBLIC in Next.js). Unlike runtime variables, build time variables are baked into JavaScript bundles and cannot be changed without rebuilding. Exposing secrets as build time variables is a security risk.

Bytecode caching
A Fluid Compute optimization that pre compiles function source code to V8 bytecode and caches it between invocations. This dramatically reduces the CPU time spent parsing and compiling JavaScript on each cold start, making subsequent executions faster and cheaper under Active CPU pricing.

C.

Cache Control
The standard HTTP response header that instructs both browsers and Vercel's CDN how to cache a response. Key directives relevant to Vercel: (time an edge cache may serve the response), (grace window to serve stale content while revalidating), and (disable caching entirely). Vercel's edge reads to determine HIT/MISS/STALE behavior.

Cache HIT / MISS / STALE
The three cache states reported by Vercel's CDN in the response header. HIT: the response was served from the edge cache without hitting the origin. MISS: no cached entry existed; the request was forwarded to the origin and the response was cached for future requests. STALE: a cached entry existed but had expired; the stale response was served immediately while a background revalidation fetched a fresh copy (stale while revalidate pattern).

Cache tag
A string label attached to one or more cached responses (via the response header or framework APIs like Next.js revalidateTag). Cache tags enable on demand revalidation: a single API call that names a tag purges all cached responses bearing that tag simultaneously, regardless of their individual TTLs. Useful for content driven invalidation (e.g., purge all pages related to a specific blog post).

CDN (Content Delivery Network)
Vercel's globally distributed network of Points of Presence (PoPs) that serve static assets and cached responses to users from the nearest location. Vercel operates its own CDN layer rather than relying on a third party provider, allowing tight integration between caching behavior, deployment aliases, and function execution.

Cold start
The latency overhead incurred when a new function instance must be initialized, downloading the code bundle, starting the runtime process, and executing module level initialization, before the first request can be handled. Fluid Compute reduces cold starts through concurrent execution (fewer new instances needed), bytecode caching (faster initialization), and optionally pre warmed instances on paid plans.

Concurrent execution
A Fluid Compute capability (Node.js and Python runtimes) that allows a single function instance to handle multiple in flight requests simultaneously rather than routing each request to its own isolated instance. This increases resource efficiency and dramatically reduces the number of cold starts under bursty traffic, because existing warm instances absorb new requests rather than spawning fresh ones.

Custom domain
A user owned domain name (e.g., www.mycompany.com) assigned to a Vercel project. Vercel provisions TLS certificates automatically via Let's Encrypt. The domain can be delegated to Vercel's nameservers or configured with CNAME/A records pointing to Vercel's infrastructure.

Custom environment
A named deployment environment beyond the built in Production and Preview environments (e.g., "staging", "QA"). Available on Pro and Enterprise plans. Custom environments support their own branch tracking rules, environment variables, and deployment protection settings, enabling workflow stages beyond a single preview/production split.

D.

Deployment
A single immutable snapshot of your project, source code built, static assets uploaded, and functions packaged, served at a unique URL. Every push to a connected git repository creates a new deployment. Deployments are never mutated after creation; changes always produce a new deployment.

Deployment Protection
A set of access controls that restrict who can view a deployment's URL. Methods include Vercel Authentication (requires a Vercel account on the team), Password Protection, and Trusted IPs. Protection can be configured per environment and selectively bypassed via Deployment Protection Exceptions.

Deployment Protection Exceptions
A list of specific preview domains for which Deployment Protection is disabled, making those URLs publicly accessible. Removing a domain from the exceptions list re applies the project's protection settings.

Distributed trace
An end to end record of a request's journey across multiple services, represented as a tree of spans. Vercel automatically instruments requests with traceId and spanId headers and enriches runtime log entries with these identifiers so you can correlate logs to traces. Trace data can be exported via Vercel Drains in OpenTelemetry format.

DNS configuration
The process of linking a custom domain to a Vercel project via DNS records. Vercel supports two approaches: delegating the domain's nameservers to Vercel (recommended, enables full management including automatic apex/www redirect), or adding a CNAME record (for subdomains) or A record (for apex domains) to your existing DNS provider pointing to Vercel's infrastructure.

Durable storage
Persistent data stores that survive beyond the lifetime of individual function executions. On Vercel, durable storage is provided through Marketplace integrations (e.g., Neon for Postgres, Upstash for Redis) and Vercel's own Vercel Blob (object storage) and Edge Config (low latency global key value). Note: first party Vercel KV and Vercel Postgres were deprecated; use Marketplace equivalents.

E.

Edge Config
A Vercel managed global key value store designed for ultra low latency reads at the edge (typically sub 1ms, with 99th percentile reads under 10ms). Values are replicated across Vercel's edge network and read from the nearest PoP without a round trip to origin. Intended for feature flags, A/B test configuration, and other frequently read, infrequently updated data.

Edge Function (deprecated)
The former name for functions that ran on V8 isolates at CDN PoPs using a restricted Web API surface. As of June 2025, Edge Functions are deprecated. The underlying runtime (V8/Web APIs) now runs as a Vercel Function with the Edge Runtime. Migrate by using Vercel Functions with configuration.

Edge network
Vercel's globally distributed infrastructure layer, the CDN PoPs, routing layer, and compute nodes, that intercepts all requests to deployed projects. Requests are resolved at the nearest PoP, served from cache when possible, and forwarded to function compute only when needed.

Environment variable
A key value pair made available to build scripts or running functions, configured in Project Settings. Vercel scopes variables to one or more environments (Production, Preview, Development, or custom environments). Variables marked Secret are encrypted at rest and never visible in plaintext after creation.

F.

Fast origin transfer
An optimization on Vercel's network where cache misses are forwarded to the origin over Vercel's own backbone rather than the public internet, reducing latency for uncached responses. The request still reaches the origin function, but the network path is faster and more reliable.

Fluid Compute
Vercel's current serverless compute model, launched February 2025. It replaces the old one request per instance serverless model with concurrent execution (multiple requests per instance), reducing cold starts and enabling Active CPU pricing. Fluid Compute supports Node.js, Python, Edge Runtime, Bun, and Rust. Enable it per project via in vercel.json or vercel.ts.

Frontend cloud
Vercel's positioning term for a platform that combines CDN delivery, git integrated CI/CD, serverless/edge compute, observability, and storage primitives specifically optimized for frontend and full stack web applications, as opposed to general purpose cloud infrastructure (AWS, GCP). The "frontend cloud" abstracts away infrastructure management so developers focus on application code.

Function duration
The maximum wall clock time a Vercel Function is permitted to run before it is forcibly terminated. Limits vary by plan and runtime; check current docs for exact figures. Exceeding the limit produces a 504 Gateway Timeout. Long running work should be offloaded to background tasks or external queues.

G.

Git integration
Vercel's native connection to GitHub, GitLab, and Bitbucket that automatically triggers deployments on every push. A push to the Production branch creates a Production deployment; pushes to any other branch create Preview deployments. The integration also posts deployment status checks and preview URLs directly to pull/merge requests.

I.

Immutable build
A deployment artifact that is sealed at creation time and never modified. Vercel's deployment model is immutable by design: once a deployment URL is issued, its content is fixed. This guarantees reproducibility, safe rollbacks (re point aliases to any previous deployment), and auditability.

Incremental Static Regeneration (ISR)
A caching strategy that serves pre built (static) responses from the CDN while asynchronously regenerating them in the background when they become stale. ISR follows the stale while revalidate HTTP pattern: the first request after expiry receives the old cached page immediately; a background process rebuilds and stores a fresh version for subsequent requests. Supported natively in Next.js and other frameworks via Build Output API prerender configs.

Instant Rollback
A near zero downtime recovery mechanism that reassigns production aliases to a previously promoted deployment without rebuilding. Because deployments are immutable and their artifacts remain available, the rollback is a pure alias pointer swap, typically completing in seconds. Contrast with a full redeploy, which rebuilds from source.

M.

Monorepo
A single git repository containing multiple projects or packages. Vercel supports monorepos by allowing you to specify a Root Directory per project, so each sub project gets its own build, deployment lifecycle, and environment variables while sharing one repository.

N.

Node.js runtime
The primary Vercel Function runtime, offering the full Node.js API surface (file system, native modules, all npm packages, streaming). Node.js runtime functions support Fluid Compute with concurrent execution and are the recommended migration target from deprecated Edge Functions for workloads requiring full Node.js APIs.

O.

Observability
Vercel's umbrella product for understanding application behavior in production. It encompasses Runtime logs, Build logs, Speed Insights, Web Analytics, and Distributed traces, all accessible from the Vercel dashboard and exportable via Vercel Drains.

On demand revalidation
Programmatically purging a cached ISR page or data cache entry before its TTL expires. In Next.js this is done by calling revalidatePath (purge by URL) or revalidateTag (purge by cache tag) from a server action or API route. Vercel propagates the purge across its CDN PoPs.

OpenTelemetry
The open source observability standard for traces, metrics, and logs. Vercel exports distributed trace data in OpenTelemetry format via Vercel Drains, making it compatible with backends such as Datadog, Honeycomb, Grafana Tempo, and New Relic without vendor specific agents.

P.

Platform limits
Hard constraints imposed by Vercel on resource usage: function duration, payload size, concurrent executions, build duration, deployment size, and more. Limits vary by plan tier (Hobby, Pro, Enterprise). Always consult current docs for exact figures as they change with platform updates.

Preview deployment
A deployment created for every non production git branch push or pull request. Preview deployments receive a unique URL and are not assigned production aliases or custom domains. They can be shared with teammates and stakeholders for review before merging. Access is typically restricted by Deployment Protection (Vercel Authentication by default on Pro/Enterprise).

Production branch
The git branch (commonly main or master, configurable) whose pushes trigger Production deployments. Only one branch is designated the production branch per project at a time.

Production deployment
A deployment promoted to serve live user traffic on the project's custom domains and production alias. Created automatically when code is pushed to the Production branch, or manually by promoting any Preview deployment.

Project
The top level organizational unit in Vercel. A project maps to a single deployable application and contains its git connection, environment variables, domains, deployment history, team membership, and settings. One git repository can contain multiple Vercel projects (monorepo pattern).

Promote deployment
The action of taking a Preview (or any previous) deployment and assigning it to production aliases, making it the live deployment. This triggers an atomic swap with no downtime. Available via the dashboard or CLI.

Provisioned memory
Under Fluid Compute's pricing model, the memory allocated to a function instance. It is billed at a low rate (a small fraction of Active CPU cost) continuously from when the first request begins until the last in flight request finishes. You pay for memory even during I/O wait; you pay for CPU only during active execution.

R.

React Server Components (RSC)
A React architecture where components render on the server and send serialized UI (not raw HTML) to the client, enabling fine grained server/client code splitting without client side JavaScript for server components. Vercel's infrastructure is optimized for RSC streaming: responses are streamed progressively rather than buffered, reducing Time to First Byte and improving perceived performance.

Region
A geographic location where Vercel Function compute runs (e.g., iad1 for US East, sfo1 for US West, cdg1 for Europe). By default, functions run in a single region close to your datastore. You can configure additional regions for latency sensitive workloads. Static assets and edge logic run globally across all CDN PoPs regardless of region setting.

Revalidation
The process of refreshing a stale cached resource, either time based (a TTL expiry triggers a background rebuild on next request) or on demand (an explicit API call purges and regenerates the resource). See ISR and On demand revalidation.

Routing Middleware (formerly Edge Middleware)
A Vercel infrastructure primitive that runs before the cache on every request, allowing you to rewrite, redirect, modify headers, or gate access before the response is served. As of mid 2025, it is powered by the unified Vercel Functions infrastructure (replacing the deprecated standalone Edge Middleware product), supports both the Edge Runtime and Node.js runtime, and participates in Fluid Compute. Configure in middleware.ts (Next.js) or the Build Output API.

Runtime logs
The real time console output emitted by Vercel Functions during request handling, console.log, errors, uncaught exceptions, and HTTP status codes. Visible in the Vercel dashboard and filterable by environment, log level, status code, and time range. Automatically enriched with traceId/spanId for correlation with distributed traces.

S.

Secret
A sensitive environment variable stored encrypted at rest in Vercel. After creation, the plaintext value is never displayed in the dashboard. Secrets are referenced in vercel.json with the syntax. Use secrets for API keys, database passwords, and other credentials.

Speed Insights
A Vercel observability feature that collects real user Core Web Vitals (LCP, CLS, INP, FCP, TTFB) from your visitors' browsers and surfaces them in the dashboard. Data is collected via a lightweight script. Helps identify performance regressions in production.

SSG (Static Site Generation)
A rendering strategy where all pages are pre built to static HTML at build time and served directly from the CDN with no per request server computation. SSG pages have the lowest possible TTFB and the highest cache hit rates. Dynamic data must be fetched client side or refreshed via ISR.

SSR (Server Side Rendering)
A rendering strategy where each request triggers a server side function that fetches data, renders HTML, and returns it to the client. SSR pages are always fresh but consume compute resources per request and have higher TTFB than cached responses. On Vercel, SSR is executed by Vercel Functions.

Stale while revalidate
An HTTP caching directive (also a pattern) that instructs caches to serve a stale cached response immediately while fetching a fresh copy in the background. Eliminates the latency spike of a cache miss for users at the cost of one request seeing slightly stale data. The foundational mechanism behind ISR.

Static asset
A file (HTML, CSS, JavaScript, image, font, etc.) that is identical for every request and served directly from Vercel's CDN without invoking any function. Static assets are uploaded to the CDN during deployment and served from the nearest PoP with very low latency. Vercel automatically sets long lived cache headers on hashed static assets (fingerprinted filenames).

Streaming
The technique of sending a response incrementally, flushing chunks to the client as they are produced rather than buffering the entire response. Vercel Functions support HTTP streaming, which is essential for React Server Components, AI token streaming, and large file downloads. Streaming reduces Time to First Byte for complex server rendered pages.

System environment variable
An environment variable automatically injected by Vercel into every build and function execution without user configuration. Examples include VERCEL ENV (production/preview/development), VERCEL URL (the deployment's unique URL), VERCEL REGION, and VERCEL GIT COMMIT SHA. Access them via process.env (Node.js) or the getEnv helper from.

T.

Time to First Byte (TTFB)
The duration from when a browser sends an HTTP request to when it receives the first byte of the response. A key Web Vital and a common Vercel optimization target. CDN cache HITs, streaming SSR, and edge execution all reduce TTFB compared to fully server rendered responses that must round trip to a distant origin.

traceId / spanId
Identifiers that uniquely identify a distributed trace (traceId) and a single unit of work within it (spanId). Vercel automatically propagates these values through the request lifecycle and injects them into runtime log lines, so a log entry can be clicked through to its full trace in the observability UI or an external backend.

V.

Vendor lock in
The degree to which an application depends on Vercel specific APIs, making migration to another platform difficult. Vercel has varying lock in levels by feature: static hosting and generic Node.js functions are portable; Build Output API artifacts are Vercel specific; ISR, Edge Config, Vercel Blob, and Vercel specific caching headers are proprietary. Mitigation strategies include using framework native APIs (Next.js cache APIs) rather than Vercel SDK calls directly, and using standard HTTP headers where possible.

Vercel Authentication
A Deployment Protection method that requires a visitor to be logged into a Vercel account that belongs to the project's team before they can access a deployment URL. The most common protection mode for Preview deployments on Pro/Enterprise plans. Can be bypassed for specific domains via Deployment Protection Exceptions or via shareable protection bypass links.

Vercel Blob
Vercel's managed object storage service for files, images, videos, and other binary assets. Blobs are stored durably and served via Vercel's CDN with globally unique URLs. Part of the Durable storage offering.

Vercel Drains
A data forwarding feature that streams logs, distributed traces, Web Analytics events, and Speed Insights metrics from Vercel to an external destination (custom HTTPS endpoint or native integrations with observability platforms). Trace data is exported in OpenTelemetry format. Drains enable teams to consolidate Vercel telemetry into their existing observability stack.

Vercel Function
The current unified name for serverless compute on Vercel (as of 2025). A Vercel Function is a server side handler, written in Node.js, Python, Bun, Rust, or the Edge Runtime, that executes on demand per request (or concurrently under Fluid Compute). Previously called "Serverless Functions" (Node.js) and "Edge Functions" (V8 isolates); both now fall under the Vercel Functions umbrella. Functions can run before the cache (Routing Middleware) or after the cache (standard function execution).

Vercel Routing Middleware
See Routing Middleware.

W.

waitUntil
A method on the RequestContext object  that registers a Promise to keep the function instance alive after the HTTP response has been sent. The registered work runs as a background task and must complete before the instance is eligible for teardown. Billed under Active CPU pricing for the duration of the background work.

Web Analytics
A Vercel observability feature that tracks page views, unique visitors, and custom events from your deployed applications without cookies or PII collection. Data is collected server side (from request headers) rather than via client side JavaScript where possible. Exportable via Vercel Drains.

Web Vitals
Google's set of user experience metrics that measure loading (LCP, Largest Contentful Paint), interactivity (INP, Interaction to Next Paint), and visual stability (CLS, Cumulative Layout Shift), plus supporting metrics (FCP, TTFB). Vercel's Speed Insights product collects and surfaces Web Vitals from real users in production.

Always verify exact limits, pricing rates, and feature availability in the Vercel documentation, these change frequently.
