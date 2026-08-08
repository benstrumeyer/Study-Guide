# L03 — Secure by Default — Making the Safe Choice the Only Choice

## Intuition

Picture two versions of the same new API endpoint. In version A, the engineer writes the handler, wires it into the router, and it works — anyone with a valid session token can call it, it returns full object payloads, and if the authorization check throws an exception the request... still goes through, because the `try/catch` around it swallows errors and falls into a `return next()`. In version B, the endpoint doesn't respond to anything until an explicit `@requiresRole('admin')` decorator is added, the serializer only returns fields on an allowlist, and if the authorization check throws, the framework's global error boundary turns that into a 500 with no data returned.

Both engineers were equally rushed. Both skipped writing a threat model. Only one of them shipped a hole — because the *default* did the remembering for them.

That's the whole idea of this lesson. You cannot rely on every engineer, on every PR, on every Friday afternoon deploy, to consciously think "is this secure?" People are inconsistent; defaults are not. Secure by default means: when someone does nothing extra — doesn't add a check, doesn't configure a permission, doesn't handle an edge case — the system fails toward safety, not toward exposure. The insecure path should require *deliberate, visible, reviewable* extra work. The secure path should be the path of least resistance.

This is different from L02 (deciding *when* a feature needs a threat model) and different from L04 (catching mistakes in CI before merge). This lesson is about code-level and API-level design habits that make the mistake structurally hard to make in the first place — the layer beneath both of those.

## What's actually happening

Three related principles do the work here, and it's worth pulling them apart because they get conflated:

**1. Secure defaults.** Every configurable behavior has a default value when nobody sets it explicitly. The question is: what happens when nobody sets it? A CORS middleware with no config defaulting to `Access-Control-Allow-Origin: *` is an insecure default. A database client defaulting to `sslmode=disable` is an insecure default. A new user role defaulting to `isAdmin: true` because someone forgot to set it explicitly on account creation is an insecure default. The fix isn't "remember to set it" — it's "the default value is the safe one, and enabling anything riskier is an opt-in."

**2. Least privilege by default.** Every actor — a user, a service account, an API key, a background job — should start with the minimum access needed to do its job, and nothing more. This shows up at multiple altitudes: a new database role should not inherit `SUPERUSER`; a new IAM policy should not be `*:*` on `Resource: *`; a new API endpoint should not be reachable without an explicit authorization check; a new microservice's service account should not have write access to every table because "we'll need it eventually." Access is granted incrementally, on demonstrated need, not subtracted later from an overly broad starting point (because it never gets subtracted — see Pitfalls).

**3. Fail securely.** When something goes wrong — an exception, a timeout, a malformed input, a downstream service that's unreachable — the system should fail *closed* (deny, reject, decline) rather than *open* (allow, default-permit, proceed anyway). This is the one engineers violate most often by accident, because "fail open" often looks like "the code that doesn't crash." A `try { checkPermission(user) } catch (e) { /* log and continue */ }` around an authorization check is a textbook fail-open bug — the exception path silently grants access. The correct shape is: no permission check result means no access, full stop.

Underneath all three is **defense in depth**: don't rely on a single control. If the network firewall is the only thing stopping an unauthenticated request from reaching an internal admin panel, and someone mis-configures the firewall, there's nothing else standing between an attacker and root access. Defense in depth at the code level means stacking independent, non-redundant checks — authentication *and* authorization *and* input validation *and* output encoding — so that one broken layer doesn't equal total compromise. It's not "add more security theater," it's "assume any single control will eventually fail or be misconfigured, and don't let that be catastrophic."

The unifying insight: secure-by-default isn't a checklist item you complete once. It's a set of *default postures* baked into frameworks, base classes, scaffolding templates, and code review norms, so that the secure behavior happens even when nobody in the room is thinking about security that day.

### Defense in depth traced through a single request

It helps to see all three principles stacked on one request instead of discussed in the abstract. Take `PATCH /cases/482/notes` — a user editing a case note.

