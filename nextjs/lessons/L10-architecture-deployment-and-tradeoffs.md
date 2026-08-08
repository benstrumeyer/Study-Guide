# Architecting and Deploying for Production
> **System ownership**: The reader can design, defend, and operate the full Next.js rendering and caching model as a coherent system — and know when to reach for something else.

**Tier:** Master  ·  **Lesson handle:** Produce an architecture decision record (ADR) for a non-trivial app: router choice, rendering/caching strategy per major route, deployment target and its cache implications, auth approach, and the top three risks with mitigations. Defend each decision against a plausible alternative.

---

## Intuition

Think of a Next.js production app the way a civil engineer thinks of a bridge. A bridge is not just steel — it is a system of forces in balance: tension, compression, load distribution, expansion joints. Every piece was chosen not for its own sake but because of how it interacts with every other piece under real conditions.

A Next.js app is the same kind of system. The rendering mode on a route is not an isolated decision — it determines which cache layer serves that route, which in turn determines how a mutation must invalidate it, which in turn determines what your deployment target must support, which in turn determines whether your auth layer can run at the edge or must live in a Node.js process. Pull one wire and the tension changes everywhere else.

Most engineers who "know Next.js" have learned the individual pieces — Server Components, Server Actions, route handlers, ISR — in isolation. They can answer "how does ISR work?" but cannot answer "should route X use ISR or PPR, given that we deploy to Docker with three replicas and revalidation is triggered by a webhook?" That second question is system thinking. This lesson teaches you to think that way, and to produce a document — an Architecture Decision Record — that proves you can.

---

## What's actually happening

### The rendering-cache-deployment triangle

Every route in your app sits at the intersection of three constraints:

**Rendering mode** determines when HTML is produced: at build time (static), on every request (dynamic), at some combination (PPR), or after the first request (ISR). The choice is made by whether the route opts into dynamic APIs (`cookies()`, `headers()`, `searchParams`) and by your `revalidate` export or `fetch` cache settings.

**Cache layer** determines where that HTML (or the data behind it) is stored and who serves it. There are several distinct layers, each with its own TTL and invalidation mechanism: the in-memory Data Cache per Next.js process, the file-system cache (ISR artifacts on disk), a CDN in front of your origin (edge cache), and optionally a shared external cache like Redis that multiple instances share. These layers are not interchangeable.

**Deployment target** determines which of those cache layers you actually get. This is the piece most teams underestimate:

- **Vercel** manages all layers for you. ISR pages are distributed across a global CDN, revalidation propagates across nodes, `cacheHandlers` wires into Vercel's infrastructure, and the edge runtime is a first-class citizen. PPR (Partial Prerendering) works because Vercel's infrastructure can serve the static shell from cache while streaming the dynamic shell in the same request.
- **Self-hosted Node.js / Docker** gives you a single `next start` process. Every Next.js feature *functions* — Server Components, ISR, PPR, Server Actions, `after()` — but ISR artifacts are written to the local file system, which means they are per-instance. With three Docker replicas, each builds its own ISR cache independently. A CDN you add yourself caches at the edge, but you must configure cache-control headers and invalidation manually.
- **Docker with a shared cache handler** (Redis via `cacheHandlers` in `next.config`) is the correct self-hosted answer for multi-instance deployments. All instances read and write ISR artifacts and Data Cache entries from a shared store so revalidation fires once and propagates everywhere. The `@neshca/cache-handler` library and the official `examples/cache-handler-redis` in the Next.js repo are the reference implementations (check current Next.js docs for the exact `cacheHandlers` API, as the config key changed between versions).

### The `output: "standalone"` build

When you set `output: "standalone"` in `next.config`, the build emits a `.next/standalone` directory that contains only the files needed to run: the compiled server, a minimal `server.js` entry point, and a pruned copy of `node_modules` with only production dependencies. You do not ship your full workspace `node_modules`. A multi-stage Dockerfile can produce an image that is roughly 150–250 MB instead of several gigabytes. This is the only sensible path for containerized production.

```js
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: 'standalone',
};
module.exports = nextConfig;
```

The resulting Dockerfile pattern:

