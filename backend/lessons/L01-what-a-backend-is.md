# L01: What a Backend Is — The Request/Response Lifecycle

This is the ground floor of the whole ladder. You won't touch a framework, a database, or routing code in this lesson — that starts at L02, when we open the black box of "the server." The job here is narrower and more important: get the single loop everything else is a variation of so deeply into your bones that you can narrate it without hesitation, byte-region by byte-region, for any request against any API. Every later level — designing a contract in L03, choosing a store in L4/L5, deciding who's allowed through in L6, moving work off the request path in L7, drawing architecture in L8, chasing tail latency in L9, deriving a whole system in L10 — is an elaboration on this one exchange: something asks, your code answers. If this level is shaky, everything on top of it has a hairline crack that eventually shows.

## The client/server split, and why it exists

A **client** is whatever initiates the conversation: a browser tab, a mobile app, a curl command, another server calling a third-party API. A **server** is whatever's on the other end, and here is the entire secret of what a server is — a program sitting there, listening on a numbered port, waiting for someone to connect and say something. That's it. If you wrote a ten-line script that opened a socket, accepted a connection, read some bytes, and wrote some bytes back, you'd have built a server. Production backends are elaborate machinery wrapped around that ten-line idea, but the idea never gets more complicated than "listen, read, respond."

The split exists because of an asymmetry: the client is transient, personal, and untrusted; the server is durable, shared, and (ideally) trusted. Your phone sleeps, loses signal, changes IP address every network switch. It can't be the thing that remembers your bank balance or holds the definitive shopping cart, because it isn't reliably *there*. The server is always there, running on infrastructure someone pays to keep up, holding the one copy of the truth that many clients can all ask about and agree on. A "backend" is not just "the code that isn't the frontend" — it's specifically the durable, shared, authoritative side of the conversation.

> **Common misconception:** the client "connects to a website." It connects to a *program*. The URL resolves (via DNS) to an IP address, and at that address, on a specific port, a running process — someone's Node.js app, Python service, or Go binary — sits in a loop waiting for connections. Once "backend" means "a program someone is running, listening on a port," you start asking the right questions when something breaks: is the program running? Is it listening on the port I think? Is the network between us open?

**The pitfall:** conflating "the server" with "the database" or "the cloud" as some vague self-sustaining entity. A server is a specific running process, at a specific address, on a specific port, right now. If that process crashes, there is no server until something restarts it. Staff engineers keep this concrete because it's what lets you reason about failure: a 502 Bad Gateway usually means the proxy in front couldn't find a live process to hand the request to — a sentence that's meaningless until "server" means "a specific running program."

## Localhost and ports

Every networked program that wants to receive connections must **bind to a port** — a number from 0 to 65535 the operating system uses to route incoming traffic to the right process. A machine has one IP address (more nuanced in reality, but treat it as one for now) and runs many programs, each listening on its own port — one street address, many numbered mailboxes. Port 80 is the default for plain HTTP, 443 for HTTPS; omit the port in a URL and the browser assumes one of those based on the scheme. Ports below 1024 are "well-known" ports for standard services and typically require elevated privileges to bind on Unix; anything above (3000, 4000, 5000, 8000, 8080 constantly in local dev) is fair game.

**localhost** (which resolves to the loopback address `127.0.0.1`) always means "this machine, talking to itself." When you visit `http://localhost:3000` during development, no network card, router, or ISP is involved — the OS routes the traffic internally between two processes on the same machine. This is why local development feels instantaneous and production doesn't: locally you've skipped every physical hop in the round trip below.

**The pitfall beginners hit constantly:** two things trying to bind the same port. The OS refuses the second with "address already in use," because a port can only be owned by one listening process at a time on a given address. When your dev server won't start and the error says `EADDRINUSE`, some earlier process (often a zombie from a crashed run) is still squatting on the port.

## HTTP: a text protocol, on purpose

**HTTP** (HyperText Transfer Protocol) is the language clients and servers speak. The single most underrated fact about it — the one that demystifies everything else — is that it is *plain text*. Not a binary blob you need special tooling to read: human-readable text with a specific structure, which you could type by hand into a raw TCP connection and get a real response from. That's deliberate — HTTP was designed to be debuggable by eyeball, and the choice has paid off for three decades. When you use curl, Postman, or your browser's network tab, you're looking at real text, not a translation of something else.

Here is a complete, real HTTP request, annotated:

```
GET /users/42?include=posts HTTP/1.1
Host: api.example.com
Accept: application/json
Authorization: Bearer eyJhbGciOi...
User-Agent: curl/8.4.0

```

