# Rung 8 — Reading a Diff Like an Attacker: Source-to-Sink Review

> **The scanner said green, the tests passed, and the PR got two thumbs-up — and the attacker walked straight through anyway.** Security review is not proofreading; it is data-flow analysis by eye.

**Tier:** Advanced  ·  **Lesson handle:** A written source-to-sink review of a real diff: the sources introduced or touched, the sinks they can reach, each path marked safe/unsafe with its controlling (or missing) check, and at least one review comment naming vulnerability class, concrete exploit, and the fix to ship in that PR.

---

## Intuition

Picture a large international airport. Every day, thousands of passengers move through it. Most of what a customs inspector does is not read every word of every passport, check every label on every bag, or audit every conversation at the gate. What they actually do is watch *flow*. Specifically, they watch whether objects — bags, crates, pallets — move from the *arrivals* zone, where they came in from outside, into the *secure* zone, where aircraft are loaded, without ever passing through a screening checkpoint.

The inspector is not interested in whether the bag is red or blue. They are not interested in whether the airline spelled the passenger's name correctly. They are interested in exactly one thing: did this object cross the boundary unscreened?

Reading a diff for security is the same discipline. You are a customs inspector watching data move through code. Your job is not to decide whether the new feature is well-designed, whether the variable names are good, whether the error handling is idiomatic, or whether the tests cover the happy path thoroughly. Your job is to answer: does untrusted data — data that arrived from outside the system, from a user, from an external API, from a file upload, from a webhook — ever reach a dangerous operation without a correct control sitting on the path?

When you read a diff like an attacker, you impose a lens on it before you read a single line. You ask: where does new data enter the system in this PR? Where could that data end up being used in a way that is dangerous? What sits between those two points, and is it the right thing?

Most engineers reading a PR read it like an editor: they check that the logic is correct, the types match, the tests cover the intent. That is valuable and necessary, but it leaves a category of bugs entirely invisible — the category where the logic is perfectly correct but the trust model is wrong. A function that correctly parses, stores, and later retrieves a user-supplied filename is doing exactly what it was asked to do. The security question is: was the filename ever stripped of path-traversal sequences before it was used in a filesystem call? That question is invisible to correctness review. It requires a different kind of reading.

The customs inspector doesn't get distracted by whether the bag is neatly packed. They trace the bag's path from arrivals to departure gate and ask: was it screened?

---

## What's Actually Happening

### Security Review Is Data-Flow Analysis by Eye

Automated tools — static analysis, dependency scanners, secret scanners — are good at recognizing syntactic patterns. They find a `sprintf` into a SQL string, a `innerHTML =` with a variable, a hardcoded API key. What they cannot do reliably is reason about *intent* and *trust*. They do not know which parameters come from users and which come from internal configuration. They do not know whether the authorization check three functions up the call stack actually covers this path. They do not know whether the value written into the database at one point is the same value read back and used unsafely somewhere else. That reasoning requires a human.

When you perform a source-to-sink review, you are doing a simplified form of taint analysis: you identify where untrusted data enters, mark it conceptually as *tainted*, and then trace whether that taint reaches a dangerous sink before a control is applied that removes the taint.

The word "taint" is borrowed from formal program analysis. In automated tools, taint is tracked literally — variables are annotated, propagation rules fire as data flows through assignments, function calls, and data structures. In a human review, taint is a mental model: you make a note that "the `sort` parameter in this request comes from the user" and then you ask "where does `sort` go from here?" If it goes into a string-concatenated SQL fragment, you have found a vulnerability. If it goes into an allowlist check that maps the string to a safe enum value before it enters the query, the taint has been neutralized.

### Sources: Where Untrusted Data Enters

Every diff introduces or modifies places where data enters the system. These are your sources. The common families are:

**Request parameters, query strings, and path segments.** Anything on the URL. Trivially untrusted: the client constructs the URL.

**Request body and form fields.** JSON, multipart forms, URL-encoded bodies. Also trivially untrusted regardless of any client-side validation — the client controls the HTTP request.

**Request headers.** `User-Agent`, `Referer`, `X-Forwarded-For`, `Cookie`, custom headers. Headers are especially dangerous because engineers sometimes trust them reflexively: "we set `X-Internal: true` on internal requests, so we trust it." Any header can be set by an attacker making a direct HTTP request.

**Uploaded files.** The filename, the MIME type, and the content. All three are attacker-controlled. The filename is used in path operations and is a path-traversal source. The MIME type is advisory only. The content can be crafted to trigger vulnerabilities in parsers.