```dockerfile
FROM node:22-alpine AS deps
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN corepack enable && pnpm install --frozen-lockfile

FROM node:22-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN pnpm build

FROM node:22-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
# non-root user for security
RUN addgroup -S nextjs && adduser -S nextjs -G nextjs
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public
USER nextjs
EXPOSE 3000
CMD ["node", "server.js"]
```

### App Router vs Pages Router: the architectural fork

As of 2026, the App Router is the default and receives all new investment from the Vercel team. The Pages Router is maintained but is not receiving new architectural features. For new projects, the choice is straightforward: App Router.

The harder question is migration. Next.js explicitly supports coexistence: `app/` and `pages/` directories can both exist in the same project. But this coexistence comes with a meaningful caveat — **when a user navigates from an App Router page to a Pages Router page, Next.js treats them as separate applications and must reload the full JavaScript bundle**. This creates a visible performance cliff and breaks the seamless navigation model. The migration strategy that minimizes this is to pick a seam (typically a subdirectory or a feature area) and move entire sections at once rather than interleaving App and Pages routes for the same user journey.

Signals that an org should stay on Pages Router longer:
- The app uses `getServerSideProps` in dozens of routes with complex per-request logic that does not map cleanly to Server Components.
- The team is small and the migration cost exceeds the near-term benefit.
- Heavy use of `next/legacy/image` or other APIs that have breaking changes in App Router.

Signals to migrate now:
- New feature work is starting — build new features in App Router while leaving existing Pages Router routes in place.
- Performance is a priority — the client bundle reduction from RSC is measurable.
- The team has already internalized the server/client boundary (L2 of this curriculum).

### Auth architecture

Authentication in Next.js App Router has a well-defined layered model. The critical lesson from 2025 is that **middleware alone is not sufficient for auth**. A critical vulnerability (CVE-2025-29927, patched in Next.js 15.2.3 and earlier patch releases) demonstrated that the `x-middleware-subrequest` header could bypass middleware checks entirely. Even after patching, the architectural lesson holds: middleware is a thin, fast gate — it is not the authorization layer.

The correct model is defense in depth with three layers:

**Layer 1 — Middleware (edge gate).** Check for the presence of a session cookie or JWT. If absent, redirect to `/login`. This is fast and runs at the edge, but it is only a UX redirect, not a security gate. Never make data access decisions here.

**Layer 2 — Data Access Layer (server-side enforcement).** Every server function — Server Components, Server Actions, route handlers — that touches protected data must call an auth check before doing anything. A centralized `getSession()` or `requireUser()` function that throws or redirects if the session is invalid. This is the real security layer.

**Layer 3 — Database/ORM row-level security.** For sensitive multi-tenant data, the database itself enforces access. This is the defense-in-depth layer that survives any application bug.

```mermaid
flowchart TD
    A["Request arrives"] --> B["Layer 1: Middleware<br/>(session cookie present?)"]
    B -->|No| C["Redirect to /login"]
    B -->|Yes| D["Layer 2: Data Access Layer<br/>requireUser() validates the session"]
    D -->|Invalid or expired| C
    D -->|Valid| E["Layer 3: DB / ORM row-level security<br/>(scoped to the owning user)"]
    E --> F["Protected data returned"]
```
*Each layer catches what the one before it cannot — a cookie's presence is not a valid session, and a valid session does not by itself prove ownership of the row.*

**Session storage choice** is a classic architectural trade-off:

| | JWT (stateless) | Database session (stateful) |
|---|---|---|
| Scalability | Horizontal by default — no DB lookup per request | Requires fast session store (Redis) at scale |
| Revocability | Cannot revoke before expiry | Revoke immediately — "sign out everywhere" |
| Edge compatibility | Works in Edge Runtime | Requires network call to session store |
| Complexity | Simple to issue; complex to rotate keys | Simple to revoke; requires session store infra |

For most apps, a **short-lived JWT (15 min) plus a long-lived refresh token stored in an HttpOnly cookie** is the pragmatic choice. The refresh token is validated against a database; the JWT is validated locally. This gives you near-instant revocation (on next refresh) with edge-compatible validation for most requests.

