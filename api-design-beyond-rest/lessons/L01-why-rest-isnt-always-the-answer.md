# L01 — Why REST Isn't Always the Answer

> **The core problem**: REST's fixed resource representations force every client to accept the same shape of data, creating predictable waste on one side and predictable extra trips on the other — and three paradigms exist precisely because that waste has a real cost.

**Tier:** Beginner  ·  **Lesson handle:** A completed paradigm-fit triage for one real REST-backed screen, documenting over-fetched fields, round-trip count, and a one-sentence candidate mapping for GraphQL, gRPC, and tRPC.

---

## Intuition

Picture a diner in a small town in 1975. The menu has twelve plates. You walk in hungry but you only want scrambled eggs, no toast, a side of fruit instead of hash browns. The waiter shakes his head. "We don't do substitutions. You get the plate." You eat the toast you didn't want, leave the hash browns untouched, and pay for both. That is REST. The kitchen decided the plate shape in advance. Every customer gets the same plate whether they wanted all of it or not.

Now imagine a different kind of place — a counter where you call out exactly what you want and a cook assembles only those things. "Two eggs scrambled, fruit cup, black coffee." The kitchen hears exactly what you ordered and sends exactly that back. Nothing wasted, nothing missing. That is the core promise of GraphQL: the client declares the shape it needs, and the server returns that exact shape, no more, no less.

Now walk through the back of the house into the kitchen itself. The line cooks talk to each other not through menus or order tickets — they use a dedicated intercom, one cook to another, with a tight protocol. "Table seven needs the sauce, ready in thirty seconds, pass it now." Short, precise, no ambiguity, no ceremony. The intercom only works inside the kitchen; a customer out front can not pick it up. That is gRPC: a fast, typed, purpose-built channel between services that already trust each other and share a common language.

Last scenario: two cooks share a single recipe card taped above the pass. Both of them can read it at any moment. If one cook changes a step — say, the sauce now needs a pinch of smoked paprika — the card updates and the other cook immediately sees the change. Their agreement is the card itself, always in sync, never out of date. There is no separate protocol document to maintain. That is tRPC: when both sides of the API are TypeScript, the shared types become the contract, inferred automatically, updated the moment the code changes.

Each of these is a different answer to the same question: how do two parties — a client and a server — agree on what the server will produce and what the client will send? That agreement is an API contract. REST has one way of making that contract. The three paradigms in this guide each have a different way, chosen because REST's way breaks down under specific pressures. Learning to name those pressures — before you install anything, before you write a single line — is the skill this lesson builds.

---

## What's Actually Happening

### What an API contract is

An API contract is the standing agreement between a caller and a callee about two things: the operations that are available, and the shapes — the names, types, and structure — of the data that flows in and out of those operations. Both sides depend on this agreement. The client is written against it. The server is implemented to satisfy it. If either side violates the contract — the server removes a field the client expects, or the client sends a payload the server does not understand — something breaks.

REST formalizes contracts loosely. A URL like `GET /users/42` implies that the server will return something representing user 42, but the exact shape of that representation is determined by the server, and the client has no say. The server author decides which fields go in the response. The client must accept whatever comes back. This is fine, even elegant, when there is one kind of client and that client needs exactly what the server naturally produces. It starts to hurt when those two conditions stop being true.

A more precise way to say this: REST contracts are server-shaped. GraphQL contracts are client-shaped. gRPC contracts are explicitly typed and mutually compiled. tRPC contracts are inferred from the TypeScript source itself. Each model is a different distribution of authority — who gets to say what the data looks like, and when.

### Over-fetching defined with a concrete mobile-screen example

Over-fetching is what happens when the server sends fields the client does not use. The data travels across the network, gets parsed, occupies memory, and is then ignored. On a fast desktop over a wired connection, you might never notice. On a mobile device on a variable LTE connection, the cost is real.

