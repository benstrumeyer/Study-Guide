# L02 — The Server Decides, Always

> **The disabled Delete button stops your grandmother, not your attacker**: front-end authorization is a UX feature; the only place a "no" is enforceable is the server.

**Tier:** Beginner  ·  **Lesson handle:** A raw HTTP request that bypasses a UI-only control, paired with the server-side check that must exist to stop it.

---

## Intuition

Picture a high-end jewelry store. The display cases are locked, the velvet ropes are up, and big signs on every cabinet say "Staff Only — Do Not Touch." Out front, the salesperson only shows you pieces that match your budget. They never pull out the $50,000 rings for a customer who walked in wearing flip-flops. That is your front-end authorization: a thoughtful, well-intentioned act of presentation.

Now picture the stockroom door at the back. It has a sign too — "Authorized Personnel Only" — but the lock is broken. Anyone who ignores the sign and walks through that door has unrestricted access to every piece in the inventory.

The salesperson's careful curation is irrelevant. The stockroom is the vulnerability.

This is the exact relationship between UI controls and server-side enforcement. Hiding the Delete button, greying out the Admin panel, collapsing a menu section behind a role check in your JavaScript router — these are the salesperson's careful curation. They make the experience coherent for legitimate users. They do absolutely nothing for someone who opens a terminal and types `curl`.

The stockroom lock is the server. If the server does not independently verify whether this subject is permitted to perform this action on this resource, the front-end is theater. An attacker does not need to defeat your UI. They simply walk around it.

This lesson is about internalizing that mental model so deeply that every time you write a UI check, a small voice in your head immediately asks: "And what is the server check that enforces this?"

---

## What's Actually Happening

### The client is fully attacker-controlled

This is the foundational fact. Everything that runs in the browser — every React component, every route guard, every conditional render, every disabled attribute on a button — executes on hardware that the attacker owns and controls. They can open DevTools and toggle `disabled` attributes. They can edit JavaScript at runtime. They can bypass your SPA entirely and send raw HTTP requests with `curl`, Postman, Burp Suite, or a few lines of Python.

There is no technical mechanism that prevents a user from sending any HTTP request they want, with any headers they want, any body fields they want, and any URL path they want. None. The browser is a convenience, not a constraint.

When you keep this fact front-of-mind, the implications cascade quickly.

### Every client-supplied value is attacker input

Read that heading again slowly. It is not "most client-supplied values" or "values from untrusted users." Every value that arrives in an HTTP request — URL path parameters, query string parameters, request body fields, HTTP headers, cookies — is attacker input. The attacker chose to send that value. They can send any value they want.

Consider the common shapes this takes:

**URL path parameters.** Your API has `GET /api/documents/4821`. The number `4821` comes from the client. The attacker can change it to `4822`, `1`, or `99999`. If the server does not verify that the requesting user is allowed to read document `4821` — not just "can read some documents," but specifically this one — you have an IDOR vulnerability (more on that at rung 5). The UI might not render a link to document `4822`. The server does not know that. The server sees a request. It must decide.

**Request body fields.** A form submission sends `{"title": "My Note", "folderId": 12}`. The `folderId` is attacker input. They can send `folderId: 7` to try to create content inside a folder they do not own. The UI might only populate the dropdown with folders they have access to. The server must validate that the submitted `folderId` is one they are actually permitted to write to.

**Role and flag fields.** This is where developers make the most expensive mistakes. An API might accept `{"username": "alice", "password": "hunter2", "role": "admin"}` on a registration endpoint, or `{"isAdmin": true}` in a profile-update body. If the server reads `role` or `isAdmin` from the request and uses it to decide what the user can do, the user has simply told the server what permissions to give them. This is not a hypothetical — it has caused serious breaches in real systems.

**Custom HTTP headers.** Some internal architectures use headers like `X-User-Id`, `X-Tenant-Id`, or `X-Role` to pass identity information between services. If a client-facing service passes these through without stripping and re-deriving them from a trusted source, an external attacker can send whatever identity they want.

**Hidden form fields.** Classic web-era pitfall: `<input type="hidden" name="price" value="49.99">`. The server receives `price=0.01` and bills the user zero cents. The field was hidden from the UI, not from the attacker.

### Why UI controls fail as security

Imagine a colleague telling you, "Don't worry, we removed the Admin Settings link from the navbar for regular users, so they can't access it." This is a deeply intuitive-sounding but completely incorrect form of security reasoning. The reason it feels safe is that most users only interact with the system through the UI. If the link is gone, they never try the URL. Statistically, this works great — for legitimate users.

