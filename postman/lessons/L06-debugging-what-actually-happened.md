# L06 — Debugging: Reading What Actually Happened

> Console-first triage of 401s, empty variables, JWT claims, cookie-jar state, TLS/proxy failures, and the CORS boundary.

**Tier:** Intermediate  ·  **Lesson handle:** Given a failing request, use the console and the JWT payload to name the specific cause — missing header, expired token, wrong audience, missing scope, stale cookie, or TLS/proxy interception — before touching anything else.

---

## Intuition

Picture a package that never arrives. The tempting move is to re-print the shipping label and mail it again, hoping this time it works. That's what re-clicking Send is: repeating the action and hoping the outcome changes. The useful move is to go to the shipping company's tracking page and read the actual scan history — what address the package actually carried, which facility rejected it, and why.

The request builder in Postman is the label you wrote. The console is the tracking history. The label shows `Authorization: Bearer {{token}}` because that's the template you typed. It does not tell you whether `{{token}}` resolved to an actual string, an empty string, or literally the text `{{token}}` because the variable didn't exist. The console shows you the request exactly as it left your machine — after every `{{variable}}` was substituted, after the auth helper injected its header, after any redirect Postman followed, and with the cookies that rode along for the trip. If you're debugging by staring at the builder and clicking Send again, you're reading the label. You need the tracking history.

This lesson is about building the habit of going to the tracking history first, every time, and reading it in a specific order so you never waste a debugging session guessing at things the console would have told you in five seconds.

---

## What's actually happening

### Two different objects wearing the same clothes

The request builder shows you a *template*. It has `{{baseUrl}}/orders/{{orderId}}`, an Authorization tab set to "Bearer Token" with a value of `{{token}}`, maybe a pre-request script that sets a header. None of that is the request. It's the recipe.

The actual request — the one that left your network interface — is produced by a pipeline: Postman resolves every `{{variable}}` against the current variable scope, runs your pre-request script (which can add, remove, or rewrite headers and the body), applies whatever the Authorization tab's helper does (adds a header, appends a query param, whatever that auth type does), and only then sends bytes over the wire. If a redirect comes back, the client may follow it and send a second request you never explicitly wrote. Cookies that were stored from previous responses may get attached automatically depending on cookie jar behavior.

The **Postman Console** (opened as a separate panel, and the standard place to look first) is the log of what actually happened at each of those stages — the resolved request as sent, the response as received, redirects as separate entries, and relevant timing and, where applicable, TLS/connection information for that entry. When your request behaves in a way the builder doesn't explain, the console is where the explanation lives, because the console shows results, not intentions.

**The builder shows what you intended to send. The console shows what was actually sent and what actually came back — and those two are only guaranteed to match if nothing in the pipeline (resolution, scripts, auth helper, redirects) is broken.**

---

### The 401 that lies to you

A 401 Unauthorized response looks identical whether the server rejected a token it saw and understood, or whether it never received any token at all. The response pane gives you a status code and maybe a body with an error message, but the body is written by the server, and a server that never got a header can't tell you "you forgot to send one" — from its point of view, no credential was presented, full stop.

This is the single highest-value habit in this lesson: **before doing anything else with a 401, open the console and read the actual outgoing headers on that request.** Is `Authorization` present at all? If it's there, what's the value — is it `Bearer` followed by nothing, `Bearer {{token}}` (literal, unresolved), or `Bearer eyJhbGc...` (an actual JWT)?

An empty or unresolved `{{token}}` produces exactly the same response-pane 401 as a token the server rejected outright. If you only look at the response, both bugs look identical. If you look at the console's outgoing request, they're immediately distinguishable — one has no meaningful Authorization value, the other has a full JWT that the server is actively refusing. Those are different bugs with different fixes, and you cannot tell them apart without reading the console.

### The token-problem decision tree

Once you've confirmed a non-empty, plausible-looking Authorization header actually left your machine, the next move is to decode the token itself — not guess at it. If it's a JWT, its three dot-separated parts are base64url-encoded JSON: header, payload, signature. You don't need the signing key to read the payload; you need it only to verify the signature is legitimate. For debugging you almost always just want to read the claims, which any JWT decoder (including one built into Postman's Authorization tab's OAuth helper displays, or an external decoder) will show you without validation.

