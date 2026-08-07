# Lesson 1 — The Box-and-Arrow Mental Model

> **Every system you will ever design is just boxes connected by arrows**: learn to draw those boxes honestly, name what each one owns, and trace a single request across every hop without hand-waving.

**Tier:** Beginner  ·  **Lesson handle:** A box-and-arrow diagram of a single-server URL shortener plus a numbered, hop-by-hop walkthrough of both the "shorten" and "follow" operations, naming the work done inside each box and the data carried on each arrow.

---

## Intuition

Imagine a restaurant on a Saturday night.

A customer walks in and stands at the host stand. The host checks the reservation book, finds an open table, and seats the customer. The customer orders; the waiter carries the ticket to the kitchen; the line cook pulls ingredients from the pantry and assembles the dish. The finished plate travels back the same path in reverse. The customer eats, pays, and leaves.

You just watched a distributed system process a request.

The customer is the **client** — the party with a desire and no idea how the kitchen works. The front door and host stand act like a **load balancer** — a gatekeeper that receives every arrival and decides where to direct them. The kitchen is the **application server** — where actual work happens: logic, decisions, transformations. The pantry is the **database** — long-term storage the kitchen consults and updates but that never talks to the customer directly. The path between every station is the **network** — and just like carrying a plate to table 14 takes measurable time, every arrow on your diagram carries measurable latency.

Notice what the analogy already gives you:

- The kitchen does not store food permanently. The pantry holds the authoritative record.
- The host stand does not cook. It routes. Mixing those jobs creates chaos.
- If the pantry burns down, the restaurant cannot serve anything, even if the kitchen and host stand are fine. That pantry is a **single point of failure**.
- Adding a second kitchen does not require rebuilding the front door or the pantry — you can scale one piece without touching the others.

Every insight in the rest of this guide traces back to those four facts. Systems design is the discipline of taking the restaurant's common-sense separations and applying them to software at scale.

---

## What's Actually Happening

### The four boxes and what each one owns

**The Client**

The client is whatever initiates a request — usually a browser or mobile app on a user's device. It does not hold your business logic or own your data. Its job is to express intent — "shorten this URL," "follow this short code" — and render the response.

Clients live outside your control. A user can run many of them at once, close them mid-request, and send you anything, including malformed or malicious input. Every design decision must account for an adversarial, unreliable, multi-instance client population. The client is not your friend; it is your customer.

**The Application Server**

The application server is the box where your code runs. It receives an HTTP request from the client (or the load balancer in front of it), executes logic — validates input, computes an answer, reads or writes data — and returns an HTTP response.

The application server owns your business logic, but deliberately owns nothing else. It should not store files permanently or hold the authoritative copy of data. The moment application servers accumulate state, you lose the ability to run multiple interchangeable copies, and horizontal scaling becomes impossible.

Think of it as a skilled worker who brings their brain to work but leaves all the materials in the warehouse — replaceable by another worker with the same skills without losing anything.

**The Database**

The database is where data lives persistently. When the application server exits, crashes, or is replaced, the database still holds the record of everything that happened. It answers the question "what is the current state of the world?"

Databases are complex systems in their own right — concurrent reads and writes, crash durability, indices for fast lookup. For now, treat the database as a reliable, long-lived store that the application server queries and mutates, but that never directly serves the client.

The physical separation matters: the application server talks to the database over the network. That wire is not free. Every query has latency — typically single-digit milliseconds within a well-tuned data center — but never zero. When a single request triggers twenty database queries, you feel it.

**The Load Balancer**

The load balancer sits in front of your application servers. It receives incoming requests and distributes them across however many app server instances you run. It knows which servers are healthy and routes traffic away from ones that have crashed.

Early in a system's life — including our running example — there is one application server and the load balancer does essentially nothing except forward traffic. That is not wasteful: it is the component that lets you add a second and third app server later without changing a single client. Clients talk to one stable address; the load balancer abstracts the fleet behind it. It also commonly terminates TLS, handles basic rate limiting, and records access logs.

