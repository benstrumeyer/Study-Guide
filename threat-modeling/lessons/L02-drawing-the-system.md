# Rung 2 — Drawing the System

> **Your threat model is only as good as your picture of the system**: a scoped data-flow diagram is the shared map that makes every threat-hunting conversation possible.

**Tier:** Beginner  ·  **Lesson handle:** A one-page data-flow diagram for one feature using only the four element types, with every trust boundary overlaid and a one-sentence note per boundary naming what is trusted on each side and the direction data crosses.

---

## Intuition

Think about two ways you could represent a city's transit system.

The first is a satellite photograph. It's accurate. You can see every rail tie, every patch of gravel, every overhead wire. What you cannot do is read it quickly — not when you're standing on a platform trying to figure out how to get from the financial district to the airport in under forty minutes. The photograph is a faithful representation of reality, but it is nearly useless as a navigational tool because it refuses to simplify.

The second is a subway map. Every line is smooth and straight. Stations that are physically a kilometer apart look equidistant from ones that are actually adjacent. Bodies of water are decorative gestures, not true coastlines. The map lies about geography constantly — and yet it is exactly what you need, because it shows the thing that matters: where can I go, how do I get there, and where do the lines connect?

A data-flow diagram is a subway map for your software. Its job is not to show deployment topology, container orchestration, or which engineers own which microservices. Its job is to show how data moves: where it starts, what transforms it, where it rests, and — most critically — where it crosses from one zone of trust into another.

Those crossings are the customs checkpoints. Picture an international airport. Your luggage leaves your hands at check-in (one zone), passes through the airline's baggage handling (another zone), crosses the international boundary where customs officers may inspect it (a third zone), and eventually lands in the destination country's baggage claim where you pick it up again (a fourth zone). At each crossing, a different party has authority over what happens. At each crossing, new rules apply. At each crossing, someone could interfere — mislabel a bag, insert contraband, swap tags. Nobody worries about tampering with the luggage while it's in your own home because you control that zone. The interesting problems all happen at the boundaries.

That is the mental model for this entire lesson. We are not drawing to be comprehensive. We are drawing to locate the boundaries — because that is where attackers live, and that is where your controls need to be.

---

## What's actually happening

### The four DFD element types

A data-flow diagram has exactly four kinds of things. Every threat model notation you'll encounter builds on these four, even when it invents new symbols. Learning them cleanly now means you can pick up any notation later without being confused.

**External entity.** An external entity is a person or system that is outside your control. Outside your control means you cannot dictate its behavior, you cannot see its source code, you cannot deploy changes to it, and you cannot assume it tells the truth. A user's browser is an external entity. A third-party payment processor is an external entity. Another team's API that you call but do not own is an external entity. Your own mobile app running on a user's phone is an external entity — you wrote the code, but once it's on someone's device, you no longer control the environment it runs in.

The test for whether something is an external entity is simple: if an attacker could take control of it and send you whatever they wanted, would you notice? If yes, it's external.

Draw external entities as rectangles (or, in some notations, doubled rectangles). Label them with a noun that names the actor or system.

**Process.** A process is your code doing something. A backend API service is a process. A serverless function is a process. A background job that runs nightly to expire tokens is a process. A queue worker that consumes messages is a process. The word "process" here doesn't mean an OS-level process — it means a unit of computation that transforms or routes data. You own it, you can inspect it, and you can change it.

Draw processes as circles or rounded rectangles. Label them with a verb phrase: "validate payment", "issue JWT", "export report".

**Data store.** A data store is where data rests when it's not moving. A relational database is a data store. A Redis cache is a data store. A message queue is a data store (data sitting in the queue waiting to be consumed). An S3 bucket is a data store. A local file your application writes to disk is a data store. The key property is persistence — even briefly — rather than the technology.

Draw data stores as two parallel horizontal lines (open-ended rectangle, like a barrel viewed from the front). Label them with a noun: "user accounts DB", "session cache", "audit log".

