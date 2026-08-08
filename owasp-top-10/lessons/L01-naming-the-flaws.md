# Lesson 1 — Naming the Flaws: The Vocabulary of What Goes Wrong

> **Every security flaw is the same flaw in a different costume**: untrusted data reached a place where it was treated as more than data.

**Tier:** Beginner  ·  **Lesson handle:** A one-page glossary for one feature listing every untrusted-data entry point and the vulnerability class each could cause, plus plain-English definitions of injection, XSS, and broken access control with one concrete example each.

---

## Intuition

Picture a mid-size office building. It has two ways things arrive from the outside world.

The first is the front desk. People walk in, announce themselves, show ID, and get a visitor badge. The receptionist knows who they are, logs their presence, and decides which floors they can reach. Everything is slow, deliberate, and logged. The building chose to let this person in.

The second is the loading dock. Trucks roll up. Pallets come off. Nobody particularly checks the contents beyond the manifest the truck driver hands over — a manifest the driver wrote themselves. A crate labeled "office supplies" might contain office supplies. It might contain something else. Once it's inside the freight elevator and moving through the building, nobody is watching it particularly carefully. The building didn't pack that crate. It has no idea what's actually in it.

Almost every real-world web security flaw lives at the loading dock.

In software, the "front desk" is data the server produces itself: a value your code computed, a constant in your source, a timestamp you generated, a session token you issued. You packed it. You know what it is.

The "loading dock" is everything else. A query string parameter. An HTTP header. A cookie value. A JSON body. An uploaded filename. A webhook payload from a third-party service. A record pulled from a database table that a user populated last week. You did not pack any of that. You are receiving a delivery from someone who had full control over its contents, and all you have is their word — in the form of bytes — about what it contains.

The building's security team has a job. Before anything from the loading dock goes anywhere important — the executive suite, the server room, the mail slots of individual employees — someone needs to inspect it, confirm it matches what was requested, and decide what it's allowed to do inside the building.

The application developer's job is exactly that: identify every loading dock, understand where those deliveries go, and ensure they are inspected before they reach anywhere sensitive.

When that job is done poorly, you get vulnerability classes. Not one giant vulnerability class — many, because the "somewhere sensitive" is different in each case. SQL databases interpret commands. Web browsers interpret scripts. File systems interpret paths. Shell environments interpret command strings. Each interpreter has its own syntax and its own rules about what counts as a command versus what counts as data. When you push untrusted data into one of those interpreters without checking it, the interpreter cannot tell the difference between the content you intended and the content the attacker slipped in. That is the mechanism behind every injection-family flaw.

But not all loading-dock problems are about interpreters. Some are about permissions: the delivery gets to the right place, but it opens a door it shouldn't. That is broken access control. Some are about whose context data ends up running in: the delivery gets delivered to another visitor's desk and activates something on their machine. That is cross-site scripting.

Three flagship classes. One underlying idea. Build that vocabulary now, and every lesson that follows will be a refinement of the same map.

---

## What's actually happening

### Untrusted input is broader than you think

New engineers almost universally underestimate the attack surface. When asked where untrusted input comes from, they say "form fields" or "the request body." That is a small slice.

Here is a more complete list of sources — places where untrusted data enters your system:

**URL components**: the path, query string parameters, and fragment identifier. Any of these can be crafted by an attacker who simply types a URL.

**HTTP headers**: `Content-Type`, `Accept`, `Referer`, `User-Agent`, `X-Forwarded-For`, `Authorization`, custom application headers like `X-Tenant-ID`. Your application probably reads many of these and acts on them. The client sends them.

**Cookies**: even though your server set the original cookie, the client sends it back on every request. The client can modify it before sending. A signed or encrypted cookie protects its integrity, but raw cookies are fully attacker-controlled.

**Request bodies**: JSON, form data, multipart/form-data, XML, raw binary uploads. The attacker controls the shape, the field names, the field values, and the encoding.