> **Common misconception:** "A load balancer is pointless until you have multiple servers." Wrong — it is the stable public address that makes adding servers later invisible to clients, and it carries TLS termination and health-checking from day one.

### The arrows are the network — requests and responses, latency lives here

Every line on your diagram represents data crossing a wire. Wires introduce three things you cannot escape:

**Latency** is the time for data to travel from one end to the other. A round trip from a browser in New York to a server in Virginia costs several milliseconds at minimum, even if the server does no work — it is a function of distance and the speed of light, and it does not improve with more bandwidth. Ten sequential database queries at two milliseconds each add twenty milliseconds to your response time before any compute happens.

> **Common misconception:** "A faster connection means lower latency." Bandwidth is how *much* data moves per second; latency is how *long* one byte takes to arrive. A bigger pipe does not shorten the pipe.

**Bandwidth** is how much data can travel per unit of time. For most web APIs — small JSON payloads — bandwidth is not the constraint. For video streaming or bulk export, it becomes a primary concern. Knowing which kind of product you are building is the first filter.

**Failure** is routine. Any arrow can fail at any time: the app-server-to-database link goes down, the database is unreachable for thirty seconds, the load balancer loses contact with an app server. Your diagram needs to answer: what happens to the user when any given arrow breaks? A diagram that assumes all arrows always work describes a system that has never been in production.

When you draw an arrow between two boxes, you silently accept those three costs. Naming them explicitly separates a thoughtful design from a wishful one.

### The request lifecycle traced step by step

A user types a URL into their browser and presses Enter:

1. The browser (client) constructs an HTTP GET request and opens a TCP connection to the address in the URL — which resolves via DNS to the load balancer's IP.
2. The load balancer accepts the connection, reads the request, picks a healthy application server, and forwards the request over its own connection to that server.
3. The application server parses the path and headers, identifies the operation, runs its logic — likely querying the database — and constructs a response.
4. The application server sends the response back to the load balancer.
5. The load balancer forwards the response to the browser.
6. The browser renders the page (or follows the redirect), and the cycle ends.

Steps 1 and 5 cross the public internet — high latency, unreliable. Steps 2–4 cross a private network inside a data center — low latency, more reliable, but still fallible.

### Why systems are drawn as boxes — you scale by splitting, copying, and fronting boxes, not rewriting code

The box-and-arrow diagram is not just a communication tool. It is an architectural commitment.

Putting two things in the same box says: these scale together, fail together, and deploy together. Separate boxes say: these can scale, fail, and deploy independently.

That separation has real power. If the application server is the bottleneck, add a second copy behind the load balancer without touching the database. If the database is the bottleneck, upgrade, replicate, or shard it without touching the app servers. You scale by operating on individual boxes.

The spectrum runs from a single-box toy — one machine running a web server process and a database process side by side — to a massive distributed system where each box is a fleet of hundreds of machines and the arrows carry retries, timeouts, and circuit breakers. The mental model is identical at every scale: boxes with jobs, arrows with costs. A large system's complexity is just more boxes, more arrows, and more careful management of what fails.

This is why your first move in any design session is to draw the boxes — not because they are the final answer, but because they force you to state explicitly what the pieces are and what each is responsible for, before the interesting problems inside any single piece distract you.

---

## The Workflow (copy this)

Use this five-step workflow every time you start a system design problem, from job interview to greenfield project.

**Step 1 — Name the actors.**
Who sends requests? Who receives them? For a URL shortener: a user with a browser (or any HTTP client) — one actor type. A more complex system might have end users, admins, and partner services, each potentially a different client-side box.

**Step 2 — Name the core operations.**
Not every edge case — the minimum set of operations that define the product. For a URL shortener: (a) given a long URL, produce a short code; (b) given a short code, redirect the user to the long URL. Two operations. Name them before drawing anything.