```json
// A realistic row in the reset-tokens data store from the password-reset feature
{
  "resetToken": "8f14e45fceea167a5a36dedd4bde2ec5",
  "userId": "u_8841",
  "issuedAt": "2026-08-07T18:00:00Z",
  "expiresAt": "2026-08-07T18:15:00Z",
  "used": false
}
```
*The shape of what actually sits in a data store — this is what "reset tokens table" means concretely.*

**Data flow.** A data flow is data moving between any two of the above elements. It's the arrow connecting them. An HTTP request from a browser to your API is a data flow. Your API querying the database is a data flow. A webhook notification arriving from a third-party service is a data flow. The arrow's direction tells you which way the data moves.

Important: label the arrow. Don't just draw lines. "POST /login with credentials", "JWT", "SQL query + params", "query result rows" — these labels are where a lot of threat-thinking happens. When you label a flow "user password (plaintext)", you've already surfaced a finding before you've formally run any analysis.

Those four types are all there is. External entities, processes, data stores, data flows. Every threat-modeling diagram in this guide will use exactly these four elements.

### Modeling the system as designed, not the org chart or deployment topology

Here is the mistake nearly every first-time modeler makes: they draw what they can see rather than what matters.

What you can see includes: the Kubernetes pods and how they're networked together; the teams that own each service; the infrastructure diagram from the architecture review; the AWS VPC layout.

What matters for threat modeling is different: who sends what data to whom, what transforms it, and where it rests.

The deployment topology is not irrelevant — it becomes relevant when you think about network-level threats at rung seven or eight. But at this stage, drawing containers and pods will drown the diagram in operational detail while obscuring the question you actually need to answer: at which seams does data leave a zone where you trust it and enter a zone where you don't?

An org chart is even more misleading. Team A owns services X, Y, and Z — but services X and Y might handle only internal administrative data while Z handles payment information that crosses into a card network. The org chart treats X, Y, and Z as equivalent. Your DFD will show immediately that Z is categorically different.

So when you sit down to draw: ignore infrastructure. Ignore ownership. Ask only: where does data come from, what code touches it, where does it go, and where does it rest? That's the diagram.

### Scoping — feature-sized, not company-sized

The second mistake is scope inflation. You're asked to threat-model the "checkout flow" and you end up drawing the entire e-commerce platform, including the recommendation engine, the warehouse fulfillment system, and the customer support portal.

A diagram that won't fit on a page will not be read, reasoned about, or maintained. It will be filed and forgotten. The purpose of drawing is to create a shared artifact that a small group of people can argue over in real time, pointing at specific elements and flows. That requires it to be readable at a glance.

The rule is: one feature, fits on one page. If you're modeling "user password reset," your diagram should contain: the user's email client or browser, your API endpoint that receives the reset request, your email delivery service, the token store, the user accounts database, and the flows between them. That's it. The search feature doesn't belong here. The billing service doesn't belong here unless the reset flow touches it, which it shouldn't.

Scope is also honest. When you intentionally leave something out of a model's scope, you write that down. "This model covers the password reset flow only; it does not cover session invalidation on other devices after a reset, which should be modeled separately." That sentence is doing real work — it prevents people from assuming the model covers things it doesn't, and it flags a follow-on modeling task.

If a single feature is genuinely too large, decompose it. "Checkout" becomes "add to cart," "enter payment information," and "process payment and confirm." Model each piece separately if needed. Correctness matters more than comprehensiveness in a single diagram.

### Trust boundaries as the high-value overlay

Once you have the four-element diagram drawn, you overlay the trust boundaries. This is the layer that turns a pretty picture into a security instrument.

A trust boundary is a line you draw across the diagram marking where data or control crosses from one zone of trust into another. "Zone of trust" means: the collection of things controlled by the same party, running in the same security context, operating under the same authority.

Here are the canonical trust boundaries you will encounter in nearly every web application:

**Browser to server.** The user's browser is outside your control. The server is inside your control. Every HTTP request the browser sends crosses this boundary. This is the original attacker-controlled input — someone hostile can fire any request they want at your server, with any headers, any body, any cookies. The server should never trust the browser unconditionally. Controls that belong at this boundary: authentication, input validation, CSRF protection, rate limiting.

**Service to external API.** When your backend calls a third-party API — a payment processor, an SMS gateway, an identity provider — data flows out of your zone and into theirs, and responses flow back. The response from that API is attacker-influenced the moment you consider what happens if that third party is compromised, or if someone can manipulate DNS, or if the API returns malformed data. This boundary is frequently under-protected because engineers feel that an API they chose is "trusted." The question is not whether you chose them. The question is whether you validate what comes back.

**Application to database.** Your application code talking to its own database crosses a trust boundary, though it's subtler. The database is often implicitly trusted — it's "ours" — but the data in it came from somewhere. A user injected a malicious payload three months ago and it's sitting in a row in that table. Your process is about to read it back out and do something with it. The flow from the database to the process carries attacker-influenced data. This boundary matters primarily for injection vulnerabilities and for the question of which processes get read vs. write vs. admin-level access to the store.

**Service to service.** In microservice architectures, services call each other. An internal call from Service A to Service B crosses a trust boundary even though both are "internal." If Service A is compromised, can it make Service B do anything it wants? If so, you have no meaningful internal boundary — you have one large zone that fails together. Meaningful boundaries here mean: Service B authenticates the caller, not just trusts the network.

**Privilege change within a single process.** This one surprises people. A single process can cross a trust boundary internally — when it escalates from a low-privileged operation to a privileged one. Reading from a config file is low-privilege. Using the contents of that config file to run a shell command is a privilege escalation. The trust boundary is the line between "data I read" and "code I execute" or "commands I run." This is the family of vulnerabilities behind injection attacks.

Mark each trust boundary on the diagram as a dashed line. Label it. The label should name what each side represents: "browser (attacker-controlled) | server (owned)". That label is a tiny decision — you've declared what you trust on each side, which is exactly what you'll challenge when you run STRIDE on the flows that cross it.

### Why threats cluster on boundary-crossing flows

Here is the key insight this lesson is building toward, and it's worth stating plainly before you proceed to the workflow.

When you look at the history of real-world exploits — SQL injection, cross-site scripting, broken authentication, server-side request forgery, insecure deserialization — nearly all of them have the same anatomy: data under attacker influence crossed a trust boundary and was not adequately validated or handled by the receiving side.

SQL injection: attacker-controlled input from the browser crosses the browser-to-server boundary, then crosses the application-to-database boundary embedded in a query without proper separation of code from data.

Cross-site scripting: attacker-controlled content crosses the browser-to-server boundary, gets stored, and then crosses the server-to-browser boundary later and executes in a victim's browser.

Broken authentication: a request crosses the browser-to-server boundary claiming to be from a legitimate user. The server fails to verify the claim. The attacker has crossed a boundary without real credentials.

Server-side request forgery: an attacker sends a URL to your server. Your server, behind the firewall, fetches that URL. Now the attacker has leveraged a boundary crossing — server is more trusted than browser — to reach internal resources the attacker could never directly contact.

This is not coincidence. Boundaries are the places where data changes hands, where assumptions about the data's source shift, where the receiving side may not know what the sending side knew. They are structurally the most dangerous places in any system.

This is why you overlay the boundaries before you hunt for threats. The boundaries are your checklist. Every arrow that crosses a boundary is a candidate for scrutiny. Not every crossing will have a live threat, but every interesting threat will involve a crossing.

---

## The workflow (copy this)

This seven-step process takes about thirty to sixty minutes for a typical feature the first time you do it, and ten to twenty minutes once you've done a few dozen.

**Step 1: Pick the feature and write a one-line scope statement.**

