# Lesson 1 — The Box-and-Arrow Mental Model

> **Every system you will ever design is just boxes connected by arrows**: learn to draw those boxes honestly, name what each one owns, and trace a single request across every hop without hand-waving.

**Tier:** Beginner  ·  **Lesson handle:** A box-and-arrow diagram of a single-server URL shortener plus a numbered, hop-by-hop walkthrough of both the "shorten" and "follow" operations, naming the work done inside each box and the data carried on each arrow.

---

## Intuition

Imagine a restaurant on a Saturday night.

A customer walks in through the front door and stands at the host stand. The host checks the reservation book, finds an open table, and seats the customer. The customer looks at a menu, decides what to order, and tells the waiter. The waiter walks back to the kitchen, hands the ticket to the line cook, who retrieves ingredients from the pantry and assembles the dish. The finished plate travels back the same path in reverse: cook to waiter to table. The customer eats, pays, and leaves.

You just watched a distributed system process a request.

The customer is the **client** — the party with a desire and no idea how the kitchen works. The front door and host stand together act like a **load balancer** — a gatekeeper that receives every arrival and decides where to direct them before they ever touch the kitchen. The kitchen is the **application server** — the place where actual work happens: logic, decisions, transformations. The pantry is the **database** — long-term storage that the kitchen consults and updates but that never talks to the customer directly. The path between every one of those stations is the **network** — and just like carrying a plate from the kitchen to table 14 takes measurable time, every arrow on your diagram carries measurable latency.

Notice what the restaurant analogy already gives you:

- The kitchen does not store food permanently. It grabs what it needs from the pantry, uses it, and the pantry holds the authoritative record.
- The host stand does not cook. It routes. Mixing those jobs creates chaos.
- If the pantry burns down, the restaurant cannot serve anything, even if the kitchen and host stand are perfectly fine. That pantry is a **single point of failure**.
- Adding a second kitchen in the back does not require rebuilding the front door or the pantry — you can scale one piece without touching the others.

Every insight from the rest of this guide traces back to those four facts. Systems design is not an exotic discipline. It is the discipline of taking the restaurant's common-sense separations and applying them to software at scale.

---

## What's Actually Happening

### The four boxes and what each one owns

**The Client**

The client is whatever initiates a request. In a web product, the client is usually a browser or mobile app running on a user's device. It does not hold your business logic. It does not own your data. Its job is to express intent — "I want to shorten this URL," "I want to follow this short code" — and to render the response it gets back.

Clients live outside your control. A user can run many of them simultaneously, can close them mid-request, and can send you anything they want, including malformed or malicious input. Every design decision you make has to account for an adversarial, unreliable, multi-instance client population. The client is not your friend; it is your customer.

**The Application Server**

The application server is the box where your code runs. It receives an HTTP request from the client (or from the load balancer in front of it), executes logic — validates input, computes an answer, reads or writes data — and returns an HTTP response.

The application server owns your business logic, but it deliberately owns nothing else. It should not store files permanently. It should not hold the authoritative copy of data. The moment you let application servers accumulate state, you lose the ability to run multiple copies of them interchangeably, and horizontal scaling becomes impossible.

Think of the application server as a skilled worker who brings their brain to work every day but leaves all the materials in the warehouse. They can be replaced by another worker with the same skills without losing any materials.

**The Database**

The database is where data lives persistently. When the application server exits, or crashes, or is replaced by a new instance, the database still holds the record of everything that happened. The database answers the question "what is the current state of the world?"

Databases are complex systems in their own right — they handle concurrent reads and writes, ensure data is not lost on crash, manage indices for fast lookup, and much more. For now, think of the database as a reliable, long-lived store that the application server queries and mutates, but that never directly serves the client.

The physical separation matters: the application server talks to the database over the network. That wire is not free. Every query from app server to database has latency, usually measured in single-digit milliseconds on a well-tuned setup in the same data center, but it is never zero. When a single request triggers twenty database queries, you feel it.

