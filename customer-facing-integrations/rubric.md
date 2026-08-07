# Customer-Facing Integrations — Rate Yourself 1-10

Find the highest level where every descriptor is honestly true of you. That is your rung. The descriptors are behavioral: "you can do X without looking it up," not "you have heard of X." Grade on what you could ship, defend in a design review, or debug on-call today — not on vibes.

## Level 1 — Platform mindset
- You can explain how a public API differs from an internal one, and why publishing an endpoint is a one-way door.
- You understand that your callers are invisible customers you cannot ping, migrate, or phone when something changes.
- You can say, in a sentence, why "we'll just fix it later" is far more expensive once outsiders depend on you.

## Level 2 — The public contract
- You can design a small resource-oriented API surface — URLs, identifiers, pagination — that a stranger could use without asking you questions.
- You know which internal details to hide and why leaking them creates promises you didn't mean to make.
- You can point to at least two design choices that make a future change easier vs harder to ship without breaking anyone.

## Level 3 — API keys
- You can explain what an API key is, how it rides on a request, and why it's a program's password rather than a person's.
- You can describe issuing live vs test keys, prefixing them, and storing only a hash of the secret — and say why you store the hash.
- You can reason about what an attacker does with a leaked key, and why keys must be individually revocable.

## Level 4 — Secret rotation
- You can walk through rotating a key with zero downtime using overlapping active credentials, without looking it up.
- You can name the common places secrets leak (git history, logs, chat) and what leaked-credential scanning + auto-revoke buys you.
- You can design a credential lifecycle — issue, rotate, revoke, expire — instead of treating a key as forever.

## Level 5 — The OAuth app model
- You can explain when you need OAuth instead of an API key: a third-party app acting on a user's behalf.
- You can trace the authorization code flow — client ID/secret, redirect, consent, code, access + refresh tokens — end to end.
- You can articulate why the consent screen exists and what "delegated access" means to the user granting it.

## Level 6 — Scopes and least privilege
- You can design a scope set that lets an integrator ask for exactly the access it needs and no more.
- You can explain why a broad "god-token" is a liability for both you and the integrator, and how incremental authorization reduces it.
- You can map a stated integration use case to a minimal set of scopes and defend where you drew the line.

## Level 7 — Limits and quotas
- You can explain why a public API needs per-app and per-key limits, and how one integrator's for-loop can starve everyone else.
- You can map rate limits and quotas to plan tiers and return a correct 429 with Retry-After as part of the contract.
- You can reason about where public-API limiting differs from internal limiting (see the Rate Limiting & Quotas guide) — fairness across untrusted tenants, not just protecting the box.

## Level 8 — Webhooks out
- You can explain why polling doesn't scale for integrators and when to push events instead (see the Webhooks guide, provider side).
- You can describe modeling subscriptions, signing payloads, and committing to at-least-once delivery on the sending side.
- You can say what "at-least-once" forces the integrator to build, and why that's an honest contract rather than a bug.

## Level 9 — Developer experience
- You can list what an integrator needs to succeed — sandbox with seed data, SDKs, reference docs, quickstart, changelog — and why each one lowers your support load.
- You can explain why a sandbox environment is a hard product requirement, not a nicety, for anyone selling a platform.
- You treat time-to-first-successful-call as a real metric and can name two things that shorten it.

## Level 10 — Versioning and the long game
- You can write a versioning policy — what counts as breaking, how versions are selected, how long old ones live — that the org can actually honor.
- You can design a full deprecation lifecycle: announce, Sunset header, migration window, removal, with communication at each step.
- You can weigh the ongoing support, on-call, and backward-compatibility burden of a public API against its business value, and argue for or against having one at all in front of both engineering and product.
