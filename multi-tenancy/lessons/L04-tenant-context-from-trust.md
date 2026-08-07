# Tenant Context from Trust
> Every request needs to know which tenant it belongs to — and the one place that answer must never come from is the request itself.

**Tier:** 4/10 - Tenant Context from Trust | **Lesson handle:** `tenant-context-from-trust`

## Intuition

Picture a hotel with a thousand rooms sharing one key-cutting machine. A guest walks up and says "cut me a key for room 214." If the machine just believes them, anyone can ask for anyone else's room. The machine only works safely if it looks up which room *this guest, right now, already checked into* — from the front desk's own record, not from what the guest is saying.

That's tenant context. Somewhere in every request, your system has to answer "which tenant is this for?" before it touches a single row of data. Lesson 2 showed you what happens once you have that answer — you filter every query by `tenant_id`. This lesson is about the step before: **where does that `tenant_id` legitimately come from?**

The naive, dangerous answer is: the client tells you. A `tenantId` field in the request body, a `X-Tenant-ID` header, a query parameter. It works perfectly in every demo, every happy-path test, and every code review — because nobody on your team is trying to attack it. Then one day a request arrives with someone else's tenant ID in that field, your code trusts it, and you've handed a stranger's data to an attacker with a curl command. This isn't a hypothetical edge case; it is arguably the single most common root cause of real-world cross-tenant breaches, because it requires the attacker to do almost nothing — no injection, no exploit, just changing a value they were never supposed to control in the first place.

The fix is a discipline, not a library: tenant identity must be *derived*, from something the server trusts because the server itself established it — a session, a signed token, a subdomain the server owns — never *asserted* by the caller in a field the caller controls.

## What's actually happening

There are two fundamentally different kinds of data flowing into your request handler, and the entire lesson is about keeping them from getting confused:

**Trusted signals** — things the server established or verified:
- A session cookie, opaque and server-validated, pointing at a session record that has a `tenant_id` baked in from login time.
- A JWT or similar token, cryptographically signed by *your* auth service, with a `tenant_id` claim inside the signed payload.
- The subdomain or custom domain the request arrived on (`acme.yourapp.com`), resolved server-side against a domain-to-tenant mapping you own.
- An API key, looked up server-side, whose owning tenant is stored in your own database next to the key.
- mTLS client certificates, where the certificate's identity maps to a tenant in a table you control.

**Untrusted signals** — things the client typed into the request:
- A `tenantId` in the JSON body.
- A `X-Tenant-ID` header.
- A `?tenant=acme` query string.
- A hidden form field.
- Literally any value that arrived as part of the payload rather than as part of how the connection was authenticated.

The rule is not "never let a tenant ID appear in a header or body." Plenty of legitimate systems *do* pass a tenant ID around in a header — the difference is whether that header value is **verified against a trusted source before use** or **trusted at face value**. A `X-Tenant-ID` header that your gateway sets *after* validating a signed token is fine — the client never gets a vote. A `X-Tenant-ID` header the client sets and your app reads directly is not fine, no matter how professional the header name sounds.

Here's the mental test: **if I flipped this value to a different tenant's ID, does anything in my system independently verify I was allowed to?** If the answer is "no, the app just uses whatever's there," you have a hole. If the answer is "yes, the token/session/cert this value was extracted from was signed or stored server-side and can't be forged," you're fine.

> **Common misconception:** "We validate the tenant ID against the database, so it's safe even if the client sends it." Validating that a tenant ID *exists* is not the same as validating that *this request is allowed to act as that tenant*. `acme-corp` is a perfectly real, perfectly valid tenant ID — it's just not *yours*. Existence checks catch typos, not attackers.

### Where trusted context comes from, concretely

The most common patterns, roughly in order of how much infrastructure they assume:

1. **Session-based**: user logs in, server creates a session record server-side (in a session store, in a signed-and-encrypted cookie, whatever), and that record includes which tenant the user belongs to. Every later request carries only a session ID or token; the server looks up the tenant, the client never states it.
2. **Token claims**: your auth service (Auth0, Cognito, your own OIDC provider) issues a JWT after login with a `tenant_id` (or `org_id`, `tid` — Azure AD uses `tid`) claim embedded in the signed payload. Your API verifies the signature, then reads the claim from the verified token — never from an unsigned header the client also happens to send.
3. **Domain/subdomain resolution**: `acme.yourapp.com` resolves, server-side, to tenant Acme via a lookup table you maintain (custom domains need the same table, keyed by the incoming `Host` header, resolved against your own domain records — not client-asserted).
4. **API key ownership**: the key itself, once looked up in your database, has an owning tenant attached. The caller supplies the key; your database supplies the tenant.
5. **mTLS / client certs**: for service-to-service or high-security B2B integrations, the certificate identity maps to a tenant record you control.