**Uploaded file contents and filenames**: the filename the user supplies is attacker-controlled. The MIME type the browser sends is attacker-controlled. The contents of the file are attacker-controlled. All three matter.

**Webhook payloads**: your server receives HTTP callbacks from a third-party service. Those payloads are not trustworthy just because they arrived at a known endpoint. Anyone can send an HTTP request to your endpoint. Signature verification exists precisely because of this.

**Data already in your own database**: this surprises people. If a user submitted their display name six months ago and you stored it, that stored value is tainted. When you read it back and render it in an HTML page today, you are still dealing with attacker-supplied input — just deferred in time. Security people call this a second-order flow. The data passed through storage, but it did not become clean.

**OAuth tokens, JWT claims, API keys passed as parameters**: these carry identity assertions and scopes, but they are still client-supplied values that must be validated before you act on their claims.

The useful mental model is this: if the server did not produce the value by executing its own trusted code, treat it as untrusted. The source of truth is not "did the server previously store it" — it is "could an attacker control its contents."

### The trust boundary as the home of nearly every bug

A trust boundary is the seam where data crosses from untrusted to trusted — or from a lower-trust principal to a higher-trust context. These seams are where you must install controls.

Think about the seams in a typical request lifecycle:

- The internet → your load balancer (anything arriving from the internet is untrusted by default)
- Your load balancer → your application server (most headers are still user-supplied even here)
- Your application → your database (your SQL queries are trusted commands; user-supplied values that get interpolated into those queries are not)
- Your application → the user's browser (HTML and JavaScript you generate is trusted; user-supplied content that ends up in your response may not be)
- Your application → a third-party API (the request body you construct is trusted; values from the original user request that you forward are not)

At each seam, there is a question: what controls sit here, and do they cover all the data crossing? When a control is absent, weak, or applied at the wrong seam, a vulnerability class appears on the other side.

```mermaid
flowchart LR
    A["Internet<br/>(untrusted by default)"] --> B["Load balancer"]
    B --> C["Application server<br/>(most headers still user-supplied)"]
    C --> D["Database<br/>(query trusted, interpolated values not)"]
    C --> E["User's browser<br/>(HTML/JS trusted, user content may not be)"]
    C --> F["Third-party API<br/>(request trusted, forwarded values not)"]
```

*Each arrow is a seam — the control needed there depends on the destination, not just the origin.*

The key insight is that a control must match the destination, not just the origin. Sanitizing HTML on the way into your database does not protect you from SQL injection — those are different interpreters, different destinations, different controls. Encoding values for HTML output does not protect against SQL injection. Parameterizing queries does not protect against XSS. Every seam where a dangerous interpreter lives needs its own appropriate control.

### The three flagship classes

#### Injection: data changes a command's meaning

Every interpreter — SQL, shell, template engine, LDAP directory, NoSQL query language — has a syntax that distinguishes commands from data. Injection happens when an attacker-controlled value moves from the "data" slot into a position where the interpreter parses it as part of the command.

Consider a conceptual SQL query that builds a login check by concatenating a username string directly into a query template. The developer's intent is that the username goes into a data slot: find rows where this column matches this value. But if the attacker supplies a value that contains SQL syntax — comparison operators, string delimiters, keywords — the interpreter cannot tell the difference. It sees one long command string and parses it. The attacker's fragment becomes part of the command structure, not its value. They can change what the query does: return all rows, skip the password check, write data, or exfiltrate the whole table.

The same shape applies to shell injection (an attacker-supplied filename that contains shell metacharacters gets passed to a system call), template injection (an attacker-supplied value gets rendered by a template engine that can execute expressions), and NoSQL injection (an attacker-supplied JSON body inserts query operators where plain values were expected).

The common thread: the developer treated a data slot as safe to fill with untrusted values because they were "just data." But the interpreter never got that memo — it sees syntax, and if the syntax is valid, it executes it.

