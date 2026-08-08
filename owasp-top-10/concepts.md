# OWASP Top 10 in Practice — Shipping the Fix: The Route Up

The OWASP Top 10 is the closest thing the industry has to a shared map of where breaches actually come from, but most developers meet it as a compliance checklist rather than a way of seeing. This ladder rebuilds it as a skill: learning to read your own code the way an attacker reads it, recognize the handful of dangerous patterns that recur across every language and framework, and ship remediations that close the class of bug rather than the single instance. Each rung depends on the one beneath it — the attacker's mindset (rung 2) underlies every specific flaw; reading a diff (rung 8) requires having internalized the flaws themselves (rungs 3–7); designing classes out of existence (rung 10) is only possible once you know the canonical fix for each (rung 9). Work the handle on each rung before climbing.

---

## 1. [Beginner] Naming the Flaws

**Cluster: The vocabulary of vulnerability and what untrusted input is.**

Before you can fix anything, you need names for the things that go wrong and a feel for the one boundary every flaw crosses: the line between data the server produced itself and data that arrived from the outside world. Injection is untrusted data changing the *meaning* of a command rather than serving as a value within it. Cross-site scripting (XSS) is attacker-controlled script executing in another user's browser, in that user's session. Broken access control is performing an action or reading data you should not be permitted to. These are not exotic — they are the consistent leaders in breach data year after year, precisely because they are easy to introduce and easy to overlook. The unifying idea is that "user input" is far larger than a text box: it is every query-string parameter, header, cookie, request-body field, uploaded filename, and webhook payload — anything the request carries.

Getting the vocabulary right early pays off because the rest of the ladder is variations on a theme. Almost every flaw is some version of "untrusted data reached a place where it was treated as more than data." Injection treats it as code; XSS treats it as markup; access control treats a user-supplied identifier as proof of permission; SSRF treats a user-supplied URL as a trusted destination. Naming the flaws is the first step toward seeing that they rhyme.

**Handle:** Take one feature you have built and write a one-page glossary: list every place untrusted data enters (the sources), and for each, name which vulnerability class would result if that data reached the wrong place. Define injection, XSS, and broken access control in your own words with a concrete one-sentence example of each.

---

## 2. [Beginner] The Attacker's Mindset

**Cluster: Trust boundaries, client-vs-server trust, and authn vs authz.**

Security competence begins as a habit of mind: looking at any feature and asking "what could someone make this do that I did not intend?" The attacker controls the entire request — every byte of it. Hidden form fields, disabled buttons, JavaScript validation, dropdown menus that only offer three options: all of these are suggestions the client is free to ignore. The single most common root cause behind broken features is trusting something the client sent as if the server had produced it. From this follows the cardinal rule: client-side checks are for user experience; the server must independently re-verify everything that matters. You also need two distinctions kept rigorously separate — authentication (proving who you are) and authorization (what that identity is permitted to do) — because conflating them is itself a vulnerability pattern.

The practical tool of this mindset is the trust boundary: the seam where data or control crosses from untrusted to trusted. Drawing these boundaries on a feature turns vague unease into a concrete checklist. Every arrow that crosses from "user can control this" into "the server acts on this" is a place a control must exist. This is the lens you will apply to every specific flaw on the ladder above — injection, XSS, access control, and SSRF are all just trust boundaries with a missing or wrong control.

**Handle:** Pick one feature and draw its trust boundaries: a simple diagram or list showing every point where data crosses from user-controlled to server-trusted. For each crossing, write what the feature currently trusts and what it should re-verify server-side. Identify at least one client-side check that an attacker could simply skip.

---

## 3. [Novice] Injection — SQL and Friends

**Cluster: Why concatenation is the bug and parameterization is the structural fix.**

Injection happens when untrusted data is woven into a command — a SQL statement, a shell invocation, a NoSQL query object, an LDAP filter, a template — in a way that lets the data change the command's structure rather than just supply a value. The textbook case is SQL: build a query by concatenating a username into a string and an attacker supplies `' OR '1'='1` or a trailing `; DROP TABLE`, and their data becomes new syntax the database faithfully executes. The structural fix is parameterized queries (prepared statements): the query template with placeholders is sent to the database separately from the values, so the values can never be parsed as code. This is categorical, not heuristic — done correctly, the input is incapable of becoming syntax, which is why parameterization beats escaping. Escaping and allow-list validation still matter as defense in depth and for cases parameters cannot cover (like dynamic column names), but they are the second line.

