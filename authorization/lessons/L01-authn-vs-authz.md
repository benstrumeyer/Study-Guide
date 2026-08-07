# Lesson 1 — Authentication Is Not Authorization

> **A stamped passport opens the border, not every room**: proving who you are and deciding what you're allowed to do are two separate jobs, enforced at two separate points, and collapsing them into one is the single most common source of data leaks in web applications.

**Tier:** Beginner  ·  **Lesson handle:** An annotated protected endpoint that marks the exact authentication line and the exact authorization line(s) — or a written note identifying what's missing.

---

## Intuition

Picture a busy nightclub on a Saturday night.

There is a bouncer at the front door. His job is narrow and specific: he checks your ID, confirms you are who you say you are, and decides whether you're old enough to be on the premises at all. When he waves you through, he stamps your wrist. That stamp says one thing — "this person is a verified adult who passed the door check." It does not say what you're allowed to drink, whether you're on the VIP list, whether you have a reserved booth in the back room, or whether you're allowed backstage.

Once you're inside, a completely different set of gatekeepers takes over. The host at the velvet rope by the VIP section looks at your wristband and cross-checks it against the reservation list. The backstage manager asks for a laminate. The bartender checks whether your tab is open and whether your card is on file. Each of these checks is a separate, independent decision about a specific thing you want to do in a specific place.

The bouncer and the host are doing entirely different jobs, even though they're both "checking" something. If the nightclub collapsed those two jobs into one — if the bouncer just said "you're verified, you can do anything you want in here" — people would walk into private rooms, help themselves to the VIP bar, and wander backstage. The bouncer's check is **authentication**: it establishes your identity and baseline eligibility. Every subsequent check is **authorization**: it decides whether this specific identity is allowed to take this specific action on this specific thing.

This is not a metaphor that breaks down at the edges. It maps almost perfectly to how web systems work:

- The bouncer's stamp = your session cookie, JWT, or API key. Proof that you authenticated.
- The door check = your application's authentication middleware, which validates that token.
- The host, the backstage manager, the bartender = your authorization checks, which run at each endpoint before any privileged action or data access.

When you see a production incident where "user A was able to see user B's data," it almost always traces back to one failure: the application checked the stamp but forgot to check the list.

---

## What's Actually Happening

### The two questions

Every protected operation in a system can be understood as two sequential questions:

1. **Who is making this request?** — This is the authentication question. The answer is a **subject** (also called a **principal**): a trustworthy identity the system can reason about. "This request comes from user ID 4821, authenticated via a valid signed token." At this point, the system knows *who*, but has made zero commitments about what they can do.

2. **Is this subject allowed to perform this action on this resource?** — This is the authorization question. The answer is a binary decision — permit or deny — but the inputs are richer: the identity of the subject, the action they're attempting (read, write, delete, approve), and the specific resource they want to act on (this invoice, this document, this user record). "Is user 4821 allowed to DELETE invoice #9973?"

These two questions feel related because they're both about security. But they are mechanically different:

- Authentication happens **once per request**, at the perimeter, when the token or session is validated.
- Authorization happens **at every gate** — potentially multiple times in a single request, once per resource or action the code touches.
- Authentication is **binary and stateless** with respect to the domain: either the credential is valid or it isn't. Authorization is **contextual**: it depends on the relationship between this subject and this specific resource.

### The request lifecycle

Tracing a typical HTTP request through a server helps make the sequence concrete:

**Step 1 — Token arrives.** The client sends a request with a credential: a `Bearer` token in the `Authorization` header, a session cookie, an API key. This credential is untrusted input. The server has not yet established who is making the request.

**Step 2 — Authentication middleware runs.** The middleware validates the credential: checks the signature (for a JWT), looks up the session in the datastore, or verifies the API key against the database. If validation fails, the server responds with **401 Unauthorized** — meaning "I don't know who you are." If validation succeeds, the middleware extracts a trustworthy **subject** (a user ID, a service account, an identity object) and attaches it to the request context. Authentication is now complete.

**Step 3 — The request reaches the handler.** The handler has access to the authenticated subject. But now it must answer the authorization question before doing anything meaningful. Can this subject perform this action? On this specific resource?

**Step 4 — Authorization check(s) run.** The handler (or a layer just before it) asks: is subject X allowed to do action Y on resource Z? This might be a simple role check ("is this user an admin?"), a resource ownership check ("does this user own this invoice?"), or a policy evaluation. If the check fails, the server responds with **403 Forbidden** — meaning "I know who you are, but you're not allowed to do this." If the check passes, execution continues.