- `GET` — the **method** (or verb). It states the *intent* of the request (covered properly below).
- `/users/42?include=posts` — the **path**, split into the **route path** (`/users/42`) and the **query string** (`?include=posts`). The path identifies *what resource*; the query string carries optional modifiers — filters, includes, pagination cursors — that aren't part of the resource's identity.
- `HTTP/1.1` — the protocol version.
- Everything from the second line to the blank line is **headers**: colon-separated key-value metadata. `Host` says which domain you meant (critical when one server answers for many domains). `Accept` says what response format you'll take. `Authorization` carries credentials. `User-Agent` identifies the client software. There's no fixed list you must send — HTTP defines standard headers with agreed meanings, and applications add custom ones (often `X-`-prefixed by convention, though that convention has faded).
- The **blank line** is not decorative. It's the load-bearing separator between "metadata about the request" and "the payload." Every HTTP message — request or response — has exactly this shape: start line, headers, blank line, optional body.
- There's no body here: a `GET` conventionally carries none — the query string is how a GET passes parameters.

Now a request with a body, the shape you'd send to create something:

```
POST /users HTTP/1.1
Host: api.example.com
Content-Type: application/json
Content-Length: 46

{"name": "Ada Lovelace", "email": "ada@x.com"}
```

`Content-Type` tells the server how to *parse* the body (JSON here; it could be `application/x-www-form-urlencoded`, `multipart/form-data` for file uploads, plain text, etc.). `Content-Length` says exactly how many bytes of body to read — the server needs to know where the body ends, especially on a connection kept open for more than one request.

And the response that comes back:

```
HTTP/1.1 201 Created
Content-Type: application/json
Content-Length: 56
Location: /users/43

{"id": 43, "name": "Ada Lovelace", "email": "ada@x.com"}
```