Attackers are not legitimate users. An attacker's workflow looks nothing like yours:

1. Open the app once to understand the general shape.
2. Open the browser's network tab and observe what API calls the UI makes.
3. Note the URL patterns, request formats, and headers.
4. Close the browser.
5. Open a terminal.
6. Replay and modify those requests directly.

```mermaid
sequenceDiagram
    actor A as Attacker
    participant UI as Browser / SPA
    participant API as Server API
    A->>UI: Use the app normally
    UI->>API: (UI makes API calls)
    A->>A: Observe network tab: URLs, formats, headers
    A--xUI: Close the browser
    A->>API: Replay/modify requests directly (curl, Postman)
    API-->>A: Response — depends entirely on the server-side check
```
**Every UI-only control — route guards, disabled buttons, hidden menus — disappears the moment the attacker leaves the browser; only the server's own check remains.**

Step 4 is where your route guards, your disabled buttons, your collapsed menus, and your conditional renders all become irrelevant. The attacker has mapped the API surface. Now they probe it directly.

The question is never "did we hide it in the UI?" The question is always "what does the server do when it receives this request?"

### Trusted state vs. untrusted input

Here is the cleanest mental model to carry forward from this lesson:

**Trusted state** is information that the server already knows about the subject from a source it controls. The session store. The database. A lookup by the verified session token. The server issued the session token, the server controls what the session maps to, and the server can query what permissions that identity has.

**Untrusted input** is anything the client sent in this request. The URL. The body. The headers. Even a JWT in a header is, in a sense, untrusted until the server has cryptographically verified the signature and expiry — and even after verification, the claims inside only reflect permissions as of the time the token was issued, which may be stale.

The principle: authorization decisions must be derived entirely from trusted state. The client's opinion of its own permissions is not an input into the authorization decision. The server re-derives everything from what it knows.

A concrete example. A user logs in. The server creates a session record in its own database, keyed to a session ID. The server sets a `session_id` cookie. Now when a request arrives:

- The cookie value (`session_id`) is untrusted input — the client sent it.
- But the server looks up `session_id` in its own session store and retrieves the associated `user_id`. That lookup result is trusted state.
- The server then queries the database for what this `user_id` is permitted to do. That query result is trusted state.
- The authorization decision is made entirely from trusted state.

The client never told the server who they were or what they could do. The client only presented a token that the server used as a key to look up what the server already knows.

```mermaid
sequenceDiagram
    participant C as Client (untrusted)
    participant S as Server
    participant DB as Session Store / DB
    C->>S: Request with session_id cookie
    S->>DB: Look up session_id
    DB-->>S: user_id (trusted state)
    S->>DB: Query permissions for user_id
    DB-->>S: Permissions (trusted state)
    S->>S: Authorization decision, derived only from trusted state
    S-->>C: 200 OK or 403 Forbidden
```
**The client hands over only a key — every value the decision is actually based on comes back from the server's own store, never from the request.**

### The spectrum: defense in depth

Hiding UI elements for unauthorized actions is not wrong. It is a legitimate part of good design. A user who cannot delete records should not see a Delete button — not because hiding it provides security, but because showing it provides a bad experience: they click it, get a 403, and are confused.

The error is treating UI hiding as a *substitute* for server enforcement rather than a *complement* to it. These two things belong in different mental buckets:

| Control | Purpose | Who it stops |
|---|---|---|
| Hide button in UI | UX clarity | Confused legitimate users |
| Disable button in UI | Prevent accidental clicks | Distracted legitimate users |
| Route guard in SPA | Avoid loading unauthorized views | Legitimate users navigating by mistake |
| Server-side authz check | Security enforcement | Everyone, including attackers |

The first three rows are worth doing. They reduce support tickets, prevent accidents, and make the product feel coherent. They provide zero security because security is defined by what a determined adversary can achieve, and a determined adversary ignores all three rows entirely.

The fourth row is the only one that provides security. If you have only the first three, you have a locked display case with a broken stockroom door. If you have only the fourth, you have a slightly confusing but secure system. If you have all four, you have good design with real security underneath.

Defense in depth, in this context, means: every level adds friction, but only the server-side check is load-bearing for security. All other layers reduce noise and improve UX. None of them substitute for the check that happens after the HTTP request arrives.

### The re-derivation principle

"Re-derive" is the operative word. The server does not trust claims about identity or permissions that arrived in the request. It takes the session credential, looks up the session, gets a subject identifier, queries what that subject is permitted to do, and makes a decision — freshly, for every request.