**Step 5 — Side effects happen.** The database query runs, the record is modified, the email is sent. Side effects happen *after* authorization, never before.

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Auth Middleware
    participant H as Handler
    participant D as Database

    C->>M: Request + credential (token / cookie / API key)
    alt credential missing or invalid
        M-->>C: 401 Unauthorized
    else credential valid
        M->>M: Extract trustworthy subject
        M->>H: Forward request + subject
        H->>D: Fetch resource
        alt subject not authorized for this resource
            H-->>C: 403 Forbidden
        else subject authorized
            H->>D: Perform side effects
            H-->>C: 200 OK + data
        end
    end
```

**Authentication happens once at the perimeter; authorization is checked again, per resource, inside the handler — and only after both pass do side effects run.**

The critical insight is in step 3: the handler receives a *trustworthy* subject, but a trustworthy subject is not an authorized subject. Trustworthy means "we know who this is." Authorized means "this specific identity is allowed to do this specific thing." Those are different claims.

### Why conflation is the number-one beginner bug

The most common mistake looks like this, in pseudocode:

```
function getInvoice(req, res) {
  // Authentication check
  if (!req.user) {
    return res.status(401).send("Not authenticated")
  }

  // No authorization check — just fetch the record
  const invoice = db.getInvoice(req.params.invoiceId)
  return res.json(invoice)
}
```

This code successfully separates the authentication check (the `if (!req.user)` guard) from the handler logic. But it has *no authorization*. Any authenticated user can fetch any invoice by knowing or guessing its ID. This is the classic **IDOR — Insecure Direct Object Reference** pattern: the only thing standing between user A and user B's data is whether user A can guess user B's resource ID. In a sequential integer system, that is trivially easy.

The fix is exactly one additional check:

```
function getInvoice(req, res) {
  if (!req.user) {
    return res.status(401).send("Not authenticated")
  }

  const invoice = db.getInvoice(req.params.invoiceId)

  // Authorization check — is this user allowed to see this invoice?
  if (!invoice || invoice.ownerId !== req.user.id) {
    return res.status(403).send("Forbidden")
  }

  return res.json(invoice)
}
```

Notice that the authorization check cannot happen *before* fetching the record, because the check depends on data inside the record (the `ownerId`). This is why authorization is not just a gate you add once at the front — it often lives *in* the handler, woven around the data access.

### 401 vs 403: they are not interchangeable

This distinction matters more than it looks. Both are error responses, but they mean different things to clients:

- **401 Unauthorized** means "I do not know who you are. Present credentials." A well-behaved client receiving a 401 should prompt the user to log in, refresh the token, or re-authenticate.
- **403 Forbidden** means "I know exactly who you are, and you are not allowed to do this." No amount of re-authentication will fix a 403 — the problem is the permission, not the identity.

Returning 403 when you should return 401 (because authentication actually failed) confuses clients and breaks retry logic. Returning 401 when you should return 403 (because the user is authenticated but not authorized) sends the user through a pointless re-login loop and leaks information — it implies that *some* authenticated user might be able to do this, which might be true but is often not what you want to communicate.

```mermaid
flowchart TD
    A[Request rejected] --> B{Do we know who\nthe requester is?}
    B -->|No credential, or invalid/expired| C["401 Unauthorized\n(re-authenticate)"]
    B -->|Yes, identity confirmed| D{Is this identity allowed to do\nthis action on this resource?}
    D -->|No| E["403 Forbidden\n(re-authentication won't help)"]
    D -->|Yes| F[Proceed with request]