Notice the shape repeats: *the client supplies a credential; the server looks up or verifies what that credential means.* The tenant ID is never the credential itself.

```mermaid
sequenceDiagram
    participant C as Client
    participant GW as API Gateway / Middleware
    participant Auth as Auth Verifier
    participant DB as Tenant Lookup
    participant H as Request Handler

    C->>GW: Request + session cookie or Bearer token
    GW->>Auth: Verify signature / session validity
    Auth-->>GW: Verified identity + tenant_id claim
    GW->>DB: (if needed) Resolve subdomain/key to tenant
    DB-->>GW: tenant_id
    GW->>H: Request + tenant_id injected into trusted context
    Note over H: Handler never reads tenant_id from body/header/query
    H-->>C: Response scoped to that tenant_id
```
**Takeaway: tenant_id enters the request pipeline exactly once, from a verification step the client cannot influence, and travels downstream as trusted context — never re-read from client input.**

### Propagation: don't let it leak back to untrusted once it's trusted

Establishing tenant context correctly at the edge is necessary but not sufficient. The context has to survive the trip through every layer of your system without silently reverting to "whatever the client said" or getting lost and defaulting to nothing.

Concretely, propagation means:

- **Middleware extracts once, early.** A single piece of middleware (or gateway layer) is responsible for resolving trusted tenant context and attaching it to the request — e.g., `request.tenantContext = { tenantId, source: 'jwt-claim' }`. Downstream code reads from `request.tenantContext`, full stop. It never re-parses a header or re-reads the body to "double check."
- **Pass it explicitly through the call stack**, not through ambient global mutable state that another concurrent request could stomp on. In request-per-thread models, thread-locals are common (and fine, if scoped correctly). In async/event-loop models (Node, most modern stacks), use continuation-local storage (`AsyncLocalStorage` in Node, `contextvars` in Python) or thread it explicitly through function parameters — a naive module-level variable will leak tenant A's context into tenant B's concurrently-running request.
- **Re-verify at trust boundaries**, don't just carry a string. When context crosses into a background job (Lesson 6), a different service, or a queue message, it should be re-derivable or cryptographically tied to something — not just a bare `tenant_id` string floating in a message body that any producer could set to anything. At minimum, the *producer* of that message must itself have derived the tenant ID from a trusted source, and ideally the consuming service still validates it's a real, active, non-suspended tenant before acting.
- **Fail closed on absence.** If context extraction produces no tenant ID — token missing the claim, session not found, subdomain unmapped — the request must be rejected, not passed through with a null/default tenant that "conveniently" resolves to some fallback. A missing tenant is a 401/403, never a "proceed anyway."

```mermaid
flowchart TD
    A[Request arrives] --> B{Trusted source present?}
    B -- No: no session, no valid token, unmapped domain --> Z[Reject: 401/403]
    B -- Yes --> C[Extract tenant_id from verified source]
    C --> D{Client also sent a tenant hint?<br/>header/body/query}
    D -- Yes --> E{Does it match the<br/>trusted tenant_id?}
    E -- No --> Z
    E -- Yes / ignored --> F[Attach tenant_id to request context]
    D -- No --> F
    F --> G[Propagate via AsyncLocalStorage /<br/>thread-local / explicit param]
    G --> H[Handler, DB layer, cache, jobs<br/>all read from context, never from client input]
```
**Takeaway: a client-supplied tenant hint is, at best, ignored and at worst a mismatch that should trigger rejection — it is never the thing that decides tenant scope.**

### The subtle trap: client hints that aren't malicious, just redundant

Sometimes there's a legitimate reason a client sends a tenant identifier — a support tool where an internal admin picks which tenant to view, a multi-org user switching workspaces in the UI. This is fine *as long as the server treats it as a request to be validated against the user's actual memberships*, not as ground truth. The pattern is: user is authenticated (trusted), they have a list of tenants they belong to (trusted, server-side), and the client-sent "I want to act as tenant X" is checked against that list before context is set. The client is choosing *among tenants they're proven to belong to* — they are not asserting a tenant out of thin air. That's a meaningfully different operation from "the tenant ID this request operates on is whatever's in the header," and it's why "never trust client input" needs the more precise framing: never *use* client-supplied tenant input *without independently verifying the requester's right to that tenant*.

## The workflow (copy this)