**Step 3 — Draw the minimal boxes.**
Resist adding boxes you've seen in other designs. Start with the irreducible minimum: client, application server, database — plus a load balancer, which we always include even when it does almost nothing today. Every box you add must be justified by a job no existing box should own.

**Step 4 — Draw arrows for each operation.**
For each operation from step 2, trace the flow: which boxes does a request touch, in which order, and what data crosses each arrow? Use different notation for "shorten" and "follow" if it helps. Arrows are directional — requests go one way, responses come back.

**Step 5 — Walk one request aloud, naming the work and data per hop.**
The most important step, and the one most people skip. Say aloud or write as a numbered list: "The client sends X to the load balancer. The load balancer forwards X to the app server. The app server does Y and sends query Z to the database. The database returns W. The app server constructs response V and sends it back." If you cannot say what data crosses a given arrow, you do not understand the design yet. Go back and think.

```mermaid
flowchart TD
    A[Name the actors] --> B[Name the core operations]
    B --> C[Draw the minimal boxes:<br/>client, LB, app server, DB]
    C --> D[Draw arrows per operation]
    D --> E[Walk one request aloud,<br/>naming work + data per hop]
    E --> F{Can you name the data<br/>on every arrow?}
    F -- No --> C
    F -- Yes --> G[Design is ready to discuss]
```

**The five-step loop: operations come before boxes, and you are not done until every arrow's payload can be spoken aloud.**

---

## Produce the Artifact

Below is the deliverable for this lesson: a box-and-arrow diagram of the single-server URL shortener, followed by a numbered walkthrough of both operations.

```
┌──────────┐         ┌───────────────┐         ┌──────────────────┐         ┌────────────────┐
│          │  HTTP   │               │  HTTP   │                  │  SQL /  │                │
│  Client  │ ──────> │ Load Balancer │ ──────> │ Application      │ query > │   Database     │
│ (Browser)│ <────── │               │ <────── │ Server           │ <────── │ (urls table)   │
│          │         │               │         │                  │         │                │
└──────────┘         └───────────────┘         └──────────────────┘         └────────────────┘
  "shorten this URL"       routes                  runs logic                stores mappings
  "follow this code"       forwards                validates input            short_code -> long_url
                           health checks           generates code
                                                   looks up code
```

---

### Operation A: Shorten a URL

The user submits a long URL and wants a short link back.

1. **Client → Load Balancer**: The browser sends `POST /shorten` with a JSON body `{"url": "https://example.com/some/very/long/path"}`. This is a write request — it will create new data.

2. **Load Balancer → Application Server**: The load balancer confirms the target app server is healthy and forwards the request unchanged. The app server's IP is private; the client never knows it.

3. **Application Server (internal work)**: The app server parses the body, validates that the value looks like a real URL, and generates a short code — typically six to eight characters not used before (collision avoidance is a topic for Rung 3). Pure compute so far: string parsing, perhaps a random code generator, no I/O yet.

4. **Application Server → Database**: The app server issues a write query: store the mapping `{short_code: "aB3xZ9", long_url: "https://example.com/...", created_at: now}`. The data crosses the network to the database.

5. **Database (internal work)**: The database validates the insert, enforces constraints (e.g., the short code must be unique), writes the row to disk durably.

6. **Database → Application Server**: The database returns success (or an error if the code already exists).

7. **Application Server → Load Balancer**: The app server builds the response: `HTTP 201 Created` with body `{"short_url": "https://short.ly/aB3xZ9"}`.

8. **Load Balancer → Client**: The load balancer forwards the response to the browser. The user sees their short link.

**Summary of data on each arrow:**
- Client → LB: `POST /shorten`, long URL in body
- LB → App: same request forwarded
- App → DB: `INSERT INTO urls (short_code, long_url) VALUES ('aB3xZ9', '...')`
- DB → App: success confirmation
- App → LB: `201 Created`, short URL in body
- LB → Client: same response forwarded