**The Load Balancer**

The load balancer sits in front of your application servers. It receives incoming requests from clients and distributes them across however many application server instances you are running. It knows which application servers are healthy, and it routes traffic away from ones that have crashed.

Early in a system's life — including our running example today — there is one application server and a load balancer that does essentially nothing except forward traffic. That feels wasteful. It is not. The load balancer is the component that allows you to add a second and third application server later without changing a single client. Clients talk to one stable address; the load balancer abstracts away the fleet behind it.

The load balancer also terminates TLS in many architectures, handles basic rate limiting, and records access logs. It earns its place even when you have one server behind it.

### The arrows are the network — requests and responses, latency lives here

Every line on your diagram represents data crossing a wire. Wires introduce three things you cannot escape:

**Latency** is the time for a byte to travel from one end to the other. A request from a browser in New York to a server in Virginia takes roughly one to five milliseconds just for the round trip, even if the server does no work. Latency does not improve with more bandwidth. It is a function of distance and the speed of light. Ten sequential database queries at two milliseconds each add twenty milliseconds to your response time before any compute happens.

**Bandwidth** is how much data can travel per unit of time. For most web APIs, bandwidth is not the constraint — you are sending small JSON payloads. For video streaming or bulk data export, it becomes a primary concern. Knowing which kind of product you are building is the first filter.

**Failure** is routine. Any arrow on your diagram can fail at any time. The network between your application server and your database goes down. The database itself becomes unreachable for thirty seconds. The load balancer loses contact with one of your app servers. Your diagrams need to answer: what happens to the user when any given arrow breaks? A diagram that assumes all arrows always work is a diagram of a system that has never been in production.

When you draw an arrow between two boxes, you are silently accepting those three costs. Naming them explicitly is what separates a thoughtful design from a wishful one.

### The request lifecycle traced step by step

Let's trace a concrete request through the system before we introduce our specimen application.

A user types a URL into their browser and presses Enter. Here is what happens:

1. The browser (client) constructs an HTTP GET request and opens a TCP connection to the address in the URL. In a production system, that address resolves to the load balancer's IP via DNS.
2. The load balancer accepts the connection, reads the incoming request, picks a healthy application server, and forwards the request to it — opening its own connection to the app server.
3. The application server receives the request. It parses the path and headers, identifies what operation is being requested, runs the logic for that operation — which likely involves querying the database — and constructs a response.
4. The application server sends the response back to the load balancer.
5. The load balancer forwards the response to the browser.
6. The browser receives the response, renders the page (or follows the redirect, or updates the UI), and the cycle ends.

Every step involves data crossing an arrow. Steps 1 and 5 cross the public internet — high latency, unreliable. Steps 2, 3, and 4 cross a private network inside a data center — low latency, more reliable, but still fallible.

### Why systems are drawn as boxes — you scale by splitting, copying, and fronting boxes, not rewriting code

The box-and-arrow diagram is not just a communication tool. It is an architectural commitment.

When you put two things in the same box, you are saying: these things scale together, fail together, and deploy together. When you put them in separate boxes, you are saying: these things can scale independently, fail independently, and deploy independently.

That separation has real power. If your application server is the bottleneck — it's consuming all the CPU — you can add a second copy of that box behind the load balancer without touching the database. If your database is the bottleneck, you can upgrade it, replicate it, or shard it without touching the application servers. You scale by operating on individual boxes.

The spectrum runs from a single-box toy — one machine running a web server process and a database process side by side — to a massive distributed system where each box represents a fleet of hundreds of machines and the arrows represent elaborate protocols with retries, timeouts, and circuit breakers. But the mental model is the same at every scale. Every system, no matter how complex, decomposes into boxes with jobs and arrows with costs. The complexity of a large system is just more boxes, more arrows, and more careful management of what fails.

This is why your first move in any system design session is to draw the boxes. Not because the boxes are the final answer. Because they force you to state, explicitly, what the pieces are and what each one is responsible for — before you get distracted by the interesting problems inside any single piece.