Name the feature. Write exactly one sentence that says what it includes and, if there are obvious adjacent things that might get dragged in, what it explicitly excludes. Example: "This model covers the password reset flow: requesting a reset, receiving the email, using the link to set a new password. It excludes session invalidation and notification preferences."

Post this at the top of the diagram. When the conversation drifts during review, point at the scope statement.

**Step 2: List every external entity that touches this feature.**

Ask: who or what sends data into this feature, or receives data from it, that is outside my control? Write them down as a list before drawing anything. Common answers: end-user browser, mobile app, third-party OAuth provider, external webhook sender, email delivery service, admin dashboard (if operated by a different team or context), another team's API.

Don't argue yet about whether something is "inside" or "outside." If you're uncertain, put it on the external entity list. You can always demote it later. The cost of missing an external entity is much higher than the cost of including an extra one.

**Step 3: List your processes.**

What code runs as part of this feature? List the services, functions, or jobs that transform or route data. Don't list every microservice in your platform — list only the ones that participate in this feature's data flows. Typical answers for a password reset: reset-request API endpoint, token-generation logic, email dispatch job or function, token-validation endpoint, password-update logic.

If two of these run in the same service and under the same security context, you can represent them as one process in the diagram with sub-labels, or as two circles connected by an internal flow. Either is fine. Keep readability in mind.

**Step 4: List your data stores.**

Where does data rest during this feature's execution? Be specific about what data and what store: user accounts table in the primary relational DB, reset tokens table (same DB or separate?), rate-limit counters in Redis, email delivery queue. Every persistence point is a data store.

Also ask: does this feature read from any store that was written to by a different part of the system? If your reset flow reads user records that were written by the registration flow, that data store is shared and the data in it reflects attacker choices made during registration.

**Step 5: Draw the flows.**

Connect the elements with labeled arrows. The label on the arrow answers: what data specifically is moving, in which direction? At minimum, label the noun (token, credentials, reset link, query result). Where relevant, add context: "reset token (plaintext, in URL query param)" is a much more useful label than "token," because you've already surfaced an information-exposure question.

Don't draw bidirectional arrows yet. Separate each direction into its own arrow. "Request" and "response" are two different flows with different data and different trust properties.

Check: can you trace a complete path from an external entity through your processes to data stores and back? If a path is missing, you're missing an element or a flow.

**Step 6: Overlay the trust boundaries.**

Draw dashed lines across the diagram, grouping elements by zone of trust. Label each line with a note on what each side represents. A typical diagram for a web feature will have two to four boundaries.

Now write a boundary table — a separate short table listing each boundary, what's trusted on each side, which flows cross it, and the direction of crossing. This table becomes your primary checklist in the next rung when you run STRIDE.

Check: is there any flow that crosses a boundary without you noticing? If yes, add a boundary line or reclassify one of the elements. There should be no surprise crossings.

**Step 7: Sanity check — does it fit on a page?**

Print it or zoom out. Can you see the whole thing without scrolling? Can someone unfamiliar with the feature orient themselves in sixty seconds? Can you point at any element and someone else immediately understands what it represents?

If no to any of these: cut scope, merge closely related processes that add no analytical value by being separate, or split the feature into two models. A model that no one reads has zero security value.

---

## Produce the artifact

Below is a template you can fill in. The ASCII art is deliberately rough — the diagram's value is in what it represents, not in its visual polish. Draw it in whatever tool your team uses (a whiteboard, a text file, a diagramming tool) and convert it into a shared, living document.

