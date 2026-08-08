# L06 — HTTP Semantics: Methods, Status, Headers, and Cookies

> **The contract that outlives the wire:** HTTP's verbs, reply codes, labeled fields, and cookie mechanism stay stable across every transport version — master the semantics once and they apply everywhere.

**Tier:** Intermediate  ·  **Lesson handle:** Given a raw HTTP response, a written prediction of the browser's next action plus the precise when-to-return rule for one chosen status code.

---

## Intuition

Picture a formal letter exchange between two bureaucracies — a city council and a planning department. Every letter must follow a strict template: it opens with a declared *intent* ("I am requesting," "I am submitting," "I am deleting"), carries a reply code on the envelope ("200 — approved," "404 — file not found," "301 — we moved offices, here is our new address"), and then fills in named fields in a fixed order — *Subject:*, *Date:*, *Authorization:*, *Content-Type:* — before the body of the letter begins. Neither department cares whether the letter arrived by hand, courier, or overnight air freight. The envelope is irrelevant to the protocol; the protocol is the template itself.

HTTP works exactly like this. A request says which *method* (intent) it is using, which *resource* it wants, and attaches named *headers* carrying metadata. A response replies with a numeric *status code*, its own headers, and optionally a body. This template — finalized in HTTP/1.1 and inherited unchanged by HTTP/2 and HTTP/3 — is the *HTTP application contract*. The wire format (text frames vs. binary frames vs. QUIC datagrams) is just the envelope. The semantics described in this lesson live above that envelope entirely.

There is one further trick the template enables. The server remembers nothing about you between letters. Every exchange is self-contained and stateless. To fake memory — to keep you logged in — the server slips a small token into your first reply letter. Every subsequent letter you write must include that token. The server reads the token, looks up who you are, and treats the exchange as a continuation. That token mechanism is the *cookie*. It is the whole reason HTTP can support sessions despite being stateless at its core.

---

## What's actually happening

### Methods: the declared intent

HTTP defines a fixed vocabulary of *methods* (sometimes called verbs). Each one carries a semantic contract about what the request means and what the server is allowed to assume.

The eight you will encounter are:

| Method  | Typical use |
|---------|-------------|
| GET     | Retrieve a resource without changing anything |
| POST    | Submit data to be processed; the server decides what to do with it |
| PUT     | Replace a resource entirely with the supplied body |
| PATCH   | Apply a partial update to a resource |
| DELETE  | Remove a resource |
| HEAD    | Same as GET but the server returns only headers, no body |
| OPTIONS | Ask the server which methods and headers it accepts for this resource |
| CONNECT | Establish a tunnel (used by proxies for HTTPS) |

Two properties govern how clients and intermediaries may treat a request: **safety** and **idempotency**.

A method is *safe* if it produces no server-side side effects. GET and HEAD are safe. The browser can preload a GET link, a proxy can cache it, a search-engine crawler can follow it — all without worrying that calling it will mutate state. The moment a GET request *does* cause a side effect (say, incrementing an analytics counter in a way that matters, or triggering a purchase), it violates the contract other parts of the stack depend on. Caches will serve stale copies. Back-button navigation will silently re-run the side effect without the user expecting it.

A method is *idempotent* if calling it N times has the same result as calling it once. GET, HEAD, PUT, DELETE, and OPTIONS are all idempotent. POST and PATCH are not. Why does this matter? Network failures are common. When a request times out, the client does not know if the server received it before the failure. For idempotent methods, the safe answer is: retry. For POST, retrying may create a duplicate order, a duplicate payment, a duplicate record. The browser shows you that "resubmit form?" dialog precisely because it knows a POST is not safe to replay.

PUT is the "overwrite the whole thing" verb. If you PUT a user record, you send the entire new state and the server replaces whatever was there. PATCH means "apply only these changes" — the body is a diff, not a full replacement. DELETE removes the resource; calling DELETE on an already-deleted resource should return 404, but the *effect* (resource is gone) is the same regardless, so it is idempotent.

