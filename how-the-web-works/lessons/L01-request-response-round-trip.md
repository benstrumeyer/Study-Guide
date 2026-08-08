# Rung 1 — The Request/Response Round Trip

> **Every web interaction is a conversation**: a client asks a specific question, and a server sends back a specific answer — and one page load is dozens of those conversations happening in rapid sequence.

**Tier:** Beginner  ·  **Lesson handle:** A labeled URL breakdown plus a count of how many separate requests one real page load fired, taken from the browser network panel.

---

## Intuition

Picture yourself at a restaurant. You sit down, pick up the menu, and decide you want the pasta. You call the waiter over and say: "I'd like the linguine with clam sauce, please." The waiter walks to the kitchen, the kitchen prepares the dish, and a few minutes later the waiter returns carrying exactly that plate and sets it in front of you.

Notice what had to happen for that exchange to work:

1. **You initiated it.** The kitchen did not spontaneously decide to cook pasta and drop it on your table. Nothing moved until you asked.
2. **Your request was specific.** You did not say "bring me food." You named a dish. The address on the menu — "Table 4, Item 12" — told the waiter exactly where to go and what to retrieve.
3. **The kitchen sent back exactly what you ordered, plus a little slip** describing what's in the dish and whether it contains allergens. That slip is like the response headers — metadata about the content.
4. **One meal is many trips.** The waiter brings bread first, then the salad, then the main, then the check. Each trip is a separate round-trip from your table to the kitchen and back. You did not eat everything in one atomic moment.

The web works exactly this way. You are the **client**. The restaurant kitchen is the **server**. The menu address is the **URL**. Every resource — the page, its images, its stylesheets, its JavaScript files — is a separate dish. And nothing in that kitchen moves until a client asks for it.

This is the foundational loop of the entire web, and everything in this guide is built on top of it.

---

## What's actually happening

### The client/server relationship

A **client** is anything that initiates a request. In everyday web use, that is your browser — Chrome, Firefox, Safari, Edge. But clients can also be command-line tools like `curl`, mobile apps, IoT devices, or other servers calling your API. The defining characteristic of a client is that it speaks first.

A **server** is a program running on a machine somewhere that listens for incoming requests and sends back responses. The server is passive: it sits and waits. It does not push content to you unless you asked for it (or unless a special real-time mechanism like WebSockets or Server-Sent Events is in play, which is well beyond rung 1). The key mental model is: **the client holds all the initiative in the basic HTTP exchange**.

This seems obvious, but it has real implications. If a server goes offline between your requests, the browser does not know until it fires another request and gets no answer. The server is not narrating its own state to you continuously — it just answers calls.

The client and server can be on the same physical machine (common in local development), on machines in the same data center, or on opposite sides of the planet. The protocol does not care about physical distance; it only cares that a network path exists between them.

### Anatomy of a URL

A URL — Uniform Resource Locator — is the address your client uses to find and ask for a specific resource. It is not a single opaque string; it is several distinct parts glued together, each with a specific job. Misreading any one part leads to real confusion, so let's dissect one.

Take this URL:

```
https://www.example.com:443/articles/web-basics?page=2&sort=asc#introduction
```

Here are its parts:

**Scheme: `https`**

The scheme comes before the `://` and declares the protocol the client should use to make the connection. `http` means plain, unencrypted HTTP. `https` means HTTP layered over TLS — encrypted and authenticated. Other schemes exist (`ftp://`, `mailto:`, `file://`), but on the web you almost always see `http` or `https`. The scheme is not optional: it tells the browser what kind of conversation to open before it even looks at the rest of the URL.

**Host: `www.example.com`**

The host is the domain name (or sometimes a raw IP address) that identifies which server to talk to. The browser cannot connect to "www.example.com" directly — domain names are human-readable aliases. Behind the scenes, the browser has to translate this name into a numeric IP address before it can open a connection. That translation process is DNS, and it is the entire subject of rung 3. For now, just know that the host tells the browser *who* to call, even if it takes a step to look up their phone number first.

**Port: `443`**

After the host, an optional colon-and-number specifies the TCP port on the server to connect to. Ports are like apartment numbers in a building: the IP address gets you to the right building (server), and the port number gets you to the right door (the specific service running on that server). You rarely see the port in a browser URL because there are well-known defaults: port `80` for `http` and port `443` for `https`. When the port is absent from the URL, the browser fills in the default silently. If a development server runs on port `3000`, you do see it explicitly: `http://localhost:3000`.

**Path: `/articles/web-basics`**