```

**401 means "I don't know you"; 403 means "I know you, and the answer is no" — mixing them up breaks client retry logic and leaks information about what exists.**

### The spectrum from coarse to fine

Authorization is not a single dial set to "on" or "off." It is a spectrum from very coarse to very fine, and where you land on that spectrum determines what class of bugs you're exposed to.

**Coarse authorization (any logged-in user):** The check is just "is there an authenticated subject?" This is appropriate for truly public-facing authenticated content — a dashboard that shows only the current user's own summary data, with no way to specify a different user's ID. The authentication check and the authorization check are the same gate. This is the safest possible design *only when* the underlying data is already scoped to the requester.

**Role-based authorization (this role can perform this action type):** The check asks whether the subject has a particular role — "admin," "editor," "viewer." This is appropriate for actions that are not resource-specific: "only admins can create new user accounts," "only editors can publish articles." The check runs before or at the handler, without needing to load the specific resource.

**Resource-level authorization (this subject can perform this action on this specific object):** The check asks whether the subject has permission to interact with the particular record being requested. This is the most precise form and the one most often missing. It cannot be pushed into generic middleware because it depends on data inside the resource.

These levels are not mutually exclusive. A well-designed endpoint often performs multiple checks in sequence: "is this user authenticated? → do they have the 'editor' role? → do they own or have been granted access to this specific document?" Each check is its own authorization decision.

### Session-based vs token-based authentication — the authz question is the same

Beginners sometimes think that switching from session authentication to JWT authentication changes the authorization story. It does not.

With session-based authentication, the server stores session state and the client sends a session ID. When the session ID arrives, the server looks it up and retrieves the subject. Authentication establishes the subject.

With token-based authentication (e.g., a JWT), the server encodes claims directly into a signed token. When the token arrives, the server verifies the signature and extracts the claims. Authentication establishes the subject.

The mechanism is different. The authorization question is identical in both cases: "Is this subject — however we established it — allowed to do this thing?" Tokens add complexity around *stale claims* (the token was issued when the user had a certain role, but the role has since changed), but they don't change the fundamental structure of the authn/authz sequence.

---

## The Workflow (copy this)

Use this workflow on any endpoint you're writing, reviewing, or auditing. It takes less than five minutes per endpoint and surfaces the most common beginner-level authorization gaps.

**Step 1 — Find where identity is established.**
Look for the authentication middleware or guard that runs before the handler. In most frameworks, this is a middleware function, a decorator, or a guard class. Confirm that it:
- Validates the credential (signature, expiry, revocation if applicable)
- Attaches a trustworthy subject to the request context (a user ID, user object, or claims map)
- Returns 401 if the credential is absent or invalid

Mark this line or layer in your notes: **"Authentication happens here."**

**Step 2 — Find where permission is decided.**
Scan the handler (and any service functions it calls) for the authorization check. Look for:
- A check against a role attached to the subject (`user.role === 'admin'`)
- An ownership check comparing a resource field to the subject's identity (`resource.ownerId === user.id`)
- A call to a permission service or policy engine (`can(user, 'read', resource)`)
- A middleware that runs between authentication and the handler specifically to check permission

Mark this line or layer in your notes: **"Authorization happens here."**

**Step 3 — Check whether they are the same line.**
If you cannot find a distinct authorization check — if the only check in the handler is "is the user object present?" — you have no authorization. Write that down explicitly: **"Authorization is missing."**

**Step 4 — Verify the 401/403 distinction.**
Confirm that authentication failures return 401 and authorization failures return 403. If both return the same status, the error semantics are incorrect.

**Step 5 — Identify the granularity.**
Ask: what is the narrowest unit this check controls? Is it "any user," "this role," or "this specific user on this specific resource"? If it's "any user" but the data contains other users' private records, the check is too coarse.

**Step 6 — Annotate the endpoint.**
Mark the code (or write a note) with:
- Where authentication runs
- Where authorization runs
- The granularity of the authorization check
- Any gaps

---

## Produce the Artifact

The artifact for this lesson is an annotated endpoint. Here is the template — fill in the blanks with your actual code and annotations.

```
// ─────────────────────────────────────────────────────────────────────────────
// ENDPOINT: [METHOD] [PATH]
// e.g.      GET /invoices/:id
// ─────────────────────────────────────────────────────────────────────────────

// ── AUTHENTICATION LINE ──────────────────────────────────────────────────────
// WHERE: [describe the middleware or guard that runs here]
// e.g.   jwtAuthMiddleware, applied globally in app.use()
//
// WHAT IT DOES:
//   - Validates the Bearer token signature and expiry
//   - Extracts { userId, email } from token claims
//   - Attaches subject to req.user
//   - Returns 401 if token is absent, expired, or invalid
//
// RESULT: req.user is now a trustworthy subject. Authentication complete.
// ─────────────────────────────────────────────────────────────────────────────


// ── HANDLER ENTRY ────────────────────────────────────────────────────────────
// req.user is available here. Identity is established. Permission is not yet.
// ─────────────────────────────────────────────────────────────────────────────


// ── AUTHORIZATION LINE ───────────────────────────────────────────────────────
// WHERE: [describe the check and where it lives — in handler, service, etc.]
// e.g.   inline ownership check in the handler, after fetching the record
//
// WHAT IT CHECKS:
//   - Fetches invoice by ID
//   - Verifies invoice.ownerId === req.user.id
//   - Returns 403 if mismatch (authenticated but not authorized for this record)
//
// GRANULARITY: resource-level (this user, this specific invoice)
//
// STATUS CODES:
//   - 401 returned by authn middleware if credential invalid
//   - 403 returned here if ownership check fails
// ─────────────────────────────────────────────────────────────────────────────