Consider a user profile screen in a mobile app. The screen shows a circular avatar, a display name, and a short bio — three pieces of information. The REST endpoint `GET /users/42` returns the full user object: avatar URL, display name, bio, email address, phone number, account creation timestamp, last login timestamp, subscription tier, notification preferences object, privacy settings object, and a list of linked social accounts. If the server was designed for an admin dashboard that needs all of this, those extra fields are reasonable there. But the mobile profile screen only ever reads three of them. The other dozen fields cross the network for no purpose. That is over-fetching.

The practical consequences compound. More bytes means longer parse time on low-end hardware. More fields means more data the developer has to consciously ignore — and in weakly typed codebases, those ignored fields sometimes get accidentally used, creating accidental coupling. Over-fetching also becomes a maintenance trap: when the server adds a new heavyweight field (say, a large nested object for computed recommendations), every client that hits that endpoint absorbs the cost, whether or not it cares about recommendations at all.

### Under-fetching and the N round-trips to assemble one view

Under-fetching is the mirror problem. A single REST endpoint does not return enough data to render a view, so the client must make additional requests. Each additional request is a round-trip — a full network traversal out and back. Round-trips are expensive in ways that extra bytes are not, because latency compounds serially: you cannot start the second request until you have the response from the first, unless you know the second request's parameters in advance.

Imagine a social feed screen. The initial request `GET /feed` returns a list of post IDs: `[101, 102, 103, ...]`. Now the screen needs the content of each post, so it fires `GET /posts/101`, `GET /posts/102`, `GET /posts/103` — one request per post. Each post response includes an `authorId`. Now the screen needs the author's name and avatar for each post, so it fires `GET /users/7`, `GET /users/12`, `GET /users/7` (duplicate — same author appeared twice). Each of those author responses includes a `followedByCurrentUser` flag, which requires yet another call. By the time the screen renders, it has made a dozen or more requests in a chain. The user is staring at a spinner.

This specific failure mode has a name in the GraphQL world — the N+1 problem, which gets its own lesson later — but the shape of the problem predates GraphQL. It is a consequence of the REST resource model: each URL represents one resource, so assembling a view that spans multiple resources requires multiple URLs. The client knows what it needs to show, but the server only knows about individual resources, not about the views that compose them.

### Why these are a spectrum, not a binary

It would be a mistake to read the above and conclude that REST is broken. REST is the most successful API architectural style in history for good reasons: it is stateless, cacheable at every layer of the stack, uniform across every language and runtime, and deeply familiar to every developer. The vast majority of APIs in the world are REST APIs and they work correctly.

The failure modes described above — over-fetching and under-fetching — are not bugs in REST. They are inherent tradeoffs of a design choice: fixed server-defined resource representations. That choice trades client flexibility for simplicity. For many systems, that tradeoff is excellent. A single-page web app consuming its own backend, where the team controls both sides and the data shapes are stable? REST is probably the right call. An internal microservice that handles payment processing, called only by one other service, with a small and well-defined API surface? REST works well there too.

The tradeoffs start to hurt when two conditions compound. First, client diversity: when you have a web app, a native iOS app, a native Android app, a smart TV app, and a public third-party integration, each needing a different shape of the same data, the fixed representation serves none of them well. You either over-serve the lightweight clients (over-fetching) or build a bespoke endpoint for each one (which collapses the uniformity that made REST valuable). Second, latency budget pressure: when you are serving users on mobile networks in high-latency regions, every extra round-trip and every extra byte has a visible cost, and that cost accumulates across an app session.

The honest picture is a two-axis space. On one axis: how diverse are your clients? On the other: how tight is your latency budget? When both scores are low, REST is excellent. As either score rises, the alternative paradigms start paying their cost. The right question is never "should we use REST or GraphQL?" The right question is "which failure mode are we actually experiencing, and which paradigm was designed to address it?"

### The three paradigms, one-lined

**GraphQL** is a query language and execution engine where the client declares the exact shape of the data it needs, and the server returns precisely that shape from a single endpoint. It was designed to solve the client-diversity and over/under-fetching problems. The contract is a schema — a typed graph of all available data. The client selects from that graph. One endpoint, every shape possible.