Once decoded, walk the payload in this order:

1. **Is there a token at all, and does it look like a JWT?** (Three base64url segments separated by dots.) If not, you have a variable or scripting problem, not an auth-server problem — go back to variable resolution.
2. **`exp` (expiration)** — a Unix timestamp. If it's in the past, the token expired. This is by far the most common cause of "it worked five minutes ago." Tokens fetched once and pasted into an environment variable, or fetched by a pre-request script that isn't actually re-running, go stale silently.
3. **`aud` (audience)** — the resource the token was issued for. A token minted for one API sent to a different API is a wrong-audience failure. It's a valid, unexpired token — for somewhere else.
4. **`iss` (issuer)** — who minted the token. If the server checks `iss` against an expected value (its own auth server, a specific tenant) and the token was issued by a different issuer than expected, this fails even though the signature might otherwise be fine.
5. **Scope / permission claims** (commonly `scope`, sometimes a custom claim) — the token is valid, current, correctly audienced, but doesn't carry the specific permission the endpoint requires. This usually surfaces as a 403, not a 401, which is itself a diagnostic clue: 401 generally means "who are you," 403 generally means "I know who you are and you can't do that."
6. **If all of the above check out**, the failure is server-side authorization logic you can't diagnose from the client at all — a role check, an IP allowlist, a feature flag. At this point the bug isn't in Postman or in your token; it's in the service, and the fix is on that side.

Expired, wrong audience, missing scope, and never-attached are four different bugs that all produce a 401-shaped failure at first glance. Reading `exp`, `aud`, and scope claims — in that order, after confirming the header is even present — is what turns "auth is broken" into a specific, fixable claim.

```mermaid
flowchart TD
    A["Request fails with 401/403"] --> B{"Console:<br/>Authorization header present<br/>in outgoing request?"}
    B -- "No / empty / literal {{token}}" --> C["Variable never resolved.<br/>Check environment selection<br/>and variable scope (L03)"]
    B -- "Yes, has a value" --> D{"Is it a JWT?<br/>(decode the payload)"}
    D -- "Not decodable" --> C
    D -- "Yes" --> E{"exp claim<br/>in the past?"}
    E -- "Yes" --> F["Token expired.<br/>Re-run the auth flow /<br/>refresh, don't just retry Send"]
    E -- "No" --> G{"aud / iss match<br/>what this API expects?"}
    G -- "No" --> H["Wrong-audience or<br/>wrong-issuer token.<br/>Check which environment/<br/>auth config minted it"]
    G -- "Yes" --> I{"Required scope<br/>present in scope claim?"}
    I -- "No" --> J["Missing scope.<br/>Token is valid but under-privileged<br/>(often surfaces as 403)"]
    I -- "Yes" --> K["Token is fine on every axis.<br/>Failure is server-side authz logic<br/>(role check, allowlist, flag) —<br/>not diagnosable from the client"]
```

---

### The other high-frequency causes

Not every failure is a token claim problem. In rough order of how often they actually bite:

**Stale or wrongly-scoped variables.** L03 covered the resolution chain — global, collection, environment, data, local, in that precedence order. A variable set once during an earlier debugging session at collection scope will silently shadow the environment variable you think you're editing. The console shows you the *resolved* value, which tells you what actually got used, but if the value is wrong, the fix is to go find which scope is holding the stale copy — usually with the eye icon that lists current values across scopes, or by temporarily clearing a suspect scope and re-testing.

**The wrong environment selected.** The environment dropdown is easy to leave on "staging" after a morning of testing against it, then spend twenty minutes confused why "production" credentials aren't working — because production was never actually selected. This is embarrassing precisely because it's invisible: the request looks identical in the builder regardless of which environment is active. Get in the habit of checking the environment name in the dropdown as step zero, before console, before anything.

**The cookie jar quietly carrying a session.** This is the sneakiest one, and it deserves its own section below because it doesn't just cause failures — it causes *false successes* that hide a broken auth setup.

---

### The cookie jar illusion

Postman maintains a cookie jar per domain, the same way a browser does: any `Set-Cookie` response header gets stored and automatically re-attached to subsequent requests to that domain, regardless of whether your collection's scripts or Authorization tab have anything to do with cookies at all.

