# Rung 1 — Reading the Response: What Your Server Is Actually Telling the Browser

> **The security header is a label, not a lock**: your server can only ask the browser to behave — and that distinction shapes everything you will learn on this ladder.

**Tier:** Beginner  ·  **Lesson handle:** A written inventory of every response header on one real document, each marked as security-control-or-not with a one-sentence guess at its purpose.

---

## Intuition

Picture a package being shipped across the country. The box travels through carriers, sorting facilities, and delivery trucks, and it eventually arrives on a doorstep. On the outside of that box is a label: "Fragile — this side up. Keep away from heat. Do not leave unattended." None of those instructions are enforced by the sender. The sender packed the box, taped the label, handed it off, and then lost all physical control. Every instruction on that label is a request to whoever is holding the box next. A careful carrier follows the instructions. A careless one ignores them. And critically: the label does absolutely nothing to protect whatever is inside the box if someone intercepts the package in transit — that is a different problem entirely.

HTTP response headers are that label.

When your server responds to a browser's request, it sends back a small block of text before the actual page content. Those lines of text are instructions to the browser: "treat this content as HTML, not something else," "cache this for ten minutes," "refuse to load any images from unknown domains," "only allow this page to be embedded by my own origin." The server types those instructions into the response and then, as far as the server is concerned, its job is done. It handed the package to the carrier — the network — and ultimately to the recipient — the browser. What happens next is entirely up to the browser.

A cooperating modern browser is, actually, a remarkably cooperative recipient. When Chrome or Firefox or Safari receives a response header that says "do not embed this page in an iframe," it will genuinely not embed that page in an iframe. The browser has the page content. The browser has the instructions. The browser applies them — not because it is forced to, but because browsers are built to follow the web's security conventions and because browser vendors have strong incentives to maintain user trust.

But here is the sharp edge: `curl` does not care. A server-to-server HTTP call does not care. A custom HTTP client does not care. Any non-browser recipient will receive those headers, glance at them, and proceed to do whatever it was going to do anyway. The headers disappear into the void. This is not a bug in curl — it is just what those headers are. They are browser-addressed instructions. They have no authority over anything that is not playing along.

```mermaid
sequenceDiagram
    participant Server
    participant Browser
    participant curl

    Server->>Browser: Response, X-Frame-Options DENY
    Server->>curl: Same response, same header

    Note over Browser: Parses header, refuses to embed page in an iframe
    Note over curl: Prints header as text, takes no action
```
*Same bytes, same header — one recipient obeys it, the other just prints it.*

This single insight reframes every other lesson on this ladder. Security headers are not locks. They are not server-side controls. They do not prevent an attacker from calling your API directly. They protect the specific, narrow, critically important attack surface of a real user sitting in a real browser, navigating to your page, where a class of attacks — injected scripts, invisible iframe overlays, forged cross-site requests, cookie theft — can only happen inside that browser context. For that surface, headers are genuinely powerful. For everything outside it, they are invisible.

The skill this lesson builds is the most basic one: actually reading what your server is sending. Before you can tune or harden anything, you need to see it. And most developers, if they are honest, have never sat down and read their own response headers with any care.

---

## What's Actually Happening

### The anatomy of an HTTP response

Every HTTP response has the same structure, and understanding it takes about five minutes. Strip away all the framework magic and what travels across the wire is text in a rigid three-part format.

**Part one: the status line.** A single line identifying the HTTP version, a numeric status code, and a short human-readable reason phrase. Something like `HTTP/1.1 200 OK` or `HTTP/2 404 Not Found`. This is the server's summary verdict: "I understood your request, and here is what happened."

**Part two: the headers.** A block of `Name: Value` pairs, one per line, each separated from the next by a newline. The block ends when the server sends a blank line. These are the label. Every instruction, hint, and metadata item about what follows lives here. There can be a handful or there can be several dozen. The order generally does not matter to browsers, though convention puts certain headers near the top.

**Part three: the body.** Everything after that blank line. Usually HTML for a document request, JSON for an API call, binary bytes for an image. The body is the actual contents of the box. The headers exist purely to describe and govern it.

The request that preceded this response has the same shape — status line replaced by a request line (`GET /path HTTP/1.1`), then request headers, then an optional body. The important point for this lesson is that request headers and response headers are completely different beasts traveling in opposite directions.