This is slightly more expensive than "just read the role from the token." It is also the only way to ensure that when you revoke a permission, the revocation takes effect. If the server simply reads `{"role": "admin"}` from a client-supplied JWT and acts on it, then:

1. You cannot revoke the token early — it is valid until expiry.
2. You cannot change the role without reissuing the token.
3. An attacker who crafts a token with `"role": "admin"` gets admin access (if signature verification is absent or broken).

Re-deriving from trusted state sidesteps all three issues. The authoritative state of "what can this user do" lives in the server's own data store, updated in real time when you revoke, suspend, or change a role. Every request gets the current answer, not a snapshot from whenever the token was issued.

---

## The Workflow (Copy This)

Use this process every time you are reviewing or building a feature that involves any kind of access restriction.

**Step 1: Name the resource and the action.**
What is the thing being acted on, and what is being done to it? "Document 4821, being read" or "Invoice 99, being deleted." Be specific. Vague action names hide gaps.

**Step 2: Identify the UI control that restricts access.**
Where in the front-end does the product prevent an unauthorized user from doing this thing? A hidden button, a disabled input, a route guard, a conditional render, a filtered dropdown?

**Step 3: Construct the raw HTTP request that bypasses it.**
Ignore the UI entirely. What curl command or Postman request would let an attacker attempt this action directly? Write it down explicitly. Example:
```
DELETE /api/documents/4821
Authorization: Bearer <token of a user who cannot delete>
```
If you cannot construct this request, look harder — there is always a direct HTTP call behind every UI action.

**Step 4: Ask: "What does the server do with this request right now?"**
Read the server-side handler for this endpoint. Does it check authorization before executing? Specifically: does it verify that the authenticated subject is permitted to DELETE document 4821, not just that they are authenticated?

**Step 5: Identify the trusted state lookup.**
Where does the server get the authoritative answer? It should be querying its own data (session store, database, permissions table) with the subject's verified identity. If the check is reading a field that came from the client's request body or headers, that is not a trusted-state lookup — that is an attacker input.

**Step 6: Ensure the check runs before any side effects.**
The authorization check must happen before the server reads the record, writes to the database, sends an email, or does anything else. An authorization check that happens after reading sensitive data is too late — you've already leaked information in error cases and timing side-channels.

**Step 7: Verify the failure case.**
What does the server return when the check fails? It should be a `403 Forbidden` (the server understood the request and the subject is authenticated, but they are not permitted to do this). The action should not be taken. No partial writes, no partial reads, no information leakage about whether the resource even exists — in some contexts, a 404 is more appropriate than a 403 to avoid confirming the resource's existence.

```mermaid
flowchart TD
    A[Name the resource + the action] --> B[Identify the UI control that restricts access]
    B --> C[Construct the raw HTTP request that bypasses it]
    C --> D{Does the server check<br/>authorization before executing?}
    D -- No --> X[Gap found: server trusts the request]
    D -- Yes --> E[Identify the trusted-state lookup]
    E --> F{Does the check run<br/>before any side effects?}
    F -- No --> X
    F -- Yes --> G{Does the failure case return<br/>403/404 with no partial writes/leaks?}
    G -- No --> X
    G -- Yes --> H[Check is sound]
```
**Any "No" branch in this flow is a concrete authorization gap — the workflow exists to force you down every branch, not just the happy path.**

---

## Produce the Artifact

For every access-controlled feature, fill out this template. Keep a copy per endpoint during a security review.

```
## Bypass + Server Check Template

### Feature
[One sentence: what this endpoint does and who it is meant for]
Example: "Allows a document owner to permanently delete their document."

### UI control (the UX layer — not the security layer)
[How the UI prevents unauthorized users from attempting this]
Example: "Delete button is only rendered for the document owner; hidden for viewers."

### Raw bypass request (the attacker's path)
[The HTTP request that ignores the UI entirely]
Example:
  DELETE /api/documents/4821 HTTP/1.1
  Host: app.example.com
  Authorization: Bearer eyJ... (token of a user who is NOT the owner)

[Why this bypasses the UI control:]
Example: "Attacker observed the URL from the owner's network tab, copied it, replayed
it with their own token. The Delete button was never involved."

### Required server-side check
[In plain English, what the server must verify before executing]
Example: "Look up document 4821 in the database. Read its owner_id. Compare
owner_id to the user_id from the verified session. If they do not match,
return 403 immediately. Do not delete."

### Trusted state source
[Where the server gets the authoritative answer — must NOT be from the request]
Example: "user_id comes from the session store, keyed to the session cookie.
owner_id comes from the documents table in the database. Neither comes from
the request body or headers."

### Failure response
[What the server returns when the check fails]
Example: "HTTP 403 Forbidden — no body that confirms the resource exists."

### Check placement
[Confirm: does the check run before any side effects?]
Example: "Yes — authorization check runs before the DELETE query."
```

