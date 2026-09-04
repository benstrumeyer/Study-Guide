# Tools Knowledge Base

One file per tool we actually run. Each teaches the **class** the tool belongs to — the
alternatives named, what each is genuinely for, and the one axis that actually separates them —
then points at the concept guide in the `study-guides` workspace for the underlying theory.

**The split:** each `<topic>/` ladder in this repo teaches the *subject* as a 14-file ladder. These files
answer *which one to pick, and what will bite you*. Every pricing, limit and version claim below
was fetched from the vendor's own documentation on 2026-09-03/04 and cited in that file's Further
Reading — never asserted from memory, and where a page could not be fetched the cell says so
instead of guessing.

**House format**, following networking/decision-matrix.md:
comparison table with tools as columns and the distinguishing axis as the first row · a
definitions table where terms get confused · numbered *Gotchas & Mental Model Traps* · numbered
*Common Misconceptions* · cited *Further Reading*.

## Data & persistence

- [Neon](neon.md) — serverless Postgres · *vs Supabase, PlanetScale, Turso, CockroachDB, Xata, RDS*
  — axis: cold-start behaviour and whether a branch forks the **data**
- [Postgres job queues](postgres-job-queues.md) — `FOR UPDATE SKIP LOCKED` · *vs BullMQ, Sidekiq,
  pg-boss, Temporal, Inngest, Trigger.dev, SQS* — axis: whether the job shares a transaction with
  the data, which is the dual-write problem in disguise

## Identity, access & secrets

- [Clerk](clerk.md) — auth as a service · *vs Auth0, WorkOS, Supabase Auth, Stytch, Kinde,
  Keycloak, Ory* — axis: who owns the user table, and whether MFA is paywalled
- [Cloudflare Access](cloudflare-access.md) — zero trust · *vs Tailscale, Teleport, Pomerium, VPN*
  — axis: identity-aware proxy per **hostname** vs network-layer VPN per **network**
- [Bitwarden](bitwarden.md) — human secrets · *vs 1Password, KeePassXC, Proton Pass; and Vault,
  Doppler, Infisical for machine secrets* — axis: human secrets and machine secrets are different
  problems

## Money

- [Stripe](stripe.md) — payments · *vs Paddle, Lemon Squeezy, Polar, Adyen, Braintree* — axis:
  **merchant of record** — who legally owes the sales tax

## Content

- [Sanity](sanity.md) — headless CMS · *vs Contentful, Strapi, Payload, Directus, Storyblok,
  Prismic, TinaCMS* — axis: document store vs relational model, and dataset visibility

## Delivery & hosting

- [Cloudflare Workers](cloudflare-workers.md) — edge compute + static assets · *vs Vercel, Netlify,
  Deno Deploy, Lambda@Edge, Fastly* — axis: does the edge run your code or only cache it
- [Cloudflare R2](cloudflare-r2.md) — object storage · *vs S3, B2, Wasabi, GCS* — axis: **egress
  fees**, which is the entire reason it exists
- [Railway](railway.md) — application hosting · *vs Render, Fly.io, Heroku, ECS/Fargate, Cloud Run*
  — axis: container vs function, and whether a process stays warm
- [Astro](astro.md) — SSG / meta-framework · *vs Next.js, Nuxt, SvelteKit, Remix, Eleventy, Hugo,
  Qwik* — axis: default hydration posture — zero JS by default vs hydrate by default

## Communication

- [Resend](resend.md) — transactional email · *vs Postmark, SendGrid, Mailgun, SES, Loops, Brevo* —
  axis: who owns deliverability reputation, and whether transactional is separated from marketing

## Defence

- [Turnstile](turnstile.md) — bot mitigation · *vs reCAPTCHA, hCaptcha, Arkose, Friendly Captcha* —
  axis: where the signal comes from, and whether a human is ever asked to solve a puzzle

## Application frameworks

- [ASP.NET Core](aspnet-core.md) — *vs Express, Fastify, NestJS, Spring Boot, Quarkus, FastAPI,
  Rails, Go* — axis: the runtime concurrency model
- [Spring Boot](spring-boot.md) — the JVM landscape · *vs Quarkus, Micronaut, Helidon, Dropwizard,
  Jakarta EE* — axis: runtime vs compile-time dependency injection, which drives startup cost and
  native-image viability

## Observability & analytics

These three **compose** rather than compete — OTel instruments, Grafana stores and alerts, Better
Stack probes from outside your failure domain. Treating them as alternatives is the common error.

- [OpenTelemetry](opentelemetry.md) — instrumentation · *vs vendor agents, Prometheus clients,
  statsd* — axis: vendor-neutral instrumentation vs agent lock-in
- [Grafana Cloud](grafana-cloud.md) — metrics/logs/traces backend · *vs Datadog, New Relic,
  Honeycomb, Axiom, SigNoz* — axis: pricing model, which is what actually decides the bill
- [Better Stack](better-stack.md) — uptime + status page · *vs Pingdom, UptimeRobot, Checkly,
  Statuspage* — axis: black-box external probing vs white-box internal telemetry
- [PostHog](posthog.md) — product analytics · *vs Amplitude, Mixpanel, Heap, Plausible, Fathom,
  Matomo, GA4* — axis: autocapture vs explicit instrumentation, and data residency

## Testing

- [Playwright](playwright.md) — browser automation · *vs Cypress, Puppeteer, Selenium, WebdriverIO*
  — axis: how the driver talks to the browser, which explains every downstream difference

---

## Two classes with no concept guide yet

Both are legitimate `GAP` rows for
the guide backlog in the Paperstack `study-guides` workspace
under its graduation rule:

- **Bot mitigation** — nothing in the 280 covers it; [Turnstile](turnstile.md) points at
  `rate-limiting-and-quotas` as the nearest neighbour, which is not the same subject.
- **Spring** — only `java` exists. [Spring Boot](spring-boot.md) points there and says so.