```mermaid
flowchart TD
    A["HTTP Response"] --> B["Status Line<br/>HTTP/1.1 200 OK"]
    A --> C["Headers<br/>Name: Value pairs, one per line"]
    C --> D["Blank line<br/>terminates the headers block"]
    D --> E["Body<br/>HTML, JSON, or binary bytes"]
```
*The three parts always arrive in this order, and only a blank line marks where headers end and the body begins.*

### Request headers versus response headers

A browser sending a request includes headers too: `Host` (which domain it thinks it is talking to), `Accept` (which content types it can handle), `Cookie` (session identifiers and preferences), `Authorization` (bearer tokens or credentials), `User-Agent` (browser identification string), and others. Those headers travel from the client to the server. The server reads them and uses them to decide what to send back.

Response headers travel from server to client. They answer the question: "now that I have the content, how should the browser handle it?" Some of these are utterly mundane. `Content-Length` tells the browser how many bytes to expect so it knows when the response is complete. `Content-Type` says whether what follows is HTML, plain text, JSON, a PNG, or a PDF. `Cache-Control` says how long the browser should hold onto this before fetching it again. `Date` is a timestamp.

These are not security headers. They are necessary plumbing. But it is important to see them clearly for what they are, because the security headers live among them, and a beginner scanning a response for the first time will see everything mixed together.

### The security subset

A security header is any response header whose primary purpose is to instruct the browser to restrict, limit, or refuse some action on the page's behalf. Some restrict what the page can load. Some restrict how the page can be embedded. Some restrict how cookies behave. Some tell the browser to never downgrade to plain HTTP again.

A rough mental sorting test: if removing this header would make an active attack easier to execute against a real user in a real browser, it is a security header. If removing it would merely change caching behavior or break content negotiation, it is infrastructure.

```mermaid
flowchart TD
    Q{"Would removing this header make<br/>an active attack easier against a<br/>real user in a real browser?"}
    Q -->|Yes| S["Security header"]
    Q -->|No| I["Infrastructure header<br/>(caching, content negotiation, logistics)"]
```
*The sorting test is a single yes/no question, not a list of header names to memorize.*

Some examples from both buckets:

**Mundane:** `Content-Type`, `Cache-Control`, `Content-Length`, `Date`, `Last-Modified`, `ETag`, `Vary`, `Transfer-Encoding`, `Server` (mostly mundane; arguably leaks server identity but not itself a control header).

**Security:** `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `Cross-Origin-Opener-Policy`, `Cross-Origin-Embedder-Policy`, `Cross-Origin-Resource-Policy`, `Access-Control-Allow-Origin` (and the rest of the CORS family on API responses).

Not all of these are equally important. Not all are appropriate on every response. Some belong on HTML documents only. Some belong on subresource responses. Rungs 3 through 10 of this ladder go through each family in depth. Right now the goal is simply to be able to look at a raw list of response headers and identify which category each one falls into.

### The spectrum from informational to enforced

Headers are not a binary of "enforced" versus "ignored." Think of a spectrum.

At one end: purely informational headers. `Date` tells the browser what time the server thinks it is. The browser might use this for cache calculations. It imposes no restriction. `Server: nginx/1.24.0` tells anyone reading the headers which software is running — this is arguably a mild information leak (attackers love knowing what software to target) but it enforces nothing.

In the middle: advisory headers that cooperating browsers enforce but that have real-world compliance gaps. `X-Frame-Options` is a good example. It is old, universally supported, and well-enforced by all modern browsers. But it is technically a legacy mechanism. A very old browser from fifteen years ago might not obey it. A custom webview in a poorly written app might not obey it. The server asks; the browser is supposed to comply; most do.

At the stronger end: headers the modern browser ecosystem enforces quite consistently. `Strict-Transport-Security`, once received over HTTPS, is respected reliably by every major browser in active use. The browser stores the policy and will genuinely refuse plaintext HTTP to that host for the specified duration, even if the user types `http://` explicitly.

But even at the strongest end: a non-browser client sees all of this as decoration. If you hit your own server with `curl -I https://yoursite.com`, you will see every security header in the output. Curl happily delivers them as data. Curl does not apply them. This is important to internalize because it shapes how you think about threat models.

### The browser-enforces-it model: server asks, browser obliges

The full chain of trust for a security header looks like this:

1. Your server emits the header in the response.
2. The header travels across the network as part of the response.
3. The browser receives it.
4. The browser parses it.
5. The browser applies the restriction described — or ignores it if the header is malformed, unrecognized, or if the browser is too old to know it.
6. The page's behavior is now shaped by what the browser is willing to enforce.