```mermaid
flowchart TD
    A["Developer intent:<br/>username fills a data slot"] --> B["Interpreter receives<br/>one concatenated string"]
    B --> C{"Does the string<br/>contain interpreter syntax?"}
    C -->|"No, plain value"| D["Query executes as intended"]
    C -->|"Yes, attacker-crafted value"| E["Interpreter parses the<br/>attacker's fragment as command"]
    E --> F["Check skipped, data altered, or rows exfiltrated"]
```

*The interpreter cannot tell "data" from "command" — it only sees valid or invalid syntax.*

The harm is usually to the application and its data, not directly to users. SQL injection can expose every row in a database. Command injection can run arbitrary processes on the server. These are high-severity, often catastrophic outcomes.

#### XSS: attacker script runs in a victim's session

Cross-site scripting is injection too, but the interpreter is a web browser and the victim is not the server — it is another human being who loads a page. The attacker's goal is to get JavaScript (or other executable content) into a web page that a different user's browser will render and execute, in the context of that user's authenticated session.

This matters enormously because of what "the context of an authenticated session" means in a browser. JavaScript running on a page can read cookies (unless they are `HttpOnly`), read the DOM, make authenticated fetch requests to the same origin, read form values as the user types, and exfiltrate all of this to a server the attacker controls. A successful XSS on a banking page is, effectively, a remote keyboard logger with access to the user's account.

There are three shapes. Stored XSS: the malicious payload is saved in your database (a comment, a display name, a bio field) and rendered for every subsequent user who views it. This is typically the most impactful form because it is persistent and affects many victims. Reflected XSS: the payload comes in the request (usually a query parameter) and is echoed back in the same response without being stored. The attacker tricks a victim into clicking a crafted link. DOM-based XSS: the payload never touches the server's HTML at all — client-side JavaScript reads an untrusted source (like `location.hash` or a `postMessage`) and writes it to a dangerous sink in the DOM directly. Server-side encoding cannot help with DOM XSS because the flow is entirely within the browser.

```mermaid
flowchart TD
    A["Attacker-controlled script"] --> B{"Where does the payload<br/>live before it executes?"}
    B -->|"Saved in DB<br/>(comment, bio, display name)"| C["Stored XSS<br/>runs for every future viewer"]
    B -->|"In the request, echoed back<br/>without being stored"| D["Reflected XSS<br/>victim must click a crafted link"]
    B -->|"Never touches server HTML,<br/>client JS writes it to the DOM"| E["DOM-based XSS<br/>server-side encoding can't help"]
```

*Same goal, three different points where the payload enters the page.*

The harm falls primarily on users: their sessions can be hijacked, their actions impersonated, their credentials captured.

#### Broken access control: doing or seeing what you shouldn't

Broken access control is not about data flowing into the wrong interpreter. It is about principals performing or observing things they should not be permitted to. The data arrives intact; the application just fails to ask "is this person allowed to do this?"

The two common shapes are vertical and horizontal. Vertical privilege escalation: a regular user accesses a function that should be restricted to administrators — a route that deletes any account, a management dashboard, a mass-export endpoint. Horizontal privilege escalation: a user with the right level of access accesses another user's data at the same level — user A retrieves user B's order history simply by changing the order ID in a request. This second shape is called IDOR (Insecure Direct Object Reference): the application exposes a direct handle to a resource (a numeric ID, a filename) and does not check whether the requesting principal is the owner of that resource.

Both shapes share the same root cause: authorization logic was absent, incomplete, bypassed client-side only, or checked at the wrong layer. The application knew who the user was (authentication worked), but it failed to ask whether that user was allowed to do the specific thing they were requesting (authorization failed).

The harm can be severe and varied: data exposure, account takeover, privilege escalation to admin, data destruction.

### Spectrums, not binaries

A few important things to hold loosely rather than as rigid rules:

**Data can be partially trusted.** An internal microservice behind your VPN is more trusted than the open internet, but is not infinitely trusted — a compromised internal service can still supply malicious data. A field you validate to be a positive integer is more trusted than a raw string, but only in the specific way you validated it. Trust is not all-or-nothing; it is contextual and graduated.