---

## The Workflow (copy this)

Use this five-step workflow every time you start a system design problem, from job interview to greenfield project.

**Step 1 — Name the actors.**
Who is sending requests? Who is receiving them? For a URL shortener: the actor is a user with a browser (or any HTTP client). There is one actor type. In a more complex system, you might have end users, admins, and partner services — each actor type may have a different box on the client side.

**Step 2 — Name the core operations.**
What does this system need to do? Not every edge case — the minimum set of operations that define what the product is. For a URL shortener: (a) given a long URL, produce a short code; (b) given a short code, redirect the user to the long URL. Two operations. Name them before drawing anything.

**Step 3 — Draw the minimal boxes.**
Resist the temptation to add boxes you've seen in other designs. Start with the irreducible minimum: client, application server, database. Add a load balancer because we always include one, even if it's doing almost nothing today. Every box you add must be justified by a job that no existing box should own.

**Step 4 — Draw arrows for each operation.**
For each operation you named in step 2, trace the flow: which boxes does a request touch, in which order, and what data crosses each arrow? Use one color or notation for "shorten" and another for "follow" if it helps. The arrows should be directional — requests go one way, responses come back.

**Step 5 — Walk one request aloud, naming the work and data per hop.**
This is the most important step, and the one most people skip. Say out loud (or write in a numbered list): "The client sends X to the load balancer. The load balancer forwards X to the app server. The app server does Y work and sends Z query to the database. The database returns W. The app server constructs response V and sends it back." If you cannot say what data crosses any given arrow, you do not understand the design yet. Go back and think.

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

2. **Load Balancer → Application Server**: The load balancer receives the POST, confirms the target app server is healthy, and forwards the request unchanged. The app server's IP is private; the client never knows it.

3. **Application Server (internal work)**: The app server parses the request body, validates that the value looks like a real URL, and generates a short code — typically a string of six to eight characters that has not been used before (collision avoidance is a topic for Rung 3). The work here is pure compute: string parsing, perhaps a random code generator, no I/O yet.

4. **Application Server → Database**: The app server issues a write query: store the mapping `{short_code: "aB3xZ9", long_url: "https://example.com/...", created_at: now}`. The data crosses the network from app server to database.

5. **Database (internal work)**: The database validates the insert, enforces any constraints (e.g., the short code must be unique), writes the row to disk durably, and returns a confirmation.

6. **Database → Application Server**: The database returns success (or an error if the code already exists).

7. **Application Server → Load Balancer**: The app server builds the response: `HTTP 201 Created` with body `{"short_url": "https://short.ly/aB3xZ9"}`. This travels back to the load balancer.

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

3. **Application Server (internal work)**: The app server parses the path, extracts the short code `aB3xZ9`, and determines it needs to look up the corresponding long URL. No computation yet — it does not know the answer without asking the database.

4. **Application Server → Database**: The app server issues a read query: `SELECT long_url FROM urls WHERE short_code = 'aB3xZ9'`. This crosses the network.

5. **Database (internal work)**: The database looks up the short code. If an index exists on `short_code`, this is a fast logarithmic lookup (covered in Rung 4). It finds the row and retrieves the `long_url` value.

6. **Database → Application Server**: The database returns `{"long_url": "https://example.com/some/very/long/path"}`.

7. **Application Server → Load Balancer**: The app server builds the response: `HTTP 301 Moved Permanently` (a redirect) with the header `Location: https://example.com/some/very/long/path`. No response body is needed — the browser knows what to do with a 301.

8. **Load Balancer → Client**: The load balancer forwards the redirect response to the browser.

9. **Client (follow-up)**: The browser reads the `Location` header and immediately sends a new `GET` request to the long URL. This new request goes to `example.com`'s servers, entirely outside our system. From our system's perspective, the job is done.