The server's only lever is step one. Everything else happens inside the browser, outside the server's control. This is why it matters that browser vendors have converged on supporting these headers reasonably well. The web security header ecosystem is a distributed governance agreement between server operators and browser vendors. Server operators send instructions. Browser vendors implement the rules. Users benefit.

### Consequence one: headers do not replace server-side validation

This cannot be overstated. A Content-Security-Policy header that blocks inline scripts does not prevent an attacker from submitting malicious input to your server-side API. Your server accepts a POST request with a payload of `<script>alert(1)</script>` in a text field. CSP does nothing at that moment. CSP only kicks in later, when the server takes whatever it stored and echoes it back into an HTML response and a browser tries to execute it.

The primary defense against XSS is contextual output encoding — making sure that when you echo user input back into HTML, attributes, JavaScript, or URLs, it is properly escaped for that specific context so the browser cannot interpret it as code. CSP is a backup layer that limits the blast radius if your encoding fails. It is not a substitute for encoding.

More broadly: security headers are a browser-side defense layer for a specific class of browser-mediated attacks. They do not harden your database queries, your authentication logic, your access controls, your input parsing, or your server configuration. Every rung of this ladder will make the same point implicitly: headers are one tool in the toolbox, addressing one part of the threat model.

### Consequence two: headers defend browser-mediated attacks, not direct API abuse

The attacks that security headers defend against have something in common: they require a victim user sitting in a browser, navigating to a page, and having their browser's trust exploited.

XSS works because the browser executes script on behalf of the page's origin, and attacker-injected script runs with that same trust. Clickjacking works because the browser renders a page inside an invisible iframe and the victim interacts with it without knowing. CSRF works because the browser automatically attaches cookies to requests, and a forged cross-site request rides that ambient authority.

Direct API abuse — an attacker calling your API directly with a stolen token, an automated script hammering your endpoints, a SQL injection payload sent directly via curl — is entirely outside the scope of response headers. Rate limiting, authentication middleware, input validation, and output encoding handle those. Security headers do not.

Knowing this keeps you from developing false confidence. You can have a perfect response header posture and still be vulnerable to injection attacks, broken authentication, or insecure direct object references. The posture is necessary but not sufficient.

---

## The Workflow (Copy This)

This workflow takes roughly ten minutes on your first try. By your third time you will do it in three.

**Step 1: Pick a target page.**
Start with a page you control or one you have permission to inspect. Your own app in development is ideal because you can compare what you see against what you configured. A well-known site with a strong security posture is useful as a reference point for what good looks like. Avoid testing sites you do not own for any other purpose.

**Step 2: Open your browser's developer tools.**
In Chrome and Edge, press `F12` or `Ctrl+Shift+I` (Windows/Linux) or `Cmd+Option+I` (Mac). In Firefox, same shortcuts. In Safari, you must first enable the Develop menu in preferences, then `Cmd+Option+I`.

**Step 3: Navigate to the Network tab.**
Find the tab labeled "Network." If you just opened devtools on an already-loaded page, you may need to reload so devtools captures the request. Press `Ctrl+R` or `Cmd+R` with devtools open.

**Step 4: Find the main document request.**
In the Network tab, you will see a waterfall of all the requests the page triggered — HTML, CSS, JS files, images, fonts, API calls. Find the first one — usually the one with the same name as the path you navigated to, or labeled as type "document." Click it.

**Step 5: Open the Headers pane.**
In the detail panel that opens, click "Headers." You will see two main sections: "Request Headers" (what your browser sent to the server) and "Response Headers" (what the server sent back). You want "Response Headers."

**Step 6: Read every response header.**
Go through each one, line by line. Read the name. Read the value. Ask: do I recognize this? Do I know what it does? Does it seem to be controlling something about how the browser handles the page, or does it seem to be logistics?

**Step 7: Write it down.**
Open a text file, a note, a spreadsheet — anything. Create a two-column (or three-column) record: header name, value, and your classification. Is it a security header, a cache/logistics header, a content-type header, or something you do not recognize? Add a one-sentence guess at its purpose.

**Step 8: Note the gaps.**
After listing what is present, think about what is absent. Do you see `Strict-Transport-Security`? `Content-Security-Policy`? `X-Content-Type-Options`? If you are looking at your own app and you do not see those, you now have a concrete list of work to investigate.

**Step 9: Repeat on a different request.**
Click on a CSS file, a JS file, or an API response in the same waterfall. The response headers there will likely be different. Some security headers belong on HTML documents only. Some belong on all responses. Some belong on specific content types. Note the differences.

---

## Produce the Artifact

