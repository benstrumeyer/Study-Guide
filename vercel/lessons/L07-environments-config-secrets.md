# Environments, Configuration, and Secrets

> **Config is part of the artifact**: understand which values are frozen at build time, which are read at runtime, and why that distinction is the source of most production config incidents.

**Tier:** Advanced  ·  **Lesson handle:** Configure variables that differ across production and preview, prove a build-time value is baked into the artifact while a runtime value is read live, and explain why a rollback restores old code but not necessarily old env vars.

---

## Intuition

Imagine you're printing a book. Before the press runs, the typesetter locks in every word on every page. Once it's printed, the text is frozen — you can't sneak in a correction after the fact without reprinting. That's what happens to your `NEXT_PUBLIC_API_URL` when Vercel builds your Next.js app: the build process reads the value, substitutes it directly into the JavaScript bundle, and the resulting artifact carries a hard-coded string. Changing the variable in the Vercel dashboard afterwards does nothing to that book. It's already been printed.

Now imagine the book has a companion website that the reader visits to get live pricing. The website looks up the current price from a database every time someone requests the page. Nobody printed the price into the book — the book just has an address. The price is always fresh because it's always fetched at the moment of the request. That's how server-side environment variables work: your function reads `process.env.DATABASE_URL` when it actually executes, so the value is whatever Vercel has stored right now, not whatever it had when you deployed.

The key insight: **Vercel's deployment model is immutable, but "immutable" applies to the code artifact, not to runtime configuration.** This asymmetry is the source of most config-related incidents teams hit in production. The goal of this lesson is to make that asymmetry legible so you can architect around it deliberately.

---

## What's actually happening

### The environment topology

Vercel organizes deployments into environments. Every project gets three by default:

**Production** is the environment that serves your live domain (e.g., `yourdomain.com`). Deployments are triggered by pushes to your production branch (typically `main` or `master`). There is exactly one active production deployment at any time — the one your domain points at.

**Preview** catches every other push and every pull request. Each preview deployment gets a unique generated URL (e.g., `my-project-git-feature-xyz-team.vercel.app`). Preview environments exist to let you test and share a branch before it lands in production without any risk to live traffic.

**Development** is not a deployed environment at all — it's the configuration scope that `vercel dev` and `vercel env pull` pull from. It represents the variables you want available when running locally.

**Custom Environments** (Pro plan: one; Enterprise: up to twelve) let you define named environments beyond this trinity. The canonical use case is a `staging` environment that tracks a `staging` branch, has its own domain, and carries its own set of variables distinct from both preview and production. Custom environments can be bound to branch rules that automatically assign any matching branch to that environment.

### How variables are scoped

When you create an environment variable in the Vercel dashboard, you choose which environments it applies to. You can check all three, or just one. This scoping is how you give production a real database URL while giving preview deployments a test database URL — same key name, different values, different scope.

When a build runs, Vercel injects the variables scoped to the triggering environment. A push to `main` gets production variables. A pull request gets preview variables. `vercel dev` gets development variables.

### The build-time / runtime split

This is the load-bearing distinction of the entire lesson.

**Build-time values** are consumed by the build process itself. The canonical example is Next.js's `NEXT_PUBLIC_*` prefix convention. When the Next.js compiler encounters `process.env.NEXT_PUBLIC_STRIPE_KEY` in your code, it performs a text substitution: the actual value of the variable is written directly into the compiled JavaScript bundle as a string literal. After the build, the variable name is gone — only its value remains, frozen in the artifact. This is what makes public client-side values possible: the browser has no way to read server-side environment variables, so they must be baked in before the code reaches the browser.

The consequences follow directly from this mechanism:
- Changing a build-time variable after a deploy has zero effect on that deployment.
- Two builds with different values of `NEXT_PUBLIC_API_URL` produce two different artifacts, even if every line of source code is identical.
- Build-time values are inherently part of the immutable artifact — they are as frozen as the JavaScript itself.

**Runtime values** are read when your function executes. A Vercel Function — whether Node.js, Python, Go, or any other supported runtime — can read `process.env.DATABASE_URL` inside its handler body. That call happens at request time, against the current state of Vercel's environment variable store. This means:
- You can update a runtime variable and the very next request to your function will see the new value, without a redeploy.
- The variable is never shipped to the browser or baked into any bundle.
- Server-side secrets belong here.

**The 64 KB ceiling**: The total size of all environment variable names and values combined is capped at 64 KB per deployment for standard runtimes (Node.js, Python, Go, Ruby, etc.). Edge Functions share this expanded limit as well. If you are embedding large blobs (like full PEM certificates or serialized configuration objects) into environment variables, watch this limit — check the current Vercel docs for exact figures as they have been updated before.