HEAD is underused but valuable: it lets you check whether a resource exists, what its Content-Type is, or when it was last modified, without paying the cost of downloading the body. OPTIONS is used by browsers before cross-origin requests (the CORS preflight — more on that shortly).

### Status codes: the reply envelope

Every HTTP response begins with a three-digit status code. The first digit is the *family*; the remaining two specify the exact situation.

**1xx — Informational.** The server is acknowledging that it received and is processing the request, but has not yet produced a final response. The most relevant today is `100 Continue`, which a client can receive after sending a large body with `Expect: 100-continue` — it means "keep going, I'm listening." You rarely interact with 1xx directly in application code.

**2xx — Success.** The request was received, understood, and acted on.

- `200 OK` — standard success; the body contains the resource.
- `201 Created` — the POST or PUT produced a new resource; the `Location` header points to it.
- `204 No Content` — success, but there is deliberately no body. Common for DELETE or PUT when you want the client to stay on the current page.
- `206 Partial Content` — a range request was honored; used for video seek and resumable downloads.

**3xx — Redirection.** The client must take further action to complete the request.

- `301 Moved Permanently` — the resource has moved to the URL in the `Location` header forever. Browsers and caches will remember this and go directly to the new location in future. Search engines transfer ranking signals. Critically, older browser behavior was to downgrade the method to GET on a 301 redirect — so a POST to an old URL could silently become a GET to the new one. Use this only when you are sure the permanent redirect is correct, because un-ringing it requires waiting for caches to expire.
- `302 Found` — temporary redirect. Older browsers also historically downgraded POST to GET here. In practice 302 is almost always used to redirect after a form POST to a GET page (the Post-Redirect-Get pattern), but its formal semantics say the method *should* be preserved.
- `307 Temporary Redirect` — like 302, but the spec *guarantees* the original method is preserved. A POST to a 307 redirect will POST to the new URL.
- `308 Permanent Redirect` — like 301, but method-preserving. A POST to a 308 redirect will POST to the new URL permanently.
- `304 Not Modified` — the resource has not changed since the client last retrieved it; use your cached copy. This is the conditional-request mechanism: the client sends `If-None-Match` or `If-Modified-Since`; the server compares, and if nothing changed, returns 304 with no body rather than repeating the full payload. This is one of the most important codes in practice and is covered in depth in Rung 7.

**4xx — Client error.** The request was malformed or the client lacks permission. The server did nothing wrong.

- `400 Bad Request` — the request syntax or semantics were invalid.
- `401 Unauthorized` — the client has not authenticated. The name is misleading; it means "you haven't told me who you are yet." The server will include a `WWW-Authenticate` header describing what credentials it expects. If you are not logged in, you get 401.
- `403 Forbidden` — the client *is* authenticated but does not have permission. You are logged in, the server knows who you are, and the answer is still no. Confusing 401 and 403 is one of the most common mistakes in API design — returning 401 when the user is already authenticated tells the client to try logging in again, which is confusing and sometimes a security information leak.
- `404 Not Found` — the resource does not exist. May also be returned deliberately to hide the existence of a resource a caller does not have access to.
- `405 Method Not Allowed` — the resource exists but does not accept this method (e.g., you sent a DELETE to a read-only endpoint).
- `409 Conflict` — the request conflicts with the current state of the resource (e.g., a uniqueness violation).
- `410 Gone` — the resource existed and has been permanently deleted. Unlike 404, this tells crawlers to remove it.
- `422 Unprocessable Entity` — the request body is syntactically valid but semantically incorrect (commonly returned for validation failures in REST APIs).
- `429 Too Many Requests` — the client has exceeded a rate limit. A `Retry-After` header may indicate when to try again. Clients that ignore 429 and keep hammering are a reliability risk to themselves and the service.

**5xx — Server error.** The request was valid but the server failed to fulfill it.

- `500 Internal Server Error` — a catch-all for unhandled exceptions. The server encountered something unexpected.
- `502 Bad Gateway` — a proxy or load balancer received an invalid response from an upstream server. The proxy itself is up; the backend it is talking to is not behaving correctly.
- `503 Service Unavailable` — the server is temporarily unable to handle requests, usually because it is overloaded or down for maintenance. A `Retry-After` header may be present.
- `504 Gateway Timeout` — a proxy is waiting for an upstream server that is taking too long to respond. The upstream is alive enough to accept the connection but not alive enough to reply.