Your artifact for this lesson is a header inventory table. Fill it out for a real page you navigate to. The template:

```
## Header Inventory — [Site] — [Date]
URL inspected: https://example.com/

| Header Name                  | Value (abbreviated if long)      | Category              | One-sentence purpose guess                                      |
|------------------------------|----------------------------------|-----------------------|------------------------------------------------------------------|
| content-type                 | text/html; charset=UTF-8         | Content logistics     | Tells browser to parse the body as HTML with UTF-8 encoding.    |
| content-length               | 14823                            | Transport logistics   | How many bytes the body contains; browser knows when it's done. |
| cache-control                | max-age=0, no-cache              | Caching               | Do not cache this; revalidate on every request.                 |
| strict-transport-security    | max-age=31536000; includeSubDomains | SECURITY — Transport | Tells browser to enforce HTTPS for this host for one year.      |
| x-content-type-options       | nosniff                          | SECURITY — Content    | Prevents browser from guessing content type; use declared type. |
| content-security-policy      | default-src 'self'; ...          | SECURITY — XSS        | Restricts which sources the page may load resources from.       |
| x-frame-options              | SAMEORIGIN                       | SECURITY — Framing    | Only allow this page to be embedded by its own origin.          |
| referrer-policy              | strict-origin-when-cross-origin  | SECURITY — Privacy    | Controls how much of the URL leaks in the Referer header.       |
| vary                         | Accept-Encoding                  | Caching               | Cache should store separate copies per Accept-Encoding value.   |
| date                         | Mon, 15 Jun 2026 12:00:00 GMT    | Informational         | Timestamp of when the server generated this response.           |
| server                       | nginx                            | Informational         | Identifies the server software (mild info leak; not a control). |

### Gaps noted (security headers absent):
- [ ] permissions-policy
- [ ] cross-origin-opener-policy
- [ ] cross-origin-embedder-policy

### Notes:
- Content-Security-Policy present but did not read the full value yet — do that in Rung 7.
- Strict-Transport-Security present — good. Check max-age value against Rung 3 recommendations.
```

Fill this out for a real site. Do not invent values. Actually read the headers. The act of writing them down forces you to look at each one.

A few instructions for filling it out honestly:

- If you do not know what a header does, write "unknown — research needed" in the purpose column. Do not guess convincingly. The whole point is to surface your real current knowledge.
- Mark security headers with the prefix "SECURITY —" in the category column, followed by a sub-label. This makes gaps visually obvious.
- Note every header, including the boring ones. The boring ones provide context for the interesting ones.
- If you are auditing your own app and you see a header you did not intentionally configure, that is worth noting. Frameworks and servers emit defaults you may not have consciously chosen.

---

## Pitfalls

**Pitfall 1: Confusing request headers with response headers.**
The tell: you look at the headers pane and note "Referer" or "Cookie" as something your server is sending back. But those are request headers — sent by the browser to the server. In devtools, the "Request Headers" and "Response Headers" sections are right next to each other, and a fast scan can mix them up.
Fix: slow down and consciously read which section you are in. The response headers are what your server controls. The request headers are what the browser decided to send. They are completely separate. For this lesson, you only care about response headers.

**Pitfall 2: Assuming a header blocks something on the server.**
The tell: you add `X-Frame-Options: DENY` and think "now my page cannot be framed — my server will reject framing requests." But the server does not reject anything. The server just adds a line of text to the response. If a browser ignores that line, the framing happens. If a non-browser client receives that response, the header is irrelevant.
Fix: internalize the label-not-lock model. The server's only job is to emit the header. The browser's job is to enforce it. Your threat model should be about browser-context attacks, not server-side interception.

**Pitfall 3: Trusting a header you cannot verify is being enforced.**
The tell: you see `Content-Security-Policy` in the response and assume your users are protected from XSS. But you have not checked whether the policy is actually restrictive, whether there are loopholes like `unsafe-inline`, or whether the browser version your users are running implements the specific directives you used.
Fix: presence is not protection. The value of a header matters as much as its presence. A CSP with `default-src *` is not a content security policy in any meaningful sense. Reading the value and understanding what it actually restricts is a later rung — but from rung 1, establish the habit of reading both the name and the value.

**Pitfall 4: Thinking these headers replace input validation or output encoding.**
The tell: "we have a CSP, so we do not need to worry about XSS in our templates." This is the most dangerous misunderstanding on the ladder.
Fix: server-side input validation and contextual output encoding are primary defenses. Security headers are secondary or tertiary defenses that limit what happens if primary defenses fail. The mental model: if your encoding fails and attacker-controlled content makes it into an HTML response, a tight CSP might still prevent the injected script from executing. But the right goal is to not have the encoding failure in the first place.