The reason injection earns an early rung is that the same shape recurs everywhere: command injection (user data in a shell string), NoSQL injection (a request body deserialized straight into a query object, letting an attacker inject operators), ORM raw-query escape hatches, and server-side template injection. Once you see "data concatenated into a command interpreter" as a single pattern, you can find it in any language. The fix always has the same spirit: keep data on a separate channel from code, and never let the interpreter parse user input as instructions.

```mermaid
flowchart TD
    A["Username input: ' OR '1'='1"] --> B{"How is the query built?"}
    B -->|"Concatenated string"| C["SQL string: SELECT * FROM users WHERE name='' OR '1'='1'"]
    C --> D["Database parses attacker text as SQL syntax"]
    D --> E["All rows returned, injection succeeds"]
    B -->|"Parameterized query"| F["Query template sent separately from value"]
    F --> G["Database binds value as data, not syntax"]
    G --> H["Only the exact-match row is returned"]
```
*Concatenation lets attacker data become syntax; parameterization keeps it a value no matter what it contains.*

**Handle:** Take one vulnerable concatenated query (write a realistic one if you do not have it handy) and rewrite it as a parameterized query. Then write a short note identifying two other interpreters in your stack (shell, NoSQL, template engine, etc.) where the same "data becomes code" pattern could occur, and how you would keep data and code on separate channels in each.

---

## 4. [Novice] XSS — The Three Faces and CSP

**Cluster: Stored / reflected / DOM XSS, contextual output encoding, and Content-Security-Policy.**

Cross-site scripting is injection's browser-side cousin: untrusted data ends up in a page where the browser interprets it as markup or script and runs it in the victim's session. The three faces differ in where the payload lives. Reflected XSS bounces a payload straight back in the response (a search term echoed unescaped). Stored XSS persists the payload (a comment containing a script tag) so it fires for everyone who views it. DOM-based XSS never touches the server's HTML at all — client-side JavaScript reads an untrusted source (the URL fragment, say) and writes it to a dangerous sink (`innerHTML`, `document.write`) in the browser. The primary fix is contextual output encoding: data destined for HTML body, an HTML attribute, a JavaScript string, a URL, or a CSS context each require different encoding, and getting the context wrong reintroduces the hole. Modern frameworks auto-escape in templates by default, which is why XSS often hides behind the deliberate escape hatches — `dangerouslySetInnerHTML`, `v-html`, raw `innerHTML`, trust-bypass APIs.

```mermaid
flowchart TD
    A["Untrusted data enters the app"] --> B{"Where does the payload live?"}
    B -->|"Reflected"| C["Echoed straight back in the response<br/>e.g. search term in results page"]
    B -->|"Stored"| D["Persisted server-side<br/>e.g. comment with a script tag"]
    B -->|"DOM-based"| E["Client JS reads an untrusted source<br/>e.g. the URL fragment"]
    C --> F["Browser renders it as markup/script"]
    D --> F
    E --> G["Client JS writes it to a dangerous sink<br/>e.g. innerHTML"]
    G --> F
    F --> H["Script executes in the victim's session"]
```
*The three faces differ only in where the payload lives before it reaches a rendering sink.*

Content-Security-Policy is the second layer. A well-constructed CSP restricts where scripts may load from and can forbid inline script, so that even if a payload slips through, the browser refuses to execute it. CSP is genuinely valuable but it is a blast-radius reducer, not a primary control — a policy riddled with `unsafe-inline` buys little, and CSP does nothing for the data exfiltration an injected script might still manage within policy. The discipline is: encode for the output context first, then add CSP as defense in depth.

**Handle:** For one user-supplied value that gets rendered, document which of the three XSS types could apply and which output contexts it flows into, then show the correct encoding for each context (or the framework default that handles it and the escape hatch that would break it). Separately, write a starter Content-Security-Policy for one page and explain in two sentences what each directive buys and what it does not.

---

## 5. [Intermediate] Broken Access Control and IDOR

**Cluster: Per-object authorization, IDOR, function-level checks, mass assignment, default-deny.**