**External API responses.** When your service calls a third-party API or a webhook, the response body is untrusted. It entered the system from outside the trust boundary. This surprises engineers who think of their service as the client rather than the server — but if the external API is compromised, or if your service fetches an attacker-specified URL, the response is hostile.

**Database rows that originated from users — second-order flows.** This is the subtlest source family and the one that scanners almost never catch. A user submits a display name. The display name is stored correctly — maybe it is parameterized into an INSERT, maybe it is stored as a plain string. Later, somewhere else in the codebase, a query retrieves that display name and uses it in a context that is dangerous. If the retrieval path does not re-sanitize or re-encode the value for its new context, the data that was "safe" at storage time becomes unsafe at use time. The taint was not destroyed by storing it — it was just deferred.

When reading a diff, look for any code that reads from storage and immediately uses the result in a sink. Ask: where did the stored value originally come from? If the answer is "a user at some point," the value is a second-order source and must be treated as untrusted.

```mermaid
flowchart LR
    A["User submits display name"] --> B["Stored as-is<br/>(parameterized INSERT)"]
    B --> C["Later: query reads<br/>the stored value back"]
    C --> D{"Re-encoded for<br/>this new context?"}
    D -->|No| E["Rendered into HTML<br/>UNSAFE: stored XSS"]
    D -->|Yes| F["Safe"]
```

*Storing the value safely doesn't destroy the taint — it just defers the question to every place the value is read back out.*

### Sinks: Where Data Can Cause Harm

A sink is any operation where untrusted data could change behavior in a dangerous way. Every vulnerability class from earlier rungs is exactly a source-to-sink pair with a missing or incorrect control.

**Query execution.** SQL strings built with concatenation or interpolation. NoSQL queries where a request body is deserialized into a query object. ORM raw-query escape hatches. The control that neutralizes taint here is parameterization — the query template and the values travel on separate channels and cannot be confused.

**HTML rendering.** Any operation that inserts a string into an HTML page without contextual encoding: `innerHTML`, template strings in the DOM, server-rendered templates with raw/unescaped interpolation. The control is contextual output encoding — or, for rich text, a vetted sanitizer. Auto-escaping frameworks help here, but the escape hatch is the danger: `|safe`, `dangerouslySetInnerHTML`, `raw()`, `noescape` — any of these in a diff deserves a hard look.

**Deserialization.** Feeding untrusted bytes into a native object serialization format (Java's `ObjectInputStream`, Python's `pickle`, Ruby's `Marshal`, PHP's `unserialize`). The control is: do not do this. Use a data-only format — JSON with schema validation — for untrusted input.

**Filesystem paths.** Building a file path from untrusted input and passing it to `open`, `readFile`, `unlink`, `rename`, or similar. Without path normalization and a check that the resolved path sits inside the intended directory, an attacker can supply `../../../../etc/passwd` and reach files well outside the intended scope. This is path traversal.

**Outbound URL fetches.** A server-side HTTP client being told which URL to fetch, directly or indirectly, by untrusted input. This is SSRF. The sink is the fetch call; the control is allow-listing the resolved destination IP (after DNS resolution, because DNS rebinding defeats string-based checks).

**Redirects.** An HTTP redirect whose destination is built from untrusted input. Without validation, an attacker can redirect users to a phishing site, or — if the redirect is followed server-side — use it as an SSRF vector.

**Reflection, eval, template evaluation.** `eval()`, `exec()`, dynamic `require()`, server-side template engines that receive unsanitized input. The control is: do not pass untrusted data to code evaluators.

**Object IDs passed to data access.** When an object identifier from a request is used to look up data without verifying that the requesting user owns or may access that object, you have IDOR — the sink is the data access call, and the missing control is an ownership check.

### The Vulnerability Map: Every Class Is a Source-to-Sink Pair

Once you see it this way, every vulnerability category you studied in rungs 3–7 snaps into a single framework:

| Source (untrusted data) | Sink (dangerous operation) | Missing control | Vulnerability class |
|---|---|---|---|
| Request param | SQL string construction | Parameterization | SQL injection |
| Request param | HTML rendering | Contextual encoding | XSS |
| Request param / stored user data | HTML rendering (deferred) | Encoding at render time | Stored or second-order XSS |
| Object ID in request | Data access without ownership check | Server-side ownership assertion | IDOR |
| User-supplied URL | Server-side HTTP fetch | Allow-listed resolved IP | SSRF |
| Untrusted bytes | Native deserialization | Use of data-only format | Insecure deserialization / RCE |
| User-supplied path segment | Filesystem operation | Path normalization + containment check | Path traversal |
| User-supplied template fragment | Template engine evaluation | Never pass untrusted data to template engine | Server-side template injection |