The 502/503/504 cluster is operationally important. When your load balancer returns 502, the backend is returning garbage. When it returns 503, the backend is unreachable or explicitly refusing connections. When it returns 504, the backend started a response but stalled. Each one points to a different diagnosis.

### Headers: the behavior carrier

Headers are name-value pairs that precede the body and control almost everything interesting about how requests and responses are interpreted. They fall into three rough groups.

**Request headers** — sent by the client to describe what it wants and who it is.

*Host* is arguably the most important header in HTTP/1.1. Because many servers share a single IP address (virtual hosting), the server must know which domain name the client intended. The `Host` header carries that information. Without it, a server hosting dozens of domains would not know which one to route to. HTTP/2 and HTTP/3 encode this differently internally but the semantic requirement is unchanged.

*Accept* and *Accept-Language* and *Accept-Encoding* implement *content negotiation*. The client declares what content types, languages, and compression schemes it supports, in order of preference. The server picks the best match and says what it chose via `Content-Type` and `Content-Encoding` in the response. This is how a single URL can serve JSON to an API client and HTML to a browser, or gzip-compressed content to a client that understands it.

*Authorization* carries credentials. The two common forms are `Authorization: Basic <base64>` (username and password, weakly encoded — only safe over HTTPS) and `Authorization: Bearer <token>` (a signed token, the form used by most modern APIs). The server inspects this header to determine identity.

*User-Agent* identifies the client software. Widely used for analytics, and occasionally for serving different content to different clients. Not a reliable security signal because it is trivially forged.

**Response headers** — sent by the server to describe the response and instruct the client.

*Content-Type* tells the client what kind of data is in the body: `text/html; charset=utf-8`, `application/json`, `image/png`, and so on. If the server sends JSON but labels it `text/html`, browsers will try to render it as markup. Mismatched Content-Type is a common source of broken integrations.

*Content-Length* tells the client how many bytes to expect. If absent, the server may use chunked transfer encoding.

*Location* carries the URL the client should go to for 3xx redirects, or the URL of the newly created resource for 201 responses.

*Cache-Control* is the primary cache directive header — we cover it extensively in Rung 7, but its presence here matters: the server uses it to tell caches whether and for how long a response may be stored.

*Set-Cookie* is the mechanism by which the server hands the client a token to carry in future requests. We will return to this in the statelessness and cookies section.

**CORS headers** — a special sub-category that governs cross-origin access.

*Access-Control-Allow-Origin* tells the browser whether a response from one origin may be read by JavaScript running at a different origin. `*` allows any origin to read the response; a specific origin like `https://app.example.com` restricts access.

*Access-Control-Allow-Methods* and *Access-Control-Allow-Headers* appear in the response to a preflight OPTIONS request and tell the browser which methods and headers are permitted for cross-origin requests to this resource.

### Statelessness and cookies

HTTP has no built-in memory. Each request is independent. The server does not inherently know whether this request is from the same person as the last one. This is statelessness, and it is a feature, not a bug: it makes servers easy to scale horizontally (any server can handle any request) and caches easy to reason about.

But virtually every useful web application needs some notion of "who you are" to persist across requests. The mechanism HTTP uses is the *cookie*.

When you log in, the server sends back a response containing a `Set-Cookie` header. The value is typically an opaque, server-generated session token — a long random string that maps to your identity in a server-side session store. From that point forward, your browser includes a `Cookie` header in every subsequent request to that origin, carrying that token back. The server reads the token, looks up the session, and knows who you are.

This means cookies are the security boundary for sessions. If an attacker steals your session cookie, they can impersonate you completely. The attributes on the `Set-Cookie` header are therefore security-critical, not optional polish.