Broken access control is consistently the highest-impact category because it is invisible to the casual eye: the code works perfectly for the legitimate user and silently works for the illegitimate one too. The classic instance is IDOR (insecure direct object reference): an endpoint like `/orders/123` that returns the order without checking whether the requesting user actually owns order 123, so changing the number walks through everyone's data. Its siblings are missing function-level access control (a normal user calling an admin-only endpoint that simply was not protected), and mass assignment (binding a request body straight onto a model so an attacker can set `isAdmin: true` on a field the form never showed). The throughline is that authorization must be enforced on the server, on every request, at the level of the specific object or action — the question is always "may *this* authenticated principal perform *this* action on *this* resource?" and the default answer must be no.

What makes this rung depend on the attacker's mindset is that access control cannot live in the UI. Hiding the admin button, omitting the link, or relying on "they would have to guess the ID" are not controls — an attacker reads the API directly and enumerates IDs trivially. Nor is possession of a URL proof of permission. The robust pattern is centralized, default-deny authorization checked against resource ownership or role at the point of every data access, ideally in one place the whole codebase routes through rather than scattered `if` checks that someone will forget on the next endpoint.

**Handle:** Audit one resource's route table (or write one out): for every endpoint, state who should be allowed and whether the code currently enforces an *object-level* ownership/role check on the server. Flag every endpoint relying on UI hiding, unguessable IDs, or client trust. Then write the corrected authorization check for one IDOR-vulnerable endpoint and one mass-assignment fix (an explicit allow-list of bindable fields).

---

## 6. [Intermediate] SSRF — Server-Side Request Forgery

**Cluster: User-supplied URLs, the metadata/internal-network prize, and allow-list validation of resolved IPs.**

SSRF turns your server into the attacker's proxy. Any feature where the server fetches a URL the user provided — a webhook callback, an image or avatar proxy, a "import from URL" button, a link-preview unfurler, a PDF or screenshot renderer — is a candidate. The danger is that the server sits inside a trusted network the attacker cannot reach directly. By supplying an internal URL, the attacker borrows the server's network position to hit the cloud metadata endpoint (often a path to credentials), internal admin panels, databases, or the loopback interface. The naive defense — blocklisting "internal-looking" addresses — fails against a long list of evasions: DNS rebinding (a hostname that resolves to a public IP at check time and an internal one at fetch time), HTTP redirects to an internal target, IPv6 and IPv4-mapped addresses, decimal or octal IP encodings, and `0.0.0.0`. The robust approach inverts it: validate against an allow-list of permitted destinations, resolve the hostname and validate the *resolved IP* (not just the string), disable redirect following or re-validate each hop, and treat the response body as untrusted (do not reflect it back).

```mermaid
sequenceDiagram
    participant Attacker
    participant App as App Server
    participant Meta as Cloud Metadata Endpoint

    Attacker->>App: Submit webhook URL = http://169.254.169.254/latest/meta-data/
    App->>Meta: Server fetches the URL on the attacker's behalf
    Meta-->>App: Returns internal credentials
    App-->>Attacker: Response body reflects the internal data
```
*The server's trusted network position becomes the attacker's proxy.*

SSRF rewards the trust-boundary thinking from rung 2 directly: the user-supplied URL is untrusted data, and "the server makes an outbound request" is the sink. Because evasions are endless, the strongest postures push the control below the application — an egress proxy or network policy that only permits the specific outbound hosts the feature legitimately needs, so even a perfect application-layer bypass hits a wall at the network. This sets up the architectural thinking on rung 10.

**Handle:** Take one URL-fetching feature (real or hypothetical) and harden it end to end: write the allow-list of permitted destinations, the resolve-then-validate-IP step, the redirect-handling decision, and the response-handling rule. Then list three evasion techniques your control defeats and one residual risk it does not, and name the network-layer control that would close it.

---

## 7. [Advanced] Deserialization, Misconfiguration, and Cryptographic Failures

**Cluster: Three quieter classes — RCE via deserialization, the configuration attack surface, and getting crypto primitives right.**