**Sanitization, validation, and encoding are different stations, not synonyms.** Validation asks: does this value conform to what I expect? (Is this a valid email format? Is this number between 1 and 100?) Validation typically runs at the entry point. Encoding transforms a value for safe use in a specific output context: encoding a string for insertion into HTML is different from encoding it for insertion into a URL, which is different from encoding it for a JavaScript string literal. Encoding runs as close to the output context as possible. Sanitization cleans a structured value to remove dangerous elements while retaining useful content — primarily used when you must allow some HTML (like a rich-text editor) and need to strip dangerous tags while keeping benign ones. Conflating these is a common mistake: validating at entry does not replace encoding at output.

**The OWASP Top 10 is a map, not a specification.** The OWASP community periodically revises a list of the most impactful categories of web security risk. It is useful as a vocabulary and a rough prioritization guide. It does not enumerate every possible flaw, and its categories shift over time as attack patterns evolve and defenses become commonplace. Treat it as a qualitative orientation, not a checklist that, when fully checked, means you are secure.

---

## The workflow (copy this)

This is the four-step process for building your entry-point glossary for any feature.

**Step 1 — Enumerate every entry point.**

Pick one feature. ("User updates their profile" or "Search returns results" or "Webhook processes a payment event.") Write down every place where data enters the system to make this feature work. Go further than "the form fields." List HTTP headers your code reads, cookies your code inspects, the database rows your code fetches, any external API responses your code parses. Be exhaustive. If you are unsure whether a channel counts, list it.

**Step 2 — For each entry point, ask: where does this data end up?**

Trace the flow. Does this query parameter get interpolated into a database query? Into a filename? Into an HTML template? Does this header value get logged, and if so, is the log ever rendered in a browser? Does this webhook payload get deserialized into an object? Does this uploaded filename get passed to a system utility? The destination is what determines the risk.

**Step 3 — Name the class that results if it reaches the wrong place unguarded.**