---

### Operation B: Follow a Short Code

The user clicks a short link and expects to land on the original long URL.

1. **Client → Load Balancer**: The browser sends `GET /aB3xZ9`. This is a read request — it will not change any data.

2. **Load Balancer → Application Server**: The load balancer forwards the GET to a healthy app server. (In a single-server setup, there is only one choice.)

3. **Application Server (internal work)**: The app server parses the path and extracts the short code `aB3xZ9`. It cannot answer without asking the database.

4. **Application Server → Database**: The app server issues a read query: `SELECT long_url FROM urls WHERE short_code = 'aB3xZ9'`. This crosses the network.

5. **Database (internal work)**: The database looks up the short code. If an index exists on `short_code`, this is a fast logarithmic lookup (covered in Rung 4). It retrieves the `long_url` value.

6. **Database → Application Server**: The database returns `{"long_url": "https://example.com/some/very/long/path"}`.

7. **Application Server → Load Balancer**: The app server builds the response: `HTTP 301 Moved Permanently` (a redirect) with the header `Location: https://example.com/some/very/long/path`. No response body is needed — the browser knows what to do with a 301.

8. **Load Balancer → Client**: The load balancer forwards the redirect response to the browser.

9. **Client (follow-up)**: The browser reads the `Location` header and immediately sends a new `GET` request to the long URL. That request goes to `example.com`'s servers, entirely outside our system. From our system's perspective, the job is done.

```mermaid
sequenceDiagram
    participant C as Client (Browser)
    participant LB as Load Balancer
    participant App as App Server
    participant DB as Database
    participant Ext as example.com

    C->>LB: GET /aB3xZ9
    LB->>App: forward request
    App->>DB: SELECT long_url WHERE short_code='aB3xZ9'
    DB-->>App: long_url
    App-->>LB: 301 + Location header
    LB-->>C: 301 + Location header
    C->>Ext: GET https://example.com/... (outside our system)
```

**Every hop is a network crossing with real latency, and our system's job ends at the 301 — the browser, not the shortener, fetches the destination.**

**Summary of data on each arrow:**
- Client → LB: `GET /aB3xZ9`
- LB → App: same request forwarded
- App → DB: `SELECT long_url FROM urls WHERE short_code = 'aB3xZ9'`
- DB → App: `long_url = 'https://example.com/...'`
- App → LB: `301 Moved Permanently`, `Location:` header set
- LB → Client: same redirect forwarded

**What is a redirect?** A redirect is an HTTP response with a 3xx status code and a `Location` header telling the client to go somewhere else. The browser does not display the response body; it reads the location and immediately fires a new request to that URL.

> **Common misconception:** "The shortener fetches the long URL and serves its content." It never does. The shortener only tells the browser where to go — the moment it returns the 301, its job is finished, and the destination site does the rest.

---

## Pitfalls

**Pitfall 1: Drawing boxes you cannot explain — the silent box with no verb.**
The tell: you add a "cache" or "CDN" or "message queue" box because you've seen them in other diagrams, but when asked "what does this box do?" you reach for vague language: "it makes things faster," "it handles async stuff." Every box must have a job stated as a single active verb: "stores key-value pairs," "routes incoming requests," "runs application logic." Boxes you cannot explain make a design seem sophisticated while hiding confusion. The fix: before drawing any box, ask "what is the one job this box owns that no other box should?" If the answer is not crisp, you are not ready to add it.

**Pitfall 2: Confusing the load balancer with the application server.**
The tell: you describe the load balancer as "the thing that handles requests," or you put business logic ("if the user is authenticated, do X") inside it. The load balancer's job is routing and health-checking — it knows nothing about your application's domain. The fix: ask "does this decision require knowledge of my application's data or rules?" If yes, it belongs in the application server. If it is purely traffic management (which server is alive, how to distribute load), it belongs in the load balancer.