**Summary of data on each arrow:**
- Client → LB: `GET /aB3xZ9`
- LB → App: same request forwarded
- App → DB: `SELECT long_url FROM urls WHERE short_code = 'aB3xZ9'`
- DB → App: `long_url = 'https://example.com/...'`
- App → LB: `301 Moved Permanently`, `Location:` header set
- LB → Client: same redirect forwarded

**What is a redirect?** A redirect is an HTTP response with a 3xx status code and a `Location` header telling the client to go somewhere else. The client — the browser — does not display the response body. It reads the location and immediately fires a new request to the given URL. The original server (our URL shortener) never fetches the destination; it just tells the browser where to go. This is a crucial detail: our system's job ends the moment we return the 301.

---

## Pitfalls

**Pitfall 1: Drawing boxes you cannot explain — the silent box with no verb.**
The tell: You add a box labeled "cache" or "CDN" or "message queue" because you've seen those in other diagrams, but when asked "what does this box do?" you reach for vague language: "it makes things faster," "it handles async stuff." Every box must have a job you can state as a single active verb: "stores key-value pairs," "routes incoming requests," "runs application logic." If you cannot say the verb, delete the box. Adding boxes you cannot explain makes the design seem sophisticated while actually hiding confusion. The fix: before drawing any box, ask "what is the one job this box is responsible for that no other box should own?" If the answer is not crisp, you are not ready to add that box.

**Pitfall 2: Confusing the load balancer with the application server.**
The tell: You describe the load balancer as "the thing that handles requests" — which is true but conflates two different jobs. Or you put business logic ("if the user is authenticated, do X") inside the load balancer. The load balancer's job is routing and health-checking, not logic. It does not know anything about your application's domain — it does not know what a URL shortener does or what a valid short code looks like. The fix: ask yourself, "does this decision require knowledge of my application's data or rules?" If yes, it belongs in the application server. If it is purely a traffic management decision (which server is alive, how to distribute load), it belongs in the load balancer.

**Pitfall 3: Forgetting the database is a separate machine across a real network.**
The tell: You describe the database query as if it happens instantaneously, or you treat the app server and database as a single unit. You say "the server looks up the URL" without acknowledging that "the server" has to make a network call to do that. This causes you to undercount latency and miss failure modes. The fix: every time you reference a database operation in your walkthrough, explicitly name the arrow: "the app server sends a query across the network to the database, and the database returns the result across the network." Make the wire visible. In a well-run data center this round trip might be one or two milliseconds, but it is never zero, and it can fail.

**Pitfall 4: Treating the network arrow as free.**
The tell: You add boxes liberally — a separate service for every concern — without considering the cost of the arrows connecting them. The request now crosses six services instead of two. You have not counted how many network round trips a single user request triggers, or what happens when one of those six services is slow or unavailable. The fix: count the arrows on the critical path. Every arrow is a latency cost and a failure point. When the count grows, ask "which of these could be collapsed without mixing concerns?" The goal is not to minimize boxes at the expense of good separation — it is to not add arrows carelessly.

**Pitfall 5: Designing boxes before knowing the operations.**
The tell: You start drawing infrastructure — "we'll need a CDN, probably microservices, definitely a message queue" — before articulating what the system actually does. This is like designing a kitchen before deciding what cuisine the restaurant will serve. The fix: always run through steps 1 and 2 of the workflow (actors and operations) before drawing a single box. The operations dictate the data flows, and the data flows dictate the boxes you need. Boxes drawn before operations are decoration.

**Pitfall 6: Omitting the response path.**
The tell: Your walkthrough traces the request going forward — client to load balancer to app server to database — but stops there, as if the response magically appears in the user's browser. Or you describe the response at the end without tracing it hop by hop. The fix: trace every response explicitly, in reverse order, naming what data travels back on each arrow. The response path has its own latency and failure modes. A response stuck inside the application server due to a buffer overflow or a slow network write is just as bad as a request that never arrived.

---

## Terms Used