### System / automatic environment variables

Vercel injects a set of variables into every deployment automatically, without you doing anything. The most useful ones are:

| Variable | When available | What it contains |
|---|---|---|
| `VERCEL` | Build + Runtime | Always `"1"` — lets code know it's on Vercel |
| `VERCEL_ENV` | Build + Runtime | `"production"`, `"preview"`, or `"development"` (or custom env name) |
| `VERCEL_URL` | Build + Runtime | The generated URL of the current deployment (not your custom domain) |
| `VERCEL_BRANCH_URL` | Build + Runtime | The branch-specific alias URL |
| `VERCEL_GIT_COMMIT_SHA` | Build + Runtime | The full SHA of the commit that triggered the build |
| `VERCEL_GIT_COMMIT_REF` | Build + Runtime | The branch or tag name |
| `VERCEL_REGION` | Runtime only | The region code where the function is executing |

These are available without any configuration. You do need to enable the "Expose System Environment Variables" toggle in your project settings to make them accessible to your build step — it defaults to on for new projects, but older projects may have it off.

`VERCEL_ENV` is particularly useful for runtime branching logic: you can write code that behaves differently in production versus preview without duplicating deployments or adding framework-specific magic.

`VERCEL_URL` is the generated deployment URL, not your custom domain. It changes with every deployment. Do not use it as a stable base URL for links in emails or webhooks — use your custom domain for those. It is correct to use it for server-side absolute URLs that only need to work for the lifetime of one deployment, like internal API calls within the same deployment.

### Sensitive variables

Marking a variable "Sensitive" in the Vercel dashboard changes how it is stored. Sensitive values are encrypted at rest and masked in the dashboard UI — once saved, you cannot view the raw value again; you can only overwrite it. They are never exposed in logs or error messages.

Non-sensitive variables (the default) are stored in plain text in Vercel's internal storage and are readable by anyone with dashboard access to the project.

Practically: every secret that would cause harm if leaked (database credentials, private API keys, signing keys, OAuth secrets) should be marked Sensitive. Public configuration (analytics IDs, feature flag names, non-secret service URLs) does not need to be. The discipline to mark secrets at creation time prevents plain-text leakage to collaborators who should not see them.

A note from 2026 reality: Vercel experienced a security incident in early 2026 where OAuth supply chain compromises exposed environment variables that were not marked sensitive. The industry takeaway is that Vercel's sensitive flag is a meaningful control, but for highest-stakes secrets (payment processor keys, private signing keys), consider external secret managers (AWS Secrets Manager, HashiCorp Vault, Doppler, Infisical) and pull the value into your function at runtime rather than storing it in Vercel's variable store at all.

### The rollback caveat — the most important paragraph in this lesson

Vercel's rollback feature (covered fully in L08) re-points your production domain at a previous immutable deployment artifact. The code and build-time-baked values revert to whatever they were when that artifact was created.

**Environment variables stored in the dashboard do not roll back.** They live in a separate store that is not part of the deployment artifact. If you deployed v1 with `FEATURE_FLAG=false`, then updated it to `FEATURE_FLAG=true` and deployed v2, then rolled back to v1's artifact — the code is v1, but `FEATURE_FLAG` is still `true`. Your v1 code is now running against v2's configuration.

This is not a bug; it's a direct consequence of the architectural separation between the frozen artifact and the mutable config store. But it means a rollback is not a guaranteed full reversion unless you also manually revert your environment variables to their previous values.

The practical implication: treat environment variable changes in production with the same deliberateness as code changes. If a new variable is required for new code, add it before you deploy the code. If removing a variable would break old code, keep it until you're confident no old artifact is still in service.

---

## The workflow (copy this)

This procedure walks you through setting up per-environment config, proving the build-time/runtime split, and experiencing the rollback gap firsthand (safely, in preview).

**Prerequisites:** A Vercel project linked to a Git repository. The examples use Next.js but the concepts apply to any framework.

### Step 1 — Add per-environment variables in the dashboard

1. Open your project in the Vercel dashboard.
2. Go to **Settings → Environment Variables**.
3. Add a variable named `API_BASE_URL`:
   - For **Production**: set the value to your real API (e.g., `https://api.yourapp.com`).
   - For **Preview**: set the value to your staging API (e.g., `https://api-staging.yourapp.com`).
   - For **Development**: set the value to `http://localhost:3001` (or your local mock server).
   - To do this in one pass: create the variable once, tick only "Production", save. Then add it again with the preview value, tick only "Preview", save. Repeat for Development.