The diff tells you which sources are introduced or modified and which sinks are introduced or modified. Your job is to check whether new paths connect them — or whether existing paths are modified in a way that removes or bypasses a control.

### Why Human Review Beats Scanners for This Work

Scanners pattern-match on syntax. They recognize a `cursor.execute("SELECT … " + param)` because it looks like a known vulnerable pattern. They fail at:

- **Authorization logic.** A scanner cannot tell whether `getUserById(req.params.id)` is safe. It requires knowing whether the calling function verified that `req.params.id` belongs to `req.user.id`. That is business logic, not syntax.
- **Second-order flows.** A scanner sees the INSERT is parameterized and marks it safe. It does not follow the value into a later SELECT that feeds a template renderer.
- **Trust boundary changes.** A refactor that moves a function from an internal admin context to a public API may not change the function's syntax at all. But it eliminates the trust that made the function safe. Scanners do not track which callers call which callees.
- **Novel compositions.** An attacker can combine a mildly incorrect CORS policy with an XSS to achieve credential theft. Neither flaw triggers a scanner alert in isolation. The combination is the vulnerability. Human reasoning about *what an attacker could do with this* is irreplaceable here.

The scanner is your first filter. It removes the easy wins — the obviously wrong patterns — so you can spend your attention on the cases that require reasoning.

### Spectrum of Confidence: Safe / Unsafe / Needs-a-Question

Not every source-to-sink path will be obviously safe or obviously unsafe. Expert reviewers operate across a spectrum:

**Clearly safe.** The data is validated against an allowlist before use. The query is parameterized. The output is run through a trusted contextual encoder. The authorization check is explicit and tested. You mark it safe and move on.

**Clearly unsafe.** Untrusted input reaches a sink with no control on the path. You can sketch a concrete exploit. You write the comment.

**Needs a question.** The control might be there, but it is not visible in this diff. Maybe there is a middleware layer not shown. Maybe the field was validated elsewhere. In this case, the right move is to ask the question explicitly in your review comment: "I see `req.query.format` reach the template call on line 47 — is there validation on `format` before it gets here? If not, this needs an allowlist." Asking the question is not weakness; it is diligence. It surfaces assumptions and forces them to be documented or corrected.

```mermaid
flowchart TD
    A["Traced source-to-sink path"] --> B{"Correct control<br/>on the path?"}
    B -->|"Yes, and it's visible<br/>in this diff"| C["Clearly safe<br/>mark it, move on"]
    B -->|"No control present"| D["Clearly unsafe<br/>sketch the exploit, write the comment"]
    B -->|"Might exist, but not<br/>shown in this diff"| E["Needs a question<br/>ask it explicitly in review"]
```

*Most paths sort quickly into safe or unsafe; the third bucket is where diligence actually shows up.*

### What Makes a Review Comment Actionable

A security review comment that says "this looks unsafe" is close to useless. A comment that says:

- **The vulnerability class** (SQL injection, SSRF, path traversal, IDOR, XSS)
- **The concrete exploit** — specifically: what does the attacker send, and what happens? ("An attacker sets the `sort` query parameter to `1; DROP TABLE users--` and the query executes the injected SQL.")
- **The specific fix for this PR** — not a reference to a generic article, but the actual change: "replace the string concatenation on line 34 with a parameterized query; the ORM's `findAll({ where: { status: type }, order: [[sequelize.col(sort), 'ASC']] })` call should be replaced with an allowlist that maps `sort` to known-safe column names before being passed to `sequelize.col`."

This is actionable because the author knows exactly what the problem is, what the blast radius is, and what to do right now. It does not require them to become a security engineer; it gives them the answer.

The class names the category so the author can research it. The exploit makes it real — it is no longer theoretical, it is "here is what happens when an attacker does X." The fix points at the specific line and gives the specific remedy for the specific context.

---

## The Workflow (Copy This)

This is the five-step procedure you run on every PR where security matters. It takes ten to twenty minutes for a medium-sized diff once it becomes habitual.

**Step 1: List the sources introduced or touched.**

Read through the diff with one question in mind: where does new data enter the system in this PR, or where are existing entry points modified? Write them down — literally, in a scratchpad or a review draft:

- New route parameter added: `req.params.userId`
- New query parameter used: `req.query.sort`
- Response body from external API now parsed and stored
- Uploaded file MIME type now used in a conditional

Do not evaluate yet. Just enumerate.

**Step 2: List the sinks introduced or touched.**

Now read again with the other half of the question: where are dangerous operations introduced or modified? Look for:

- Database query calls, especially any that construct strings rather than use parameters
- Template renders or any operation that writes a string into HTML
- Calls to deserialize, parse binary formats, or `eval`
- File `open`, `read`, `write`, `unlink`, `rename` calls where a path is involved
- HTTP client calls (`fetch`, `axios`, `requests.get`, `curl`) where a URL is constructed
- HTTP redirect calls where the destination is variable
- Object lookups by ID from the request

Write them down.

**Step 3: Trace each source-to-sink path.**

For each source, ask: can this value reach any of the sinks you found? This is usually quick — most sources have an obvious path (a parameter goes into a query in the same function). Some are longer (a parameter is stored, later read back and rendered). Sketch the path: `req.query.sort → sort variable → SQL ORDER BY string`.

**Step 4: Mark each path safe or unsafe, and name the control (or its absence).**

For each path you traced, decide: is there a correct control between the source and the sink?

- If yes, name it: "parameterized query — safe."
- If no, mark it unsafe: "no parameterization — injectable."
- If uncertain: "cannot see the validation — needs question."

**Step 5: Write the comment for each unsafe path.**

For every path marked unsafe: write a review comment naming the class, the concrete exploit, and the specific fix. Attach it to the specific line in the diff — the sink line is usually the right place, since that is where the harm occurs.

For paths that need a question: write the question as a review comment on the relevant line. Make it clear what you are asking and why.

```mermaid
flowchart TD
    S1["Step 1<br/>List sources introduced or touched"] --> S2["Step 2<br/>List sinks introduced or touched"]
    S2 --> S3["Step 3<br/>Trace each source-to-sink path"]
    S3 --> S4["Step 4<br/>Mark each path safe, unsafe, or needs-question<br/>name the control or its absence"]
    S4 --> S5["Step 5<br/>Write the comment for each unsafe path<br/>and the question for each uncertain one"]
```

*Enumerate before judging — steps 1 and 2 are deliberately separated from steps 4 and 5 so evaluation doesn't creep into the listing pass.*

---

## Produce the Artifact

The deliverable for this lesson is two things: a source-to-sink review table, and at least one full review comment. Here is the template.

```
## Source-to-Sink Review — PR #<number>: <title>

### Sources identified

| # | Source | Location (file:line) | Type |
|---|--------|----------------------|------|
| S1 | req.query.sort | routes/items.js:14 | Request query param |
| S2 | req.body.redirectUrl | routes/auth.js:88 | Request body field |
| S3 | rows[0].displayName (read from DB) | views/profile.js:31 | Second-order: stored user input |

### Sinks identified

| # | Sink | Location (file:line) | Operation |
|---|------|----------------------|-----------|
| K1 | db.query("SELECT … ORDER BY " + sort) | db/items.js:42 | SQL string construction |
| K2 | res.redirect(redirectUrl) | routes/auth.js:91 | HTTP redirect |
| K3 | res.render("profile", { name: displayName }) | views/profile.js:34 | Template render (check auto-escape) |

### Paths

| Path | Source | Sink | Control present | Verdict |
|------|--------|------|-----------------|---------|
| P1 | S1 req.query.sort | K1 SQL ORDER BY | None — raw concatenation | UNSAFE |
| P2 | S2 req.body.redirectUrl | K2 res.redirect | None — no domain check | UNSAFE |
| P3 | S3 displayName from DB | K3 template render | Auto-escaping on (confirmed line 2 config) | Safe |

---

### Review comment (P1 — SQL injection)

**[Security] SQL Injection via `sort` parameter — `db/items.js:42`**

The `sort` query parameter is concatenated directly into the SQL ORDER BY clause without validation or parameterization.

**Class:** SQL injection

**Exploit:** An attacker sends `GET /items?sort=1;%20DROP%20TABLE%20items--`. The database receives `SELECT … ORDER BY 1; DROP TABLE items--` and executes both statements. Alternatively, `sort=name,(SELECT%20password%20FROM%20users%20LIMIT%201)` leaks credential data in the sort key error message. No authentication is required to reach this endpoint.

**Fix for this PR:** The ORDER BY column cannot be parameterized as a value in most databases — the column name is structural. The correct fix is an allowlist: define the permitted sort columns explicitly and map the input to them before use.

```js
const ALLOWED_SORT_COLUMNS = new Set(['name', 'created_at', 'price']);
const col = ALLOWED_SORT_COLUMNS.has(sort) ? sort : 'created_at';
db.query('SELECT … ORDER BY ' + col);  // safe: col is now a known-safe constant
```

This eliminates the injection at the source rather than escaping around it, which is fragile.

---

### Review comment (P2 — Open redirect / SSRF)

**[Security] Open redirect via `redirectUrl` — `routes/auth.js:91`**

The `redirectUrl` field from the POST body is passed directly to `res.redirect()` without validation.

**Class:** Open redirect (and potential SSRF if the redirect is ever followed server-side).

**Exploit:** An attacker crafts a login link pointing to your domain with `redirectUrl=https://evil.example.com/steal-cookies`. After authenticating, the user is redirected to the attacker's site, which can harvest the session or display a convincing phishing page. If this redirect is ever consumed server-side (e.g., a bot or internal service follows the post-auth URL), it becomes an SSRF vector reaching internal services.