Same shape, mirrored: a start line (protocol version, **status code**, then a human-readable reason phrase — `Created` — which exists for humans reading logs and isn't meant to be parsed programmatically), headers, blank line, body. `Location` is the convention for a `201`: it tells the client where to find the thing it just made.

**The pitfall:** treating "the request" and "the response" as opaque objects your framework hands you (`req`/`res` in Express, `request`/`response` in Flask) and never connecting them to this literal text. When you're debugging something subtle — a body that never arrives, a header silently stripped by a proxy, a charset mismatch — the framework's abstraction is exactly what's hiding the problem, and the fastest diagnostic move a senior engineer makes is dropping to raw text: `curl -v`, a packet capture, the actual bytes. Fluency at this level is a debugging superpower you'll use your entire career.

## The anatomy of a request, one more pass

Pulling the pieces apart explicitly, since the rubric for this level demands you can label every part cold:

- **Method** — the verb, declaring intent (see below).
- **Path** — identifies the resource, e.g. `/users/42`. Segments are often hierarchical (`/users/42/posts/7`) and sometimes contain **route parameters** — the `42` and `7` substituted into a pattern like `/users/:id/posts/:postId` — but binding segments to variables is a routing concern for L2. Here, the path is text identifying "what."
- **Query string** — key-value pairs after a `?`, joined by `&` (`?include=posts&sort=name`), for optional modifiers that aren't part of the resource's identity — filters, sort orders, pagination.
- **Headers** — metadata, one per line, `Key: Value`. Case-insensitive by spec (`Content-Type` and `content-type` are the same header), though most tools normalize casing.
- **Body** — the payload, present on requests carrying data to write or process (typically `POST`, `PUT`, `PATCH`; rare and discouraged on `GET`/`DELETE`), absent otherwise.

## The anatomy of a response, one more pass

- **Status code** — the three-digit number, the single most important thing a response says (its own section below).
- **Headers** — same shape as request headers, but describing the response: `Content-Type` for parsing the body, `Content-Length` or `Transfer-Encoding` for framing, `Set-Cookie` for state the client should remember, caching headers, and so on.
- **Body** — the payload the client asked for, or an error description. Not every response has one — `204 No Content`, by definition, has no body.

## HTTP methods and what they actually promise

The **method** is a promise about the *kind* of operation, not just a label:

- **GET** — retrieve a representation of a resource. It must be **safe**: no side effects the client is responsible for (a server logging the access doesn't count — the point is a GET should never create an order or charge a card). Safe implies **idempotent** (defined below), and because it's both, browsers and proxies freely cache, prefetch, and retry GETs without asking.
- **POST** — create something, or perform an action that doesn't map to a specific resource ("process this payment," "send this email"). Neither safe nor idempotent by default: doing it twice can create two things or charge twice. This is why "did my form double-fire?" is a POST problem you'll never have with GET.
- **PUT** — replace a resource entirely at a known URL. `PUT /users/42` with a full user body means "this is now the complete state of user 42." Idempotent: once or five times with the same body leaves the same final state, because you're saying "set it to exactly this," not "add one more."
- **PATCH** — partially update ("just change the email field"). *Not* guaranteed idempotent in general (a patch meaning "increment the counter" explicitly isn't), though many real implementations are idempotent in practice because they describe a target state rather than a delta. Know the distinction; don't retry PATCH blindly the way you can PUT.
- **DELETE** — remove a resource. Idempotent: deleting something already gone still ends at "the resource does not exist." (Whether the *response* is identical the second time — some APIs return `404` on re-delete instead of `204` — is an API-design nuance; the resource *state* converges regardless.)

**Idempotency**, precisely, since it follows you through this entire ladder: an operation is idempotent if performing it multiple times has the same effect as performing it once. It matters because networks are unreliable — a client sends a request, the server processes it, but the response is lost in transit. The client sees a timeout and must decide: retry? If the operation was idempotent, retrying is always safe. If not, retrying might duplicate the effect (charge twice, create two accounts). You'll meet this again in L3 as the reason idempotency keys exist for unsafe operations, and in L7/L9 as the reason "just retry on failure" is only safe when the receiving end tolerates it.

**The pitfall:** using GET for something with side effects (the old, bad pattern `GET /users/42/delete`) because it's convenient to trigger from a plain link. This breaks the safety contract browsers, crawlers, and caching proxies rely on — web crawlers prefetching links have accidentally deleted data in real systems, historically. The method is a contract with every piece of infrastructure between you and the client, not decoration.

## Status codes: who broke it

The **status code** is the most information-dense part of a response: in three digits it answers the question that matters most when something goes wrong — *whose fault is it, and what should I do next?* The families, by first digit:

- **1xx (Informational)** — rare in day-to-day API work; signals like `100 Continue` used mid-transfer.
- **2xx (Success)** — received, understood, accepted. Nobody did anything wrong.
  - `200 OK` — generic success, the workhorse. Successful GETs, and often PUT/PATCH/POST when there's a body to return.
  - `201 Created` — a POST (sometimes PUT) succeeded and a new resource exists. Convention pairs it with a `Location` header pointing at the new resource.
  - `204 No Content` — succeeded, deliberately no body (common for DELETE, or updates where the client doesn't need the resource echoed back).
- **3xx (Redirection)** — the resource moved, or the client must take another step (like following a different URL). `301 Moved Permanently` tells clients and search engines to update their links; `302 Found` is temporary. Neither is an error — the server is routing the client elsewhere on purpose.
- **4xx (Client Error)** — *the caller* did something the server won't honor. The crucial dividing line: 4xx means "you, the client, must change something before trying again."
  - `400 Bad Request` — malformed or failed validation (missing required field, wrong type, invalid JSON).
  - `401 Unauthorized` — you didn't prove who you are (missing or invalid credentials). Confusingly named — it's about *authentication*.
  - `403 Forbidden` — the server knows exactly who you are, and you're not allowed. The *authorization* failure. (Deep authn/authz coverage is L6, but the codes already encode it: 401 means "I don't know you," 403 means "I know you, and no.")
  - `404 Not Found` — nothing at this path. Sometimes deliberately returned instead of 403 when a server doesn't want to confirm a resource *exists* to someone unauthorized to see it — a tradeoff you'll weigh consciously later.
- **5xx (Server Error)** — *the server* broke handling an otherwise-legitimate request. The other side of the line: "not your fault as the caller."
  - `500 Internal Server Error` — the catch-all for an unhandled exception in the server's code.
  - Others you'll meet later (`502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout`) describe failures in the infrastructure in front of your application rather than your application code — L2 territory.

```mermaid
flowchart TD
    A[Response status code] --> B{First digit?}
    B -->|2xx| C[Success - proceed]
    B -->|3xx| D[Follow the redirect - not an error]
    B -->|4xx| E[Caller's fault - fix the request;<br/>retrying unchanged will fail forever]
    B -->|5xx| F[Server's fault - request was fine;<br/>retry may succeed, alert the owners]
```

**The status code's first digit assigns blame and dictates the retry decision — 4xx means fix the request, 5xx means the server owes you.**

> **Common misconception:** that returning `200` with `{"error": "..."}` in the body, or `500` for a validation failure, is a harmless style choice. The 4xx/5xx line is the mechanism by which a response assigns blame in a way *machines* act on automatically: a client library can safely retry a `503` (transient server trouble) but must not blindly retry a `400` (broken request, will fail identically forever); monitoring pages engineers on a 5xx spike but treats a 4xx spike as a client bug or an attack. Blur the line and every one of those automated decisions goes wrong. This is why the Handle for this level makes you deliberately trigger a 404 and a validation 4xx and explain, out loud, who caused each one.

## Statelessness, and why databases exist

HTTP is **stateless**: the server, by design, retains no memory of a client between one request and the next. Each request must carry everything the server needs to act on it. This is a deliberate design principle, and it's what makes HTTP scale: any server instance can handle any request from any client, because no session is pinned to server-side memory that has to be found first (more on horizontal scaling in L9). But it has a consequence every backend hits on day one: if the server forgets you the instant it answers, how does an application "remember" you're logged in, that you added an item to your cart, that a user named Ada exists at all?

Anything that must persist across requests has to be **deliberately stored somewhere** — and that "somewhere" is, in essence, the entire reason databases exist. A database remembers between requests what the stateless loop cannot. Your handler reads from the store to reconstruct context ("who is this user, what's in their cart") and writes to it to record whatever must survive past this one exchange. This is why almost every real backend has the same skeleton: a stateless layer of request-handling code in front of a stateful store holding the durable truth. Levels 4 and 5 teach that store in depth — schemas, transactions, caching, consistency — but the reason it exists is here in L1: HTTP forgets, so something else has to remember.

> **Common misconception:** "stateless protocol" means "stateless application." HTTP carries no memory, but plenty of real systems bolt statefulness on anyway — e.g., a server keeping a logged-in user's session in its own process memory. That works on one server and breaks the moment you run two behind a load balancer, because the second server has never heard of that session. This failure mode — and the fix, externalizing session state — is a thread you'll pick back up in L6 (sessions vs. tokens) and L9 (why statelessness makes horizontal scaling easy). For now, hold the principle: HTTP forgets you by design, and every "stay logged in" or "remember my cart" mechanism is something a developer built on top of that fact.

## The full round trip

Put it together and trace what happens between a user clicking a button and seeing a result:

1. **Client action.** The browser (or app) decides to talk to a server — a clicked link, JavaScript firing an API call. It has a URL: scheme (`https://`), hostname (`api.example.com`), maybe a port, a path, maybe a query string.
2. **DNS resolution.** The hostname isn't routable — it's a human-friendly name. The client asks a DNS resolver "what IP is `api.example.com`?" and gets back something like `93.184.216.34`. This lookup is heavily cached (OS, browser, intermediate resolvers), so it doesn't happen fresh on every request.
3. **Network transit — the request leg.** The client opens a TCP connection to that IP on the target port (443 for HTTPS), performs a TLS handshake if HTTPS (encrypting everything from here on), and sends the HTTP request as text. The trip physically crosses your home router, your ISP, and a chain of backbone routers before reaching the data center hosting the server. Every hop adds latency — why "close to the user" (CDNs, regional deployments) matters for performance, a thread for L9.
4. **Server receives and processes.** The bytes arrive at a socket bound to that port (the idea this lesson opened with). A web server or the language runtime reads the raw bytes and parses them into a structured request, then runs the application code responsible for answering it. That code might read or write a database (not every request touches storage, but any request that must remember or recall something does), call another internal service, or just compute in memory.
5. **Server responds.** The application code produces a status code, headers, and a body; the web server writes them back onto the same TCP connection as an HTTP response — the same start-line/headers/blank-line/body shape, with a status line instead of a request line.
6. **Network transit — the response leg.** The response retraces the network path to the client's end of the same connection.
7. **Client handles the response.** The browser or app parses the status code and body and acts — renders, updates the UI, shows an error, retries.

```mermaid
sequenceDiagram
    participant C as Client (browser/app)
    participant D as DNS resolver
    participant S as Server process (port 443)
    participant DB as Database (maybe)
    C->>D: What IP is api.example.com?
    D-->>C: 93.184.216.34 (often cached)
    C->>S: TCP connect + TLS handshake
    C->>S: HTTP request (method, path, headers, body?)
    S->>S: Parse bytes, run handler code
    S->>DB: Read/write durable state (if needed)
    DB-->>S: Rows / ack
    S-->>C: HTTP response (status, headers, body)
    C->>C: Parse status + body, render or retry
```

**Every request walks this same path — and each arrow is a distinct place the exchange can fail, which is what the status code exists to disambiguate.**

The whole loop, door to door, might take tens of milliseconds against a well-run service, or seconds against a slow one — and every step is a place something can go wrong, which is exactly why the status code exists: one clear three-digit signal about what happened and whose problem it is.

**How a staff engineer holds this model:** when a user reports "the app is slow" or "I got an error," the first move is not opening application code — it's mentally walking this seven-step loop and asking which step is implicated. Is DNS resolving? Can you even open a TCP connection? Is the server process alive and listening? Did the code throw, or succeed slowly? Did the client mishandle a response it actually got correctly? This loop is your default diagnostic checklist for the rest of your career — which is why L1, despite touching no framework and no database, is not a "beginner" lesson to rush past.

## What a backend "is," restated plainly

By now the definition should feel almost anticlimactic, which is the point: **a backend is a program that listens on a port, receives HTTP requests, and returns HTTP responses — usually consulting or updating some durable store along the way, because the protocol itself remembers nothing.** Everything else — framework, language, cloud provider, server count, architecture diagram — is implementation detail layered on that one sentence. When you open an unfamiliar codebase, orienting with this sentence first ("where does it listen, what requests does it accept, what does it touch when it answers") gets you further, faster, than reading top to bottom.

## Prove it

**The Handle for this level:** using curl (or any HTTP client) against a public API, capture one full request and one full response and annotate them byte-region by byte-region — label the method, the path, every header and what it's for, the body if there is one, and the status code. Then deliberately trigger a 404 (request a resource that doesn't exist) and a 4xx validation error (send a malformed or incomplete body to an endpoint that validates input), and for each, write out in your own words who caused the failure and how the status code communicates that to a client program without it reading a word of the body.

Completing this demonstrates the one thing this level exists to build: you can read a raw HTTP exchange the way a staff engineer does — not as an opaque call your framework made for you, but as literal text whose every part you can name, explain, and reason about the failure modes of. That fluency is what lets L2 open the black box of "the server" without you flinching, because you already know exactly what's arriving on the wire before anything routes it.

## Check yourself

1. In one sentence, what is a server — concretely, not metaphorically — and what three questions does that definition tell you to ask first when a service is unreachable?
2. Write out, from memory, the four structural parts of every HTTP message, in order, and name the separator between metadata and payload.
3. Which methods are idempotent, which are not, and why does idempotency decide whether a client may safely retry after a timeout?
4. A response comes back `403`. Who is at fault, what does the server know about the caller, and how does that differ from `401`?
5. HTTP is stateless. Walk the chain from that fact to "this is why databases exist," and name the failure mode of keeping session state in one server's process memory.

<details><summary>Answers</summary>

1. A server is a specific running program listening on a specific port at a specific address. So ask: is the program running? Is it listening on the port I think? Is the network between me and it open?
2. Start line (request line or status line), headers, a blank line, then an optional body. The blank line is the separator.
3. GET, PUT, and DELETE are idempotent (GET is also safe); POST is not; PATCH is not guaranteed to be. After a timeout the client can't know if the server processed the request — retrying an idempotent operation is always safe; retrying a non-idempotent one may duplicate the effect (double charge, duplicate account).
4. The caller is at fault (4xx). The server knows exactly who the caller is — authentication succeeded — but authorization was denied. `401` is the opposite: the server does *not* know who you are (missing/invalid credentials).
5. The server forgets each client between requests by design, so anything that must persist — logins, carts, users — must be deliberately written to a durable store; the database is the thing that remembers what the protocol cannot. Keeping session state in one process's memory breaks behind a load balancer: the second server has never heard of the session.

</details>

## TL;DR

- A backend is a program listening on a port that receives HTTP requests and returns HTTP responses, usually consulting a durable store because HTTP itself remembers nothing.
- Client = transient, personal, untrusted. Server = durable, shared, authoritative. That asymmetry is why the split exists.
- Ports 0-65535 route traffic to processes; one listening process per port ( `EADDRINUSE` otherwise). 80 = HTTP, 443 = HTTPS, `localhost` = `127.0.0.1` = this machine, no network involved.
- HTTP is plain text on purpose: start line, headers, blank line, optional body — every message, both directions. Drop to `curl -v` when frameworks hide the problem.
- Methods are contracts: GET safe + idempotent; PUT and DELETE idempotent; POST neither; PATCH not guaranteed. Idempotent = safe to retry after a timeout.
- Status codes assign blame: 2xx success, 3xx go elsewhere, 4xx the caller must fix the request, 5xx the server broke. Never return 200-with-error-body or 500 for validation.
- 401 = "I don't know you" (authentication); 403 = "I know you, and no" (authorization).
- HTTP is stateless by design; databases exist because something has to remember between requests. Session state in process memory breaks behind a load balancer.
- The seven-step round trip (client action → DNS → transit → server parses + runs handler → response → transit → client handles) is your lifelong diagnostic checklist.