4. Add a second variable named `NEXT_PUBLIC_ANALYTICS_ID`:
   - Production: your real analytics write key.
   - Preview: a sandbox analytics key (or a dummy value like `preview-analytics-placeholder`).
   - Tick both scopes for the appropriate values.

### Step 2 — Pull variables for local development

```bash
# Link your local directory to the Vercel project (one-time setup)
vercel link

# Pull development variables into .env.local
vercel env pull .env.local
```

Your `.env.local` now contains the development-scoped values. Verify it looks right:

```bash
cat .env.local
# Expected:
# API_BASE_URL=http://localhost:3001
# NEXT_PUBLIC_ANALYTICS_ID=preview-analytics-placeholder
```

Add `.env.local` to `.gitignore` if it isn't already — never commit this file.

### Step 3 — Consume the variables in code

In your Next.js app:

```typescript
// lib/config.ts

// Runtime value — read in a server component or API route
// This is never sent to the browser
export const apiBaseUrl = process.env.API_BASE_URL!;

// Build-time value — baked into the client bundle
// This IS visible to anyone who inspects your JavaScript
export const analyticsId = process.env.NEXT_PUBLIC_ANALYTICS_ID!;
```

In a server component or API route:
```typescript
// app/api/data/route.ts
import { apiBaseUrl } from '@/lib/config';

export async function GET() {
  const res = await fetch(`${apiBaseUrl}/items`);
  const data = await res.json();
  return Response.json(data);
}
```

In a client component:
```typescript
// components/Analytics.tsx
'use client';
import { analyticsId } from '@/lib/config';

// analyticsId is a hard-coded string in the compiled bundle
console.log('Analytics ID:', analyticsId);
```

### Step 4 — Deploy to preview and prove the build-time freeze

Push the changes to a feature branch (not `main`). Vercel creates a preview deployment with preview-scoped variables.

1. Open the preview URL in your browser.
2. Open DevTools → Sources (or Network tab → any JS bundle).
3. Search the bundle for `preview-analytics-placeholder`. You will find it as a literal string.
4. Now go to the Vercel dashboard and change the **Preview** value of `NEXT_PUBLIC_ANALYTICS_ID` to `preview-v2`. **Do not redeploy.**
5. Refresh the preview URL. Open DevTools again. The bundle still contains `preview-analytics-placeholder`. The change has no effect on the existing deployment.
6. Now trigger a new preview build (push an empty commit: `git commit --allow-empty -m "trigger rebuild"`). After the build completes, inspect the new bundle. It now contains `preview-v2`.

This is the build-time freeze, proven empirically.

### Step 5 — Prove the runtime variable is live

1. Still on the preview deployment from before (the one with the old `NEXT_PUBLIC_ANALYTICS_ID`).
2. Add a new runtime variable: `RUNTIME_TIMESTAMP` = the current date (e.g., `2026-06-13-v1`). Scope to Preview.
3. In your API route, temporarily log `process.env.RUNTIME_TIMESTAMP` and return it in the response.
4. Deploy. Call the API route. Observe `2026-06-13-v1` in the response.
5. In the dashboard, change `RUNTIME_TIMESTAMP` to `2026-06-13-v2`. No redeploy.
6. Call the API route again. Observe `2026-06-13-v2` — updated without a new build.

This proves the runtime read is live against the current variable store.

### Step 6 — Check system variables

Add a route that returns system variables:

```typescript
// app/api/env-check/route.ts
export async function GET() {
  return Response.json({
    vercel: process.env.VERCEL,
    env: process.env.VERCEL_ENV,
    url: process.env.VERCEL_URL,
    commitSha: process.env.VERCEL_GIT_COMMIT_SHA,
    region: process.env.VERCEL_REGION,
  });
}
```

Call `/api/env-check` on both a preview deployment and on production. Observe how `VERCEL_ENV` differs (`"preview"` vs `"production"`) and how `VERCEL_URL` changes per deployment while the region stays consistent.

**Remove this route before merging to main** — it is a diagnostic tool, not a production endpoint.

---

## Produce the artifact

The deliverable is an environment variable strategy document for a real or hypothetical project. Fill in the table for your project:

```markdown
## Environment Variable Register — [Project Name]

| Variable | Scope | Build-time or Runtime | Sensitive? | Notes |
|---|---|---|---|---|
| NEXT_PUBLIC_ANALYTICS_ID | Production, Preview | Build-time (NEXT_PUBLIC_) | No | Preview uses sandbox key |
| API_BASE_URL | All | Runtime | No | Localhost for dev, staging for preview |
| DATABASE_URL | Production, Preview | Runtime | YES | Different DB per environment |
| STRIPE_SECRET_KEY | Production | Runtime | YES | Never in preview; use test key there |
| STRIPE_SECRET_KEY | Preview | Runtime | YES | Stripe test mode key |
| JWT_SIGNING_SECRET | Production, Preview | Runtime | YES | 256-bit random; rotate quarterly |
| NEXT_PUBLIC_APP_URL | Production, Preview | Build-time | No | Used for OG image base URL |
| FEATURE_FLAG_NEW_CHECKOUT | Production, Preview | Runtime | No | Controls A/B rollout |

## Rollback runbook addendum:
When rolling back production:
1. Note the environment variable state at the deployment being restored (capture from git history or your own changelog).
2. Manually revert any variables that changed between then and now.
3. Then trigger the rollback to the deployment artifact.
4. Verify runtime behavior, not just code version.
```

The goal of this artifact is to make the build-time/runtime distinction and the sensitive flag explicit and reviewable, so it doesn't live only in one engineer's head.

---

## Pitfalls

### Pitfall 1: Putting a secret in a `NEXT_PUBLIC_` variable

**Symptom:** Your API key or database credential is visible in the browser's DevTools source panel.

**Why it happens:** Any variable prefixed `NEXT_PUBLIC_` (or the equivalent for your framework — Nuxt uses `NUXT_PUBLIC_`, SvelteKit uses `PUBLIC_`, Vite uses `VITE_`) is inlined into the client bundle at build time. It is then publicly readable by anyone who visits your site.

**Fix:** Never use the public prefix for secrets. Private API keys, database URLs, signing secrets, and OAuth credentials go in unprefixed variables, consumed only in server components, API routes, or serverless functions — never in client-side code.

### Pitfall 2: Updating a build-time variable and expecting it to take effect immediately

**Symptom:** You changed `NEXT_PUBLIC_API_URL` in the dashboard, refreshed the production site, and the old URL is still being used. You assume there's a bug.

**Why it happens:** The value was baked into the bundle during the last build. The dashboard change only affects the next build.

**Fix:** After changing any build-time variable, you must trigger a new deployment. In the dashboard, use the "Redeploy" button on the latest deployment (or push a new commit). Verify by checking the new deployment's build logs — you'll see the variable printed during the build step.

### Pitfall 3: Rolling back code without reverting config

**Symptom:** You rolled back to a previous deployment because of a bug in new code. The rollback completes, but production is still broken — the old code is now running against new config it wasn't designed for.

**Why it happens:** As described in the architecture section — environment variables live in a separate, mutable store. Rolling back the artifact does not roll back the config.

**Fix:** Before any production change that involves both code and config, document the "before" state of the relevant variables. If you roll back, roll back the config manually in lockstep. If you use a secret manager (AWS Secrets Manager, Doppler, etc.), you can version the config there and have a clear audit trail to restore from.

### Pitfall 4: Committing `.env.local` to git