**Client**: The party that initiates a request. In web systems, typically a browser or mobile application running on a user's device. The client sends requests and receives responses; it does not hold authoritative data or run core business logic.

**Server**: A machine or process that listens for requests and returns responses. A generic term — in practice, a system has many servers with specific roles (application server, database server, etc.).

**Application server**: The server that runs your application's business logic. It receives requests (from the load balancer or directly from clients), does computation, reads and writes data via the database, and returns responses. Also called an app server or backend server.

**Database**: A persistent store that holds the authoritative state of your data. The application server queries and mutates the database; the database survives crashes and restarts. Examples include relational databases (PostgreSQL, MySQL) and non-relational stores.

**Load balancer**: A component that sits in front of a fleet of application servers, receives incoming requests, and distributes them across healthy servers. It decouples the client-facing address from the individual machines behind it, enabling horizontal scaling and automatic failover.

**Request**: A message sent from a client (or one server to another) asking for work to be done or data to be returned. In HTTP, a request has a method (GET, POST, etc.), a path, headers, and optionally a body.

**Response**: A message sent back in reply to a request. In HTTP, a response has a status code, headers, and optionally a body. The status code signals success, redirect, client error, or server error.

**Network**: The infrastructure — physical cables, switches, routers, wireless links — that carries data between machines. The network introduces latency, finite bandwidth, and the possibility of failure. Every arrow on a system design diagram represents a network connection.

**Latency**: The time it takes for a single unit of data to travel from one point to another. Usually measured in milliseconds. Latency is a function of distance and the physical medium; it cannot be reduced below the speed-of-light floor. Sequential operations accumulate latency additively.

**Single point of failure**: A component whose failure causes the entire system to stop functioning. If only one machine runs both the application server and the database, that machine is a single point of failure. Redundancy eliminates single points of failure.

**Redirect**: An HTTP response with a 3xx status code (commonly 301 Moved Permanently or 302 Found) and a `Location` header indicating a different URL. The client, upon receiving a redirect, immediately makes a new request to the URL in the `Location` header. The original server does not fetch the destination; it only tells the client where to go.

**URL shortener**: A service that accepts a long URL and returns a short, opaque identifier that, when visited, redirects the user to the original long URL. The core data model is a mapping from short code to long URL. Used in this lesson as the running specimen because it has exactly two operations and a trivially simple data model, keeping the focus on the architecture rather than the domain.

---

## Going Deeper

**Read:**
- The HTTP specification's description of 3xx redirect responses is worth reading directly — it explains the difference between 301 (permanent, browser may cache the redirect) and 302 (temporary, browser should always re-check). Understanding what the client does with a redirect response deepens your intuition about where work happens in the system.
- Any introductory treatment of the client-server model and the OSI or TCP/IP network stack will give you a richer picture of what "the network" actually is and why latency has a physical floor.

**Practice:**
- Draw a box-and-arrow diagram for a second familiar application — a simple login/authentication flow, a tweet being posted, or a photo being uploaded. Apply the five-step workflow: name the actors, name the operations, draw minimal boxes, draw arrows per operation, walk one request aloud. Notice what stays the same (client, load balancer, app server, database) and what differs (the operations, the data on each arrow, the number of database round trips).
- Describe your URL shortener diagram to someone unfamiliar with software systems. Use the restaurant analogy if it helps. If they can follow the story — "so the short link is stored in the pantry, and when I visit it the kitchen looks it up and tells my browser where to go" — your mental model is clear enough to build on.

**Bridge to Rung 2:**
The diagram you have drawn is correct for a single user and a single request. It will break the moment you ask "but what if a million people use this?" Before you can add boxes — a cache, a second app server, a replica database — you need to know whether you actually need them. That means sizing the load: how many requests per second, how much data, what's the read-to-write ratio? Adding infrastructure before answering those questions is guessing dressed up as engineering. Rung 2 teaches you how to pin a vague prompt to a concrete scale estimate, so that every box you add in later rungs is justified by a real number rather than instinct.