The path is the specific resource you are asking for within that server. Think of the server as a filing cabinet and the path as the folder/file location inside it. The path always starts with a `/`. It may be a literal file on disk (rare today), or it may be a route pattern that the server's application code interprets to decide what to return. The server is completely free to map paths to whatever logic it wants — the path is just a string the client sends, and the server decides what it means.

**Query string: `?page=2&sort=asc`**

The query string begins with a `?` and carries key-value pairs separated by `&`. It is a way to pass parameters to the server as part of the URL. Common uses include pagination (`page=2`), filtering, search terms, and tracking parameters. The query string is part of the request — the server receives it and can use it to customize the response. One important point: **the query string is not hidden or private**. It appears in the browser address bar, in server access logs, in browser history, and in the `Referer` header that gets sent to third-party resources. Never put passwords, tokens, or sensitive data in a query string.

**Fragment: `#introduction`**

The fragment begins with `#` and is the odd one out in this list, because it **never leaves the browser**. When you type a URL with a fragment into the address bar and press Enter, the browser strips the fragment off before sending the request to the server. The server receives the path and query string, but it never sees `#introduction`. The fragment is a purely client-side instruction: once the browser has the page loaded, scroll to the element with `id="introduction"` or, in single-page applications, change the displayed view to the one named "introduction." Because the server never sees it, the fragment cannot be used for server-side routing or access control. Developers sometimes mistakenly assume a `#token` in a URL is secure because it is not in the server logs — but it is still visible in the browser address bar and can be extracted by JavaScript on the page.

The browser exposes this same breakdown programmatically. The `URL` object parses a string into exactly these parts:

```javascript
const url = new URL(
  "https://www.example.com:443/articles/web-basics?page=2&sort=asc#introduction"
);

url.protocol   // "https:"
url.hostname   // "www.example.com"
url.port       // "" (default 443, so it's omitted)
url.pathname   // "/articles/web-basics"
url.search     // "?page=2&sort=asc"
url.hash       // "#introduction"
```

### What the server actually receives

When you press Enter or click a link, the browser constructs an HTTP request. Strip away everything else and an HTTP/1.1 request is a text document with two parts: a **request line** and **headers** (and sometimes a **body** for POST/PUT requests, which we are not sending in a simple page load).

The request line looks like:

```
GET /articles/web-basics?page=2&sort=asc HTTP/1.1
```

Three things: the **method** (`GET` — I want to read this resource), the **path plus query string** (notice: no scheme, no host, no fragment), and the **HTTP version**.

Immediately after the request line come the headers, one per line, in `Name: Value` format. The single most important header for a basic request is:

```
Host: www.example.com
```

The `Host` header is how the server knows which site you are asking for when a single server IP address hosts many different domain names (called virtual hosting). Without `Host`, the server would not know whether you wanted `www.example.com` or `api.example.com` or `shop.example.com` — all of which might be running on the same machine behind the same IP. The browser always sends `Host` automatically.

Other headers the browser sends on a typical page request include things like `Accept` (what content types the browser can handle), `Accept-Encoding` (compressed transfer is fine), `User-Agent` (browser identity), and `Cookie` (any cookies previously set for this domain). None of these are things you need to memorize now; just recognize that an HTTP request is more than "fetch this URL" — it is a structured message with a lot of context attached.

### What comes back: the response

The server processes your request and sends back an HTTP response. Like the request, it has a structured format.

First comes the **status line**:

```
HTTP/1.1 200 OK
```

The status code is a three-digit number that tells the client at a glance whether the request succeeded and, if it did not, what category of problem occurred. `200 OK` means "here is what you asked for." `301 Moved Permanently` means "this resource has moved; use this new URL going forward." `404 Not Found` means "no resource exists at that path." `500 Internal Server Error` means "the server tried to handle your request and something went wrong on its end." You will learn the full taxonomy of status codes in rung 6 — for now, just know the first digit tells you the family: 2xx is success, 3xx is redirect, 4xx is client error, 5xx is server error.

After the status line come **response headers** — again, `Name: Value` pairs. These tell the client what kind of content is coming (`Content-Type: text/html`), how long it is (`Content-Length`), whether and how to cache it, what cookies to set, and much more.

After the headers comes a blank line, and then the **body** — the actual content. For an HTML page request, the body is the HTML markup. For an image request, the body is the image bytes. For a JSON API call, the body is a JSON string. The `Content-Type` header tells the browser how to interpret whatever bytes show up in the body.

### One page is many requests

Here is the insight that surprises almost everyone the first time they open the browser's network panel: loading one web page fires not one request, but dozens — sometimes hundreds.