**Symptom:** Your secret API keys are in your git history. Anyone with repository access (or anyone if it's a public repo) can read them.

**Why it happens:** `vercel env pull .env.local` creates a file with real credentials. If `.gitignore` doesn't exclude it, it gets committed.

**Fix:** Ensure `.env.local` is in `.gitignore` before running `vercel env pull`. Many scaffolding tools (create-next-app, etc.) include this by default, but verify. Audit your git history with `git log --all --full-history -- .env.local` to confirm it was never committed.

### Pitfall 5: Using `VERCEL_URL` as a stable base URL

**Symptom:** Emails sent from your app contain links like `https://my-project-abc123.vercel.app/...`. After a new deployment, those links still work (Vercel keeps all deployment URLs alive), but after a rollback or redeployment the team is confused about which URL is "real."

**Why it happens:** `VERCEL_URL` is the generated URL for the specific deployment — it changes every deploy.

**Fix:** Set your own `APP_URL` environment variable to your custom domain (`https://yourapp.com`) and use that for any links, webhooks, or OG image base URLs. Use `VERCEL_URL` only for within-deployment internal references (like SSR calls to your own API routes from a server component) where the current deployment's URL is exactly what you want.

### Pitfall 6: Not marking secrets as Sensitive

**Symptom:** A new team member with project dashboard access can view your production `DATABASE_URL` in plain text.

**Why it happens:** Non-sensitive variables are stored and displayed in plain text. The "Sensitive" flag must be set explicitly at creation time.

**Fix:** As a team policy: any variable containing a credential, private key, or token must be created as Sensitive. Audit existing variables in the dashboard and migrate any that should be sensitive. For highly regulated environments, consider using Vercel's integration with external secret managers and pulling values at runtime to avoid storing them in the variable store at all.

### Pitfall 7: Scoping a secret to the wrong environment

**Symptom:** Your `STRIPE_SECRET_KEY` for live payments is accidentally available in preview environments. A preview deployment charges a real customer.

**Why it happens:** When creating a variable, the "all environments" checkbox is selected by default. It's easy to miss and add a production secret to all scopes.

**Fix:** Explicitly scope every sensitive variable. Create the production key scoped only to Production. Create a separate test key (e.g., Stripe's `sk_test_...`) scoped to Preview. Never use the "all environments" option for secrets.

---

## Terms used

**Environment** — A named scope (Production, Preview, Development, or a custom name) that determines which set of variables is injected into a build or function execution. In Vercel, each environment can have its own variable values, domain, and branch binding.

**Custom Environment** — A user-defined environment beyond the three defaults. Available on Pro (one) and Enterprise (up to twelve) plans. Used for staging, QA, or other pre-production lanes that need isolation from preview.

**Build-time variable** — An environment variable whose value is read by the build process and substituted directly into the compiled artifact. In Next.js, any variable prefixed `NEXT_PUBLIC_` is build-time. Changing it has no effect without a new build.

**Runtime variable** — An environment variable read when a function executes, not during the build. The current value in the dashboard is what the function sees. No redeploy needed to update it (for server-side code only).

**NEXT_PUBLIC_ prefix** — Next.js's convention for marking a variable as build-time / client-visible. The build compiler replaces `process.env.NEXT_PUBLIC_FOO` with the literal value. Other frameworks use different conventions (`PUBLIC_` in SvelteKit, `VITE_` in Vite, `NUXT_PUBLIC_` in Nuxt).

**Sensitive variable** — A Vercel variable marked as encrypted-at-rest. The value is masked in the dashboard UI and encrypted in storage. Once saved, it cannot be viewed — only overwritten.

**System environment variables** — Variables automatically injected by Vercel into every deployment. Includes `VERCEL_ENV`, `VERCEL_URL`, `VERCEL_GIT_COMMIT_SHA`, `VERCEL_REGION`, and others. No user configuration required.

**VERCEL_ENV** — System variable with value `"production"`, `"preview"`, `"development"`, or a custom environment name. The primary way to branch runtime logic by environment.

**VERCEL_URL** — System variable containing the generated URL of the current deployment (e.g., `my-project-abc123.vercel.app`). Changes with every deployment; not stable across deploys.

**`vercel env pull`** — CLI command that writes the Development-scoped environment variables to a local file (`.env.local` by default). Used to sync the Vercel dashboard config to your local machine.

**Variable store** — The mutable, per-project store in Vercel's infrastructure where environment variable values live. Distinct from the immutable deployment artifact. Changes here are not rolled back when you roll back a deployment.

**64 KB limit** — The maximum total size of all environment variable names and values for a deployment across standard runtimes. Check current Vercel docs for exact figures; the limit has been expanded historically.

---

## Going deeper

**Immediate next study:** The Vercel documentation pages for [Environment Variables](https://vercel.com/docs/environment-variables), [Sensitive Environment Variables](https://vercel.com/docs/environment-variables/sensitive-environment-variables), [System Environment Variables](https://vercel.com/docs/environment-variables/system-environment-variables), and [Custom Environments](https://vercel.com/docs/deployments/environments). Read the "Managing Across Environments" page to understand the dashboard UX for scoping.

**For secrets management at scale:** Investigate Doppler, Infisical, or AWS Secrets Manager as external secret stores. The pattern is: Vercel receives only a single "master key" or API token as a Sensitive variable; your function uses that token to fetch the real secrets at startup from the external store. This avoids Vercel's variable store being a single point of credential exposure.

**Bridge to L08:** Now that you understand which parts of a deployment are frozen (the artifact and build-time values) versus mutable (runtime variables), you have the conceptual tools to reason precisely about what Vercel's rollback actually guarantees and what it does not. L08 — Domains, Promotion, Rollbacks, and Deployment Protection — works through the operational mechanics of production: how promotion, instant rollback, and access gating all operate as pointer manipulations over the artifact model, and exactly which incident scenarios the rollback-without-config-reversion gap creates.