Auth libraries worth knowing: **NextAuth.js / Auth.js** (the most adopted, now framework-agnostic as Auth.js), **Clerk** (fully managed, easiest DX), **WorkOS** (enterprise SSO). Check current docs for version compatibility with App Router — Auth.js in particular went through a major version transition.

### Structuring a large codebase

The default Next.js project structure scales poorly past a few dozen files. The pattern that survives growth is **feature colocation**:

```
app/
  (marketing)/          # route group, no URL segment
    page.tsx
    layout.tsx
  dashboard/
    page.tsx
    layout.tsx
  api/
    webhooks/
      stripe/
        route.ts

src/
  features/
    billing/
      actions.ts        # Server Actions for billing
      components/       # UI components
      hooks/            # client hooks
      lib/              # pure business logic
      types.ts
    users/
      actions.ts
      components/
      lib/
      types.ts
  lib/
    db.ts               # single Prisma/Drizzle client
    auth.ts             # centralized getSession()
    cache.ts            # tag constants + revalidation helpers
  components/
    ui/                 # design system primitives only
```

The key discipline: **route files (`page.tsx`, `layout.tsx`, `route.ts`) are thin orchestrators**. They import from `src/features/`, they do not contain business logic. This keeps the `app/` directory a routing map and keeps your features independently testable.

For very large apps (multiple teams), a **monorepo with Turborepo** is the right move. Each domain becomes a package (`packages/billing`, `packages/users`) that the Next.js app imports. Shared UI lives in `packages/ui`. This enforces the boundary at the module level rather than by convention.

### Observability, error boundaries, and rollback

A production Next.js app needs three observability pillars:

**Error boundaries.** React error boundaries (`error.tsx` files in App Router) catch rendering errors in a subtree and show a fallback UI. Place them at every major layout boundary, not just the root. A billing error should not kill the dashboard navigation. `global-error.tsx` catches errors in the root layout.

**Structured logging.** In a Node.js deployment, pipe `console.error` output to a log aggregator (Datadog, Axiom, Grafana Loki). Tag log lines with request IDs. For Vercel, Function logs are available in the dashboard and can be streamed to external sinks via Log Drains.

**Distributed tracing.** Instrument Server Components and Server Actions with OpenTelemetry. Next.js has built-in OpenTelemetry support — see the `instrumentation.ts` file convention. Trace IDs let you correlate a user-visible error with the exact server-side span where it originated.

