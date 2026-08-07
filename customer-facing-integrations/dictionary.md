# Customer-Facing Integrations — Dictionary

**429 Too Many Requests** — the HTTP status code an API returns when a caller has exceeded its rate limit or quota. It should come with a `Retry-After` header telling the caller when it's safe to try again.

**access token** — the credential an OAuth flow ultimately hands to an app, presented on each API call to prove the app has been authorized to act on a user's behalf. It's typically short-lived and scoped to whatever permissions the user granted.

**API contract** — the documented, implicit promise an API makes to its callers: request/response shapes, status codes, error formats, and behavior. Breaking the contract without warning breaks every integration built against it, which is why versioning and deprecation policy exist.

**API key** — a single opaque credential (usually a long random string) that identifies and authenticates a calling application or account. Simpler than OAuth — no user-consent flow — so it's typically used for server-to-server integrations rather than acting on behalf of an end user.

**API reference docs** — the exhaustive, generated-or-hand-written listing of every endpoint, parameter, field, and error code an API exposes. Distinct from a quickstart: reference docs are for looking something up, not for learning the API end to end.

**at-least-once delivery** — the delivery guarantee most webhook systems offer: an event will be delivered one or more times, never zero, but duplicates are possible (retries after a timeout, network blips). Consumers must handle duplicates themselves, usually via idempotency keys.

**authorization code flow** — the standard OAuth 2.0 flow for server-side apps: the user is redirected to the provider to log in and consent, the provider redirects back with a short-lived authorization code, and the app exchanges that code (plus its client secret) for an access token. Safer than handing tokens directly through the browser because the secret exchange happens server-to-server.

**backward compatibility** — the property that new versions of an API don't break existing callers — old requests still work, old response fields are still present. The thing a versioning and deprecation policy exists to protect.

**bearer token** — an access token that grants access to whoever "bears" (holds) it, with no additional proof of identity required on each request. Simple but means the token itself is the entire security boundary — if it leaks, it's usable until revoked or expired.

**breaking change** — any API change that could break an existing integration written against the old behavior: removing a field, renaming an endpoint, tightening validation, changing a status code. The trigger for bumping a major version and starting a deprecation clock.

**changelog** — the running, human-readable record of what changed in the API release over release — new endpoints, deprecations, bug fixes, breaking changes. The first thing an integrator checks when something that used to work stops working.