**Pitfall 3: Forgetting the database is a separate machine across a real network.**
The tell: you describe a database query as instantaneous, or say "the server looks up the URL" without acknowledging the network call. This undercounts latency and hides failure modes. The fix: every time you reference a database operation, name the arrow: "the app server sends a query across the network; the database returns the result across the network." In a well-run data center that round trip might be a millisecond or two, but it is never zero, and it can fail.

**Pitfall 4: Treating the network arrow as free.**
The tell: you add boxes liberally — a separate service for every concern — without counting the arrows connecting them. The request now crosses six services instead of two, and you haven't asked what happens when one is slow or down. The fix: count the arrows on the critical path. Every arrow is a latency cost and a failure point. When the count grows, ask "which of these could be collapsed without mixing concerns?" The goal is not to minimize boxes at the expense of separation — it is to never add arrows carelessly.

**Pitfall 5: Designing boxes before knowing the operations.**
The tell: you start drawing infrastructure — "we'll need a CDN, probably microservices, definitely a message queue" — before articulating what the system does. That is designing a kitchen before choosing the cuisine. The fix: always run steps 1 and 2 of the workflow (actors and operations) before drawing a single box. Operations dictate data flows; data flows dictate boxes. Boxes drawn before operations are decoration.

**Pitfall 6: Omitting the response path.**
The tell: your walkthrough traces the request forward — client to load balancer to app server to database — then stops, as if the response magically appears in the browser. The fix: trace every response explicitly, in reverse order, naming the data on each arrow. The response path has its own latency and failure modes. A response stuck in the app server behind a slow network write is just as bad as a request that never arrived.

---

## Terms Used

**Client**: The party that initiates a request. In web systems, typically a browser or mobile application on a user's device. It sends requests and receives responses; it does not hold authoritative data or run core business logic.

**Server**: A machine or process that listens for requests and returns responses. A generic term — in practice a system has many servers with specific roles (application server, database server, etc.).

**Application server**: The server that runs your application's business logic. It receives requests (from the load balancer or directly from clients), does computation, reads and writes data via the database, and returns responses. Also called an app server or backend server.

**Database**: A persistent store that holds the authoritative state of your data. The application server queries and mutates the database; the database survives crashes and restarts. Examples include relational databases (PostgreSQL, MySQL) and non-relational stores.

**Load balancer**: A component that sits in front of a fleet of application servers, receives incoming requests, and distributes them across healthy servers. It decouples the client-facing address from the individual machines behind it, enabling horizontal scaling and automatic failover.

**Request**: A message sent from a client (or one server to another) asking for work to be done or data to be returned. In HTTP, a request has a method (GET, POST, etc.), a path, headers, and optionally a body.

**Response**: A message sent back in reply to a request. In HTTP, a response has a status code, headers, and optionally a body. The status code signals success, redirect, client error, or server error.

**Network**: The infrastructure — cables, switches, routers, wireless links — that carries data between machines. The network introduces latency, finite bandwidth, and the possibility of failure. Every arrow on a system design diagram represents a network connection.

**Latency**: The time for a unit of data to travel from one point to another, usually measured in milliseconds. Latency is a function of distance and the physical medium; it cannot drop below the speed-of-light floor. Sequential operations accumulate latency additively.

**Single point of failure**: A component whose failure stops the entire system. If one machine runs both the application server and the database, that machine is a single point of failure. Redundancy eliminates single points of failure.

**Redirect**: An HTTP response with a 3xx status code (commonly 301 Moved Permanently or 302 Found) and a `Location` header indicating a different URL. The client immediately makes a new request to that URL. The original server does not fetch the destination; it only tells the client where to go.

**URL shortener**: A service that accepts a long URL and returns a short, opaque identifier that, when visited, redirects the user to the original long URL. The core data model is a mapping from short code to long URL. Used as this guide's running specimen because it has exactly two operations and a trivially simple data model, keeping the focus on architecture rather than domain.