```
SCOPE: <feature name> — <one-sentence scope>
EXCLUDES: <what you are explicitly not covering>

=== DATA-FLOW DIAGRAM ===

  [ Browser / User ]          [ Email Client ]
        |                           ^
        | POST /reset-request       | reset link (URL + token)
        v                           |
  - - - - - - - BOUNDARY A: internet / server - - - - - - -
        |                           |
        v                           |
  ( Reset Request          )   ( Email Dispatch    )
  ( Handler                )   ( Service           )
        |                           ^
        | INSERT reset token        | token + email address
        v                           |
  = = = user_tokens table = = = = = = = = = = = = =
        ^
        | SELECT user by email
  = = = users table = = = = = = = = = = = = = = = =

  - - - - - - - BOUNDARY B: server app / database - - - - -

        (continued: token validation, password update paths)

  [ Browser / User ]
        |
        | POST /reset-confirm (token + new_password)
        v
  - - - - - - - BOUNDARY A (again) - - - - - - - - - - - -
        |
        v
  ( Token Validation       )
  ( Handler                )
        |                         \
        | validate token           \ SELECT token record
        v                           v
  = = = user_tokens table = = = = = = = = = (BOUNDARY B again)
        |
        v
  ( Password Update        )
        |
        | UPDATE users SET password_hash = ?
        v
  = = = users table = = = = = = = = = = = =


LEGEND:
  [ X ]     External entity
  ( X )     Process
  = X =     Data store
  -->       Data flow (label with: what data, which protocol/method)
  - - -     Trust boundary
```

```
=== TRUST BOUNDARY TABLE ===

| Boundary | Left side (trusted as...)         | Right side (trusted as...)        | Flows that cross it                          | Direction     |
|----------|-----------------------------------|-----------------------------------|----------------------------------------------|---------------|
| A        | Internet / attacker-controlled    | Server / owned by us              | Reset request, token validation request      | Inbound       |
|          |                                   |                                   | Reset link email, HTTP response              | Outbound      |
| B        | Application process (our code)    | Database (stores attacker data)   | SQL queries (INSERT, SELECT, UPDATE)         | Outbound      |
|          |                                   |                                   | Query result rows (may carry attacker input) | Inbound       |
| C        | Server application                | Third-party email delivery API    | Email send request (to, subject, body, link) | Outbound      |
|          |                                   |                                   | Delivery status / error response             | Inbound       |

One-sentence note per boundary:
- Boundary A: The internet side is fully attacker-controlled; the server must authenticate, rate-limit, and validate all inbound data.
- Boundary B: The database holds data written partly by user-controlled inputs; reads from it carry attacker influence back into application logic.
- Boundary C: The email delivery API is a third party we trust to send but not to forge; its responses should be validated before acting on them.
```

This is the artifact you hand to the next conversation, design review, or threat-modeling session. Every analysis from rung 3 onward uses this as its starting point.

---

## Pitfalls

**Pitfall 1: Drawing the whole architecture instead of one feature.**
The tell: your diagram has more than a dozen elements, covers multiple distinct user journeys, and includes services that don't directly handle the data flows for your chosen feature.
Fix: pick the smallest meaningful slice of the system that produces user-visible value on its own. Write the scope statement first, before drawing anything. Use it as a filter: if an element is not reachable by tracing data flows from the feature's entry point, leave it out.

**Pitfall 2: Drawing deployment topology instead of data flows.**
The tell: your diagram has VPCs, availability zones, load balancers, and container images but no labels on the arrows and no sense of what data is actually flowing where.
Fix: start with a blank page and ask only the data questions — where does the data come from, what code touches it, where does it go, where does it rest? Infrastructure details can be added as annotations if they're relevant to a specific trust boundary, but they should never be the skeleton of the diagram.

**Pitfall 3: Forgetting internal boundaries.**
The tell: you've drawn the browser-to-server boundary and stopped, treating everything behind the server as a single trusted zone.
Fix: after drawing the obvious external boundary, ask explicitly: "If an attacker compromised Service A in this diagram, what could they make Service B do?" If the answer is "anything," you're missing a boundary. Ask the same question about the application-to-database relationship: "If attacker-controlled data is in the database, what happens when we read it back out?"