**gRPC** is a high-performance, typed remote procedure call framework built on HTTP/2 and Protocol Buffers. It defines services as a set of explicitly named methods with strongly typed request and response messages, compiled from a shared schema file into native code in both the client and server language. It was designed for internal service-to-service communication where throughput, low latency, and strict typing matter more than universal client accessibility. The contract is a `.proto` file; the agreement is enforced at compile time on both sides.

**tRPC** is an approach that uses TypeScript's type inference to make the server's procedure signatures directly accessible to the client — no schema file, no code generation step, just shared TypeScript types. If the server changes a procedure's return type, the client's TypeScript compiler immediately flags every call site that depended on the old type. It was designed for full-stack TypeScript applications where both client and server live in the same codebase or monorepo. The contract is the TypeScript type system itself.

### These complement, not replace, REST

A tempting but wrong conclusion is that learning these three paradigms means abandoning REST. Most real production systems use REST for some boundaries and one of these alternatives for others. A public-facing REST API might exist for third-party integrations (REST is the lingua franca that every HTTP client speaks). Internally, service-to-service calls might use gRPC for performance. A full-stack TypeScript web app might use tRPC for its own internal client-server communication. The mobile app might talk to a GraphQL layer that aggregates several REST microservices underneath. These paradigms layer and coexist.

What you are building in this guide is the judgment to recognize which failure mode you are actually experiencing, which paradigm was built to address that failure mode, and what new tradeoffs that paradigm introduces. That judgment begins not with installation instructions but with observation: looking at what a screen actually needs and comparing it to what the current API actually sends.

---

## The Workflow (copy this)

Follow these five steps with any screen in any application you have access to — your own project, a public API you use, or a hypothetical system you sketch on paper.

**Step 1: Pick a real screen.**
Choose one screen in an application that makes API calls to a REST backend. A feed, a detail view, a dashboard, a settings page — anything that fetches data to display. The screen should be concrete enough that you can list what it actually renders.

**Step 2: List the fields actually rendered vs. returned.**
Write down every piece of information the screen displays to the user. Then find the API response that powers it (use browser dev tools, a proxy, or documentation) and list every field the response returns. Compare the two lists. Everything in the response list that is not in the rendered list is an over-fetched field. Count them.

**Step 3: Count the round-trips.**
Trace the full sequence of API calls the screen makes from first load to fully rendered. Count every distinct HTTP request. If any request depends on the response of a prior request (you use a field from response A as a parameter for request B), that dependency chain is where under-fetching is happening. Note the chain length.

**Step 4: Name the dominant failure mode.**
Based on what you found, give the screen a primary diagnosis. Is it mostly over-fetching (lots of unused fields, few round-trips)? Mostly under-fetching (few fields per response, many chained round-trips)? Both? Neither? Sometimes a screen is genuinely fine — the REST API serves it well. That is a valid finding.

**Step 5: Map to a candidate paradigm without committing.**
Based on the failure mode, name which paradigm was designed to address it. Over-fetching with diverse clients → GraphQL is worth investigating. Service-to-service call with performance pressure → gRPC is worth investigating. Full-stack TypeScript with tight type-safety requirements → tRPC is worth investigating. Write one sentence per paradigm explaining how it would change the picture for this specific screen. You are not committing to anything — you are building vocabulary and judgment.

---

## Produce the Artifact

Complete this template for the screen you analyzed. Copy the fenced block, fill in every cell, and keep it — it is your reference for the rest of this guide.