Match destination to class: SQL interpreter → injection. Shell command → injection. HTML/DOM → XSS. Outbound HTTP request → SSRF (you'll learn this deeply at rung 6). Authorization decision without a check → broken access control. You do not need exhaustive knowledge of every class yet; at rung 1, naming the three flagship classes accurately is the goal.

**Step 4 — Note who is harmed.**

For each row, write one word or phrase: "all users" (stored XSS, data breach), "this user" (session hijack, account takeover), "the server" (RCE, data destruction), "other users' data" (IDOR, horizontal escalation), "the database" (SQL injection exfiltration). This step forces you to think about impact, which sharpens your sense of priority.

That's the loop. It is deliberately simple at this rung. The sophistication comes in later lessons — at rung 2 you'll practice actively probing rather than passively listing; at rung 5 you'll develop systematic access-control checklists; at rung 8 you'll run this loop over pull requests in real time.

---

## Produce the artifact

Copy this template into your notes or a document for the feature you chose. Fill in every row. Add rows as needed. For columns you are unsure about, write a "?" and come back.

```
FEATURE: [Name the feature clearly, e.g., "User submits a product review"]

| ENTRY POINT                | DATA                              | WHERE IT FLOWS                          | VULN CLASS IF MISHANDLED   | WHO IS HARMED          |
|---------------------------|-----------------------------------|-----------------------------------------|---------------------------|------------------------|
| POST body: review_text    | Freeform user-supplied text       | Stored in DB, rendered in HTML later    | Stored XSS                | All viewers of page    |
| POST body: product_id     | Integer from form field           | Used in DB query to associate review    | SQL injection (if concat) | Database / all users   |
| Cookie: session_token     | Session identifier                | Looked up in DB to identify the user    | Broken access control     | This user's session    |
| Header: User-Agent        | Browser/device string             | Logged to analytics table               | Second-order XSS (if rendered in admin log UI) | Admin users  |
| Uploaded image: filename  | User-supplied filename string     | Stored, may appear in HTML src attr     | XSS / path traversal      | Viewers / server files |
| [Add your entry points]   |                                   |                                         |                           |                        |

INJECTION in one sentence: [your plain-English definition here]
INJECTION concrete example: [one sentence, specific, no jargon]

XSS in one sentence: [your plain-English definition here]
XSS concrete example: [one sentence, specific, no jargon]

BROKEN ACCESS CONTROL in one sentence: [your plain-English definition here]
BROKEN ACCESS CONTROL concrete example: [one sentence, specific, no jargon]
```

The definitions at the bottom are not optional. Writing them in your own words is the test of whether you understand the class or just recognize the label. If you cannot write a one-sentence definition without copying from a reference, re-read this lesson and try again.

A completed artifact for a non-trivial feature will have at least eight rows in the table. If you have fewer than five, you almost certainly missed some entry points. Go back to Step 1 and look harder.

---

## Pitfalls

**Pitfall 1: Input means form fields — nothing else.**

The tell: Your glossary has three rows, all from the visible form. No headers, no cookies, no database reads, no uploaded files.

Fix: Before you call the list complete, go through the HTTP specification mentally: method, URL (path + query), all headers, body. Then ask: does my code read any cookies? Does it pull any database values and do anything with them other than display them verbatim? Does it accept any file uploads? Does it receive any webhooks? Each yes is a row.

---

**Pitfall 2: Internal or admin data must be safe because it's "internal."**

The tell: You skip listing the admin dashboard's inputs because "only admins can get there." You skip the database rows fetched in a background job because "they came from our own DB."

Fix: Internal data can be attacker-influenced. A user who submitted a value two months ago is still an attacker if they crafted their value carefully. An admin account that gets compromised (via phishing, credential stuffing, or any other means) exposes everything that "only admins" can reach. Trust boundaries apply to all data, regardless of the label on the door it came through.

---

**Pitfall 3: Confusing a symptom with a class.**

The tell: You write "SQL error in the response" or "JavaScript appeared on the page" as the vulnerability class. These are symptoms — observable effects of an exploit. They are not the class.

Fix: Name the class by its mechanism, not its symptom. The class is "SQL injection": data flowed into a SQL interpreter and changed the meaning of the command. The symptom "SQL error in the response" is one observable outcome of SQL injection, but the injection is present whether or not an error is visible. Similarly, "XSS" is the class; "JavaScript executed in the admin's browser" is the outcome.

---

**Pitfall 4: "We have a WAF, so that class is handled."**

The tell: You note a WAF (Web Application Firewall) next to an injection entry and consider it resolved.

Fix: WAFs are compensating controls. They can reduce exploitability by catching common attack patterns. They do not eliminate a vulnerability class. A WAF is a blocklist operating on pattern matching, and blocklists can be evaded — through encoding, unusual syntax, protocol-level quirks, or simply patterns the WAF hasn't seen before. The structural fix (parameterized queries for SQL injection, contextual output encoding for XSS, centralized authorization checks for broken access control) eliminates the class. The WAF reduces residual risk. Both matter, but they are not the same thing, and listing the WAF as the fix in your glossary means the structural work hasn't been done.

---

**Pitfall 5: Only string data is dangerous — structured types are fine.**

The tell: You mark an integer field or a JSON object as "safe — it's not a string" and skip adding it to the table.

Fix: Injection is not string-exclusive. An integer pulled directly into arithmetic without bounds checking can cause overflow errors or logical flaws. A JSON object parsed and passed directly as a query filter can carry injected query operators in NoSQL systems — the attacker sets a field to an object like `{"$gt": ""}` instead of a plain string, and the query engine interprets the operator. Structured types passed to template engines or serialization systems can carry code. The shape of the data does not determine its safety; the destination and the control do.

---

**Pitfall 6: "Validation at entry means I can trust it everywhere downstream."**

The tell: You validate that a search term is alphanumeric at the API controller, then freely interpolate it into queries and templates throughout the codebase on the assumption that validated-once means safe-everywhere.

Fix: Validation at entry narrows what values can arrive, which is valuable. But it does not guarantee safety at every downstream destination. A value that is "safe" for one destination may still be dangerous at another. A filename validated to contain only alphanumeric characters and dots might still cause issues if passed to a path-building function that adds directory components. Encoding and other output-context controls must be applied at the destination regardless of what entry-point validation happened. Defense happens at multiple stations, not just the first.

---

## Terms used

- **Untrusted input** — Any data the server did not produce itself, including query strings, headers, cookies, request bodies, uploaded files, webhook payloads, and database rows that originated from user-supplied values. The opposite of a constant in your source code.

- **Trust boundary** — The seam where data crosses from untrusted territory into trusted territory, or from lower-trust to higher-trust context. Controls must sit at every boundary; the type of control must match the destination.

- **Injection** — A class of flaws where untrusted data changes the meaning of a command sent to an interpreter. The interpreter cannot distinguish the attacker's fragment from the developer's intended command, so it executes both.

- **XSS (Cross-site scripting)** — Injection of attacker-controlled script that executes in another user's browser session. The three forms are stored (payload persisted in the database), reflected (payload echoed in the same response), and DOM-based (payload flows through client-side JavaScript without touching the server's HTML).