**client ID** — the public identifier assigned to a registered OAuth app, sent openly as part of the authorization flow. Safe to expose (it's not a secret) — it's how the provider knows which app is asking for access.

**client secret** — the private credential paired with a client ID, used by an OAuth app to authenticate itself when exchanging an authorization code for a token. Must never be exposed in client-side code or a mobile app binary — leaking it lets anyone impersonate the app.

**consent screen** — the page a provider shows the end user during OAuth authorization, listing exactly what the requesting app wants access to (the scopes) and asking the user to approve or deny. The trust moment of delegated authorization — vague or overly broad consent screens erode user trust.

**credential lifecycle** — the full arc a credential (API key, secret, token) goes through: issuance, rotation, expiry, and revocation. A platform needs a story for every stage, not just issuance — most incidents happen at rotation or revocation, when the old credential should have stopped working and didn't.

**cursor pagination** — a pagination strategy where each response includes an opaque cursor pointing to the next page, instead of page numbers or offsets. More robust than offset pagination when the underlying data set changes between requests — it won't skip or duplicate rows.

**deprecation policy** — the platform's public commitment to how much notice it gives before removing or changing an API feature, and for how long old versions keep working. The thing that lets integrators trust the platform enough to build on it at all.

**developer experience (DX)** — how easy and pleasant it is for an outside developer to go from "I want to integrate" to "it works in production" — docs quality, error message clarity, SDK ergonomics, sandbox availability. Good DX is a direct driver of platform adoption.

**developer portal** — the self-serve web property where integrators register apps, generate API keys, manage OAuth credentials, read docs, and view their own usage/quota. The front door to the platform product.

**hashed key storage** — storing only a one-way hash of an API key server-side (never the plaintext), the same pattern used for passwords. Means a database breach doesn't hand out usable live keys — the platform can only verify a presented key against the hash, not recover it.

**HMAC signature** — a cryptographic signature attached to a webhook payload, computed from the payload and a shared secret, that lets the receiver verify the request genuinely came from the platform and wasn't tampered with in transit. The standard way to authenticate inbound webhooks since there's no login flow on that side.

**idempotency key** — a client-supplied unique value attached to a request so that if the same request is retried (due to a timeout or at-least-once delivery), the server can recognize the duplicate and return the original result instead of double-processing it. Essential for safely retrying non-idempotent operations like payments.

**incremental authorization** — requesting a minimal set of scopes upfront and asking for additional scopes later only when the user takes an action that needs them, rather than front-loading every possible permission at initial consent. Reduces the intimidating wall-of-permissions problem on the consent screen.

**internal API** — an API meant only for the platform's own frontend, mobile app, or internal services to consume. Contrasted with a public API: internal APIs can change freely since the platform controls every caller.

**key prefix** — a short, recognizable string prepended to an API key (e.g. `sk_live_`, `sk_test_`) that identifies the key's type at a glance — useful for leaked-credential scanning, log redaction, and telling live and test keys apart without decoding anything.

**key revocation** — immediately and permanently invalidating a credential so it stops working, typically done when a key is known or suspected to be compromised. Distinct from expiry (which is scheduled) — revocation is a manual, urgent action.

**leaked-credential scanning** — automated scanning of public places (GitHub repos, paste sites) for accidentally committed API keys, usually paired with the platform proactively revoking any key it finds exposed. A safety net for the inevitable developer who commits a `.env` file.

**least privilege** — the principle that an integration should be granted only the scopes/permissions it actually needs to function, nothing more. Limits the blast radius if that integration's credentials are ever compromised.

**live vs test keys** — a pair of API keys per account, one that acts on real production data (live) and one that acts against a sandbox with no real-world side effects (test). Lets integrators build and debug without risking real customer data or triggering real charges.

**OAuth 2.0** — the industry-standard protocol for delegated authorization: letting a third-party app act on a user's behalf without ever seeing the user's password. The backbone of "third-party app access" on any platform product.

**OAuth app registration** — the step where a third-party developer registers their app with the platform, providing a name, redirect URI(s), and requested scopes, and receiving a client ID and client secret in return. The prerequisite to running any OAuth flow.

**platform product** — a product strategy where, beyond the core product, the company exposes a public API and lets outside developers build integrations, apps, or workflows on top of it. Turns the product into an ecosystem, but adds a permanent support and stability burden.

**public API** — an API intentionally exposed for third-party developers outside the company to build against. Unlike an internal API, changes to it must be versioned and communicated because the platform doesn't control who's calling it or how.

**quickstart** — a short, task-oriented doc ("get your first API call working in 5 minutes") aimed at a brand-new integrator, as opposed to the exhaustive API reference. The single biggest lever on developer experience — a bad quickstart loses developers before they see the product's value.

**quota** — a cap on total usage over a longer window (e.g. calls per day, or per billing period), as opposed to a rate limit which caps burst speed. Quotas are often tied to pricing tier.

**rate limit** — a cap on how many API requests a caller can make in a short window (e.g. per second or per minute), enforced to protect the platform's infrastructure from being overwhelmed by any single caller. Exceeding it returns a 429.

**redirect URI** — the URL the OAuth provider sends the user back to after they approve or deny consent, carrying the authorization code. Must be pre-registered exactly by the app developer — an unregistered or mismatched redirect URI is one of the classic OAuth attack vectors (token/code interception).

**refresh token** — a longer-lived credential issued alongside an access token, used to obtain a new access token once the old one expires, without forcing the user to log in and consent again. Lets short-lived access tokens stay short-lived (safer) without hurting user experience.

**Retry-After** — the HTTP response header, sent alongside a 429 or 503, telling the caller how long to wait before retrying. Well-behaved API clients read and respect it instead of retrying blindly.

**sandbox environment** — an isolated environment integrators can build and test against that mimics production but has no real-world consequences — no real charges, no real emails sent, no real customer data touched. Usually paired with seed data and test keys.

**scope** — a named unit of permission an OAuth app can request (e.g. `read:contacts`, `write:orders`). The building block of least privilege — the user sees and approves scopes individually on the consent screen rather than granting blanket access.

**secret rotation** — periodically or on-demand replacing a credential (API key, client secret) with a new value, typically while briefly supporting both old and new so nothing breaks mid-rotation. A basic hygiene practice that limits how long a leaked secret stays useful.

**SDK** — a software development kit: a client library in a given programming language that wraps the raw HTTP API into idiomatic function calls, handling auth, retries, and serialization for the developer. Reduces integration time dramatically compared to hand-rolling HTTP calls, but is itself another surface the platform has to build and maintain per language.

**semantic versioning** — a versioning convention (`MAJOR.MINOR.PATCH`) where major version bumps signal breaking changes, minor bumps signal backward-compatible additions, and patch bumps signal fixes. Gives integrators a fast, standardized signal for how risky it is to upgrade.

**Sunset header** — an HTTP response header (`Sunset: <date>`) that tells a caller the exact date an endpoint or API version will stop working. The machine-readable counterpart to a deprecation policy announced in the changelog.

**support burden** — the ongoing cost of running a public API: answering integrator questions, triaging bug reports from third-party code you don't control, and maintaining backward compatibility indefinitely. Often underestimated when a platform strategy is first proposed — it doesn't stop once the API ships, it starts then.

**three-legged OAuth** — informal name for the standard OAuth flow involving three parties: the user, the third-party app, and the platform (authorization server). Contrasted with two-legged flows (like client-credentials) where there's no end user in the loop, just app-to-platform.

**URI vs header versioning** — the two common ways to signal API version on a request: baking it into the URL path (`/v2/orders`) versus passing it in a request header (`Api-Version: 2`). URI versioning is more visible and cache-friendly; header versioning keeps URLs stable but is easier for callers to forget to set.

**usage plan** — a named tier (e.g. free, pro, enterprise) that bundles a specific rate limit and quota together, usually tied to what the integrator is paying. The commercial layer on top of raw rate limiting.

**version pinning** — an integrator explicitly locking their integration to a specific API version rather than always calling "whatever is current." Protects the integration from breaking changes on newer versions, at the cost of not automatically getting new features — and it's why a deprecation policy has to account for pinned callers who never upgrade voluntarily.

**webhook** — an outbound HTTP callback the platform sends to a URL the integrator provides, firing automatically when a specific event happens (e.g. "order created"). The inverse of the integrator polling the API — the platform pushes instead. Cross-reference: see the Webhooks study guide for delivery, retries, and signing in depth.

**webhook subscription** — the record of which event types an integrator wants pushed to which URL, configured either via the developer portal or an API call. Determines what triggers a webhook delivery for that integrator.