```
# Paradigm-Fit Triage — [Screen Name]
## Screen
App / feature: _______________________________________________
Route / URL:   _______________________________________________
What the screen renders (list):
  - ___________
  - ___________
  - ___________
  (add rows as needed)

## Over-Fetching Audit
Fields returned by API: _______ total
Fields actually rendered: _______ used
Over-fetched fields (unused): _______
Most wasteful fields: _______________________________________________

## Under-Fetching Audit
Number of API calls to fully render screen: _______
Dependency chains (A → B → C style): _______________________________________________
Longest chain length: _______

## Failure Mode Diagnosis
Primary failure mode:  [ ] Over-fetching   [ ] Under-fetching   [ ] Both   [ ] Neither
Severity (1–5):  Over-fetching: ___   Under-fetching: ___
Context that amplifies severity (check all that apply):
  [ ] Multiple client types (web + mobile + third-party)
  [ ] High-latency target users (mobile, emerging markets)
  [ ] Large or growing payload size
  [ ] Rapidly changing client data requirements
  [ ] Performance-critical path (P99 latency matters)

## Candidate Paradigm Mapping
GraphQL would change this by: _______________________________________________
gRPC would change this by:    _______________________________________________
tRPC would change this by:    _______________________________________________

## Decision (tentative)
Most relevant paradigm to investigate: _______________________________________________
Reason (one sentence):               _______________________________________________
```

A well-filled triage should take about fifteen minutes. The goal is not a polished document — it is forcing yourself to look at actual numbers rather than guessing. "I think it over-fetches a little" is much weaker than "the API returns 23 fields; the screen uses 4; 19 are wasted."

---

## Pitfalls

**Pitfall 1: Treating paradigms as frameworks to install.**
The tell: a developer says "we're switching to GraphQL" the same way they'd say "we're switching to Express." GraphQL, gRPC, and tRPC are not frameworks you drop into a project and immediately gain benefits. They are contracts — agreements about how data flows. Adopting one means rethinking how your API surface is designed, how your team maintains it, and what tooling you need. The installation is the easy part. The design work is the actual effort.
Fix: Before any implementation discussion, complete the triage. Name the failure mode first. Then ask whether the new paradigm's tradeoffs are worth the cost in your specific context.

**Pitfall 2: Assuming GraphQL replaces REST.**
The tell: after discovering over-fetching, a team proposes to "migrate everything to GraphQL." Public REST APIs, webhook endpoints, file upload handlers, and simple CRUD resources all continue to work well as REST. GraphQL introduces its own costs — a runtime query parser, a resolver tree, cache invalidation complexity, and a query-cost DoS surface — that are not justified if the client is uniform and stable.
Fix: GraphQL is the answer to the over-fetching / under-fetching problem for diverse clients. It is not a universal improvement over REST. Scope it to the boundaries where those failure modes actually exist.

**Pitfall 3: Cargo-culting GraphQL for a single uniform client.**
The tell: "all the big companies use GraphQL, so we should too." If your application has one client — say, a single web app owned by the same team as the backend — and that web app's data needs are stable, a thoughtfully designed REST API is likely simpler to maintain. GraphQL's flexibility is valuable proportional to how much client diversity you have. With one client, you can tailor the REST endpoints to exactly what that client needs.
Fix: Ask "how many different clients consume this API, and how different are their data needs?" If the answer is "one, and they're stable," REST is fine.

**Pitfall 4: Ignoring that gRPC is internally-leaning.**
The tell: a team decides to expose a public API over gRPC because "it's faster." gRPC is built on HTTP/2 and Protocol Buffers, neither of which is natively supported by browsers without a translation layer. Third-party developers writing clients in arbitrary languages need to generate stubs from your `.proto` file, which adds friction. REST over HTTPS is still the most accessible interface for public consumers.
Fix: Default to gRPC for internal service-to-service calls where both ends are under your control. For public-facing APIs, REST (or GraphQL) remains more accessible. If you need gRPC internally and REST externally, a gateway that translates between them is a well-understood pattern.

**Pitfall 5: Conflating contract paradigm with data format.**
The tell: "we're using JSON, so we should use REST" — or — "gRPC uses binary so it's harder to debug." Data format and API contract paradigm are separate concerns. REST can use Protocol Buffers. gRPC uses Protocol Buffers by default but that is a serialization choice, not the essence of gRPC (which is the typed service contract and HTTP/2 transport). GraphQL almost always returns JSON, but the query language is the paradigm, not the format.
Fix: Keep two separate questions: "What is the contract paradigm?" (how do both sides agree on shapes and operations?) and "What is the serialization format?" (JSON, Protocol Buffers, MessagePack?). These can be chosen somewhat independently.