This rung gathers three categories that cause major breaches but get less classroom time. Insecure deserialization: deserializing untrusted bytes with a native object format (Java serialization, .NET `BinaryFormatter`, Python `pickle`, Ruby Marshal, PHP `unserialize`) can let an attacker construct a "gadget chain" out of classes already on your path that, on deserialization, executes code — turning a data payload into remote code execution. The remedy is to never deserialize untrusted input into live objects: use data-only formats (JSON, and even then with schema validation) and treat the parsed result as untrusted. Security misconfiguration: the unglamorous, high-frequency category — default or unchanged credentials, verbose error pages that leak stack traces and internal paths, directory listing left on, overly permissive CORS (especially `Access-Control-Allow-Origin: *` paired with credentials), missing security headers, debug modes in production, and unpatched components. Cryptographic failures: storing secrets reversibly or in plaintext, using fast general-purpose hashes for passwords (which must use a deliberately slow, salted password-hashing function), hardcoded keys in source, weak or legacy algorithms, and predictable randomness for tokens.

The connective tissue is that all three are about defaults and primitives rather than clever exploits. You do not out-think a gadget chain; you avoid the dangerous deserializer entirely. You do not invent a hash; you reach for the established password-hashing primitive and let it do the salting and work-factor tuning. You do not hand-roll CORS; you understand exactly which origins need access and why credentialed wildcard is forbidden. Because the specifics — which algorithm, which header, which library default — shift over time and across stacks, the skill is knowing the *category* of correct answer and verifying the current particulars against authoritative documentation rather than memory.

**Handle:** Produce a one-page hardening checklist covering all three: (1) one deserialization decision — where untrusted data is parsed and how you keep it data-only with validation; (2) a misconfiguration sweep of at least six items (credentials, error verbosity, CORS, headers, debug flags, dependency freshness) with the safe setting for each; (3) a crypto-primitives table naming the right *category* of tool for password storage, secret storage, and token generation — qualitative, citing that exact algorithms/params must be verified against current docs.

---

## 8. [Advanced] Reading a Diff Like an Attacker

**Cluster: Source-to-sink data-flow review, sink/source families, and writing the security review comment.**

This is the rung where the separate flaws fuse into a single reviewing skill. A security-focused code review is not line-by-line correctness checking; it is data-flow analysis done by eye. You identify the sources — every place untrusted data enters the changed code (request params, bodies, headers, cookies, uploaded files, external API responses, database rows that originally came from users) — and the sinks — the dangerous operations where that data could do harm (SQL/command execution, HTML rendering, deserialization, filesystem paths, outbound URL fetches, redirects, reflection). Then for each source you trace whether it can reach a sink, and if so, whether a correct control sits on the path. Every vulnerability class from rungs 3–7 is just a specific source/sink pairing with a missing control: untrusted string → query execution is SQLi; untrusted string → HTML is XSS; untrusted ID → data access without ownership check is IDOR; untrusted URL → outbound request is SSRF.

```mermaid
flowchart TD
    S["Source: request param, header, cookie, body field"] --> T{"Can it reach a sink?"}
    T -->|"Query execution"| V1["SQL injection"]
    T -->|"HTML output"| V2["XSS"]
    T -->|"Data access, no ownership check"| V3["IDOR"]
    T -->|"Outbound URL fetch"| V4["SSRF"]
    V1 --> R{"Is a correct control on the path?"}
    V2 --> R
    V3 --> R
    V4 --> R
    R -->|"Yes"| Safe["Safe, mark reviewed"]
    R -->|"No"| Unsafe["Unsafe, write the review comment"]
```
*Every finding is the same trace repeated: follow the source, name the sink, check for the control.*

The deliverable of the skill is a review comment that is actionable rather than vague. "This looks unsafe" helps no one. A good comment names the vulnerability class, sketches the concrete exploit ("an attacker sets `sort` to a SQL fragment and dumps the users table"), and states the specific remediation that should ship in *this* PR. Reviewing this way is also how you find the bugs that slip past automated scanners, because you are reasoning about intent and trust, not matching patterns. The trust-boundary lens from rung 2 is what makes this tractable: you are looking for arrows crossing from untrusted to trusted with nothing guarding the seam.

**Handle:** Take a real diff (yours or an open-source PR) and perform a written source-to-sink review: list the sources introduced or touched, the sinks they can reach, and for each path mark safe/unsafe with the controlling check (or the missing one). For at least one unsafe path, write the actual review comment — vulnerability class, concrete exploit, and the specific fix to ship in that PR.