```mermaid
sequenceDiagram
    participant Browser
    participant Server
    Browser->>Server: POST /login, credentials
    Server-->>Browser: 200 OK, Set-Cookie sid=abc123
    Note over Browser: Stores cookie for this origin
    Browser->>Server: GET /dashboard, Cookie sid=abc123
    Server-->>Browser: 200 OK, session abc123 recognized
```
*The cookie is the only thing that turns two otherwise-independent requests into one continuous session.*

**Secure** — the cookie will only be sent over HTTPS connections. Without this attribute, the browser will send the cookie over plain HTTP, where it can be intercepted by any observer on the network.

**HttpOnly** — the cookie is not accessible to JavaScript. `document.cookie` will not return it. This is the primary defense against XSS-based session theft: even if an attacker injects a script into your page, they cannot read a `HttpOnly` cookie. If your session cookie is not `HttpOnly`, a single XSS vulnerability anywhere on your site can compromise every user's session.

**SameSite** — controls when the browser sends the cookie on cross-site requests. There are three values:
- `SameSite=Strict` — the cookie is never sent on any cross-site request, including clicking a link from another site to yours. This is very protective but can feel jarring: arriving at a site via an external link will show you a logged-out state even if you were logged in.
- `SameSite=Lax` — the cookie is sent on top-level navigation (clicking a link) but not on sub-resource loads from cross-site contexts (images, iframes, fetch calls from another domain). This is a reasonable default for most session cookies.
- `SameSite=None` — the cookie is sent in all cross-site contexts. Must be paired with `Secure`. Required for third-party contexts like embedded widgets, OAuth flows across domains, and cross-site API calls made with credentials.

**Domain** and **Path** scope the cookie. A cookie set with `Domain=.example.com` is sent to all subdomains. A cookie with `Path=/api` is only sent to URLs under `/api`. Scoping cookies tightly reduces the surface area of exposure.

A production session cookie typically sets every one of these attributes at once:

```http
Set-Cookie: sid=8f3e9c2a1b; Secure; HttpOnly; SameSite=Lax; Max-Age=604800; Path=/
```

**Expires** and **Max-Age** control cookie lifetime. `Expires` sets an absolute expiration date. `Max-Age` sets a number of seconds from now. A cookie with neither attribute is a *session cookie* — it exists only in memory and disappears when the browser is closed. Persistent cookies survive browser restarts. If your "remember me" checkbox sets a persistent cookie and your "do not remember me" path does not, you have a session-management bug.

### A brief word on CORS

The *same-origin policy* is a browser security rule — not a server rule — that says JavaScript running at one origin may not read responses from a different origin unless the server explicitly permits it. An *origin* is the combination of scheme, host, and port: `https://app.example.com:443` and `http://app.example.com:80` are different origins even though they share a hostname.

It is critical to internalize: **CORS is enforced by the browser, not the server.** The server will still receive the request and process it. The browser is the party that decides whether to hand the response body to the JavaScript that requested it, based on the `Access-Control-Allow-Origin` header in the response. A server-side firewall or filter is a completely different protection mechanism.

For requests that could have side effects — any request that is not a "simple request" (roughly: anything other than GET/POST with standard content types) — the browser first sends a *preflight* OPTIONS request to ask the server if the real request is allowed. The server must respond with the appropriate CORS headers or the browser will block the actual request before sending it.

The common mistake is believing that removing the CORS headers will prevent unauthorized access to an API. It will only prevent browser-based JavaScript from reading the response. A curl command, a server-side application, or a browser extension will bypass CORS entirely. CORS is about protecting the end-user's browser, not about protecting the server.

---

## The workflow (copy this)

Use this procedure every time you encounter a raw HTTP response and need to understand what the browser will do next.

1. **Read the status code.** Note the family (1xx/2xx/3xx/4xx/5xx). Decide: is this a terminal response (the request is done), a redirect (follow the Location header), or an error (stop and report)?

2. **If 3xx, find the Location header.** Read the exact URL. Determine whether it is absolute or relative. Decide whether the redirect is permanent (301/308) or temporary (302/307). Ask: will the browser preserve the original method? (307/308 yes; 301/302 historically no for POST, effectively yes for GET.)