Here is why. The server's response to your initial `GET /articles/web-basics` request is just an HTML document. That HTML document is a skeleton: it contains `<link rel="stylesheet" href="/styles/main.css">` and `<script src="/js/app.js">` and `<img src="/images/hero.jpg">` and references to several web fonts. The HTML itself does not contain those resources — it just references them by URL.

When the browser receives that HTML and starts parsing it, it discovers each of those references and fires a brand-new request for each one. CSS files, JavaScript files, images, fonts, icons, analytics beacons, third-party widgets — each one is a separate HTTP request/response cycle. The browser does not wait for each one to fully complete before starting the next; it fires many of them in parallel. But each one still requires its own round trip to a server.

The practical consequence is that "loading a page" is better thought of as orchestrating a small fleet of requests. The HTML document is the captain — it arrives first and tells the browser what else to go fetch. Sub-resources are the crew members that follow.

```mermaid
sequenceDiagram
    participant Browser
    participant Server as example.com
    Browser->>Server: GET /articles/web-basics
    Server-->>Browser: 200 OK, HTML body
    Note over Browser: Parses HTML, discovers references
    par Fetch stylesheet
        Browser->>Server: GET /styles/main.css
        Server-->>Browser: 200 OK, CSS body
    and Fetch script
        Browser->>Server: GET /js/app.js
        Server-->>Browser: 200 OK, JS body
    and Fetch image
        Browser->>Server: GET /images/hero.jpg
        Server-->>Browser: 200 OK, image bytes
    end
```
*The HTML document arrives first and tells the browser what else to fetch; sub-resource requests then fire in parallel.*

This is not a flaw. It is the design. By separating content into discrete resources, servers can cache each one independently, CDNs can serve images from edge nodes close to the user, and browsers can prioritize what to fetch first. But it also means the web's performance characteristics are deeply tied to how many requests a page requires, how large each one is, and in what order they must complete.

### Why request count and ordering matter for performance

Every request-response pair takes time. Even on a fast connection, there is an irreducible delay between the moment the browser sends a request and the moment the first byte of the response arrives. This delay is dominated by **round-trip time** — the time for a signal to travel from the client to the server and back, which is bounded by the speed of light and network routing.

If a page requires fifty requests that must happen one after another (a serial chain), and each round trip takes fifty milliseconds, the page cannot finish loading in under two and a half seconds from network latency alone — before a single byte of content is even transferred. If those fifty requests can happen in parallel, the picture improves dramatically.

Three levers control this:

- **Request count:** fewer requests means fewer round trips. Combining multiple CSS files into one, inlining small images as data URIs, or removing unused third-party scripts all reduce count.
- **Size:** smaller responses transfer faster. Compression, image optimization, and removing dead code all reduce size.
- **Ordering:** some resources are more critical than others. A CSS file that blocks the browser from rendering anything is more urgent than an analytics script. Getting the right resources in front of the browser first reduces the time until the user sees useful content.

You do not need to internalize all of this now — that work happens through rungs 7, 8, and 9. The point at rung 1 is simply to understand that "one page load" is a process, not an event, and the number and order of requests shapes how fast that process feels.

---

## The workflow (copy this)

This workflow walks you through producing the lesson artifact using nothing but your browser's built-in developer tools. It works in Chrome, Firefox, Edge, and Safari (with minor UI differences).

**Step 1: Open the network panel before you load anything.**

Open a new browser tab. Open developer tools (`F12` on Windows/Linux, `Cmd+Option+I` on macOS). Click the "Network" tab. Make sure recording is on — there is usually a red circle button that should be solid red (recording). Check the "Preserve log" checkbox if it exists; this prevents the panel from clearing when a redirect fires.

**Step 2: Navigate to a real page.**

Type a URL into the address bar and press Enter. Use a real, production website — not localhost and not a blank page. A news article or a product page on a retail site works well because they tend to have rich resource waterfalls.

**Step 3: Let the page finish loading.**

Wait until the browser's loading spinner stops and the network panel shows no more requests in flight. The status bar at the bottom of the network panel will show something like "47 requests | 2.3 MB transferred | Finish: 4.1 s."

**Step 4: Identify the document request.**

At the top of the request list is the very first request — the one for the HTML document itself. Its type column usually says "document." Click on it. In the panel that opens on the right, look at the "Headers" sub-tab. You will see:
- The request URL (the full URL you typed)
- The request method (probably `GET`)
- The status code (hopefully `200`)
- Under "Request Headers," the `Host` header and others the browser sent
- Under "Response Headers," `Content-Type: text/html` and other server metadata