---

## 9. [Expert] Remediation Patterns and Defense in Depth

**Cluster: The canonical fix per class, structural vs compensating controls, and verifying the fix with a test.**

At this rung you stop fixing instances and start fixing classes, and you learn to tell a control that *eliminates* a vulnerability from one that merely *reduces* its likelihood. Each family has a canonical remediation: injection → parameterized queries (structural) with input validation as defense in depth; XSS → contextual output encoding (structural) plus CSP (compensating); broken access control → centralized, default-deny, object-level authorization (structural) over scattered checks; SSRF → allow-list validation of resolved IPs plus network egress controls (the latter structural at the infrastructure layer); deserialization → data-only formats with schema validation (structural) over hardening a native deserializer; cryptographic failures → established slow password hashing and managed secret storage. The structural-vs-compensating distinction is the expert's discriminator: a structural control makes the bug impossible by construction; a compensating control assumes the bug might exist and limits the damage. You want structural controls at the core and compensating controls layered around them, so that a single bypass is contained rather than catastrophic — that is what defense in depth actually means, as opposed to piling on redundant filters of the same weak kind.

The other half of expertise is proof. A fix you cannot demonstrate is a hope. The discipline is to write a test that reproduces the exploit first — a request that *does* read another user's order, *does* inject the SQL fragment, *does* reach the internal URL — confirm it succeeds against the vulnerable code, then apply the remediation and watch the same test fail to exploit. This converts "I think this is fixed" into "here is the test that would catch a regression," which is the only form of done that survives the next refactor.

**Handle:** Build a remediation reference table for the classes you have studied: for each, the canonical fix, whether it is structural or compensating, the defense-in-depth layer you would add, and the residual risk that remains after the fix. Then take one specific vulnerability and write the verification: an exploit test that passes against the broken code and fails against the fixed code, plus a sentence on what regression it now guards.

---

## 10. [Master] Designing Vulnerability Classes Out of Existence

**Cluster: Secure-by-default architecture, guardrails in CI, and threat modeling that prioritizes by exploitability.**

The master treats security as a property of the system's design rather than a checklist applied after the code is written. The goal is to make whole vulnerability classes structurally impossible — or at least to make the unsafe path the awkward one that an engineer has to fight the tooling to take. Injection disappears when the only ergonomic data-access path is a query builder or ORM that parameterizes by default and raw concatenation requires a conspicuous, lint-flagged escape hatch. XSS shrinks to near-zero when every template auto-escapes and the bypass APIs are caught by a linter and a tight CSP. Broken access control becomes hard to introduce when every request must pass through one centralized authorization layer that defaults to deny, rather than relying on each engineer to remember a check. SSRF becomes structurally impossible when outbound traffic from the relevant service can only leave through an egress proxy that allow-lists destinations. Hardcoded secrets become a deploy-time failure when a secret scanner blocks the commit and runtime config comes from a managed secret store. The pattern is always the same: move the control from "every engineer must remember" to "the platform enforces."

The complementary skill is process: secure defaults are reinforced by guardrails in the pipeline — SAST and dependency/vulnerability scanning in CI, security tests in the suite, and a lightweight threat-modeling review on new features that asks, before the code is written, where the trust boundaries are and what controls sit on them. And because finite time forces choices, the master prioritizes findings by real exploitability and blast radius, not by scanner severity labels — a theoretical issue behind three other controls ranks below a live IDOR on customer data. The judgment that separates security engineering from security theater is the ability to say *why* a control is structural and what residual risk genuinely remains, rather than accumulating controls that feel reassuring but change nothing. Because specific library defaults, header names, and vulnerability details shift continually, the master verifies particulars against current authoritative documentation rather than trusting memory.

**Handle:** For one real feature or service, produce a secure-by-default design memo: name the vulnerability classes in scope, the structural control that makes each impossible-by-construction (or the guardrail that makes the unsafe path the hard path), the CI/pipeline checks that enforce it, and a short threat-model table prioritizing the residual risks by exploitability × blast radius with a justification for the ranking. Conclude with one control you deliberately did *not* add and why it would have been theater.