3. **If 2xx, read Content-Type.** This tells you how the body will be interpreted: rendered as HTML, parsed as JSON, displayed as an image, etc.

4. **If 4xx or 5xx, read the body if present.** Many APIs include an error detail object. Also check for `Retry-After` on 429, 503.

5. **Scan response headers for behavior instructions:**
   - `Set-Cookie` — which cookies is the server installing or updating? Check every attribute: `Secure`, `HttpOnly`, `SameSite`, `Expires`/`Max-Age`, `Domain`, `Path`.
   - `Cache-Control` — what caching behavior is the server requesting? (We expand this in Rung 7.)
   - `Location` — for redirects and 201 Created.
   - `Access-Control-Allow-Origin` — if this response is to a cross-origin fetch, will the browser allow JavaScript to read it?

6. **Reconstruct the browser's next action in plain English.** "The browser will follow a permanent redirect to `https://www.example.com/`, reusing GET, and will cache that redirect indefinitely." Or: "The browser will render the HTML body. It will store the session cookie `sid` for 7 days, not expose it to JavaScript, and only send it over HTTPS."

7. **Write down the when-to-return rule for one status code in the response.** For example, for 304: "Return 304 when the requested resource has not changed since the ETag or Last-Modified value the client sent in the conditional request headers — return a 304 with no body instead of a 200 with the full body."

---

## Produce the artifact