**Step 5: Dissect the URL.**

Take the URL from the address bar (or from the request headers panel) and break it into parts. Write them out:

```
scheme:    https
host:      www.example.com
port:      (not shown — browser used default 443 for https)
path:      /articles/web-basics
query:     page=2&sort=asc
fragment:  introduction  (note: this was NOT sent to the server)
```

If the URL you chose does not have all parts, try adding a `?q=test` query string manually or find a URL that has a `#` anchor.

**Step 6: Count the sub-resources.**

Look at the full request list in the network panel. Use the type filter buttons (usually "All", "Fetch/XHR", "JS", "CSS", "Img", "Media", "Font", "Doc") to explore the categories. Note:
- How many total requests fired?
- How many were CSS files?
- How many were JavaScript files?
- How many were images?
- Were there any requests to third-party domains (domains different from the one you visited)?

**Step 7: Find a sub-resource request and read its headers.**

Click on a CSS or image request. Look at its headers. Notice that the request path is just the path portion — no scheme, no host (because `Host` is a separate header), no fragment. Notice the `Content-Type` in the response headers tells the browser what kind of thing it received.

**Step 8: Record your findings.**

Write down your URL breakdown table and your request count. That is your artifact.

---

## Produce the artifact

Copy this template and fill it in with the URL and request count from your network panel session:

```
URL BREAKDOWN
=============
Full URL:    <paste the full URL here>

Scheme:      <http or https>
Host:        <the domain name>
Port:        <explicit port number, or "(default: 80)" / "(default: 443)">
Path:        <the path portion, starting with />
Query:       <key=value pairs, or "(none)">
Fragment:    <anchor, or "(none)"> — NOTE: never sent to server

Sent to server:   scheme + host + port + path + query
Kept in browser:  fragment only


REQUEST COUNT
=============
Page loaded:       <URL or site name>
Total requests:    <number>
  Document:        1
  CSS:             <number>
  JavaScript:      <number>
  Images:          <number>
  Fonts:           <number>
  XHR/Fetch:       <number>
  Other:           <number>
First-party reqs:  <requests to the same domain you visited>
Third-party reqs:  <requests to different domains>

One sentence on what surprised you about the request count:
<your observation>
```

A well-completed artifact for a typical news article might show 80–150 total requests, with a significant fraction going to third-party ad networks and analytics domains. A minimal developer blog might show under 10. Neither is inherently right or wrong — the number reflects the complexity of what the page is doing. The point is to see it clearly.

---

## Pitfalls

**Pitfall 1: Thinking the fragment is visible to the server**

The tell: you hear someone say "I can check the hash in my server logs to see where users are scrolling" or "the `#token` in the URL is safe because the server won't log it."

Fix: The fragment is stripped by the browser before the request goes out. The server receives nothing after the `#`. JavaScript running in the browser *can* read `window.location.hash`, but the server cannot — not through HTTP. For OAuth implicit flows, a token placed in the fragment is intentionally designed to stay client-side for this reason. For a would-be secret, it is not protection: it is visible in the address bar and in browser history on the device.

**Pitfall 2: Assuming one URL equals one request**

The tell: someone opens the network panel for the first time and is genuinely shocked that loading "one page" triggered 80 requests.

Fix: The initial HTML document is a manifest of references. Every `<link>`, `<script>`, `<img>`, `<video>`, `@font-face`, and background-image CSS rule triggers a separate request. A single page load is always a cascade, not a single transaction. When you are debugging a slow page, the total request count is one of the first numbers you look at.

**Pitfall 3: Conflating the address bar URL with what was actually requested**

The tell: you type `http://example.com` into the address bar and assume the browser sent a request for `http://example.com`. But the browser may have been redirected — the server responded with `301 Moved Permanently` pointing to `https://example.com/`, and then the browser sent a second request. The URL in the address bar at the end reflects the final destination, not what was originally sent.

Fix: Look at the network panel, not the address bar, to see the actual chain of requests. A redirect chain can add one or more round trips to a page load — a meaningful performance cost. The network panel shows every request in sequence, including redirects.

**Pitfall 4: Treating query strings as hidden or secure**

The tell: a developer passes a user's email or a password reset token in a query string because "it's just a URL parameter."

Fix: Query strings are not hidden. They appear in the browser address bar, in bookmarks, in browser history, in server access logs, in the `Referer` header of any subsequent request to a third party, and in analytics tools. Sensitive data in a query string is effectively broadcast to anyone who can see the device screen, the network logs, or the server logs. Sensitive values belong in the request body (for POST requests) or in headers, not in URLs.