1. **Identify every entry point into your system.** HTTP API, WebSocket connections, background job triggers, webhook receivers, CLI/admin tools, internal service-to-service calls. Each one needs its own answer to "where does tenant context come from here."
2. **For each entry point, name the trusted source.** Session? Token claim? Subdomain? API key? Write it down per entry point — don't assume they're all the same.
3. **Build one extraction point per entry point, not scattered inline checks.** A single middleware/interceptor/decorator that runs before any handler code and populates trusted request context.
4. **Verify, don't just parse.** Check token signatures against your own keys, check session IDs against your own session store, check subdomains against your own domain table. Never take a claim's *word* for it without checking cryptographic or database-backed proof.
5. **Reject on absence or mismatch, before any handler logic runs.** No tenant context resolved → 401/403 immediately, not "proceed with tenant = null" or "proceed with tenant = default."
6. **If a client-supplied tenant hint exists (multi-org switcher, admin tools), validate it against the authenticated principal's actual memberships before accepting it** — never accept it as-is.
7. **Propagate context explicitly through async boundaries** — continuation-local storage for in-process async work, and re-derivable/verifiable context for anything crossing into a queue, job, or another service.
8. **Audit for any code path that reads a tenant identifier from `req.body`, `req.query`, or an unvalidated header and uses it directly.** This is the single highest-value grep you can run on a multi-tenant codebase.

## Produce the artifact

Write a short **Tenant Context Map** for your system — one row per entry point:

| Entry point | Trusted source of tenant_id | Verification mechanism | What happens if absent/invalid |
|---|---|---|---|
| Web app HTTP API | JWT claim `tenant_id` | Signature verified against auth service JWKS | 401, request rejected |
| Admin support tool | User's authenticated identity + selected tenant from their membership list | Membership checked server-side against user's tenant list | 403 if not a member |
| Webhook receiver (e.g. Stripe) | Webhook signing secret, per-tenant | HMAC signature verified against stored per-tenant secret | Reject, log, alert |
| Background job | Job payload's `tenant_id`, set at enqueue time by a process that itself derived it from a trusted source | Re-validate tenant is active/non-suspended before processing | Job fails, does not silently run tenant-less |
| Internal service-to-service call | mTLS cert identity or signed service token | Cert chain / token signature verified | Reject at gateway |

Then grep your actual codebase for the untrusted patterns: `req.body.tenantId`, `req.query.tenant`, `headers['x-tenant-id']` (used without corresponding validation against a trusted source), and similar. For every hit, trace whether it's (a) validated against the authenticated principal's real memberships before use, or (b) trusted outright. Fix every (b).

## Pitfalls

- **Trusting a header your own gateway sets, but also accepting it directly from the internet.** If `X-Tenant-ID` is meant to be gateway-injected, your internal services must be unreachable from outside that gateway — otherwise an attacker just calls the internal service directly and sets the header themselves. Network topology has to back up the trust assumption.
- **Mixing up "authenticated" with "authorized for this tenant."** A valid, signed JWT proves *who the user is* — it doesn't automatically prove they should see tenant X's data unless the tenant claim is actually inside the token and checked, or their membership is checked at request time.
- **Module-level or global variables for context in async runtimes.** Under concurrent request handling, a naive `let currentTenant` global gets overwritten mid-flight by a different request on the same event loop, silently mixing tenant contexts. Use `AsyncLocalStorage`/`contextvars`/framework-provided per-request context, not a shared mutable variable.
- **Forgetting webhooks and third-party callbacks.** Incoming webhooks (Stripe, Twilio, a partner integration) often carry no session or JWT at all — the "trusted signal" has to be a per-tenant signing secret or similarly verifiable proof, resolved server-side, not a tenant ID embedded in the webhook payload itself.
- **Long-lived tokens with stale tenant claims.** If a user is removed from a tenant, does their still-valid JWT (issued before removal) continue to carry the old tenant claim until it expires? Either keep token lifetimes short, check revocation, or re-verify membership server-side on sensitive operations rather than trusting the claim blindly forever.
- **Background jobs re-trusting a bare string.** A job queue message with `{ tenantId: "acme" }` is just as forgeable as an HTTP header if anything in your system could enqueue a job with an arbitrary payload (a bug, an internal tool, a compromised service). The enqueuing code's own trust chain matters as much as the job consumer's.
- **Debug/impersonation backdoors left trusting client input "just for staging."** "We only check the header in dev mode" is exactly the kind of conditional that survives into production because nobody remembers to remove it.

## Terms used

- **Trusted signal** — a value the server itself established or independently verified (session, signed token claim, resolved subdomain, database-backed API key lookup), as opposed to a value merely stated by the client.
- **JWT claim** — a field inside a JSON Web Token's signed payload (e.g., `tenant_id`, `tid`, `org_id`); trustworthy only after the token's signature is verified against the issuer's keys.
- **Session context** — server-side (or signed/encrypted client-side) state established at login, looked up by a session identifier the client can't forge or alter.
- **Continuation-local storage / AsyncLocalStorage / contextvars** — mechanisms for carrying per-request context through asynchronous call chains without it leaking across concurrent requests, replacing thread-locals in event-loop runtimes.
- **Fail closed** — the design stance that absence or ambiguity of required information (here, tenant context) results in denial, not a default/fallback that proceeds anyway.
- **Trust boundary** — any point where a request or message crosses between systems, processes, or privilege levels (HTTP edge, queue, service-to-service call) where prior assumptions about "this is already validated" no longer automatically hold.