- **Broken access control** — Performing an action or reading data the user should not be permitted to. Includes vertical escalation (accessing privileged functions) and horizontal escalation (accessing another user's data at the same privilege level).

- **Source** — A place where untrusted data enters the system: query parameters, request bodies, headers, cookies, uploaded files, external API responses, or stored user-supplied data.

- **Sink** — A dangerous operation where untrusted data could cause harm if it arrives unguarded: a query execution, an HTML render, a shell invocation, a file path construction, a deserialization call, or an outbound HTTP fetch.

- **Attack surface** — The total set of points where an attacker can attempt to interact with or supply data to a system. Enumerating it is the first step of threat modeling and the first step of this lesson's workflow.

- **OWASP Top 10** — A periodically revised community list of the most impactful web application security risks; treated here as a qualitative map rather than fixed rankings.

---

## Going deeper

**Read:**

Read the current OWASP Top 10 overview at owasp.org — specifically the project page that lists the current categories with brief descriptions. Do not worry about understanding every category deeply yet. The goal is to see the full map once before you zoom into individual regions. Notice which categories feel familiar after this lesson (injection, XSS, broken access control) and which feel opaque (security misconfiguration, cryptographic failures). Those opaque ones are where later rungs will take you.

**Practice:**

Pick a second feature — ideally one from a codebase you work in, or a realistic one you can reason about. Run the four-step workflow again and produce a completed glossary table. The second run should go faster and produce more rows than the first, because you'll catch more entry points. Compare the two: which entry points were you most likely to miss on first pass?

Write your three definitions (injection, XSS, broken access control) from memory, without looking at this lesson. If you can write them in your own words — not the phrasing from this lesson, but your own translation — you have genuinely internalized them.

**Bridge to rung 2:**

The glossary you produced at rung 1 is a static list. You named the flaws. You identified where they could live. But you did so as an architect reviewing a blueprint — systematically, methodically, looking at a diagram of the feature.

Attackers do not look at blueprints. They poke at live things. They try inputs that make no sense. They wonder what happens if they send a negative number where you expected a positive one, or an array where you expected a string, or a path traversal sequence where you expected a filename. They ask not "where could this go wrong in theory" but "what can I make this do that the developer didn't intend?"

Rung 2 is about adopting that posture — the attacker's mindset — as an active habit. You will take each entry point in your glossary and probe it: map the trust boundaries explicitly, enumerate what you assume the developer assumed, and then ask what happens when those assumptions are violated. The vocabulary you built here is the prerequisite. You cannot probe what you cannot name.