**Fix for this PR:** Validate that the redirect destination is a relative path on the same origin, or an absolute URL on an allowlisted domain set.

```js
const ALLOWED_REDIRECT_ORIGINS = new Set(['https://app.example.com']);

function safeRedirect(url) {
  // Allow relative paths, reject anything with a different origin
  try {
    const parsed = new URL(url, 'https://app.example.com');
    if (!ALLOWED_REDIRECT_ORIGINS.has(parsed.origin)) {
      return '/dashboard'; // safe default
    }
    return url;
  } catch {
    return '/dashboard';
  }
}

res.redirect(safeRedirect(req.body.redirectUrl));
```
```

Fill in the table rows with your actual diff. The comment format — class, exploit, fix — is the non-negotiable part. Everything else can adapt to your team's conventions.

---

## Pitfalls

**Pitfall 1: Reviewing for correctness and missing the data flow.**

The tell: you read the whole diff, you check that the logic does what the PR description says, and you approve. You never asked "where does this data come from, and where does it go?"

Fix: before reading for correctness, make one dedicated pass — pencil or scratchpad — just to identify sources and sinks. Force yourself to write them down before forming any opinion about whether the code is good.

---

**Pitfall 2: Assuming the framework handles it without checking the call.**

The tell: you see a template render or an ORM call and you think "frameworks handle escaping / parameterization automatically" and move on. But the PR uses `dangerouslySetInnerHTML`, or the ORM call is a raw query escape hatch, or the template context marks the value as `|safe`. The framework would have protected — if its protection had not been bypassed.

Fix: any time you see an escape hatch — `raw`, `|safe`, `noescape`, `dangerouslySetInnerHTML`, `.literal()`, `.raw()`, `| html` in a template, `innerHTML` — treat it as a sink requiring explicit justification. Ask: is this actually safe, and why? Who reviewed the decision to opt out of the framework's protection here?

---

**Pitfall 3: Ignoring second-order flows.**

The tell: you check the INSERT path (parameterized, safe) and approve. Three weeks later, stored XSS fires from the display name that was stored correctly but rendered without encoding in a different template.

Fix: when you identify a source that is being stored rather than immediately used, follow it forward: grep for where this field is read back. Check whether the read path encodes correctly for every context it flows into. This takes longer but catches the bugs that scanners and single-pass review always miss.

---

**Pitfall 4: Trusting "internal" callers.**

The tell: the code says "this endpoint is internal-only, so we don't need to validate the input." Or a header like `X-Internal: true` is used to skip authorization checks. Or a service-to-service call is trusted because "only our own services call this."

Fix: any HTTP header can be forged by an attacker who can reach the endpoint — even if it is "internal." If the attacker can get the server to make a request (SSRF), or if the internal endpoint is accidentally exposed, or if there is a lateral movement scenario, "internal only" provides no security guarantee. Validate and authorize all requests based on what they present, not where they claim to come from.

---

**Pitfall 5: Approving because the scanner was green.**

The tell: the CI pipeline shows no SAST findings, and you use that as evidence the PR is secure. You do not perform the source-to-sink trace yourself.

Fix: understand what scanners cannot do. They cannot reason about authorization logic, second-order flows, trust boundary changes from refactors, or novel compositions of individually-mild issues. A green scanner tells you there are no obvious syntactic vulnerabilities. It does not tell you the authorization model is correct, or that the stored data is safely encoded at every render site. The scanner is your assistant; you are the reviewer.

---

**Pitfall 6: Writing vague review comments.**

The tell: your comment says "this might be injectable" or "be careful with user input here." The author reads it, disagrees or is confused, and approves anyway.

Fix: write the class, the exploit, the fix — every time. If you cannot articulate a concrete exploit, your instinct may be right but your analysis is incomplete. Keep tracing. If you genuinely cannot sketch the exploit, write the question: "I can see this value reaching the query call — can you confirm it is validated upstream, and if so, add a comment pointing to where?" A specific question is worth far more than a vague warning.

---

## Terms Used

- **Source** — A place where untrusted data enters the system: request parameters, request bodies, headers, cookies, uploaded files, external API responses, or database rows that originally came from a user.

- **Sink** — A dangerous operation where untrusted data could cause harm: query execution, HTML rendering, deserialization, filesystem operations, outbound URL fetches, redirects, or code evaluation.

- **Data-flow analysis** — Tracing how data moves from sources to sinks to decide whether an untrusted value can reach a dangerous operation unguarded. In human review, this is performed as a mental trace rather than a formal automated analysis.

- **Taint** — A conceptual mark on data indicating it is untrusted. Tracing tainted data to sinks is the core discipline of source-to-sink review.

- **Trust boundary** — The seam where data or control crosses from untrusted to trusted. Every crossing requires a control that validates, encodes, parameterizes, or explicitly authorizes the data.

- **Second-order flow** — A flow where untrusted data is stored at one point and then read back and used unsafely in a different operation later, often in a completely separate code path. The storage step does not neutralize the taint.

- **Path traversal** — Using crafted file paths (e.g., `../../etc/passwd`) in untrusted input to read or write files outside the intended directory. The sink is the filesystem call; the missing control is path normalization and containment checking.

- **Security review** — A code review focused on tracing untrusted data from sources to sinks and confirming a correct control guards every dangerous path. Distinct from correctness review.

- **False negative** — A vulnerability that exists but is not flagged — by a scanner, a review, or a test. The danger of relying on scanners alone is their high false-negative rate for authorization and second-order flows.

- **Blast radius** — The scope of damage an exploited vulnerability can cause. A SQL injection on a table that stores credentials has a larger blast radius than one on a table that stores display preferences; both matter, but blast radius informs prioritization.

- **IDOR** — Insecure Direct Object Reference. Using an object identifier from a request to access data without verifying the requesting user owns or may access that object. The sink is the data access call; the missing control is a server-side ownership check.

- **SSRF** — Server-Side Request Forgery. Coercing the server into making requests to attacker-chosen destinations by supplying a URL as untrusted input. The sink is the outbound HTTP fetch; the missing control is allow-listing of resolved destination IPs.

- **Redirect** — An HTTP response instructing the client to fetch another URL. When the destination is built from untrusted input without validation, an attacker can redirect users to a hostile site (open redirect) or exploit it as an SSRF vector.

---

## Going Deeper

**Read:**
Find any published security advisory for an open-source project — CVE advisories, GitHub security advisories, or HackerOne disclosed reports. Before reading the description, look at the code diff attached to the fix. Practice tracing the source to the sink yourself: where did the untrusted data enter, what sink did it reach, and what was the missing control? Then read the advisory description and compare your analysis. Do this three or four times and the pattern becomes automatic.

**Practice:**
Pick one real pull request from a project you work on or contribute to — something touching an HTTP endpoint, a database call, or a template render. Perform the five-step workflow explicitly: list sources, list sinks, trace paths, mark safe/unsafe, write a comment for any unsafe path you find. If you find nothing, that is a result worth documenting: "No new source-to-sink paths introduced; existing paths reviewed and safe."

**Bridge to Rung 9:**
Finding the bug is half the job. The other half — and the topic of Rung 9 — is *fixing the class, not the instance*. When you write a remediation comment in a PR, there is a temptation to patch the specific line: add one check here, encode this one variable there. But a patch fixes one instance. A structural fix eliminates the vulnerability class from the codebase. Rung 9 explores the canonical remediation per vulnerability class, the difference between structural and compensating controls, and — critically — how to prove a fix works by writing a test that reproduces the exploit against the vulnerable code and fails to exploit the fixed code. The source-to-sink analysis you built here is the input to that work: you know exactly what was wrong; now you will learn how to make it impossible to be wrong in the same way again.