**Pitfall 6: Picking by hype rather than by failure mode.**
The tell: "GraphQL is really popular right now, let's use it" — or — "gRPC is what Netflix uses, so it must be right for us." The engineering press cycles through enthusiasms. Each paradigm described in this guide has a real cost. GraphQL adds query execution overhead and loses HTTP caching. gRPC adds schema compilation and is hostile to browser clients. tRPC locks you into a TypeScript-only shared build. If you adopt any of them without experiencing the failure mode they were designed to solve, you pay the cost without capturing the benefit.
Fix: Always start with the triage. The failure mode must come first. The paradigm is the answer to a problem, not a destination.

---

## Terms Used

- **API contract**: The standing agreement between a caller and a callee specifying which operations are available and what shapes of data flow in and out. Both sides are written against this agreement; violating it causes breakage.

- **Over-fetching**: A condition in which a server response includes fields the client does not use. The unused data crosses the network, consumes parse time and memory, and is then discarded.

- **Under-fetching**: A condition in which a single API response does not contain all the data needed to render a view, requiring the client to make additional requests to assemble the complete picture.

- **Round-trip**: One complete network traversal — a request from client to server and the corresponding response back. Round-trips are expensive because each one incurs full network latency, and chained round-trips (where each depends on the result of the previous) accumulate serially.

- **Contract paradigm**: The model that governs how an API contract is expressed, maintained, and enforced. REST, GraphQL, gRPC, and tRPC are four contract paradigms, each making different tradeoffs about who defines data shapes, how the contract is encoded, and when violations are caught.

- **Client diversity**: The condition of having multiple distinct clients — web app, iOS app, Android app, third-party integrations — that consume the same API but need different shapes or subsets of the data.

- **Latency budget**: The maximum acceptable time from a user interaction to a rendered result. Every network round-trip and every extra byte of payload consumes part of this budget. Under tight latency budgets, over-fetching and under-fetching have visible user-facing consequences.

- **GraphQL**: A query language and execution engine for APIs where the client specifies the exact shape of the data it needs in a query, and the server returns exactly that shape from a single endpoint, governed by a type schema.

- **gRPC**: A high-performance remote procedure call framework using Protocol Buffers for serialization and HTTP/2 for transport, primarily used for internal service-to-service communication with strongly typed, compiled contracts.

- **tRPC**: An approach to full-stack TypeScript APIs that uses TypeScript's type inference to make server procedure signatures directly available to the client with no separate schema or code generation step, requiring both sides to share a TypeScript build.

---

## Going Deeper

**Read:** If you have access to the REST guide in this corpus, rung 10 covers the architectural maturity model for REST — the context from which these limitations emerge most clearly. Reading it gives you the vocabulary to articulate exactly what REST is doing well and where it breaks.

**Practice:** Run the triage workflow on two different screens in the same application. Pick one that you suspect over-fetches (a rich detail view) and one that you suspect under-fetches (a feed or list). Compare the results. Notice whether the failure modes are screen-specific or whether they reflect a systemic API design choice.

**Examine real responses:** Use your browser's developer tools network tab (or a tool like Postman or Insomnia against any public API you have access to) to capture a real response and count its fields. The exercise of counting fields actually returned versus fields actually used is viscerally instructive in a way that reading about it is not.

**Bridge to Rung 2:** The next lesson begins the close study of GraphQL, starting with the syntax of a query. Before you go there, form a concrete mental question: you have a server with data, and a client that only needs part of it — what would it look like to write down exactly what you want? That is the question GraphQL's query syntax answers. Rung 2 will show you how to read and write a GraphQL query, a mutation, and a subscription, and how the response always mirrors the shape of the query. The fixed-menu diner gives way to a counter where you call out exactly what you need — and the next lesson is your first order.