Here's the trap. You log in once, early in a session, using a request that happens to return a `Set-Cookie` session header — maybe that endpoint sets a session cookie as a side effect even though the API is nominally bearer-token-based. Every request after that succeeds, because the server is authenticating you off the cookie, not off the (possibly broken, possibly expired, possibly never-attached) bearer token you think is doing the work. Your auth setup can be completely broken — wrong audience, expired token, empty header — and you won't see it, because the cookie is quietly doing the actual authenticating underneath.

This surfaces later, painfully: someone else runs the collection fresh, or you run it after clearing cookies, or you move to CI where there's no persistent cookie jar carried over from your last manual login — and everything that "worked" now fails, because it never actually worked on the bearer token. It worked on a cookie nobody was tracking.

```mermaid
sequenceDiagram
    participant You
    participant Postman
    participant API

    You->>Postman: Send "Login" request
    Postman->>API: POST /login (broken/empty bearer token)
    API-->>Postman: 200 OK, Set-Cookie: session=abc123
    Note over Postman: Cookie jar stores<br/>session=abc123 for this domain

    You->>Postman: Send "Get Orders" request
    Note over Postman: Authorization header is still<br/>broken/empty — unchanged
    Postman->>API: GET /orders (cookie: session=abc123<br/>attached automatically)
    API-->>Postman: 200 OK — authenticated by the cookie
    Note over You: Looks like auth is working.<br/>It isn't. The bearer token<br/>is doing nothing.
```

The diagnostic move: open the console on the request that "works" and check whether a `Cookie` header rode along, and whether the `Authorization` header is actually what you think it is. If you suspect this, clear the cookie jar for the domain (Postman lets you inspect and clear cookies per domain) and re-run the request in isolation. If it now fails, you've confirmed the cookie was carrying the load. This matters most right before moving a collection to somewhere without a persistent cookie jar — a runner, a CI job — because that's where the illusion breaks and the "working" collection suddenly doesn't.

---

### TLS and proxy failure shapes

Some failures never make it to an HTTP status code at all — they die at the connection layer, and the response pane shows something closer to a connection error than a 4xx or 5xx.

**Self-signed or internal-CA certificates.** An internal API served over TLS with a certificate not signed by a public CA that your machine trusts will fail certificate validation. This is common against internal/dev environments.

**Corporate MITM / TLS-inspecting proxies.** Some corporate networks terminate TLS at a proxy and re-encrypt with their own certificate so they can inspect traffic. From Postman's point of view this looks identical in shape to a self-signed cert problem: the certificate presented doesn't chain to a CA your machine trusts, because it's the proxy's certificate, not the origin server's.

**Client certificates.** Some APIs require mutual TLS — the client presents its own certificate as part of the handshake, not just validates the server's. If an endpoint requires a client cert and none is configured, the failure looks like a generic connection failure, not an auth error, even though the root cause is auth-adjacent.

Postman has a setting, generally described as **SSL certificate verification**, that can be turned off (sometimes called "insecure mode") to bypass certificate validation and see whether the request otherwise succeeds. This is a diagnostic tool for isolating *whether* the certificate chain is the problem — it tells you "yes, this fails because of the cert" or "no, something else is also wrong." **It is never a fix.** Turning off certificate verification and leaving it off means every subsequent request from that point on is not actually validating who it's talking to, which defeats the entire purpose of TLS. If insecure mode makes the problem go away, the actual fix is to install the internal/proxy CA certificate into your trusted store (or configure the specific client certificate the API requires), not to leave verification off.

---

### The CORS boundary — state it loudly

**CORS (Cross-Origin Resource Sharing) is a policy enforced by browsers, not by servers, and not by Postman.** A browser, when JavaScript running on one origin tries to fetch a resource from another origin, checks whether the server's response carries headers granting permission, and if not, the browser itself blocks the JavaScript from reading the response — the request may well have gone through and the server may have responded fully; the *browser* is the one refusing to hand the result to the calling script.