**Pitfall 5: Testing in only one browser.**
The tell: you open Chrome, check that your headers are present, and declare the site hardened. But a specific header might be unimplemented or buggy in a browser your users actually run — an older mobile browser, a WebView inside an app, a regional browser with different defaults.
Fix: for production hardening work, check compatibility notes for any header you are deploying. Browser support across the mainstream modern desktop and mobile browsers is generally strong for well-established headers, but for newer headers in the COOP/COEP/CORP family, it is worth verifying. For this rung-1 exercise the goal is just observation, so one browser is fine.

**Pitfall 6: Concluding that absent headers are automatically a vulnerability.**
The tell: you run a scanner, it reports ten missing headers, and you treat all ten as equally urgent bugs. Actually, some headers are only relevant in specific contexts. `Access-Control-Allow-Origin` on an HTML document response is not missing — it would only belong there if the document is intentionally cross-origin-readable. `Cross-Origin-Embedder-Policy` requires careful thought about your embedding needs before you add it.
Fix: understand what each header does before deciding its absence is a problem. Rungs 3 through 10 provide that understanding. Absent headers that are universally recommended (like `X-Content-Type-Options: nosniff`, which has effectively no downside) are worth fixing fast. Headers that require design decisions deserve thought before deployment.

---

## Terms Used

- **Header** — A name/value instruction line a server sends above the HTTP response body, telling the browser how to treat what follows. Security headers are the subset the browser enforces on the page's behalf.

- **Request header** — A header sent by the browser to the server as part of the outgoing request. Examples: `Cookie`, `Authorization`, `Accept`, `User-Agent`. The server reads these; the page does not control them.

- **Response header** — A header sent by the server back to the browser as part of the response. Security headers are response headers. The server controls these; the browser enforces them.

- **Browser-enforced** — A control the server asks for and a cooperating modern browser actually applies. It protects users in browsers and does nothing against non-browser clients like curl.

- **Security header** — A response header whose primary purpose is to instruct the browser to restrict or limit some action on the page's behalf. Examples: `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options`.

- **Network tab** — The browser developer-tools panel where you can inspect all HTTP requests and responses, including the full headers on each. Your primary tool for this lesson.

- **Origin** — The triple of scheme, host, and port. Two URLs share an origin only if all three match exactly. `https://example.com:443` and `http://example.com:80` are different origins despite the same domain.

- **Status line** — The first line of an HTTP response, containing the HTTP version, a numeric status code, and a reason phrase. Example: `HTTP/2 200 OK`.

- **Body** — The content portion of an HTTP response, appearing after the blank line that terminates the headers block. For a document request, this is usually the HTML.

- **Contextual output encoding** — Escaping untrusted data for the exact output context (HTML, attribute, JavaScript, URL) so the browser cannot interpret it as code. The primary XSS defense; security headers back it up but do not replace it.

---

## Going Deeper

**Read:** The MDN article "HTTP headers" gives a structured overview of the full header namespace. Search for "MDN HTTP headers" and spend twenty minutes with the reference, noting which headers appear in the security section.

**Practice:** Run your header inventory exercise three times: once on your own app in development, once on a well-known site known for strong security practices, and once on an older site that probably has minimal headers. Compare the three inventories. The contrast is instructive.

**Practice:** Open your browser console on any page and run `fetch(location.href).then(r => r.headers.forEach((v, k) => console.log(k, v)))`. This uses the Fetch API to request the current page and log response headers. Note: not all response headers are exposed to JavaScript — the browser filters some for security reasons. Compare what you see here to what devtools showed you. Notice the difference.

**Bridge to Rung 2 — The Same-Origin Backdrop:** Every security header on the rest of this ladder is either tightening or deliberately relaxing one central concept: the same-origin policy. The same-origin policy is the browser's default security wall — the rule that script on one origin cannot freely read responses from another origin. Before you can understand why `Cross-Origin-Resource-Policy` or `Access-Control-Allow-Origin` or `Content-Security-Policy` work the way they do, you need to see that wall clearly: what it protects, where it sits, and what it deliberately does not protect. That is the whole job of Rung 2. The mental model you are building right now — server asks, browser enforces, non-browsers ignore — plugs directly into the same-origin policy model. The browser enforces the same-origin wall for the same reason it enforces security headers: to protect the user from attacks that exploit the browser's position as a trusted intermediary between the user and the web.