Work through this template for every endpoint in a system, especially the ones that modify state or return sensitive data. The gaps become obvious fast: if "Required server-side check" is blank or says "none," that is a vulnerability.

---

## Pitfalls

**Pitfall 1: Client-side route guards treated as security boundaries.**
The tell: the team says "only admins can access /admin — we have a route guard that redirects non-admins." The route guard lives in JavaScript. Any request to `/admin/*` API endpoints from a non-admin is not blocked by the route guard — the route guard only controls what the SPA renders in the browser. If the API endpoints behind `/admin` do not have their own server-side authorization checks, every one of them is accessible to any authenticated user who calls them directly. Fix: treat the route guard as UX scaffolding only. Every API endpoint under an "admin-only" path must independently verify the requesting user has the admin permission before responding.

**Pitfall 2: Trusting hidden form fields or client-supplied prices.**
The tell: the server reads `price`, `discount`, `folderId`, `ownerId`, `tenantId`, or similar business-critical values directly from the request body and uses them without validating them against authoritative server-side state. The classic example is an e-commerce checkout that accepts a `unitPrice` field from the client. Fix: never trust client-supplied values for anything that has security or financial implications. Derive them server-side: look up the price in your product table, look up the folder's owner in your folders table, derive the tenant from the authenticated session. The client's opinion of what these values should be is irrelevant.

**Pitfall 3: Trusting a client-sent role or permission claim.**
The tell: the request body or a custom header contains `{"role": "admin"}`, `{"isAdmin": true}`, or `X-User-Role: admin`, and the server reads that field and acts on it. This is the most direct form of privilege escalation: the attacker simply claims the role they want. Fix: the role or permission must be looked up from a server-side source using the verified identity from the session. The client never states what they are allowed to do; the server looks that up independently.

**Pitfall 4: Relying on unguessable or long URLs as authorization.**
The tell: a resource is "protected" because its URL contains a UUID, a long random token, or some other hard-to-guess identifier. The reasoning is "if you don't know the URL, you can't access it." This confuses obscurity with authorization. Someone who legitimately has the URL (the document owner) might share it, log it, paste it in a bug report, or have it leak through a Referer header. Once the URL is known, the resource is fully accessible to anyone — there is no permission check, just knowledge of the URL. Fix: treat all URLs as potentially known. The authorization check must be present regardless of how the URL was discovered.

**Pitfall 5: Validating input only in the SPA, not on the server.**
The tell: input validation — length checks, format checks, allowed-value checks, business rule checks — exists in the front-end form but not in the server-side handler. This is related to but distinct from authorization: even if the user is authorized to perform an action, they should not be able to supply malformed or out-of-range inputs. An attacker bypasses SPA validation trivially. Fix: all validation that has any security or data-integrity implication must be re-executed server-side. Front-end validation is for fast user feedback; server-side validation is for correctness.

**Pitfall 6: Authorization checks after side effects.**
The tell: the handler reads the database record (leaking its existence), starts a transaction, or sends a notification email, and then checks authorization — rejecting unauthorized requests after the fact. In the worst case, the check never runs because an unhandled exception earlier in the flow short-circuits it. Fix: the authorization check must be the first substantive thing the handler does, before any I/O, any database reads of the protected resource, and any mutations. Fail fast, fail before doing anything.

---

## Terms Used

- **Authentication**: The process of verifying the identity of a subject — confirming "who are you?" before any access decisions are made. Rung 1 covers this in depth. Authentication is a prerequisite for authorization but does not imply any specific permissions.

- **Authorization**: The process of deciding whether an authenticated subject is permitted to perform a specific action on a specific resource. This is the subject of this entire guide. A valid authentication grants nothing on its own.

- **Subject**: The entity making the request and whose permissions are being evaluated — typically the authenticated user, a service account, or an API client.

- **Resource**: The thing being acted on — a document, a record, an endpoint, a file, a database row. Authorization is always about a subject acting on a resource.

- **Action**: What the subject is trying to do to the resource — read, write, delete, share, export. Authorization checks must be specific about the action, not just the resource.