1. **Authentication** — is there a valid session at all? (Layer 1: reject anonymous callers.)
2. **Authorization** — does *this* session's user have edit rights on *case 482 specifically*, not just "notes" as a resource class? (Layer 2: reject callers who are real but not entitled.)
3. **Input validation** — is the note body within length limits, the right content type, free of a payload trying to smuggle a role change (`{"note": "...", "role": "admin"}` via mass assignment)? (Layer 3: reject well-authenticated, well-authorized requests carrying malformed or malicious data.)
4. **Output encoding** — when this note is later rendered back to another user in the case thread, is it HTML-escaped so a note body containing `<script>` doesn't execute in someone else's browser? (Layer 4: contain what got stored, in case layers 1-3 ever miss something.)

```mermaid
flowchart TD
    R["PATCH /cases/482/notes"] --> L1{"Authentication:<br/>valid session?"}
    L1 -->|No| D1["Reject anonymous caller"]
    L1 -->|Yes| L2{"Authorization:<br/>owns case 482?"}
    L2 -->|No| D2["Reject entitled-but-wrong caller"]
    L2 -->|Yes| L3{"Input validation:<br/>note body well-formed?"}
    L3 -->|No| D3["Reject malformed or<br/>malicious payload"]
    L3 -->|Yes| L4["Output encoding:<br/>HTML-escape on render"]
    L4 --> S["Note stored and<br/>safely rendered"]
```
*Four independent layers on one request — a gap in one (layer 2's BOLA bug) doesn't remove the others.*

Four independent layers, each catching a different failure class. If layer 2 has a bug (the BOLA case from Step 3 below), layers 1, 3, and 4 don't fix it — but layer 4 might mean a stored-XSS payload that slipped past validation still can't execute. That's what "defense in depth" cashes out to at code level: not four copies of the same check, four *different* checks, each covering a gap the others don't.

### How much of this is a framework choice vs. a per-PR habit

Worth naming explicitly: some of these defaults are decided once, at framework-selection time, and some have to be re-decided on every PR. "Batteries-included" frameworks (Django, Rails, Spring Security) ship CSRF protection, HTML auto-escaping, and parameterized queries on by default — an engineer has to actively opt out to introduce the vulnerable version. Minimal frameworks (Express with no security middleware, a bare Go `net/http` server) give you none of that by default — every one of those protections is something your team has to add and then keep adding on every new route, because the framework won't do it for you. This isn't an argument for one over the other (minimal frameworks have real tradeoffs in the other direction), but it is the reason the *same* audit run against two services on different frameworks can turn up wildly different amounts of work: a minimal-framework service usually needs a shared middleware layer built once (auth, validation, escaping) so individual routes inherit the safe behavior instead of re-implementing it.

## The workflow

This isn't a one-time audit — it's a habit loop that recurs every time you touch an entry point, plus a periodic sweep. Here's the practical sequence:

Before walking your own entry points, it helps to have a reference of what "insecure default" vs. "secure default" looks like across the risk areas that show up in almost every service — you'll recognize several of these in your own audit:

| Risk area | Common insecure default | Secure default |
|---|---|---|
| CORS | `Access-Control-Allow-Origin: *` because it "just works" in dev | Explicit origin allowlist; credentials-mode requests never get `*` |
| Session cookies | `Secure`/`HttpOnly`/`SameSite` unset, relying on framework docs nobody read | `HttpOnly; Secure; SameSite=Lax` (or `Strict`) set at the session-middleware level, not per-route |
| Deserialization | Generic deserializer (`pickle`, unrestricted `ObjectInputStream`, `yaml.load`) accepting arbitrary types | Schema-constrained deserialization (`yaml.safe_load`, allowlisted class deserializers) |
| Redirects | `redirect(req.query.next)` following any URL the client supplies | Redirect targets validated against an allowlist of internal paths |
| File upload | Accept any content-type/extension, store at attacker-chosen path | Allowlist extensions/MIME types, re-derive filename server-side, store outside the web root |
| Error responses | Stack traces / SQL errors returned to the client "to help debugging" | Generic error message to the client, full detail only in server-side logs |
| Password reset tokens | Long-lived, non-single-use, predictable | Short-lived (minutes), single-use, cryptographically random, invalidated on use |
| Rate limiting | None on auth-adjacent endpoints (login, password reset, OTP verify) | Default rate limit applied by the framework to any route tagged auth-sensitive, not opt-in per route |
| New DB role / service account | Inherits broad grants from a shared template role | Created with zero grants; specific `GRANT`s added per demonstrated need |

None of these require a new tool — they're the difference between a framework/library default nobody overrode and one somebody consciously chose. The pattern in every row is the same: the risky behavior is what happens when a busy engineer does *nothing extra*.

**Step 1 — Inventory entry points.** An "entry point" is anywhere untrusted input or an external actor crosses into your system: HTTP routes, RPC/gRPC methods, message queue consumers, cron/scheduled jobs that read external data, webhook receivers, GraphQL resolvers, CLI flags, file uploads, even internal service-to-service calls if the calling service isn't fully trusted. List them. For most services this is a route table plus a resolver map — usually smaller than people expect once written down.

**Step 2 — Classify each one: open or closed by default?** For each entry point, ask: *if the authorization/permission code were deleted right now, would this endpoint still respond?* If yes, it's open-by-default — it works unless something actively blocks it. If no — it 404s or 403s until something actively allows it — it's closed-by-default. You want closed-by-default everywhere except the genuinely public surface (health checks, login page, public marketing content).

**Step 3 — Classify each one: permissive or least-privilege?** For entry points that do require auth, ask what scope of access they grant. Does `GET /api/users/:id` check that the caller *is* that user (or has an explicit elevated role), or does it just check "any authenticated user" and rely on the frontend not to link to other people's IDs? The latter is a permissive default — it grants access to a *resource class* when it should grant access to a *specific resource instance*. This is the single most common real-world default-posture bug (broken object-level authorization, OWASP API Security's #1).

**Step 4 — Check the failure path, not just the happy path.** For each check (auth check, permission check, rate limiter, input validator), trace what happens if it throws, times out, or receives a value it doesn't recognize. Concretely:
- Does an unhandled exception in middleware fall through to the handler, or does it halt the request?
- Does a feature flag service being unreachable default to "flag on" or "flag off"? (For anything security-relevant — e.g., "is MFA enforced" — unreachable must mean the *stricter* behavior, not "skip it.")
- Does an `switch` / `if-elif` chain over a role or permission string have a `default` case that denies, or does it fall through with no `else` and implicitly permit?

**Step 5 — Rewrite the worst offenders, don't boil the ocean.** You will not fix every entry point in one pass. Pick the ones where the blast radius is largest (auth-adjacent, data-modifying, or handling PII) and rewrite those first. Each rewrite should be small and reviewable — this is a code-review-sized change, not a redesign.

**Step 6 — Push the fix into the default, not just the instance.** If you fixed one endpoint's fail-open bug, ask: is this pattern repeated elsewhere? Can the *framework* enforce it instead of the *endpoint*? This is the highest-leverage move in this lesson — see the worked example below.

## Produce the artifact

**Artifact: a default-posture audit of one owned service's entry points, with at least two rewritten into secure-by-default versions and a one-line rationale each.**

Below is a worked example against a small internal "case management" service (the kind of service that shows up across most SaaS backends) to show the shape the artifact should take. Substitute your own service's real routes.

### Entry point inventory & posture table

| Entry point | Open or closed by default? | Permissive or least-privilege? | Fails how? | Verdict |
|---|---|---|---|---|
| `POST /login` | Open (must be public) | N/A | Wrong password → generic 401 | OK as-is |
| `GET /cases/:id` | Open — any authenticated user gets a response | Permissive — checks "logged in," not "owns this case" | Auth check throws → 500 with case data still attached (bug) | **Rewrite** |
| `DELETE /cases/:id` | Open — same handler chain as GET | Permissive — same as above, plus no role check for "can this user delete" | Same fail-open bug | **Rewrite** |
| `POST /admin/export-all-cases` | Closed — behind `@requiresRole('admin')` decorator | Least-privilege — admin-only | Missing role → 403 explicitly | OK as-is |
| `POST /webhooks/billing-provider` | Open — no auth header expected (webhook) | N/A but unauthenticated by design | No signature verification currently (accepts any POST body) | **Flag for L04/L05, out of scope here** |
| `internal-rpc GetCaseInternal` (service-to-service) | Open — internal network trust only | Permissive — no per-caller scoping, any internal service can fetch any case | No fallback; network ACL is the only control | Defense-in-depth gap, noted, not rewritten this pass |

### Rewrite 1 — `GET /cases/:id`

**Before:**
```js
router.get('/cases/:id', authenticate, async (req, res) => {
  try {
    const isMember = await checkTeamMembership(req.user, req.params.id);
    // if this throws, we never reach the next line —
    // but if checkTeamMembership resolves to undefined/false,
    // execution still continues below unchecked
  } catch (e) {
    logger.warn('membership check failed', e);
  }
  const caseData = await db.cases.findById(req.params.id);
  res.json(caseData);
});
```
The bug: the `catch` swallows the error and execution falls through to fetching and returning the case regardless of what `isMember` was. There is no `if (!isMember) return res.status(403)`. This isn't hypothetical — it's the single most common shape of a fail-open bug: a check is *performed* but its result is never *enforced*, or enforcement lives inside a `try` block whose failure path bypasses it.

**After:**
```js
router.get('/cases/:id', authenticate, async (req, res) => {
  const isMember = await checkTeamMembership(req.user, req.params.id)
    .catch(() => false); // any failure of the check = deny, not skip

  if (!isMember) {
    return res.status(403).json({ error: 'forbidden' });
  }
  const caseData = await db.cases.findById(req.params.id);
  res.json(caseData);
});
```
**Rationale:** the authorization result is now enforced with an explicit `if`, and any failure in checking it — thrown exception or a slow/unreachable dependency — resolves to `false` (deny) rather than silently proceeding, turning a fail-open bug into fail-secure by construction.

### Rewrite 2 — `internal-rpc GetCaseInternal` (permissive → least-privilege)

**Before:** any internal service holding a valid service token can call `GetCaseInternal(caseId)` for *any* case, because the only check is "is this a recognized internal service," not "does this specific service need this specific case." The billing service, which only ever needs case *status* and *amount*, can pull full case notes including client PII, because nobody scoped the RPC.

**After:** split into two calls — `GetCaseBillingSummary(caseId)` returning only `{status, amount, dueDate}` for services whose token scope includes `billing:read`, and keep `GetCaseFull(caseId)` restricted to the case-management service's own token scope. Token scopes are checked server-side against a static allowlist per RPC method, not left to caller discretion.

**Rationale:** narrowing the RPC surface to the minimum fields and minimum caller set means a compromised or buggy billing service can leak amounts, not client notes — this is least-privilege applied at the service-to-service boundary, not just the human-user boundary.

### Rewrite 3 — a config-level default, not a code-level one

Not every fix is a code diff. The `internal-rpc` example above needed new code, but a large fraction of default-posture problems are single-line config changes that never got made because nobody flagged them during the audit.

**Before** (CORS middleware config, copied from a tutorial during initial scaffolding and never revisited):
```js
app.use(cors({ origin: true, credentials: true }));
```
`origin: true` reflects whatever `Origin` header the browser sends back as an allowed origin — combined with `credentials: true`, this means any website on the internet can make an authenticated, cookie-bearing request to this API from a logged-in user's browser and read the response.

**After:**
```js
const ALLOWED_ORIGINS = ['https://app.example.com', 'https://admin.example.com'];
app.use(cors({
  origin: (origin, cb) => cb(null, ALLOWED_ORIGINS.includes(origin)),
  credentials: true,
}));
```
**Rationale:** restores a secure default (explicit origin allowlist instead of reflect-any-origin) — this is a config-only change, no business logic touched, and it closes a cross-origin credentialed-request hole that a code-level audit alone would miss if the reviewer were only reading route handlers and not middleware setup.

### Format for your own audit

When you produce this for a real service, the table plus two rewrites (each with a before/after snippet and a one-line rationale) is the whole artifact — don't pad it. The rationale line should name *which* of the three principles the rewrite restores (secure default / least privilege / fail-secure) so a reviewer can see the reasoning, not just the diff.

## Pitfalls

- **"We'll tighten it later."** Broad access granted at creation time ("just give the new service admin on the DB for now, we'll scope it down before launch") almost never gets scoped down, because there's no forcing function once it works. Grant narrow from the start; widening on demonstrated need is a five-minute PR, narrowing later requires an audit nobody schedules.
- **Confusing "authenticated" with "authorized."** The most common real bug in the inventory step above: a check that verifies *who* the caller is but not *what they're allowed to touch*. `authenticate` middleware answers "is there a valid session," not "does this session own this resource." Every entry point that takes a resource ID needs an explicit ownership/scope check, separate from authentication.
- **Fail-open by accident via exception swallowing.** `catch (e) { log(e) }` with no re-throw and no explicit deny is the single most repeated fail-open shape. Grep your codebase for security-relevant `try/catch` blocks and check whether the catch path denies or silently proceeds.
- **Feature flags and circuit breakers defaulting the wrong way.** If your feature-flag service is unreachable, does the SDK default to "flag off" or "flag on"? For a flag like `enforce_mfa` or `require_email_verification`, "unreachable = off" is a fail-open outage waiting to happen. Check your flag SDK's documented unreachable-behavior for every security-relevant flag.
- **One control doing all the work (no defense in depth).** If the *only* thing preventing an internal admin tool from being internet-reachable is "it's not in the public load balancer config," one misconfigured ingress rule is a full compromise. Stack authentication on the tool itself even though the network is "supposed" to block it.
- **Copy-pasted route handlers propagating the same bug N times.** If entry point A has a fail-open auth check and someone copies it as the starting point for entry points B through F, you now have six vulnerable endpoints from one bad pattern. This is why Step 6 (push the fix into the framework/base handler, not just the instance) matters more than fixing one route.
- **Secure-by-default configs get silently overridden downstream.** A library ships with `verify: true` as the TLS default, but a config file three layers down sets `NODE_TLS_REJECT_UNAUTHORIZED=0` "temporarily" for a local debugging session and it ships to prod in an env var nobody audited. Secure defaults only hold if nothing downstream is allowed to casually override them without review.
- **Treating "least privilege" as a one-time provisioning step instead of an ongoing one.** Permissions accrete — someone gets temporary access for an incident and it's never revoked; a service integration gets broadened for one feature and the broadened scope outlives the feature. Least-privilege-by-default needs periodic re-review (see L05 for the dependency-equivalent problem, L09 for how incidents should trigger this review).
- **Over-restricting until engineers route around it.** The inverse failure: if "secure by default" is implemented as friction with no fast, legitimate path to request more access, engineers create shared service accounts, hardcode credentials, or disable the check locally "just for now" — and now you have a shadow insecure system running next to the sanctioned one. The safe default has to come with a fast, low-friction, auditable way to request more access, or people will build around it.
- **Trusting the client to enforce a server-side rule.** A permission check implemented as "hide the delete button unless the user is an admin" instead of "reject the delete request server-side unless the user is an admin" isn't a secure default at all — it's UI polish. Any check that determines what a user is *allowed* to do must be enforced where the client cannot bypass it, full stop; client-side checks are a UX nicety layered on top, never the control itself.
- **New team members inheriting the "senior" onboarding template.** A subtle least-privilege failure: onboarding scripts or IAM templates cloned from a senior/founding engineer's access profile grant every new hire the same broad footprint that person accumulated over years, rather than the minimal footprint appropriate to their actual role. The default template itself needs periodic re-scoping, not just individual grants.

## Terms used

- **Secure default** — the behavior a system exhibits when a setting is left unconfigured; should be the safest available option, with anything riskier requiring explicit opt-in.
- **Least privilege** — an actor (user, service, key) should hold only the access required for its current task, no more, granted incrementally rather than subtracted from a broad starting grant.
- **Fail securely (fail closed)** — when a check errors, times out, or can't complete, the system denies/rejects by default rather than proceeding as if the check passed (the opposite, dangerous behavior is "fail open").
- **Defense in depth** — layering multiple independent security controls so that the failure or misconfiguration of any single one does not result in full compromise.
- **Open-by-default entry point** — an endpoint/handler that responds unless something actively blocks it (the risky posture for anything non-public).
- **Closed-by-default entry point** — an endpoint/handler that does nothing (404/403) until something actively grants access (the target posture for private surfaces).
- **Broken object-level authorization (BOLA/IDOR)** — authenticating a caller correctly but failing to verify they're allowed to access the *specific resource instance* they requested, not just resources of that type in general.
- **Permissive default** — a configuration or check that grants a broad scope of access unless narrowed (the opposite of least-privilege-by-default).
- **Fail-open exception swallowing** — a `try/catch` around a security check where the catch path logs and continues instead of denying, silently turning any exception into an access grant.
- **Scoped credential / token scope** — a credential (API key, service token) restricted to a specific, minimal set of operations or resources rather than a blanket grant.
- **Blast radius** — the scope of damage possible if a given control fails or a given credential is compromised; a key lens for deciding what to rewrite first.

## Going deeper

- **OWASP API Security Top 10** — API1:2023 Broken Object Level Authorization and API5:2023 Broken Function Level Authorization are the formalized versions of the "permissive by default" failure mode in this lesson; worth reading against your own audit table. See the corpus guide: `../owasp-top-10/_index.md`.
- **Authorization patterns** — this lesson assumes you have somewhere principled to *put* the ownership/scope check (middleware, policy engine, resource-level guard). See `../authorization/_index.md` for the deeper patterns (RBAC vs ABAC, policy-as-code engines like OPA) referenced only briefly here.
- **The next lesson in this ladder, L04 (`./L04-sast-secrets-pr-checklist.md`)**, catches some of these same bugs (unhandled exceptions around security checks, hardcoded credentials) mechanically at PR time via static analysis — treat this lesson as the design habit and L04 as the safety net for when the habit lapses.
- **L08 (`./L08-secure-deploy-and-runtime.md`)** extends secure-by-default from application code into infrastructure — least-privilege IAM roles, hardened base images, secrets injected at runtime rather than baked into images. Same three principles (secure default, least privilege, fail securely), one layer down the stack.
- **Security headers** (`../security-headers/_index.md`) are a specific, high-leverage instance of "secure default at the framework level" — e.g., a web framework that sets `Content-Security-Policy` and `X-Content-Type-Options` by default versus one that requires every app to remember to add them.
- **Fail-secure vs. fail-safe in safety engineering** — the terms originated in physical/industrial safety engineering (a fail-secure door lock stays locked on power loss; a fail-safe fire door unlocks on power loss so people aren't trapped). Software borrows "fail securely" from the door-lock sense: on failure, default to the state that limits an attacker's access, even at the cost of some availability. Recognizing when availability should win instead (rare, and usually only for life-safety-adjacent systems) is itself a design decision worth writing down, not defaulting into.
- **Framework "batteries included" security defaults** — reading a mainstream framework's own security documentation (Django's security overview, Rails' Secure Headers/CSRF guides, Spring Security's default filter chain) is one of the fastest ways to calibrate what "off the shelf secure default" looks like, and to spot where your team's minimal-framework stack is missing the equivalent.
- **`../secrets-management/_index.md`** — a secure default that recurs constantly and deserves its own guide: credentials and API keys defaulting to "injected at deploy/runtime" rather than "committed or hardcoded," the config-level sibling of the code-level defaults in this lesson.
- **Cross-link forward to L06 (`./L06-testing-for-abuse-cases.md`)** — once you've rewritten an entry point to fail securely, the natural next question is "how do I prove it stays that way as the code evolves?" That's a test written against the abuse case (what happens when the permission check throws), not just the happy path — the subject of L06.