Postman is not a browser and does not enforce this policy. A request that succeeds in Postman and fails with a CORS error in an actual web application in an actual browser is **not a Postman finding and not evidence that the API is broken.** It is evidence that the browser's cross-origin policy is doing exactly what it's designed to do, and that the server's CORS configuration (its `Access-Control-Allow-Origin` and related response headers) hasn't granted the calling page's origin permission. Fixing this means fixing the server's CORS configuration or the origin the request is made from — there is nothing to adjust in Postman, because Postman was never the thing enforcing the restriction in the first place.

The same logic applies to **`SameSite` cookie behavior**, which is a browser-enforced rule about when cookies are attached to cross-site requests based on the cookie's `SameSite` attribute and the navigation/request context. Postman's cookie jar does not reproduce a browser's `SameSite` enforcement, because Postman isn't navigating pages, isn't making iframe or top-level-navigation distinctions, and isn't subject to the same-origin model at all. A request working in Postman tells you nothing about whether a `SameSite=Strict` or `SameSite=Lax` cookie will actually be attached in a real cross-site browser flow. If someone needs to verify SameSite cookie behavior, that has to be tested in an actual browser, not inferred from a Postman run.

**The boundary to hold onto: Postman tells you what a server does when asked directly. It cannot tell you what a browser will do when standing between a page and that server. Those are different questions, and a Postman success answers only the first one.**

---

### Which surface answers which question

Three surfaces exist in the Postman workspace, and each answers a different class of question. Reaching for the wrong one wastes time.

```mermaid
flowchart TD
    Q["I have a failing or confusing request.<br/>Which surface do I check?"] --> Q1{"What am I trying<br/>to find out?"}

    Q1 -- "What did I *intend* to send?<br/>What's the template/config?" --> R1["Request builder<br/>(URL, params, headers as typed,<br/>Authorization tab settings,<br/>pre-request/post-response scripts)"]

    Q1 -- "What actually left the machine,<br/>and what came back —<br/>including redirects, resolved<br/>variables, and connection info?" --> R2["Console<br/>(resolved request as sent,<br/>response as received,<br/>redirect chain, timing)"]

    Q1 -- "What was the final response<br/>body/status/headers for<br/>THIS request, and what did<br/>my test script assert?" --> R3["Response pane<br/>(body, status, headers,<br/>cookies received, test results)"]

    R1 -.->|"if it doesn't match<br/>what the console shows,<br/>something in resolution/<br/>scripts/auth changed it"| R2
    R2 -.->|"if the console request looks<br/>right but the app behaves<br/>differently"| CORSNOTE["Check whether the difference<br/>is browser-only (CORS/SameSite) —<br/>not fixable from here"]
```

The builder answers "what did I configure." The console answers "what actually happened, at every stage of the pipeline, including things I didn't type." The response pane answers "what did the server ultimately say back, and did my own test assertions pass." A debugging session that only ever looks at the response pane is reading the last page of the tracking history and skipping every scan in between.

---

## The workflow (copy this)

A fixed order for triaging any failing or surprising request:

1. **Confirm the environment.** Check the environment dropdown before anything else. Wrong environment selected explains a shocking fraction of "this should be working" tickets.

2. **Open the console before re-sending anything.** Send the request once, then go straight to the console entry for that request rather than re-clicking Send hoping for a different outcome.

3. **Read the outgoing request in the console, not the builder.** Check the resolved URL, the resolved headers (specifically Authorization, if auth-related), and the resolved body. Confirm variables actually resolved to real values and weren't left as literal `{{name}}` text or empty strings.

4. **If it's a 401/403, run the token decision tree.** Header present and non-empty → decode the JWT if it is one → check `exp` → check `aud`/`iss` → check scope claims → if all pass, it's server-side authorization logic outside what the client can diagnose.

5. **Check the cookie jar if the request "just works" and you're not sure why, or if it works manually but fails in a runner/CI.** Inspect cookies for the domain; temporarily clear them and re-run in isolation to see if the request still succeeds on its own stated auth mechanism.

6. **If the failure is a connection error rather than an HTTP status, suspect TLS or a proxy.** Try insecure mode only to confirm the certificate chain is the cause — never leave it on as the resolution. If confirmed, fix it by trusting the right CA or configuring the required client certificate.