**Pitfall 4: Treating a trust boundary as a wall rather than a checkpoint.**
The tell: you draw the boundary and write "firewall here" or "auth here" and consider the boundary handled.
Fix: a boundary is not a control — it's the location where controls need to be applied. Writing "auth here" is a reminder that auth needs to happen, not evidence that it does. The controls themselves get documented in the threat-to-mitigation work at rungs 5 through 7. For now, the boundary is a marker, and you label it with what's trusted on each side, not with what you hope will protect it.

**Pitfall 5: Omitting the boundary overlay entirely.**
The tell: you have a complete four-element data-flow diagram but no dashed lines and no boundary table. The diagram shows what the system does but gives no guidance on where to focus.
Fix: treat the boundary overlay as mandatory, not optional. A DFD without trust boundaries is a system description. A DFD with trust boundaries is a threat model input. Do not finish step 6 of the workflow until every trust-boundary-crossing flow is labeled and tabulated.

**Pitfall 6: Over-detailing one corner while leaving others vague.**
The tell: the payment processing corner of your diagram has ten elements and twelve flows with detailed labels, while "user authentication" is a single box with unlabeled arrows.
Fix: aim for consistent granularity across the whole diagram. If the auth subsystem is relevant to this feature, detail it enough to be useful. If it genuinely doesn't participate in this feature's scope, cut it. Uneven detail hides assumptions — the under-specified corner is usually where something important is being glossed over.

---

## Terms used

- **Data-flow diagram (DFD):** A simple picture of how data moves through a system, built from four element types, used as the shared notation of threat modeling.

- **External entity:** A DFD element representing a person or system outside your control — such as a user's browser or a third-party API — whose behavior you cannot constrain.

- **Process:** A DFD element representing your code that does something: a service, function, job, or any computation that transforms or routes data.

- **Data store:** A DFD element representing where data rests, such as a database, cache, file, queue, or any persistence point.

- **Data flow:** A DFD element representing data moving between other elements, drawn as a labeled arrow indicating what data moves and in which direction.

- **Trust boundary:** A line marking where data or control crosses from one zone of trust into another; the location where nearly every interesting threat lives and where controls need to be placed.

- **Zone of control:** A region of a system under one party's trust or authority; trust boundaries separate zones of control from one another.

- **Attacker-controlled:** Any data or behavior an adversary can influence, including everything that crosses an inbound trust boundary regardless of what UI constraints the attacker has bypassed.

- **Scope (of a model):** The deliberate limits of what a threat model covers — which feature, which surfaces, which adversaries, which time horizon — along with an explicit statement of what it excludes.

---

## Going deeper

**Read:**
The Microsoft Threat Modeling Tool documentation describes a notation for DFDs that is consistent with what this lesson teaches, using the same four element types with a specific visual language. Reading it will give you a concrete reference implementation to compare against your own diagrams.

Adam Shostack's writing on threat modeling, and the documentation accompanying the Threat Modeling Manifesto, both describe the DFD as the recommended starting artifact, with explanations of why other representations (deployment diagrams, architecture diagrams) fail to surface the right questions.

**Practice:**
Take a second feature from the same system you just modeled — ideally one that shares a data store with your first model — and draw its DFD separately. Notice which trust boundaries appear in both models. Notice which data stores are shared. This overlap is where inter-feature threats live: a weakness in how one feature writes to a shared store can be exploited by a different feature's read path.

After that, take an existing system you know well and draw the DFD without looking at any documentation. Then compare it to what you know the system actually does. The gaps between your mental model and the real diagram are your risk inventory.

**Bridge to Rung 3:**
You now have a labeled data-flow diagram with trust boundaries overlaid and a boundary table. That table is the exact input STRIDE needs. Rung 3 takes each element type in your diagram and applies the six STRIDE categories — Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege — as prompts to generate concrete attacker-action threats. The diagram you just drew is not background work; it is the artifact rung 3 operates on. Every boundary-crossing flow in your table becomes a row in a threat list. That's the next step.