**Pitfall 5: Assuming the browser fetches sub-resources in strict document order**

The tell: someone optimizes the order of `<script>` tags in the HTML, expecting scripts at the bottom to always load after scripts at the top, as if the browser reads the HTML sequentially and waits.

Fix: Modern browsers have a **preload scanner** — a secondary parser that skans ahead in the HTML while the main parser is blocked, discovers resource URLs, and dispatches requests early. The browser also fetches multiple resources in parallel. The actual fetch order is influenced by resource type, explicit priority hints, whether a script is `async` or `defer`, and network conditions. Document order is a starting point for reasoning, but the real picture is more complex and is covered in rungs 8 and 9.

**Pitfall 6: Confusing the port in the URL with a firewall or security concept**

The tell: someone omits the port in a URL and is confused about why their connection is refused when the server is running on port `8080` in development.

Fix: The port in the URL is simply the TCP port number the client should connect to on that server. It has nothing to do with security by itself — running a server on a non-standard port does not hide it or protect it. The browser fills in port `80` for `http://` and `443` for `https://` when no port is given. If your server is on a different port, you must state it explicitly. In production, a reverse proxy (like nginx or a load balancer) typically handles the public ports `80` and `443` and forwards traffic to your app on whatever internal port it actually runs on.

---

## Terms used

- **Client** — Any program that initiates an HTTP request. In everyday web use, this is the browser; it can also be a command-line tool, a mobile app, or another server.

- **Server** — A program that listens for incoming requests and sends responses. It is passive: it waits and answers; it does not push content unless asked.

- **Request** — A message from a client to a server asking for a specific resource or action. In HTTP, it consists of a request line (method, path, version), headers, and optionally a body.

- **Response** — A message from a server back to a client. It consists of a status line (version, status code, reason phrase), headers, and a body containing the requested content.

- **URL** — Uniform Resource Locator. A structured string that identifies a resource on the web. Composed of scheme, host, optional port, path, optional query string, and optional fragment.

- **Scheme** — The first part of a URL (before `://`), declaring which protocol to use. On the web, `http` or `https`.

- **Host** — The domain name or IP address in a URL that identifies which server to contact.

- **Port** — A number (0–65535) identifying a specific service running on a server. HTTP defaults to port 80; HTTPS defaults to port 443. Must be explicitly stated in the URL when non-default.

- **Path** — The portion of a URL after the host (and port), starting with `/`, that identifies a specific resource within that server.

- **Query string** — The portion of a URL after `?`, containing key-value pairs separated by `&`. Passed to the server as parameters; not hidden or secure.

- **Fragment** — The portion of a URL after `#`. It is a client-side-only instruction (scroll to an element, or change a single-page app view) and is never sent to the server.

- **Resource** — Any file or piece of content that can be fetched over HTTP: an HTML document, a CSS file, a JavaScript file, an image, a font, a JSON response, etc.

- **Sub-resource** — A resource referenced by another resource. When a browser loads an HTML document and that document references a CSS file and three images, those CSS and image files are sub-resources of the HTML document.

---

## Going deeper

You now have the foundational loop: client asks, server answers, one page load is many requests. The natural next question is: how does a request actually get from your browser to the server? The address bar shows `www.example.com`, but that name is not something a network cable understands. There is no envelope you can address to "www.example.com" and drop in a postal bin.

Between pressing Enter and the server receiving your request, that request descends through a layered pipeline — each layer adding its own envelope, its own addressing, its own guarantees. Rung 2 names and orders those five stages (DNS, TCP, TLS, HTTP exchange, render) and explains why engineers reason about them as distinct layers rather than one monolithic system.

**Read:** Open your browser's network panel on a page you use every day and stay in the "Timing" tab for one request. You will see labels like "DNS Lookup," "Initial connection," "SSL," "Waiting (TTFB)," and "Content Download." Those labels are direct evidence of the pipeline rung 2 describes.

**Practice:** Use `curl -v https://example.com` in a terminal. The `-v` flag prints the full request and response conversation — including the headers — to your console. Match what you see against the request anatomy described in this lesson: the request line, the `Host` header, the status line, and the response headers.

**Bridge to rung 2:** When you understand that a request first needs a DNS lookup (translating the domain name to an IP address), then a TCP connection (establishing a reliable channel), then a TLS handshake (negotiating encryption), and only then the actual HTTP exchange — you will understand why that "Waiting (TTFB)" number in the timing panel can be so large even before a single byte of the response has arrived.
