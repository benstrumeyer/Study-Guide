# Clerk

> Hosted identity-as-a-service for React/Next apps: Clerk owns the user table, mints RS256 session tokens, and paywalls MFA. **Concept guide:** [web-auth](../web-auth/_index.md) and [authorization](../authorization/_index.md) in the study-guides workspace.

## Auth-as-a-Service Comparison

*Every price and limit below was read off the vendor's own pricing page or docs on 2026-09-04 — see Further Reading. Re-check before quoting; these pages move.*

| | **Clerk** | **Auth0** | **WorkOS** | **Supabase Auth** | **Stytch** | **Kinde** | **Keycloak** | **Ory** |
|---|---|---|---|---|---|---|---|---|
| **Who owns the user table** | Clerk's. You mirror what you need via webhooks + `publicMetadata` | Auth0's by default; a *custom database connection* keeps the store in yours ("Auth0 creates a user account but does not store a hash of their passwords") | WorkOS's | **Yours** — `auth.users` lives in your project's Postgres; you join to it (`references auth.users on delete cascade`) | Stytch's | Kinde's | Yours — Keycloak's own DB, which you run, or federated LDAP/AD | Ory Network's, or your Postgres/MySQL/CockroachDB when you self-host Kratos |
| **Free-tier ceiling** | 50,000 MRU (Hobby, $0) | 25,000 MAU | first 1M MAU | 50,000 MAU (Free) | 10,000 MAU | 10,500 MAU | none — bounded by your infra | Developer plan, $0 |
| **Billing unit** | **MRU** — monthly *retained* user: only counts someone who returns at least a day after signing up | MAU, and usage between tiers bills at the next tier up | MAU **plus** $125/mo per SSO/directory connection (1–15; $65 at 51–100) | MAU on the project plan; Pro overage $0.00325/MAU | MAU ("users and AI agents") | MAU | servers, not users | aDAU — average *daily* active user ($0.14/aDAU/mo on Production) |
| **MFA on the free tier** | **No.** First appears on Pro | **No.** Free lists no MFA at all; Pro MFA starts at Essentials | Yes — AuthKit bundles MFA with passkeys, magic auth, SSO | Yes (basic MFA). *Advanced MFA – Phone* is a $75/mo add-on on Pro/Team | Yes — full authn/authz suite in the free tier | Yes — SMS, email, authenticator app | Yes — self-configured OTP | Yes on every tier, hardware MFA included |
| **First paid tier** | $25/mo Pro ($20 billed yearly); Business $300/mo | $35/mo B2C Essentials; $150/mo B2B Essentials | usage-based; $2,500/mo per additional 1M MAU | $25/mo Pro | pay-as-you-go past 10k MAU | $25/mo Pro | $0 license (Apache 2.0) + your ops bill | $770/yr Production |
| **Self-host** | No | No | No | Yes — Docker, whole stack | No | No | Self-host only | Yes (Kratos, Apache 2.0) or Ory Network |
| **What you carry out if you leave** *(judgment, not a vendor claim)* | ids + metadata via API; every session, JWT and component integration is rewritten | same, unless you were already on a custom DB connection | same | nothing to carry — the table is already a schema in your database | export via API | export via API | it is your deployment already | your DB, if you self-hosted |

Two axes explain most of that table: **whether the user row is a foreign key in your database or a record in someone else's**, and **whether a second factor is a checkbox or a plan upgrade**. Clerk sits on the expensive side of both.

## Authentication vs Authorization vs Capability

| | Definition | Example |
|---|---|---|
| **Authentication** | Proof of *who* the caller is. Ends at a verified subject id, nothing more | A Clerk session token verifies RS256 against a PEM public key and yields `sub: user_2abc…` |
| **Authorization** | A *claim the provider asserts* about that subject. Coarse, stable, few values | `{ role: "staff", tier: "pro" }` set in `publicMetadata` and minted into the token |
| **Capability** | What *this* request may do, derived in your code from the claim plus resource state | `canEditDrill(user, drill)` = `role === "staff"` **and** `drill.orgId === user.orgId` **and** subscription not expired |

Let the provider answer only the first two and keep capability derivation in your own code — swapping providers then becomes a mapping change (their claim shape → your `{role, tier}`) instead of a rewrite.

## Gotchas & Mental Model Traps

1. **"50,000 free users — we're covered."** — You are, for identity. You are not covered for MFA: the Hobby tier's 50,000 MRU comes with no multifactor at all. The second factor, not the user count, is what pushes you to Pro.
2. **"We only need MFA on three staff accounts, so we'll just enable it for them."** — MFA is a plan feature, not a per-user toggle. One real project answered this by moving the *staff* second factor to Cloudflare Access in front of the admin surface, with Google as the IdP — free up to 50 seats — and leaving Clerk to supply identity only. Two systems, but the gate that matters is enforced before the app is reached.
3. **"Verifying a token means calling Clerk."** — It does not. Session tokens are RS256; load the PEM public key from env at boot and verify locally, with zero network calls on the request path. Cache the key, never the verdict.
4. **"`authorizedParties` is optional hardening."** — Clerk's own docs: "Not setting this value can open your application to CSRF attacks." Pass an explicit origin list. A wildcard is the same as not setting it.
5. **"Cookie or Bearer, whichever is convenient."** — Accept Bearer only on your API. A cookie is attached by the browser automatically, which is precisely the property CSRF exploits; a header is not.
6. **"The secret key is just another env var."** — The secret key can write `publicMetadata` on *any* user — including `role: "admin"` on an account an attacker registered thirty seconds ago, which then passes every capability check *legitimately*, leaving no anomaly to detect. It is the highest-value credential in the system. Never ship it to a client bundle, an edge preview, or a CI log.
7. **"Rotating the key means downtime."** — Clerk supports multiple active secret keys on one instance, so rotation is add → deploy → verify → delete. Name each key after its consumer (`vercel-production`, `github-actions`) so a leak rotates one key, not all of them.
8. **"MRU is just MAU with different letters."** — MRU counts only users who come back at least a day after signup, so signup spikes and one-shot trials do not bill. It also means your Clerk usage number will never reconcile with a MAU figure from analytics.
9. **"Enterprise SSO is included once we pay."** — Pro includes one enterprise connection (EASIE/SAML/OIDC); each additional is $75/mo, sliding to $60 at 16–100. Per-connection pricing is the same shape as WorkOS's $125/connection, just cheaper at the low end — compare on connections, not on MAU.