// ── SIDE EFFECTS ─────────────────────────────────────────────────────────────
// Data access / mutations happen here, after authorization passes.
// ─────────────────────────────────────────────────────────────────────────────


// ── GAPS / NOTES ─────────────────────────────────────────────────────────────
// [Write "None identified" if both lines exist and are correct, OR describe
//  what is missing. Examples:]
//   - "Authorization check is missing — any authenticated user can fetch any record."
//   - "Check is coarse (role-only) — does not verify ownership of this specific resource."
//   - "Both authn and authz return 401 — status codes need correction."
// ─────────────────────────────────────────────────────────────────────────────
```

**How to use this on an endpoint with no authorization:**

If you find an endpoint that is missing the authorization line entirely, fill in the GAPS section with a precise description of the bug:

```
// ── GAPS / NOTES ─────────────────────────────────────────────────────────────
// MISSING AUTHORIZATION.
// This handler checks req.user exists (authentication) but does not verify
// that req.user is allowed to access the requested record. Any authenticated
// user can retrieve any record by knowing or guessing its ID.
//
// Required fix: after fetching the record, check record.ownerId === req.user.id
// and return 403 on mismatch before returning data.
// ─────────────────────────────────────────────────────────────────────────────
```

This annotation is the deliverable. A senior engineer looking at this should be able to read your annotation and immediately understand whether the endpoint is safe or broken, without reading the surrounding code.

---

## Pitfalls

**Pitfall 1: Treating "is logged in" as "is allowed"**

The tell: the handler starts with `if (!req.user) return 401` and then immediately returns the requested data with no further check. The developer reasons: "only logged-in users can hit this endpoint, so it's protected."

Fix: A successful authentication check establishes *who* is making the request, not *what they're allowed to see*. Add a second check that answers: is this specific user allowed to access this specific resource? The login check and the permission check are not the same check.

---

**Pitfall 2: Checking authorization in the authentication middleware and nowhere else**

The tell: the authentication middleware does something like "verify the token AND check that the user has role 'admin'" — but there are no authorization checks in the handlers themselves. The logic reads: "if you get past the middleware, you're fine."

Fix: Authentication middleware is the wrong place for most authorization logic. The middleware doesn't know which resource is being requested — it hasn't seen the handler's route parameters yet. Coarse role checks are sometimes appropriate in middleware, but resource-level checks must live in the handler where the resource is known. Authentication middleware establishes the subject; authorization logic uses that subject to make a contextual decision.

---

**Pitfall 3: Using 401 and 403 interchangeably**

The tell: all security-related rejections return the same status code — usually 401. Or the application returns 404 for all authorization failures "to avoid leaking whether the resource exists." The HTTP semantics are collapsed into a single generic error.

Fix: 401 and 403 have distinct meanings with real downstream effects. 401 triggers re-authentication flows in clients and browser credential dialogs. 403 tells the client the identity is known and the problem is permission — no amount of re-authentication will fix it. Use them correctly. The "hide whether the resource exists" argument is sometimes valid (you don't want to reveal that a private resource exists to an unauthorized user), but the right tool for that is returning 404 *after* the 403 check fails on resources that should be invisible — not collapsing all error codes into 401.

---

**Pitfall 4: Putting authorization in the UI and calling it done**

The tell: the front-end conditionally hides a button or a page based on the user's role. The API endpoint behind that button has no authorization check.

Fix: UI-layer hiding is a usability feature, not a security control. Any user with basic developer tools can call the API endpoint directly, bypassing the UI entirely. Every enforcement decision must be made server-side, at the API layer, on every request. The UI can mirror those decisions to create a better user experience, but the UI is never the source of truth for authorization.

---

**Pitfall 5: One-time authorization at the start of a request, nowhere else**

The tell: the application checks "is this user an admin?" at the beginning of a request handler, then runs a series of operations — fetching multiple records, updating multiple fields, sending multiple messages — with no further checks. The developer reasons: "I checked at the top, we're good."

Fix: if a single request touches multiple resources, authorization must be checked for each resource independently. The check at the top established that the user is allowed to *start* this operation — it did not establish that every record fetched or modified along the way belongs to them or is within their scope. Each gate needs its own check.

---

**Pitfall 6: Assuming the framework handles authorization**

The tell: "I'm using [framework], it handles security automatically." The developer has configured authentication (the framework's session handling, the passport strategy, the JWT middleware) and believes that authorization is included.

Fix: almost every framework that provides authentication does *not* provide authorization beyond the most basic role checks, and even those must be explicitly applied. Authentication and authorization are different concerns. Frameworks can provide the scaffolding — request context, middleware patterns, decorator utilities — but the actual permission logic is the developer's responsibility. Read the framework docs carefully: "requires authenticated user" and "requires permission to access this resource" are different features, and only one of them tends to be provided out of the box.

---

## Terms Used

- **Authentication (authn):** The process of verifying that a credential presented by a client is valid and belongs to the identity it claims. Authentication establishes a trustworthy subject. It answers "who are you?" The output of a successful authentication is an identity the system can reason about.

- **Authorization (authz):** The process of deciding whether a verified subject is permitted to perform a specific action on a specific resource. Authorization answers "are you allowed to do this?" It runs after authentication, potentially many times per request.

- **Subject / Principal:** The verified identity making a request. After authentication, the subject is a trustworthy entity — a user, a service account, an API client. "Subject" emphasizes the role in an authorization decision; "principal" is a more general term for the identity.

- **Resource:** The object of an authorization decision — the thing being accessed or modified. An invoice, a document, a user record, an API endpoint, a database row. Authorization checks are always relative to a resource.

- **Action:** The operation being attempted on a resource. Read, write, delete, approve, publish. Authorization checks evaluate whether the subject can perform this specific action, not actions in general.

- **Permission:** An explicit grant that a subject may perform a specific action. Permissions are what authorization checks look for. They are often bundled into roles for management convenience, but the check itself is against permissions, not role names.

- **IDOR (Insecure Direct Object Reference):** A vulnerability where an application exposes internal identifiers (like database IDs) in URLs or parameters, and fails to check whether the requesting user is authorized to access the referenced object. Any authenticated user can reach any object by supplying its identifier.

- **401 Unauthorized:** An HTTP status code indicating that the request lacks valid authentication credentials. The client should re-authenticate. Despite the name, it signals an authentication failure, not an authorization failure.

- **403 Forbidden:** An HTTP status code indicating that the server understood the request and knows who the requester is, but the requester does not have permission to perform the action. Re-authentication will not help.

- **Deny-by-default:** A security posture where access is denied unless explicitly granted. The authorization check returns "deny" if no matching permission exists, rather than "permit." This is the correct default.

- **Client-side enforcement:** An authorization check that runs in the browser or client application — typically hiding UI elements based on the user's role. Not a security control; trivially bypassed. Must be mirrored by server-side enforcement.

- **Server-side enforcement:** An authorization check that runs on the server before returning data or executing mutations. The only enforcement that counts for security purposes.

- **Trusted state:** Data or context that has been validated and can be reasoned about. After authentication, the subject identity is trusted state. Inputs from the client (request parameters, headers, body) are untrusted input until validated.

- **Untrusted input:** Data arriving from the client that has not yet been validated. Route parameters, query strings, request bodies, and headers are all untrusted input. Resource IDs in URLs are untrusted input — they might point to records the requester does not own.

---

## Going Deeper

**Read:**
- The OWASP "Broken Access Control" entry — this is consistently the top vulnerability in the OWASP Top 10, and nearly every example traces to the authn/authz conflation described in this lesson.
- RFC 7235 for the formal definition of 401 and its relationship to the `WWW-Authenticate` challenge header, compared against RFC 7231 for 403.

**Practice:**
- Take any endpoint you have written or are working on and apply the six-step workflow from this lesson. Annotate it using the template. If you cannot clearly mark two separate lines — one for authentication and one for authorization — write the annotation describing what's missing.
- Find an open-source project you use or admire. Pick three endpoints from its API layer and trace where authentication ends and authorization begins. Are the status codes correct? Is there resource-level checking?

**Bridge to Rung 2 — The Server Decides, Always:**
This lesson established that authentication and authorization are separate steps. But it left open a critical question: *where* must the authorization check run? The answer is not obvious to beginners, who often enforce permissions in the UI or in the client and believe that is sufficient. Rung 2 builds the complete case for why the server is the only trustworthy enforcement point, why client-side checks are usability features not security controls, and what "the client is untrusted" means in practice. The separation you learned in this lesson is necessary — but it is only safe when both steps run on the server.