## Going deeper

- Read the JWT spec sections on registered claims and how libraries like `jsonwebtoken` or `jose` enforce signature verification *before* claim access — the bug pattern "decoded the token but never checked the signature" is a close cousin of trusting client input.
- Look at how major identity platforms model tenancy in tokens: Azure AD's `tid` claim, Auth0's organizations feature, AWS Cognito's app client and group claims — each is a worked example of "tenant identity travels inside a signed credential, not a query parameter."
- For the async-context-leak failure mode specifically, read your runtime's documentation on request-scoped storage (Node's `AsyncLocalStorage`, Python's `contextvars`, Go's `context.Context` passed explicitly through call chains) — Go's model, where context is an explicit function parameter everywhere, is a useful contrast to implicit thread-locals because it makes the propagation visible in every function signature.
- OWASP's guidance on broken access control and IDOR (Insecure Direct Object Reference) is the security-literature framing of the same failure this lesson describes — a client-controlled identifier used to select a resource without server-side authorization checks.

## Check yourself

<details>
<summary>Q1: A request arrives with a valid, signed session cookie AND a `X-Tenant-ID: acme-corp` header. The session's tenant is `beta-inc`. What should the server do?</summary>

Use `beta-inc` from the trusted session, and either ignore the header entirely or treat the mismatch as suspicious and reject the request — never switch to `acme-corp` because the header said so.
</details>

<details>
<summary>Q2: Why is "we validated the tenant ID exists in our database" not sufficient proof that a request should be allowed to act as that tenant?</summary>

Existence checks confirm the tenant ID is real, not that *this* requester is authorized for it. An attacker supplying a valid competitor's tenant ID passes an existence check trivially — the missing piece is verifying the requester's own membership/authorization against that specific tenant, from a trusted source.
</details>

<details>
<summary>Q3: What's wrong with storing the current request's tenant ID in a plain module-level variable in a Node.js app?</summary>

Node's event loop interleaves concurrent requests; a shared mutable module-level variable can be overwritten by a different request's tenant before the first request finishes using it, silently mixing tenant data across concurrent operations. Use `AsyncLocalStorage` or explicit parameter passing instead.
</details>

<details>
<summary>Q4: A support engineer needs to view tenant Acme's data through an internal admin tool by selecting it from a dropdown. Is that a violation of "never trust client-supplied tenant IDs"?</summary>

Not if it's validated: the client is choosing among tenants the authenticated support engineer is actually authorized to access (checked server-side against a real permissions/membership record), not asserting an arbitrary tenant ID that's accepted at face value. The distinction is verification against the authenticated principal's real rights, not the mere presence of a client-sent value.
</details>

<details>
<summary>Q5: A background job message contains `{ tenantId: "acme" }`. Is that automatically safe to trust?</summary>

No — it's only as trustworthy as the process that enqueued it. If the enqueuing code itself derived that tenant ID from a trusted source (a verified request context), it's fine; if anything could enqueue arbitrary job payloads (a bug, a compromised internal tool), the job consumer needs its own re-validation, not blind trust in the message body.
</details>

## TL;DR

- Tenant context must be **derived** from a source the server trusts (session, signed token claim, resolved subdomain, database-backed API key/cert lookup) — never **asserted** by the client in a body field, query param, or unvalidated header.
- The test: if an attacker flipped the value to a different tenant's ID, does anything independently verify they were allowed to? If not, it's a hole.
- Existence-checking a tenant ID against your database proves the ID is real, not that the requester is authorized for it — that's a different check.
- Extract tenant context once, early, in a single middleware/interceptor — don't scatter ad-hoc extraction logic across handlers.
- Propagate context explicitly (continuation-local storage, explicit parameters) — never a shared mutable global in concurrent/async runtimes.
- Fail closed: missing or invalid tenant context is a rejection (401/403), never a silent default.
- Client-sent tenant hints are acceptable only when validated against the authenticated principal's actual memberships/authorization — chosen from a verified list, not asserted from nothing.
- Every trust boundary crossing (queue, job, service-to-service call, webhook) needs its own re-derivation or verification — a bare tenant ID string in a message is only as trustworthy as whatever produced it.
- The highest-value audit you can run on a multi-tenant codebase: grep for tenant identifiers read directly from request bodies, query strings, or client-set headers and used without validation.