## Common Misconceptions

1. **"Auth is a commodity; any provider swaps for any other."** — Only if the provider carries nothing but `{role, tier}`. Push capability rules into the vendor's policy engine, organizations model, or roles UI and you have made the migration a rewrite.
2. **"Every provider gives you MFA for free — it's table stakes in 2026."** — Clerk and Auth0 both gate it behind the first paid tier. WorkOS, Stytch, Kinde, Supabase and Ory do not. If MFA is a compliance requirement, it is a pricing question before it is a feature question.
3. **"Supabase Auth is the same kind of product as Clerk."** — Different category on the axis that matters. Supabase puts users in *your* Postgres (`auth.users`), so authorization joins are SQL and leaving is a schema you already own. With Clerk, a user is a record in someone else's system that you shadow.
4. **"Self-hosting Keycloak is the free option."** — Apache 2.0 makes the *license* free. Upgrades, HA, the database, patching, and the on-call rotation move onto your team. It is a staffing decision dressed as a build-vs-buy decision.
5. **"Per-MAU always beats per-connection."** — WorkOS gives away the first 1M MAU and charges $125/mo per SSO connection; Clerk charges per user and $75/mo per extra connection. Which is cheaper depends entirely on whether you have many users or many enterprise customers.
6. **"The `role` claim in the token is authorization."** — It is an assertion by a third party about a subject. Authorization is the check *you* run against it, on your side, for this resource. Trusting a claim you never re-evaluate is how a metadata write becomes privilege escalation.
7. **"A leaked secret key is an all-hands outage."** — It is a serious incident, but not an outage: add a new key, deploy, delete the old one. The outage only happens to teams that delete first.

## Further Reading

1. **[Clerk Pricing](https://clerk.com/pricing)** — Hobby/Pro/Business/Enterprise, the 50,000-MRU free ceiling, and the MFA line that first appears on Pro. Source for every Clerk price here.
2. **[Clerk — Manual JWT verification](https://clerk.com/docs/backend-requests/manual-jwt)** — verifying a session token without the SDK: RS256, JWKS or PEM, and the `azp`/`authorizedParties` CSRF warning.
3. **[Clerk — Rotate your API keys](https://clerk.com/docs/guides/secure/rotate-api-keys)** — multiple active secret keys, zero-downtime add → deploy → delete, and per-consumer key naming.
4. **[Clerk — User metadata](https://clerk.com/docs/users/metadata)** — which of `publicMetadata` / `privateMetadata` / `unsafeMetadata` the backend, the frontend, and the user themselves can write.
5. **[Auth0 Pricing](https://auth0.com/pricing)** — 25,000-MAU free plan, its feature list (no MFA), and the B2C/B2B Essentials split.
6. **[Auth0 — Custom database connections](https://auth0.com/docs/authenticate/database-connections/custom-db)** — the escape hatch that keeps the user store in your own database.
7. **[WorkOS Pricing](https://workos.com/pricing)** — first 1M AuthKit MAUs free, $2,500/mo per additional million, $125/connection for SSO and Directory Sync.
8. **[Supabase Pricing](https://supabase.com/pricing)** — 50,000 MAU on Free, $25/mo Pro, and the $75/mo phone-MFA add-on.
9. **[Supabase — Managing user data](https://supabase.com/docs/guides/auth/managing-user-data)** — `auth.users` in your own Postgres and the `public.profiles … references auth.users` pattern.
10. **[Stytch Pricing](https://stytch.com/pricing)** — 10,000 free MAU with the full authn/authz suite, MFA included.
11. **[Kinde Pricing](https://kinde.com/pricing/)** — 10,500 MAU free with MFA via SMS, email, and authenticator app.
12. **[Ory Pricing](https://www.ory.com/pricing/)** — Developer free through $9,350/yr Growth, billed per average *daily* active user, MFA on every tier.
13. **[Ory Kratos on GitHub](https://github.com/ory/kratos)** — Apache 2.0, headless, identities in your own Postgres/MySQL/CockroachDB.
14. **[Keycloak](https://www.keycloak.org/)** and **[keycloak/keycloak](https://github.com/keycloak/keycloak)** — CNCF incubating project, Apache License 2.0, with built-in 2FA, identity brokering, and LDAP/AD federation.
15. **[Cloudflare for Teams plans](https://blog.cloudflare.com/teams-plans/)** — Cloudflare's own announcement of the free tier protecting "up to 50 users at no cost" with social and enterprise IdP integrations. Dated 2020; confirm on the current Zero Trust plans page before relying on the seat count.