7. **If Postman succeeds but a browser-based app fails on the same call, stop looking in Postman.** That's a CORS or SameSite-cookie question, both enforced by the browser, neither reproducible in Postman. Verify in an actual browser and fix the server's CORS configuration or the cookie's `SameSite` attribute, not anything in the collection.

8. **Only after all of the above, consider that the request itself is genuinely wrong** — bad endpoint, bad method, bad payload shape — and go fix the request.

---

## Produce the artifact

Take one request in a personal collection (or the one you built while working through earlier lessons) that uses a bearer token from a variable, and do the following, in order, writing down what you find at each step:

1. Open the console, send the request, and copy the exact resolved Authorization header value as shown in the console (not what's typed in the builder).
2. If it's a JWT, decode the payload and write down the `exp`, `aud`/`iss` (if present), and any scope-like claim, in plain text.
3. Deliberately break the token three separate ways, one at a time, re-sending and recording the console's Authorization header and the response status/body each time: (a) point the environment variable at an empty string, (b) set it to an obviously expired or garbage token, (c) leave a valid token in place but change the request URL to point at an endpoint requiring a scope the token doesn't have (or simulate this if you don't have such an endpoint, by noting what claim would need to differ).
4. Compare the three response bodies and statuses. If they look identical or near-identical from the response pane alone, that's the point of this exercise — confirm in writing that the response pane could not have distinguished them, and that only the console-plus-decode approach could.
5. If your collection has any request that sets a cookie, deliberately clear cookies for that domain (Postman's cookie manager lets you view and remove cookies per domain) and re-run a later request that depends on auth. Note whether it still succeeds, and if so, on what basis.

You've produced the artifact when you have a short written record mapping each of the three broken-token variants to a distinct, correctly-identified root cause — not just "it failed."

---

## Pitfalls

**1. Reading the response pane and stopping there on a 401.**
The response body can't tell you whether a header was ever sent, because the server never saw one.
*Fix:* Console first, always, for auth failures. Confirm the header exists and has a real value before speculating about why the server rejected it.

**2. Treating "expired," "wrong audience," "missing scope," and "never attached" as one bug called "auth is broken."**
Each has a different fix — refresh the token, mint one for the right resource, request the right scope, or fix the variable/script that was supposed to attach it — and conflating them wastes retries on the wrong fix.
*Fix:* Decode the JWT and check each claim in order before touching any configuration.

**3. Re-clicking Send repeatedly instead of reading what already happened.**
This changes nothing if the underlying cause (stale variable, wrong environment, expired token) is unaffected by resending.
*Fix:* One send, then console. Resend only after you've formed a specific hypothesis to test.

**4. Trusting a request that "works" without checking whether a cookie is doing the authenticating instead of the bearer token.**
The setup looks correct in a live manual session and then fails mysteriously the moment it runs somewhere without a carried-over cookie jar — a fresh machine, a runner, CI.
*Fix:* Periodically clear cookies for the domain and re-run in isolation, especially before handing a collection off to a runner or a teammate.

**5. Leaving SSL certificate verification (insecure mode) turned off after using it to diagnose a TLS issue.**
Every subsequent request from that point stops actually validating the server it's talking to.
*Fix:* Use insecure mode only to confirm a certificate-chain problem exists, then turn it back on and fix the actual chain — install the right CA cert, or configure the client cert the API requires.

**6. Filing a bug against an API because a request that succeeds in Postman fails in the browser.**
CORS and SameSite cookie behavior are browser-enforced policies that Postman does not implement and cannot reproduce, so a Postman pass proves nothing about browser behavior.
*Fix:* Reproduce (or fail to reproduce) the issue in an actual browser before concluding anything about the server. If it's genuinely a CORS problem, the fix is the server's CORS response headers, not anything in the collection.

**7. Assuming the wrong environment is a rare mistake.**
It's one of the most common causes of "this should be working," precisely because the request looks identical regardless of which environment is selected.
*Fix:* Make checking the environment dropdown a reflexive first step, before console, before anything else.

**8. Confusing a 403 for a 401 diagnostically.**
A 403 after a token passes authentication generally signals an authorization/scope problem, not a credential problem — treating it like a 401 sends you back to checking whether the header exists, which you've already confirmed.
*Fix:* Read the status code as a hint about which stage failed — 401 points at "who are you," 403 points at "I know who you are and you're not allowed."

---

## Terms used

- **Console**: Postman's separate debugging panel showing the fully resolved outgoing request (after variable substitution, script mutation, and auth injection), the response as received, redirect entries, and connection-level information for each request sent.
- **Response pane**: the panel showing the final response body, status, headers, and cookies for the currently selected request, along with test script results.
- **JWT (JSON Web Token)**: a token format with three base64url-encoded, dot-separated segments (header, payload, signature); the payload's claims can be read without verifying the signature.
- **`exp` claim**: the expiration timestamp in a JWT payload; a past `exp` means the token is expired regardless of anything else about it.
- **`aud` claim**: the intended audience (resource/API) a JWT was issued for; a token valid for one API will be rejected by a different API checking `aud`.
- **`iss` claim**: the issuer that minted the JWT; some servers reject tokens from an unexpected issuer even if otherwise valid.
- **Scope claim**: a claim (commonly `scope`, or a custom equivalent) listing the permissions a token carries; missing the specific scope an endpoint requires typically surfaces as a 403 rather than a 401.
- **Cookie jar**: Postman's per-domain storage of cookies received via `Set-Cookie` response headers, automatically re-attached to subsequent requests to that domain.
- **TLS certificate verification / "insecure mode"**: a Postman setting that, when disabled, skips validating the server's TLS certificate chain; useful only to confirm a certificate problem exists, never a substitute for fixing it.
- **Self-signed certificate**: a TLS certificate not signed by a certificate authority the client trusts by default; common on internal or development servers.
- **MITM (man-in-the-middle) TLS-inspecting proxy**: a corporate network proxy that terminates and re-encrypts TLS traffic with its own certificate to inspect it, presenting a certificate chain the client doesn't trust unless that proxy's CA is explicitly added.
- **Client certificate / mutual TLS**: an authentication scheme where the client presents its own certificate during the TLS handshake, in addition to validating the server's certificate.
- **CORS (Cross-Origin Resource Sharing)**: a browser-enforced policy governing whether JavaScript on one origin may read the response of a request made to another origin; enforced entirely by browsers, not by Postman or by the server's request handling itself.
- **`SameSite` cookie attribute**: a cookie attribute controlling whether a cookie is attached to cross-site requests, enforced by browsers based on navigation and request context; not reproducible in Postman's cookie jar.
- **401 Unauthorized**: an HTTP status generally indicating the request lacks valid authentication credentials — "who are you" failed.
- **403 Forbidden**: an HTTP status generally indicating the request was authenticated but lacks permission for the action — "I know who you are and you can't do that."

---

## Going deeper

**Before moving to the next rung, practice these:**

- Deliberately reproduce all four token-problem shapes described in this lesson against a real or mock API you control — missing header, expired token, wrong audience, missing scope — and confirm you can name each one from the console and a decoded JWT alone, without looking at any code.
- Build the habit physically: for one full week, before re-sending any failing request, force yourself to open the console first. Notice how often the console alone answers the question before you'd have found it any other way.
- Find (or construct) a request whose "success" is actually a cookie doing the work, and deliberately break it by clearing cookies, to feel the illusion collapse firsthand rather than just reading about it.
- If you have access to a browser devtools Network tab, compare a CORS-blocked request there against the same request succeeding in Postman, side by side, so the browser-vs-Postman boundary stops being an abstract rule and becomes something you've seen with your own eyes.

**Bridge to L07 — The Collection Runner and Data-Driven Runs:**

Everything in this lesson has been about diagnosing a single request run by hand, one send at a time, with a human reading the console after each attempt. That doesn't scale to running a whole collection unattended, iterating over rows of test data, or running the same flow dozens of times with different inputs. L07 covers the Collection Runner — the mechanism for running many requests, many times, over data files, without a human clicking Send at each step. The debugging instincts from this lesson still apply there, but the failure modes compound: a stale variable or an expired token that you'd catch instantly in a single manual send can silently fail an entire data-driven run, and you won't have a console entry sitting in front of you to catch it in real time — you'll be reading a run summary after the fact. Carry the console-first, claim-by-claim habit forward; you'll need it to interpret Runner output correctly.

---

*L06 of 10 — Postman*