**Rollback strategy.** The safest rollback is a deployment platform feature (Vercel instant rollback, or your container orchestrator's rollout undo). But cache is the hidden hazard: if you deploy new code that changes a cache key format or revalidates differently, rolling back the code does not roll back cached data. The mitigation is to treat cache keys as versioned — prefix them with a deploy hash or a config version string — so old and new code never share the same cache entries.

### When Next.js is the wrong tool

This is a question that senior engineers answer honestly and junior engineers avoid. Next.js is the right default for a wide range of apps, but it is not universal.

**Reach for Astro instead if:** the product is primarily content (marketing site, documentation, blog) with minimal interactivity. Astro ships zero JavaScript by default and can island-hydrate specific interactive components. Its build output is purely static HTML where Next.js would add a JS runtime.

**Reach for Remix / React Router v7 instead if:** the app is deeply form-driven and mutation-heavy (think a CRM or an internal tool), the team wants a simpler mental model for loaders and actions without the RSC paradigm, or routing flexibility is a constraint (Remix's nested routing model is more flexible than App Router's folder structure for complex hierarchies).

**Reach for SvelteKit instead if:** the team is not committed to React, bundle size is the primary optimization target, or the team finds Svelte's reactivity model a better fit for the problem domain.

**Stay with Next.js if:** you need the full spectrum from static marketing pages to authenticated dynamic dashboards in one framework, the team already has React expertise, you want the largest community and ecosystem, or you need enterprise deployment flexibility (Vercel, Docker, cloud functions).

**Consider not using a meta-framework at all if:** you are building a pure API service (use Express or Hono directly), a native mobile app backend (use a dedicated API layer), or a heavily real-time system (WebSocket-heavy apps push against Next.js's request/response model — consider a separate WebSocket server alongside Next.js).

---

## The workflow (copy this)

Use this procedure whenever you are starting a non-trivial Next.js project or auditing an existing one. The output is an Architecture Decision Record.

**1. Inventory your routes by traffic and freshness profile.**
List every major route (or route group). For each, answer: How often does the data change? How much does stale data cost? How much traffic does this route handle?

**2. Assign a rendering mode to each route.**
- Data never changes after publish → static (`force-static` or no dynamic APIs, no `revalidate`)
- Data changes infrequently, stale is acceptable for seconds to minutes → ISR (`revalidate: N`)
- Data changes unpredictably, driven by user actions → tag-based revalidation via `revalidateTag`
- Data must be per-request fresh, and static shell can be extracted → PPR (`experimental.ppr`)
- Data is always per-request and there is no useful static shell → dynamic (opt in via `dynamic = 'force-dynamic'` or use of dynamic APIs)

**3. Decide on your deployment target.**
Answer these questions in order:
- Do you have a strong reason not to use Vercel? (Cost at scale, compliance, existing infra commitment.) If no strong reason, Vercel is the path of least resistance for full feature parity.
- If self-hosting: single instance or multiple? Single instance uses the file-system cache fine. Multiple instances require a shared cache handler (Redis).
- Is edge latency critical for your auth or API layer? If yes, evaluate Vercel Edge or Cloudflare Workers for those routes specifically.

**4. Design your cache tag taxonomy.**
List every data entity that routes display (e.g., `user`, `post`, `order`, `product`). Define tag names as constants. Define which mutations must call `revalidateTag` on which tags. This is the schema of your caching layer — treat it with the same care as a database schema.

**5. Design your auth layer.**
Choose JWT or database sessions (see trade-off table above). Define the three layers: middleware redirect, DAL enforcement, and DB-level controls if needed. Choose a library. Document which routes are public, authenticated, and admin-only in the ADR.

**6. Map the top three risks.**
For every architecture, there are at least three things that will bite you. Name them. Write a mitigation for each. This discipline is what separates an ADR from a wish list.

**7. Write the ADR.**
Use the skeleton in the next section. The document does not need to be long — it needs to be precise and defensible.

---

## Produce the artifact

Fill in this ADR skeleton for your app. The example fills it in for a hypothetical SaaS product called **Streamline** — a project management tool with a public marketing site, an authenticated dashboard, and a public-facing team page.

---

```markdown
# ADR-001: Next.js Architecture — Streamline

**Date:** 2025-09-01  
**Status:** Accepted  
**Decided by:** [names]

---

## Context

Streamline is a project management SaaS with three major areas:
1. Marketing site (/, /pricing, /blog) — public, SEO-critical
2. Authenticated dashboard (/dashboard, /projects/[id], /settings) — per-user data
3. Public team pages (/team/[slug]) — public, updated when team edits profile

The team is three engineers, familiar with React, new to App Router. We deploy to AWS ECS (Docker containers), two replicas behind an ALB, with CloudFront as CDN.

---

## Decision 1: Router choice

**Decision:** App Router only. No Pages Router.

**Rationale:** New project, no legacy code. App Router gives us RSC (smaller client bundle for the dashboard), nested layouts (shared sidebar without prop drilling), and Server Actions (mutations without a separate API layer). The team will learn RSC patterns once, correctly, rather than learn Pages Router and then re-learn.

**Alternative considered:** Pages Router. Rejected because it receives no new feature investment and would require a migration within 12–18 months.

**Migration path:** N/A — greenfield.

---

## Decision 2: Rendering and caching per route group

| Route | Mode | Rationale |
|---|---|---|
| `/` (home) | Static (`force-static`) | Never changes between deploys. Rebuild on deploy. |
| `/pricing` | Static | Same as above. |
| `/blog/[slug]` | ISR, `revalidate: 3600` | Posts update infrequently. 1-hour stale is acceptable. Tagged `['blog', 'post-{slug}']` for on-demand invalidation when a post is published. |
| `/team/[slug]` | ISR, tag-based | Tagged `['team', 'team-{slug}']`. Revalidated by Server Action when team saves profile. Short revalidate fallback (300s) for safety. |
| `/dashboard` | Dynamic (PPR when stable) | Dashboard shell (nav, sidebar) is static; project list is user-specific. Will adopt PPR once the feature is stable in our Next.js version. Until then, force-dynamic. |
| `/projects/[id]` | Dynamic | Per-user, per-project. Always fresh. |
| `/settings` | Dynamic | Per-user. Always fresh. |

**Cache tag taxonomy:**
```
TAGS = {
  blog: 'blog',
  post: (slug) => `post-${slug}`,
  team: 'team',
  teamSlug: (slug) => `team-${slug}`,
}
```

Mutations (Server Actions) call `revalidateTag(TAGS.teamSlug(slug))` on team save, `revalidateTag(TAGS.post(slug))` on blog publish.

---

## Decision 3: Deployment target

**Decision:** Self-hosted Docker on AWS ECS, two replicas, `output: "standalone"`, with Redis (`@neshca/cache-handler` or `examples/cache-handler-redis` pattern) as the shared cache handler. CloudFront as CDN.

**Rationale:** Our AWS infra is already established; the compliance team requires data to stay in our AWS account. Vercel's data residency model does not meet our requirements. We have existing Redis (ElastiCache) for session storage, so the incremental cost of wiring it as a cache handler is low.

**Cache implications of self-hosting with two replicas:**
- Without a shared cache handler, each ECS task builds its ISR cache independently. CloudFront routes a user to task A; ISR fires on task A; task B still serves stale. With Redis as the shared handler, revalidation writes to Redis and all tasks read from it.
- ISR artifacts are not automatically distributed to CloudFront edges. We configure CloudFront to cache pages with `Cache-Control: s-maxage=3600, stale-while-revalidate=86400` headers for blog and team pages. Dynamic routes set `Cache-Control: private, no-store`.
- On rollback: cache keys are prefixed with `DEPLOY_ID` (injected at build time as an env var) so a rollback to the previous image automatically uses the previous cache namespace, avoiding stale/invalid cache poisoning.

**Alternative considered:** Vercel. Rejected due to compliance requirements. If those requirements were lifted, Vercel would be the preferred target — it eliminates the shared cache handler complexity and provides automatic CDN distribution of ISR pages.

---

## Decision 4: Auth architecture

**Decision:** JWT access token (15-minute TTL) + refresh token in `HttpOnly; Secure; SameSite=Lax` cookie, validated against a Redis-backed session store. Auth.js with a custom credentials adapter.

**Session flow:**
1. Login → server issues JWT (15 min) + refresh token (7 days, stored in DB).
2. JWT validated in middleware (presence check + signature) → redirect to `/login` if absent.
3. Every Server Component, Server Action, and route handler calls `requireUser()` from `src/lib/auth.ts`. This function validates the JWT; if expired, attempts a silent refresh via the refresh token.
4. "Sign out everywhere" → delete all refresh tokens for the user from DB. All JWTs expire within 15 minutes (acceptable window for our threat model).

**Why not database sessions?** We evaluated them. The refresh-token + JWT approach gives us 15-minute effective revocability without a DB lookup on every server component render — important because the dashboard renders many server components in parallel. The ElastiCache instance used for cache handler also stores refresh tokens.

**Alternative considered:** Clerk. Rejected because it adds a third-party dependency in the auth critical path and would require data to leave our AWS account for token validation. Acceptable for startups, not for our compliance posture.

**Middleware posture:** Middleware performs a JWT signature check only — it is a UX redirect, not an authorization gate. All actual authorization is in `requireUser()`. This is the lesson from CVE-2025-29927: never trust middleware alone.

---

## Top three risks and mitigations

**Risk 1: ISR cache divergence across ECS tasks before Redis wiring is complete.**
- Scenario: We launch without the Redis cache handler (to ship faster), planning to add it in the next sprint. Under load, different users see different versions of blog and team pages.
- Mitigation: Redis cache handler is a launch requirement, not a fast-follow. If we cannot wire it in time, we set `dynamic = 'force-dynamic'` on ISR routes (accepting the performance cost) until it is ready. We do not launch with a broken cache.

**Risk 2: JWT expiry causes cascade of refresh calls under a traffic spike.**
- Scenario: After a deploy, all JWTs issued before deploy expire within 15 minutes simultaneously. All active users hit the refresh endpoint at once.
- Mitigation: Issue JWTs with a jitter on the expiry (+/- 2 minutes). The refresh endpoint is behind a Redis rate limiter (per user, 1 refresh per 10 seconds). ElastiCache absorbs the read load; the DB is only hit for refresh token validation.

**Risk 3: CloudFront caches a dynamic route that should be private.**
- Scenario: A bug in a route handler emits incorrect `Cache-Control` headers. CloudFront caches a response that contains user-specific data and serves it to other users.
- Mitigation: CloudFront distribution has a default cache behavior that strips cookies and caches `GET` responses — we override this with a policy that passes `Authorization` and session cookies and does NOT cache responses unless the origin explicitly sets `s-maxage`. We write a integration test that fires a request to each dynamic route and asserts `Cache-Control: private, no-store` in the response headers. This test runs in CI on every PR.

---

## What we would do differently at 10x scale

- Move to a monorepo (Turborepo). Billing, users, and projects become packages with explicit dependency graphs.
- Evaluate PPR for the dashboard shell once it reaches stable status in our Next.js version, to eliminate the dynamic rendering cost on the nav and sidebar.
- Add OpenTelemetry tracing to all Server Actions and route handlers, correlated with CloudFront request IDs.
- Add a CDN purge step to the CI/CD pipeline so that on deploy, blog and marketing pages are immediately purged from CloudFront rather than waiting for `s-maxage` to expire.
```

---

## Pitfalls

**Pitfall 1: Treating middleware as the auth layer.**
The fix is architectural: middleware does a JWT presence/signature check for redirects. Every data access function calls `requireUser()` independently. They are different jobs.

**Pitfall 2: Running multiple instances without a shared cache handler.**
Symptom: Users on the same page see different data depending on which container handles their request, and revalidation appears to not work. Fix: wire a Redis-backed `cacheHandler` before launch. With the official `cacheHandlers` config (check current docs — the exact key has shifted across versions), all instances share one cache.

**Pitfall 3: Coexisting App Router and Pages Router across a user journey.**
If route A (App Router) links to route B (Pages Router), the full JS bundle reloads on navigation — visible as a hard page load. Fix: migrate entire user journeys together, not individual pages. Use route groups to stage the migration so users never cross the router boundary in normal use.

**Pitfall 4: Forgetting `output: "standalone"` results in a 10x larger Docker image.**
Without it, your Dockerfile either copies all of `node_modules` (enormous) or fails to run. Fix: always set `output: "standalone"` for containerized deployments. Copy `.next/standalone`, `.next/static`, and `public` into the runner stage — nothing else.

**Pitfall 5: Shipping ISR pages to CloudFront without a CDN purge step in CI/CD.**
A deploy that changes a blog layout will not be visible to users until the CloudFront TTL expires — which could be hours. Fix: add a CloudFront invalidation (`aws cloudfront create-invalidation --paths "/*"` or more targeted paths) as the last step of your deploy pipeline.

**Pitfall 6: Cache keys that do not include a deploy identifier.**
Rolling back a deployment does not roll back the cache. New code writes cache entries; rollback code reads them and may crash or display garbage. Fix: prefix all cache tags and keys with a `DEPLOY_ID` environment variable injected at build time.

**Pitfall 7: Choosing Next.js for a real-time app without a plan for WebSocket state.**
Next.js is a request/response framework. Server Components and Server Actions do not maintain persistent connections. Fix: add a separate WebSocket server (e.g., a lightweight Node.js service with Socket.io or a managed service like Ably/Pusher) alongside Next.js. Next.js handles the page shell and REST/action mutations; the WebSocket server pushes real-time events. This is a clean architectural seam.

**Pitfall 8: Migrating to App Router by converting files one at a time without a seam.**
Interleaved App and Pages routes within the same user journey produce the full-bundle-reload problem at every cross-router navigation. Fix: identify seams (auth boundary, subdomain, a distinct product area) and migrate entire sections atomically.

---

## Terms used

**ADR (Architecture Decision Record):** A short document that captures an architectural decision, its context, the alternatives considered, and the rationale for the choice. It is written at decision time and kept in the repo alongside the code.

**Cache tag taxonomy:** A planned, named set of cache tags that maps data entities to the tags applied to their fetch calls, and maps mutations to the `revalidateTag` calls they must make. The schema of your caching layer.

**Shared cache handler:** A Next.js plugin (configured via `cacheHandlers` in `next.config`) that replaces the default file-system ISR cache with a shared store (e.g., Redis). Required for multi-instance self-hosted deployments to ensure cache coherence.

**`output: "standalone"`:** A `next.config` option that instructs the build to emit a self-contained `.next/standalone` directory with minimal production dependencies, suitable for Docker without shipping `node_modules`.

**Data Access Layer (DAL):** A centralized module in the application (e.g., `src/lib/auth.ts`, `src/lib/db.ts`) that all data-fetching code calls. The DAL enforces auth checks before any data is read or written, ensuring no route can accidentally bypass authorization.

**Defense in depth:** A security principle where multiple independent layers each enforce a control, so no single layer failure is catastrophic. In Next.js auth: middleware redirect + DAL enforcement + DB-level row security.

**Route group:** An App Router directory wrapped in parentheses, e.g., `(marketing)/`. It does not appear in the URL path but groups routes for shared layouts and organizational clarity.

**Monorepo:** A single repository containing multiple related packages or apps. In Next.js, commonly structured with Turborepo: `apps/web` (the Next.js app) and `packages/ui`, `packages/billing`, etc. (shared domain code).

**CDN cache invalidation:** The act of explicitly telling a CDN to discard cached entries for given paths, forcing it to fetch fresh content from the origin. Necessary after a deploy when TTLs are longer than deploy frequency.

**Deploy ID prefixing:** The practice of including a unique deployment identifier in cache keys or tag names so that different versions of code never share cache entries — enabling safe rollbacks.

**PPR (Partial Prerendering):** A Next.js feature (introduced as experimental, check current stable status) that allows a page to have a static shell pre-generated at build time and a dynamic "hole" streamed per-request in the same HTTP response. Requires infrastructure that supports HTTP streaming.

**JWT (JSON Web Token):** A signed, self-contained token that encodes claims (e.g., user ID, role, expiry). Verified locally without a database lookup, making it edge-compatible. Cannot be revoked before expiry without a blocklist.

**Refresh token:** A long-lived, opaque token stored server-side that is used to issue new short-lived JWTs after they expire. Stored in an HttpOnly cookie; revocation is immediate by deleting the DB record.

**`HttpOnly` cookie:** A cookie flag that prevents JavaScript running in the browser from reading the cookie. Mitigates XSS-based session theft.

**CVE-2025-29927:** A CVSS 9.1 vulnerability in Next.js middleware (patched in 15.2.3 and corresponding earlier-branch patches) that allowed the `x-middleware-subrequest` header to bypass all middleware logic. The architectural lesson: middleware is not a security gate.

---

## Going deeper

**What to study next:**

- **Next.js official docs: Self-Hosting guide** — `nextjs.org/docs/app/guides/self-hosting`. The canonical reference for `cacheHandlers`, `output: "standalone"`, and what features need extra configuration outside Vercel.
- **OpenTelemetry in Next.js** — the `instrumentation.ts` convention and `@vercel/otel` package for distributed tracing across Server Components and Server Actions.
- **Turborepo** — `turbo.repo` docs for structuring a Next.js monorepo with shared packages, remote caching for builds, and pipeline dependency graphs.
- **Auth.js (NextAuth v5)** — the current major version, re-architected for App Router. The docs cover the session provider pattern, edge-compatible JWT validation, and database adapter setup.
- **React architecture beyond Next.js** — once you have owned a Next.js system end-to-end, the next horizon is understanding where the React team is taking Server Components independently of any framework. The React 19 docs and the React server components RFC are the primary sources.

**Bridge to what comes after this curriculum:**

This lesson is the capstone of the Next.js ladder. The natural next curriculum is **production system design** — not framework-specific, but cross-cutting: how to design a database schema that survives scale, how to model domain events that drive cache invalidation cleanly, how to instrument a distributed system for observability, and how to run a blameless post-mortem when caching goes wrong in production. The skills from this ladder — knowing precisely which layer served a response, designing a tag taxonomy, choosing rendering modes deliberately — transfer directly. You have learned to think in systems. That is the skill.