Pick any real HTTP response (use your browser's Network tab, or run `curl -i https://example.com`) and fill in this template:

```
RAW RESPONSE SUMMARY
=====================
Status code:       [e.g. 301]
Status family:     [e.g. 3xx Redirection]

HEADERS OF INTEREST
-------------------
Location:          [value or N/A]
Content-Type:      [value or N/A]
Set-Cookie:        [full value including all attributes, or N/A]
Cache-Control:     [value or N/A]
Access-Control-Allow-Origin: [value or N/A]

BROWSER'S NEXT ACTION (plain English)
--------------------------------------
[One to three sentences. E.g.:
 "The browser will issue a GET to https://www.example.com/ (the Location value).
  Because this is a 301, the browser will permanently record this redirect
  and skip this URL in all future navigations."]

STATUS CODE RULE (for one code in this response)
-------------------------------------------------
Code:              [e.g. 301]
When to return:    [One sentence stating the precise condition under which a
                   server should return this code.
                   E.g.: "Return 301 when a resource has permanently moved to
                   a new URL and all future requests should go to the new URL
                   without any method change for GET traffic."]
Method-safety note: [For 3xx only: does this code preserve the original
                    HTTP method? Yes/No and why it matters.]
```

A good artifact predicts behavior precisely enough that another engineer reading it could implement a client that would behave correctly. Vague answers like "the browser will go somewhere else" do not pass. Precise answers name the new URL, the method that will be used, and the session state after the redirect.

---

## Pitfalls

**Pitfall 1: Using GET for actions with side effects**

The tell: You have a route like `GET /api/delete-account?confirm=true` or `GET /send-email?id=5`. Bookmarks, link prefetchers, crawlers, and caching proxies will happily fire that request without any user intent.

Fix: Any operation that mutates state must use a non-safe method (POST, PUT, PATCH, DELETE). Reserve GET strictly for read operations. If you are building an action in an HTML form and the action has side effects, it goes in a `<form method="post">` and is handled server-side.

---

**Pitfall 2: Returning 200 with an error body**

The tell: Your API returns `HTTP/1.1 200 OK` with a body of `{"error": "User not found"}`. Monitoring systems that check status codes report everything as healthy. Load balancers log no errors. Your on-call engineer spends an hour staring at green dashboards while users see failures.

Fix: Use the appropriate 4xx or 5xx code. A 404 for "user not found," a 422 for validation failures, a 500 for unexpected server errors. Status codes are the contract that monitoring, proxies, caches, and retry logic all depend on. Burying errors in a 200 body breaks every layer of infrastructure tooling.

---

**Pitfall 3: Confusing 401 and 403**

The tell: A user is logged in and tries to access an admin page they lack permission for. Your server returns 401. The browser (or client) concludes the user's credentials are not recognized and prompts them to log in again. The user logs in again, gets another 401, and loops.

Fix: 401 means "you have not authenticated — I don't know who you are." Send `WWW-Authenticate` with it to describe what credentials are needed. 403 means "I know who you are, and you still cannot do this." Use 401 only when authentication is missing or invalid; use 403 when authentication succeeded but authorization failed.

---

**Pitfall 4: Redirect loops from misusing 301**

The tell: You set up a 301 from `http://example.com` to `https://example.com`, and the HTTPS server has a rule redirecting back to `http://`. Or you rename a URL from `/old-path` to `/new-path` but the new path also has a redirect rule pointing somewhere else. The browser (and curl) will follow several hops and then give up with "too many redirects."

Fix: After setting up any 301, immediately test with `curl -L -v` to trace the full redirect chain end-to-end. Be especially cautious because 301s are cached permanently — a browser that has seen the redirect will not re-check it, even after you fix the server. Users already in that state need a cache-busting mechanism or just to wait for their browser cache to expire.

---

**Pitfall 5: Forgetting SameSite and Secure on session cookies**

The tell: Your session cookie has no `Secure` attribute, so it is sent over plain HTTP. Or it has no `SameSite` attribute (which in modern browsers defaults to `Lax`, but older browsers defaulted to `None`). An attacker on a coffee-shop Wi-Fi intercepts the session cookie. Or a cross-site request from a malicious page silently sends the cookie (CSRF).

Fix: All session cookies should be `Secure; HttpOnly; SameSite=Lax` at minimum. `Secure` ensures the cookie only travels over encrypted connections. `HttpOnly` ensures JavaScript cannot read it. `SameSite=Lax` prevents it from being sent on cross-origin sub-resource requests (the surface that CSRF attacks exploit). If your application genuinely needs `SameSite=None` for a cross-site use case, pair it explicitly with `Secure` and have a documented reason.

---

**Pitfall 6: Believing CORS is a server-side security control**

The tell: A developer adds CORS headers to allow their frontend and removes them from another endpoint to "block API access." They believe the endpoint is now protected from unauthorized callers. An attacker calls the endpoint directly with curl and reads the data without issue.

Fix: CORS is a browser policy to protect end-users. The `Access-Control-Allow-Origin` header tells the browser whether to hand the response to JavaScript at a cross-origin page. It has zero effect on non-browser callers. Server-side security lives in authentication (checking the `Authorization` header or session cookie) and authorization (checking that the authenticated identity has permission). CORS and authentication are orthogonal; you need both.

---

## Terms used

- **HTTP** — HyperText Transfer Protocol; the application-layer request/response protocol used to exchange resources on the web. Defines the format of messages regardless of which wire version carries them.

- **method** — the declared intent of an HTTP request: what operation the client is asking the server to perform. Also called a "verb."

- **GET** — the HTTP method for retrieving a resource without side effects. Safe and idempotent.

- **POST** — the HTTP method for submitting data to be processed. Neither safe nor idempotent; the server decides the exact action.

- **PUT** — the HTTP method for replacing a resource entirely with the supplied representation. Idempotent but not safe.

- **PATCH** — the HTTP method for applying a partial update to a resource. Not idempotent in the general case.

- **DELETE** — the HTTP method for removing a resource. Idempotent.

- **HEAD** — identical to GET but the server returns only the response headers, no body. Used to check resource metadata cheaply.

- **OPTIONS** — asks the server which methods and headers are accepted for a resource. Used by browsers to perform CORS preflight checks.

- **safe method** — a method that does not alter server state. GET and HEAD are safe. Safe methods can be retried, cached, and prefetched freely.

- **idempotent** — a method where calling it multiple times produces the same result as calling it once. GET, HEAD, PUT, DELETE, and OPTIONS are idempotent; POST and PATCH are not. Idempotency makes safe retries possible on network failure.

- **status code** — the three-digit number at the start of every HTTP response indicating the outcome of the request. The first digit denotes the family: 1xx informational, 2xx success, 3xx redirection, 4xx client error, 5xx server error.

- **redirect** — a 3xx response that instructs the client to make a new request to the URL given in the `Location` header.

- **header** — a named field in an HTTP request or response, formatted as `Name: value`, that carries metadata controlling parsing, caching, authentication, cookies, and content negotiation.

- **Host header** — a request header carrying the domain name the client is addressing. Required in HTTP/1.1 to support virtual hosting (many domains on one IP).

- **Content-Type** — a response (and sometimes request) header declaring the media type of the body: e.g., `text/html; charset=utf-8`, `application/json`, `image/png`.

- **Accept** — a request header declaring which media types the client is willing to receive, enabling server-driven content negotiation.

- **Location header** — a response header carrying the URL for a redirect (3xx) or the URL of a newly created resource (201 Created).

- **Authorization header** — a request header carrying credentials: typically `Basic <base64>` or `Bearer <token>`.

- **CORS** — Cross-Origin Resource Sharing; the mechanism by which a server declares, via response headers, which cross-origin requests the browser should permit its JavaScript to read.

- **same-origin policy** — a browser security rule preventing JavaScript at one origin from reading responses from a different origin unless the server grants explicit permission via CORS headers.

- **origin** — the combination of scheme, host, and port that identifies where a document comes from. Two URLs share an origin only if all three components match exactly.

- **cookie** — a small name-value token that the server installs in the browser via `Set-Cookie`, and which the browser returns on subsequent requests to the same origin via the `Cookie` header.

- **Set-Cookie** — the response header used by the server to create or update a cookie in the browser, including all its security and scoping attributes.

- **Secure attribute** — a `Set-Cookie` attribute that restricts the cookie to HTTPS connections only.

- **HttpOnly** — a `Set-Cookie` attribute that prevents JavaScript from accessing the cookie via `document.cookie`, defending against XSS-based session theft.

- **SameSite** — a `Set-Cookie` attribute controlling whether the cookie is sent on cross-site requests. Values: `Strict` (never cross-site), `Lax` (top-level navigations only), `None` (all cross-site contexts, must be paired with `Secure`).

- **session** — a server-side record of a user's authenticated state, identified by a session token typically stored in a cookie.

- **stateless** — a property of HTTP whereby each request is self-contained and the server holds no memory of previous requests. Sessions are layered on top of statelessness via cookies or other token mechanisms.

---

## Going deeper

**Read:**
- RFC 9110 (HTTP Semantics) is the authoritative specification for everything this lesson covers. Sections on method definitions, status codes, and header field semantics are dense but precise. Consulting it when you are uncertain about edge cases is better than relying on blog posts.
- The MDN HTTP documentation has accurate, readable entries for every status code and header discussed here — a good first reference before reaching for the RFC.

**Practice:**
- Open your browser's Network tab and load a site you use daily. Find one redirect, one cookie being set, and one cross-origin request. For each, apply the seven-step workflow above and produce the artifact. Do this five times on different sites.
- Run `curl -i -v https://httpbin.org/redirect/3` and trace every hop. Note which status codes appear, what the Location values are, and how many round trips the full chain costs.
- Use `curl -i -v https://httpbin.org/cookies/set?foo=bar` to watch a `Set-Cookie` header install a cookie, then follow it with `curl -i -v --cookie-jar /tmp/cookies.txt https://httpbin.org/cookies` to see the cookie echoed back.
- Deliberately call `https://httpbin.org/status/401` and `https://httpbin.org/status/403`. Write one sentence per code describing the scenario in which a real API should return it.

**Bridge to Rung 7:**
The least expensive HTTP response is one the client already has. Once you understand that `200 OK` is the server doing work, `304 Not Modified` is the server confirming that no work is needed, and `Cache-Control: max-age=31536000` is the server saying "do not even ask me for a year," you understand why caching is not a performance optimization layered on top of HTTP — it is part of the protocol's design. Rung 7 takes the status codes, headers, and redirect mechanics from this lesson and shows how they compose into a multi-layer caching architecture that can eliminate entire classes of requests from ever reaching the origin.