- **Permission**: A specific grant to perform a specific action, often expressed as a `verb:resource` pair (e.g., `documents:delete`). Permissions are what authorization checks ask about.

- **Trusted state**: Information that the server retrieved from a source it controls and trusts — its own session store, its own database, its own configuration. Authorization decisions must be derived entirely from trusted state.

- **Untrusted input**: Everything the client sent in the request — URL, body, headers, cookies. Any of these values may have been crafted by an attacker. They are inputs to processing, not authoritative statements of identity or permission.

- **Client-side enforcement**: Authorization logic that executes in the browser or mobile app — route guards, hidden buttons, disabled inputs, conditional renders. Provides UX clarity for legitimate users; provides zero security because the client is attacker-controlled.

- **Server-side enforcement**: Authorization logic that executes in server-side code, after the request arrives and before any protected action is taken. The only mechanism that provides actual security.

- **Defense in depth**: A security design principle where multiple independent layers of control exist, each adding friction. In authorization, UI hiding and server-side checks are complementary layers — but only the server-side check is load-bearing for security.

- **IDOR (Insecure Direct Object Reference)**: A class of vulnerability where the server accepts a client-supplied identifier for a resource and performs an operation on it without verifying the requesting subject is permitted to access that specific object. Bypassing a UI that only showed you "your" documents to access someone else's document by changing the ID is a textbook IDOR. Covered in depth at rung 5.

- **Deny-by-default**: A design posture where access is denied unless explicitly granted. The secure starting position: no permission means no access. The alternative — allowing access unless explicitly denied — requires enumerating every forbidden case, which is intractable.

- **Obfuscation vs. authorization**: Obfuscation hides a resource (long URL, unlisted page, hidden field). Authorization requires the server to independently verify that the requesting subject is permitted to access the resource regardless of how they discovered it. Obfuscation is not a substitute for authorization.

- **403 Forbidden**: The HTTP response code that means "I know who you are, you are authenticated, and you are not permitted to do this." Distinct from 401 Unauthorized (which actually means "you are not authenticated — present credentials") and 404 Not Found (which is sometimes preferable to 403 to avoid confirming a resource exists).

- **401 Unauthorized**: The HTTP response code meaning "you have not authenticated — I cannot determine who you are." Despite the name, this is the authentication failure code. See 403 for the authorization failure code.

- **Session**: A server-side record that maps a credential (typically a cookie or token) to an authenticated identity. Looking up the session from the credential is an example of deriving trusted state from an untrusted input (the credential itself).

- **Privilege escalation**: An attack in which a subject gains permissions they were not granted — either vertically (gaining a higher-privilege role, such as user to admin) or horizontally (accessing another user's resources at the same privilege level). Rung 7 covers this in depth.

- **Least privilege**: The principle that every subject should operate with the minimum permissions necessary to perform their intended function, and no more. Relevant here as the design goal that server-side checks enforce.

---

## Going Deeper

**Read:**
- OWASP's entry on "Broken Access Control" (the top web application security risk in most recent rankings) gives a broad taxonomy of what goes wrong when server-side enforcement is absent or incomplete. The IDOR-specific entry under the API Security Top 10 is equally worth reading.
- For the historical context on why "security through obscurity" fails reliably, the academic literature on Kerckhoffs's principle is a short and illuminating read.

**Practice:**
- Take any application you have access to and open the browser's network tab. Record the API calls that the UI makes for an action you are authorized to do. Then ask: if someone sent this request with a different resource ID, what would the server do? Find one endpoint and trace the server-side code to confirm (or discover) where the authorization check lives.
- Set up a simple local API (any language, any framework) with two routes: one that checks a server-side session for permissions before responding, and one that reads a `role` field from the request body. Send a crafted request to the second one. Experience the vulnerability directly.
- Work through the Bypass + Server Check template from this lesson for five endpoints in a codebase you know. Document what you find.

**Bridge to rung 3:**
Now that enforcement is settled — it happens server-side, derived from trusted state — the next question is: what exactly does the server check against? "Can this user do this?" requires a model for what users are allowed to do. The most common and well-understood model is Role-Based Access Control: users are assigned roles, roles bundle permissions, and the server checks whether the user's roles grant the required permission. Rung 3 builds that model precisely: what a role is, what a permission is, why checks should ask for permissions rather than roles, and how grants and revocations work. Carrying the mental model from this lesson into rung 3 — always asking "where does the server get this from, and is that trusted state?" — will immediately sharpen how you reason about RBAC implementation.