---

## Going Deeper

**Read:**
- The HTTP specification's description of 3xx redirect responses is worth reading directly — it explains the difference between 301 (permanent, browser may cache the redirect) and 302 (temporary, browser should always re-check). Understanding what the client does with a redirect deepens your intuition about where work happens.
- Any introductory treatment of the client-server model and the OSI or TCP/IP network stack will give you a richer picture of what "the network" actually is and why latency has a physical floor.

**Practice:**
- Draw a box-and-arrow diagram for a second familiar application — a login flow, a tweet being posted, a photo upload. Apply the five-step workflow. Notice what stays the same (client, load balancer, app server, database) and what differs (the operations, the data on each arrow, the number of database round trips).
- Describe your URL shortener diagram to someone unfamiliar with software. Use the restaurant analogy. If they can follow the story — "the short link is stored in the pantry, and when I visit it the kitchen looks it up and tells my browser where to go" — your mental model is clear enough to build on.

**Bridge to Rung 2:**
The diagram you have drawn is correct for a single user and a single request. It breaks the moment you ask "what if a million people use this?" Before adding boxes — a cache, a second app server, a replica database — you need to know whether you actually need them. That means sizing the load: requests per second, data volume, read-to-write ratio. Adding infrastructure before answering those questions is guessing dressed up as engineering. Rung 2 teaches you to pin a vague prompt to a concrete scale estimate, so every box you add later is justified by a real number rather than instinct.

---

## Check yourself

1. Name the four boxes in the minimal web architecture and the one job each box owns.
2. What three costs does every arrow on a diagram silently carry?
3. Trace the "follow a short code" operation hop by hop, naming the data on each arrow.
4. Why does a load balancer earn its place even when only one application server sits behind it?
5. When the URL shortener returns a 301, who fetches the destination page — and why does that matter?

<details><summary>Answers</summary>

1. **Client** — expresses intent and renders responses; **load balancer** — routes requests to healthy servers; **application server** — runs business logic; **database** — holds the authoritative, persistent state.
2. Latency (time to cross the wire), bandwidth (finite data per unit time), and failure (any arrow can break at any time).
3. Client → LB: `GET /aB3xZ9`. LB → App: forwarded request. App → DB: `SELECT long_url WHERE short_code = 'aB3xZ9'`. DB → App: the long URL. App → LB: `301` with `Location` header. LB → Client: forwarded redirect. Client then issues a fresh GET to the long URL, outside our system.
4. It gives clients one stable address, so app servers can be added, removed, or replaced later without any client-side change; it also health-checks, and commonly terminates TLS and rate-limits.
5. The browser does. The shortener only returns the `Location` header — its job ends at the 301, so it never bears the cost or failure modes of fetching the destination.

</details>

---

## TL;DR

- Every system is boxes (components with one job each) and arrows (network hops with real costs).
- The minimal architecture: **client** (intent + rendering), **load balancer** (routing + health checks), **application server** (business logic, stateless), **database** (authoritative persistent state).
- Every arrow carries three unavoidable costs: **latency**, **bandwidth limits**, and **possible failure**. Bandwidth does not fix latency.
- Keep app servers stateless so you can run interchangeable copies; the database holds the truth.
- Include a load balancer from day one — it is the stable address that makes later scaling invisible to clients.
- Workflow: name actors → name operations → draw minimal boxes → draw arrows per operation → walk one request aloud, naming work and data per hop.
- If you cannot state a box's job as one active verb, delete the box; if you cannot name the data on an arrow, you don't understand the design yet.
- A redirect (301/302 + `Location`) tells the browser where to go; the shortener never fetches the destination.
- Trace the response path too — it has its own latency and failure modes.
- Same box, same fate: things in one box scale, fail, and deploy together; separate boxes scale independently.
