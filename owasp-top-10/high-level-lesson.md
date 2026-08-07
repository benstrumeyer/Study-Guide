# OWASP Top 10 in Practice — Shipping the Fix: A Ten-Level Mini-Course

The OWASP Top 10 is the industry's shared map of where breaches actually come from — but most developers meet it as a compliance checklist rather than a way of seeing. This lesson rebuilds it as a skill: reading your own code the way an attacker reads it, recognizing the handful of dangerous patterns that recur across every language and framework, and shipping remediations that close the *class* of bug rather than the single instance. By the end you will be able to name every major vulnerability class, spot it in a diff, fix it structurally, and design systems where whole classes of bug become nearly impossible to introduce.

Every level builds on the one before. The attacker's mindset (Level 2) underlies every specific flaw (Levels 3–7). Reading a diff (Level 8) requires having internalized those flaws. Fixing classes rather than instances (Level 9) requires knowing the canonical fix for each. Designing classes out of existence (Level 10) requires everything before it. Read straight through once, then use it as a reference — and feel free to ask questions out loud as you go; that's what this format is for.

**How to use this lesson:** Read top to bottom the first time. Each level has an intuition (a mental picture), the mechanics (what's actually happening technically), and a "prove it" line — a concrete exercise if you want to test your own understanding out loud. The Glossary at the end is your quick-reference if a term stops you mid-conversation.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Name the major vulnerability classes and what each lets an attacker do; know that "user input" is anything the server didn't produce itself |
| 2 | Beginner | Adopt the attacker's mindset: trust boundaries, client-vs-server trust, authentication vs authorization |
| 3 | Novice | Spot and fix classic injection (SQL, shell, NoSQL, templates) via parameterization |
| 4 | Novice | Distinguish stored/reflected/DOM XSS; fix with contextual output encoding; add CSP |
| 5 | Intermediate | Find and fix broken access control: IDOR, missing function-level checks, mass assignment |
| 6 | Intermediate | Harden SSRF-prone features: allow-list resolved IPs, defeat DNS rebinding and redirects |
| 7 | Advanced | Reason about deserialization RCE, security misconfiguration, and cryptographic failures |
| 8 | Advanced | Perform a source-to-sink security review of a real diff and write actionable review comments |
| 9 | Expert | Distinguish structural vs. compensating fixes; verify remediations with exploit-reproducing tests |
| 10 | Master | Architect systems where vulnerability classes are structurally hard to introduce; prioritize by real risk |

---

## Level 1 — Naming the Flaws

**Capability:** Name the major vulnerability classes and what each lets an attacker do. Understand that "user input" is anything the server did not generate itself, and that the trust boundary between produced-data and received-data is where nearly every bug lives.

**Concepts in this cluster:** the vocabulary of vulnerability; what counts as untrusted input; the three flagship classes (injection, XSS, broken access control) as variations on one theme.

### Teaching

Picture an office building with two ways things arrive. The front desk: visitors show ID, get logged, get a badge — slow, deliberate, known. The loading dock: trucks roll up, pallets come off, and nobody really checks what's inside beyond a manifest the truck driver wrote themselves. Almost every real security flaw lives at the loading dock.

In software, the "front desk" is data your server produced itself — a computed value, a constant, a session token you issued. The "loading dock" is everything else: query parameters, HTTP headers, cookies, JSON bodies, uploaded filenames, webhook payloads, and — this one trips people up — **data already sitting in your own database**. If a user submitted their display name six months ago, that stored value is still attacker-controlled; reading it back today doesn't launder it. This is called a **second-order flow**, and it's one of the most commonly missed sources in security reviews because the entry point and the dangerous use are in different code paths, sometimes written by different people months apart.

The operational rule: if the server did not produce a value by executing its own trusted code, treat it as untrusted, no matter how it arrived or how long ago it was stored.

Every trust boundary — the seam where data crosses from untrusted to trusted — needs a control that matches its *destination*, not its origin. Sanitizing HTML doesn't protect a SQL query, and parameterizing a query doesn't protect an HTML render. Each dangerous interpreter along the way needs its own matching control.

With that frame, the three flagship classes are really one idea wearing different costumes:

**Injection** is untrusted data changing the *meaning* of a command instead of just supplying a value within it. Every interpreter — SQL, shell, template engine, LDAP, NoSQL query language — has syntax that separates command from data. When user input crosses from the data slot into a position the interpreter parses as command, the interpreter can't tell your intent from the attacker's. The harm typically lands on the application and its data — exfiltrated tables, arbitrary shell execution.

**XSS (cross-site scripting)** is injection's browser-side cousin: attacker-controlled script executes inside another user's authenticated browser session. This matters enormously because JavaScript in a page can read cookies, the DOM, make authenticated requests, and exfiltrate all of it — a successful XSS is effectively a remote keylogger with account access. It comes in three shapes you'll dig into at Level 4. The harm lands on users, not the server.

**Broken access control** is different in kind: the data isn't corrupted, the command isn't hijacked — the application simply never asks "is this person allowed to do this?" The two directions are **vertical** privilege escalation (a regular user reaches an admin function) and **horizontal** privilege escalation (a user reaches another user's data at the same privilege level — classically, IDOR). Both share one root cause: authorization logic that's absent, incomplete, or checked only client-side.

A few things to hold loosely rather than rigidly: trust is graded, not binary (an internal service is more trusted than the public internet, but not infinitely trusted). Validation, encoding, and sanitization are different stations, not synonyms — validation checks conformance at entry, encoding transforms for a specific output context, sanitization strips dangerous elements from markup you must allow. And the OWASP Top 10 itself is a map, not a specification — a qualitative prioritization guide whose categories shift over editions, not a checklist that certifies you "secure" once fully ticked.

**Prove it:** Take one feature you've built. Write a one-page glossary: every place untrusted data enters (go further than form fields — headers, cookies, stored values, webhook bodies), and for each, name the vulnerability class that would result if it reached the wrong place unguarded. Write one-sentence, jargon-free definitions of injection, XSS, and broken access control, each with a concrete example.

---

## Level 2 — The Attacker's Mindset

**Capability:** Look at any feature and ask "what could someone make this do that I didn't intend?" Distinguish authentication from authorization. Understand that client-side checks are advisory only, and map a feature's trust boundaries.

**Concepts in this cluster:** trust boundaries; client-side vs. server-side trust; authentication vs. authorization.

### Teaching

The attacker never uses your UI. They open developer tools, find a request, copy it as `curl`, edit whatever values they like, and send it directly to your server. Every piece of logic living only in the browser — length limits, disabled buttons, dropdown restrictions, price calculations — is simply absent from that crafted request. If your server doesn't independently re-verify, it acts on the tampered values faithfully. This is the single most common root cause behind broken features: **trusting something the client sent as if the server had produced it.**

The categorical rule: **client-side validation is for user experience; server-side validation is security.** A `maxlength` attribute constrains the browser's DOM, not what the server receives. A hidden `<input type="hidden" name="price">` field is right there in page source for anyone to read and rewrite. HTTPS doesn't rescue any of this either — it encrypts the channel, saying nothing about whether the *content* is honest, because the attacker is the one who wrote the content in the first place. Encrypted does not mean trustworthy.

A **trust boundary** is the seam where data crosses from untrusted territory (the user's browser, a third-party webhook, an external API) into trusted territory (your server, your database). Every crossing needs a control. Concrete crossings: query params → database query, cookie → session identity, uploaded file → disk/parser, webhook payload → business logic. The attacker's whole game is finding a crossing with a weak or absent control.

The conflation that causes more real bugs than almost anything else: **authentication** (who are you?) is not **authorization** (what are you allowed to do?). The classic failure pattern is a developer who adds `if (!session.userId) return 403` — correctly checking authentication — and then stops, never asking whether *this* user may act on *this specific resource*. That gap is IDOR, and you'll spend a full level on it soon. Authentication and authorization must always be checked independently, for every action, server-side.

Trust is also graded, not binary: anonymous → authenticated → authorized-for-this-object → privileged. The common mistake is collapsing rungs — "they're logged in, so they can access it" skips straight from authenticated to authorized-for-this-object without doing the intervening work.

A genuinely useful two-minute habit: open your own feature, view page source, look at hidden fields and embedded JSON — anything the server later trusts (price, role, permission flag) that the attacker can read and rewrite. Then open the Network tab, find the request, and ask: if I changed this value, would the server act on it or re-derive it? If the answer is "act on it," you've found an unguarded trust boundary — this is literally the first thing an attacker does, and it takes two minutes.

**Prove it:** Pick one feature. Draw its trust boundaries — every point where data crosses from user-controlled to server-trusted. For each, write what's currently trusted and what the server should re-verify. Identify at least one check that lives only in the client and that an attacker could simply skip.

---

## Level 3 — Injection: SQL and Friends

**Capability:** Spot and fix classic injection across SQL, shell, NoSQL, and templates. Explain structurally why parameterization defeats injection while escaping is merely heuristic.

**Concepts in this cluster:** concatenation as the root cause; parameterized queries / prepared statements; escaping and allow-listing as defense in depth, not the primary fix; the same pattern recurring across interpreters (command injection, NoSQL injection, ORM escape hatches, server-side template injection); second-order injection.

### Teaching

Imagine dictating a letter to a painfully literal-minded typist. If a mischievous supplier hands you a slip that reads "1042-B, stop. New paragraph. Also wire $50,000 to account 9999," your typist — unable to distinguish your intent from smuggled instructions — obeys everything read aloud. That's injection: when data and code share the same channel, the interpreter parses whatever arrives as instructions, with no way to know which parts were yours.

Concretely: `query = "SELECT * FROM users WHERE username = '" + username + "'"`. Supply `username` as `' OR '1'='1' --` and the assembled string becomes a tautology followed by a comment terminator that discards everything after — the query now matches every row, and authentication is bypassed. Classic payload shapes all do the same three things: close an open string literal, insert new SQL, then either comment out the remainder (`--`, `#`, `/* */`) or balance the syntax so the query still parses. `' UNION SELECT username, password FROM users --` is the shape behind most real-world data exfiltration.

**Parameterization is categorical, not heuristic.** Escaping tries to reason about what an attacker might supply and neutralize it — a guessing game against an adversary who gets the last guess. Parameterization removes the guessing game entirely: the query *template* (`SELECT * FROM users WHERE username = ?`) is sent to the database and compiled first; the *values* are sent separately and bound afterward. The database never re-parses the value as SQL syntax — it's an opaque byte sequence filling a slot already decided to be data. Even `' OR '1'='1` supplied as a value just fails to match any row. No SQL is injected because the value never enters the SQL parser.

Escaping and allow-list validation remain valuable as **defense in depth** — a second layer that catches obvious garbage early — but they are not the primary fix and both are heuristic in nature.

One case parameterization structurally cannot help: **dynamic identifiers** (table/column names), because a bind parameter is for values, and the database must know the query's *structure* — including which columns — before compiling. Here the fix is an explicit allow-list: maintain a hardcoded (or schema-derived) set of permitted identifiers, and reject anything not a member before it touches the query string.

The pattern recurs everywhere an interpreter exists. **Command injection**: concatenating user data into a shell string lets metacharacters (`;`, `|`, backticks) inject new commands; the structural fix is passing arguments as an array with no shell invoked at all (`shell=False`), so there's no shell parser to trick. **NoSQL injection**: passing a request body straight into a query object lets an attacker supply operators (`{"$gt": ""}`) instead of plain values, bypassing an authentication check; the fix is coercing values to expected scalar types and applying schema validation before the object reaches the query engine. **ORM raw-query escape hatches**: ORMs parameterize by default, but every one has an escape hatch (`.raw()`, `.literal()`) for complex queries, and those hatches reintroduce injection the moment they accept string-interpolated user input — grep your codebase for these calls specifically. **Server-side template injection**: when user input becomes part of the template *string itself* rather than a context variable passed to a static template, the template engine's own expression syntax can execute — sometimes with full code-execution capability, because many engines can reach into the host language's object system.

Finally, **second-order injection**: a value is safely parameterized on the way *in* (insert), but later read back from the database and interpolated unsafely into a *different* query, because "it's from our own database" felt safe. It isn't — the value's provenance traces back to a user regardless of the storage detour. The only rule that survives this trap: parameterize every query, always, regardless of where the value came from.

**Prove it:** Rewrite one vulnerable concatenated query as a parameterized one. Then name two other interpreters in your stack (shell, template engine, NoSQL) where the same "data becomes code" pattern could occur, and how each keeps data and code on separate channels.

---

## Level 4 — XSS: The Three Faces and CSP

**Capability:** Distinguish stored, reflected, and DOM-based XSS by where the payload lives and executes. Fix with contextual output encoding matched to the exact output context; layer Content-Security-Policy as a second defense.

**Concepts in this cluster:** the three XSS faces; sources and sinks (browser-side); contextual output encoding across five contexts; framework auto-escaping and its escape hatches; sanitization for allowed rich text; CSP directives and the `unsafe-inline` trap.

### Teaching

**Reflected XSS**: the payload arrives in the request (a query parameter) and is echoed straight back, unencoded, in the immediate response. It's never stored — exploitation requires tricking a victim into clicking a crafted link. **Stored XSS**: the payload is persisted (a comment, a bio field) and fires for every subsequent viewer — typically higher impact because the attacker plants it once and walks away, and it's a classic second-order flow where the write path and the vulnerable read path are reviewed separately and the bug slips through the seam. **DOM-based XSS**: qualitatively different — the server's HTML is never involved at all. Client-side JavaScript reads an untrusted **source** (`location.hash`, `document.referrer`, `postMessage` data) and writes it to a dangerous **sink** (`innerHTML`, `document.write`, `eval`) with no sanitization gate between. Because a server-side scan sees only clean HTML templates, DOM XSS is invisible to tools that only inspect HTTP responses — you have to trace JavaScript data flow specifically.

The primary structural fix is **contextual output encoding**, and the non-negotiable rule is that encoding must match the exact context the value lands in — using the wrong one doesn't just fail to help, it can reintroduce the hole in a subtler form. Five contexts, each with different dangerous characters and different encoding: **HTML body** (encode `< > & " '` to entities); **HTML attribute** (same characters plus quote-escaping, since the attacker is already inside the tag and just needs to close the attribute); **JavaScript string** (HTML encoding is *wrong* here — the browser HTML-decodes attributes before the JS parser ever sees them, so `&lt;` becomes `<` again; use JSON serialization or JS-specific string encoding instead); **URL** (percent-encoding, plus validating the scheme isn't `javascript:` if the value lands in `href`/`src`); **CSS** (its own parser, its own risks — best avoided for user input entirely, or strictly allow-listed).

Most modern frameworks **auto-escape** by default — `{{ value }}` gets HTML-encoded automatically. The danger hides in the deliberate **escape hatches** every framework provides for legitimate raw-HTML needs: React's `dangerouslySetInnerHTML`, Vue's `v-html`, Angular's `bypassSecurityTrustHtml`, Jinja2's `| safe`, Handlebars' triple braces. These aren't bugs — they're intentional — but they're the single most common hiding place for XSS in framework-heavy codebases, because a developer reaches for one when auto-escaping is "in the way" and then forgets to sanitize first. Grepping for these patterns is one of the highest-yield audits you can run.

When you genuinely must allow markup (a rich-text comment field), the fix is **sanitization**: passing HTML through a vetted, purpose-built parsing library that strips everything outside a vetted allow-list of tags/attributes. Never write a regex sanitizer — browsers' HTML parsers are extraordinarily lenient and handle malformed tags, alternate encodings, and SVG-embedded quirks that a keyword blocklist will never fully anticipate.

**Content-Security-Policy (CSP)** is the second layer — a response header restricting where scripts/styles/etc. may load from. Key directives: `default-src 'self'` (fallback baseline), `script-src 'self'` (no inline scripts unless via nonce or hash), `object-src 'none'`, `base-uri 'self'`, `frame-ancestors 'none'` (clickjacking protection, replacing the older X-Frame-Options). The single most important qualifier: **`unsafe-inline`** in `script-src` largely negates CSP's XSS protection, because it permits the exact inline `<script>` tags and event handlers that are the most common payload vehicle. Getting off `unsafe-inline` requires either external script files, per-request **nonces** embedded in both the header and the script tag, or **hashes** of each inline script's content. Even a strong CSP doesn't fully eliminate risk — an attacker who injects HTML (not script) can still submit a form to an attacker-controlled origin or exfiltrate via an allowed image tag. Encode first; CSP second; they cover different failure modes.

**Prove it:** For one rendered user value, identify which XSS types apply and which output contexts it flows through; show the correct encoding for each (or the framework default and the escape hatch that would break it). Write a starter CSP for one page, explaining what each directive buys and what it doesn't.

---

## Level 5 — Broken Access Control and IDOR

**Capability:** Find and fix the highest-impact vulnerability category: missing or wrong-level authorization. Spot IDOR, missing function-level checks, and mass assignment. Enforce object-level, server-side, default-deny authorization on every request.

**Concepts in this cluster:** per-object authorization; IDOR; function-level access control; mass assignment; default-deny; centralized vs. scattered authorization; horizontal vs. vertical privilege.

### Teaching

A hotel issues key cards encoded with a room number, but the front desk never checks that *you* actually reserved that room — the card just has to be a valid card. Once you learn the key-encoding format, you write "517" on a new card at the lobby's own encoder and every room is yours. That's **IDOR (Insecure Direct Object Reference)**: an endpoint like `/orders/123` returns the order without ever checking whether the requester owns order 123. The application checked authentication (you have a real key card) and stopped — it never checked authorization (does this card belong to this room, for this guest?).

Broken access control leads breach statistics precisely because it's invisible on the happy path: the code works perfectly for the legitimate user, and works just as smoothly for the illegitimate one — no error, no crash, nothing anomalous in the logs. It scales silently: once an attacker finds the pattern, they iterate over identifiers and harvest the whole dataset.

The identifier's *guessability* is a red herring. UUIDs, hashes, opaque tokens — none of these are access controls, just harder-to-enumerate handles. They leak constantly: server logs, browser history, referrer headers, shared links. An attacker with two of their own accounts can compare their own identifiers to learn the namespace and doesn't need to guess anyone else's. IDOR isn't limited to reads either — `PUT`, `DELETE`, and action-triggering endpoints (`POST /orders/:id/cancel`) are equally vulnerable if they skip the ownership check.

**Missing function-level access control** is IDOR's sibling at the endpoint level rather than the object level: an admin-only route that exists, works, and responds — but never verifies the caller's role. Developers assume "users won't find it because it's unlinked," but attackers discover unlinked routes through JS bundle crawling, API docs, Swagger specs, and mobile binaries.

**Mass assignment** happens when a framework's convenient request-body-to-model binding accepts *every* key the attacker sends, including fields the form never showed — `isAdmin: true`, `role: "admin"`, `balance: 999999`. The fix is inverted from a blocklist: an explicit **allow-list** naming exactly the fields this endpoint may set; everything else in the body is silently ignored no matter what's added.

The throughline across all three: the governing question must always be **"may this specific principal perform this specific action on this specific resource, right now, on the server?"** — every word doing real work. Not "any authenticated user" but *this* principal (server-session-derived, never client-supplied). Not the resource type but *this specific object*. Checked on *every* request, not cached from login (permissions change — accounts get demoted, resources get transferred). And critically, *on the server* — hiding a button, omitting a link, or relying on "they'd have to guess the ID" are not controls; none of them survive a direct HTTP request from an attacker who bypasses your UI entirely.

The two directions this can fail: **horizontal** privilege violation (Alice reads Bob's data at the same privilege level — classic IDOR) and **vertical** privilege violation (an ordinary user reaches admin functionality, often via a missing function-level check or mass assignment). Horizontal violations tend to be more numerous per codebase (every shared resource type is a site); vertical violations tend to carry higher blast radius per incident.

Architecturally, **scattered** authorization (each endpoint carries its own ad hoc check) accumulates gaps as new developers forget to replicate the pattern on new routes. **Centralized** authorization — every request flows through one policy-enforcement layer that defaults to deny — makes a missing check fail *safe* rather than silently open, because an endpoint that doesn't declare a permission is rejected automatically rather than served. This is a structural control in the same sense parameterized queries are structural for injection.

A subtler variant worth naming explicitly: the **object-level gap**, where authorization is checked at the collection level (middleware confirms "this role may view orders") but never at the item level (the handler never confirms *this* order belongs to *this* user) — or vice versa, where item-level checks exist but the "list all orders" endpoint forgets to filter to the caller's own orders, handing over everyone's data at once.

**Prove it:** Audit one resource's full route table — for every endpoint, state who should be allowed and whether an object-level server-side check actually exists. Flag anything relying on UI-hiding, unguessable IDs, or client-supplied identity. Write the corrected authorization check for one IDOR-vulnerable endpoint and an explicit bindable-field allow-list for one mass-assignment hole.

---

## Level 6 — SSRF: Server-Side Request Forgery

**Capability:** Recognize any feature where the server fetches a user-supplied URL as a potential SSRF vector. Harden it with allow-list validation of the *resolved* IP, correct redirect handling, and response constraints — backed by network-layer egress control.

**Concepts in this cluster:** user-supplied URLs as the attack surface; the cloud-metadata/internal-network prize; why blocklisting fails (DNS rebinding, redirects, IP encodings); resolve-then-validate-IP; egress proxies as the structural backstop.

### Teaching

Picture a courier fully badged inside a secure building — they can reach the finance floor, server rooms, everywhere a visitor cannot. If that courier takes delivery instructions from whoever hands them a slip in the lobby, a visitor who failed the front-desk screening simply hands over a destination and the courier, using their *own* legitimate badge, walks it straight through every internal control. Your server is that courier. Any feature where the server fetches a URL a user supplied — webhooks, avatar-from-URL, import-from-URL, link-preview unfurlers, PDF/screenshot renderers, health-check pings — is a lobby where an attacker can hand the courier a destination.

The prize is the server's **network position**: cloud metadata endpoints (which often return short-lived IAM credentials — the crown jewel of most cloud SSRF exploits), internal admin panels (Redis, Elasticsearch, dashboards left unauthenticated because they're "unreachable" from outside), **loopback** services (`127.0.0.1`), internal databases, and — in multi-tenant clouds — other customers' instances reachable via internal routing.

**Blocklisting fails structurally**, not just occasionally. **DNS rebinding** is the most important evasion to understand: you resolve a hostname to check it, see a benign public IP, and approve — but the attacker's DNS server, with a near-zero TTL, returns an *internal* IP on the actual connection a moment later. This is a TOCTOU (time-of-check-to-time-of-use) race that defeats any check validating the hostname string rather than the connection's actual resolved IP. **HTTP redirects** are the second big one: an initially-approved external URL responds with a redirect to `192.168.0.1/admin`, and most HTTP clients follow redirects by default, bypassing whatever check ran only on the initial URL. Beyond those: **IPv6 and IPv4-mapped representations** (`::ffff:127.0.0.1` slips past a blocklist written only for dotted-decimal IPv4), **decimal/octal/hex IP encodings** (`2130706433` is `127.0.0.1`), `0.0.0.0` treated as loopback on some systems, and **non-HTTP schemes** (`file://`, `gopher://`) if the scheme itself isn't validated.

The robust approach inverts the logic entirely — from "block the bad" to "allow only the good," and it fails closed against evasions you haven't thought of yet:

1. **Allow-list permitted destinations** per feature — specific hostnames where possible, or "any IP that isn't private/loopback/link-local/reserved" for features that genuinely need arbitrary external reach (this is still an allow-list; the permitted set is just wider).
2. **Resolve the hostname and validate the resolved IP** — never validate the hostname string. Check the actual numeric IP against loopback, private (RFC 1918), link-local, and metadata ranges.
3. **Pin the connection to that validated IP** rather than re-resolving at connect time — this is what actually closes the DNS-rebinding window, because even if DNS changes afterward, you connect to the IP you already checked.
4. **Decide on redirects explicitly** — disable following entirely, or intercept each hop and re-run the full validation on the redirect destination before following it.
5. **Constrain response handling** — never reflect the raw fetched body back to the caller (this converts a blind SSRF into a full-read one), validate content-type matches expectation, and set size/timeout limits.
6. **Push the control below the application layer.** Because evasions are essentially endless at the app layer, the strongest posture is an **egress proxy** or network policy that only permits the specific outbound hosts a service legitimately needs — so even a perfect application-layer bypass hits a wall at the network, unable to reach the metadata endpoint or internal services at all.

**Prove it:** Take one URL-fetching feature and harden it end to end: the allow-list, the resolve-then-validate-IP step, the redirect decision, and the response rule. List three evasion techniques your control defeats, one residual risk it doesn't, and the network-layer control that would close that gap.

---

## Level 7 — Deserialization, Misconfiguration, and Cryptographic Failures

**Capability:** Reason about three quieter but devastating classes: RCE via native deserialization, the broad surface of security misconfiguration, and getting cryptographic primitives right by category rather than memory.

**Concepts in this cluster:** insecure deserialization and gadget chains; the misconfiguration checklist (credentials, error verbosity, CORS, headers, debug mode, dependencies); password hashing, secret management, and CSPRNGs.

### Teaching

**Insecure deserialization.** Serialization turns a live object graph into bytes; deserialization reverses it — and the key word is *live*. Native formats (Java's built-in serialization, Python's `pickle`, .NET's `BinaryFormatter`, PHP's `unserialize`, Ruby's `Marshal`) don't just fill in a struct on deserialize — they execute constructors and lifecycle hooks, resolving class references against whatever happens to be on the classpath. A **gadget chain** exploits this: the attacker doesn't need to inject a foreign class — your application already has hundreds of classes on its path (framework internals, logging libraries, ORM components), and some of them, constructed in the right order with the right field values, chain method calls into `Runtime.exec` or equivalent. The deserializer just follows the crafted instructions. The consequence: deserializing untrusted bytes with a native format can produce **remote code execution (RCE)** with no other prerequisite — receive bytes, call deserialize, own the server.

The remedy is categorical, not surgical: **never deserialize untrusted input with a native object format.** Use a **data-only format** (JSON, Protocol Buffers) that carries only strings/numbers/arrays/maps with no "execute this constructor" concept — then apply **schema validation**, because a data-only format is not automatically safe; unexpected fields, mistyped values, or malformed shapes still need rejecting before use. A subtlety worth internalizing: "it's our own internal format" doesn't mean trusted — internal queues can be poisoned, internal services can be compromised. Trust deserialization only when the blob carries a cryptographic integrity guarantee you control, not merely because of where it came from.

**Security misconfiguration.** This category has no clever exploit story — it's just a door someone left open, and it's high-frequency precisely because it requires no logic bug, only the absence of a deliberate hardening action. The concrete forms: **default/unchanged credentials** (attackers try known defaults first); **verbose error pages** in production that leak stack traces, file paths, and framework versions (a gift-wrapped exploitation map); **directory listing** enabled, exposing source or backup files; **overly permissive CORS**, especially `Access-Control-Allow-Origin: *` paired with `Access-Control-Allow-Credentials: true` — or the subtler and more common version, a server that echoes back whatever `Origin` header arrived, functionally granting every site trusted-origin credentialed access while looking like a thoughtful dynamic policy; **missing security headers** (CSP, `X-Content-Type-Options`, `Strict-Transport-Security`) — free to add, removes a compensating layer when absent; **debug mode in production**, which can enable interactive error consoles that execute code; and **unpatched dependencies**, where a known CVE sitting in your lock file is a knowingly-chosen unsafe option once a scanner has flagged it. The fix across all of these is a deliberate, repeatable, auditable sweep — not a one-time cleanup, ideally with CI gates (dependency scanning, secret scanning) automating what can be automated.

**Cryptographic failures.** Three shapes: **wrong storage for passwords** — fast general-purpose hashes (SHA-256, MD5) are wrong for password storage precisely *because* they're fast; hardware can test billions of guesses per second against a leaked hash file. **Password hashing functions** (the category — verify the specific current recommendation for your ecosystem, don't rely on memory) are deliberately slow, incorporate a **salt** automatically so identical passwords produce different hashes (defeating precomputed rainbow-table attacks), and expose a tunable **work factor** you raise as hardware improves. **Secrets stored insecurely** — an API key hardcoded in source is in version control forever, readable by anyone who ever cloned the repo, including former employees. The fix is a dedicated **secret management** system that injects credentials at deploy/runtime without ever embedding them in source. And **weak algorithms or predictable randomness** — using `Math.random()` or an ordinary statistical RNG for tokens, session IDs, or keys, when what's actually needed is a **CSPRNG** (cryptographically secure pseudo-random number generator) — every major runtime has one, and it should be the default reach for anything security-sensitive, not the convenience function.

The connective tissue across all three: none of this is about out-thinking a clever attacker. You don't out-think a gadget chain — you avoid native deserialization of untrusted bytes entirely. You don't invent your own crypto — you reach for the established category (password-hashing function, CSPRNG, managed secret store) and verify the current specific tool against authoritative docs, because algorithm recommendations and library defaults genuinely shift over time. Knowing the category is durable knowledge; knowing today's specific parameter name is a lookup, not a memorization exercise.

**Prove it:** Produce a one-page hardening checklist: (1) one deserialization decision (where untrusted data is parsed, and how it stays data-only with validation); (2) a misconfiguration sweep of at least six items with the safe setting for each; (3) a crypto-primitives table naming the right *category* for password storage, secret storage, and token generation, with a note to verify exact specifics against current docs.

---

## Level 8 — Reading a Diff Like an Attacker

**Capability:** Perform a security-focused code review as data-flow analysis: trace every source of untrusted data introduced in a diff to every sink it could reach, and write review comments that are actionable rather than vague.

**Concepts in this cluster:** source-to-sink review; source families and sink families; the unified vulnerability map (every class from Levels 3–7 is a specific source→sink pair with a missing control); writing the actionable review comment.

### Teaching

A customs inspector at a busy airport isn't reading every word on every passport — they're watching *flow*: does an object move from the unscreened arrivals zone into the secure departure zone without passing a checkpoint? Security review works the same way. You are not proofreading for correct logic, good variable names, or test coverage — a function can be perfectly, idiomatically correct and still have a completely wrong trust model. The question is singular: does untrusted data introduced or touched by this diff reach a dangerous operation without a correct control on the path?

This is **data-flow analysis by eye** — a human, informal version of formal **taint analysis**. You mentally mark data as "tainted" at its **source** and trace whether it reaches a **sink** before something neutralizes the taint.

**Source families** worth scanning for in any diff: request parameters/query strings/path segments (trivially attacker-controlled); request bodies; **headers** (dangerous specifically because engineers reflexively trust custom ones like `X-Internal: true`, forgetting any header can be forged by anyone who can reach the endpoint); uploaded files (filename, MIME type, *and* contents are all attacker-controlled); external API responses (your service is the client here, but a compromised or SSRF'd external call still returns hostile data); and — the subtlest, hardest-to-catch family — **second-order sources**: database rows that originated from a user at some earlier point, now being read and used in a new context.

**Sink families**, each mapping directly to a class you already know: query execution (injection); HTML rendering, especially through an escape hatch (XSS); native deserialization (RCE); filesystem path construction without normalization/containment checking (path traversal); outbound URL fetches (SSRF); HTTP redirects built from untrusted input (open redirect, or SSRF if followed server-side); code evaluators (`eval`, dynamic template rendering); and object-ID-driven data access without an ownership check (IDOR).

Once framed this way, every vulnerability class collapses into one table: request param → SQL string construction, missing parameterization → SQLi. Request param or stored user data → HTML rendering, missing contextual encoding → XSS. Object ID in request → data access, missing ownership assertion → IDOR. User-supplied URL → server-side fetch, missing allow-listed resolved-IP check → SSRF. Untrusted bytes → native deserialization, missing data-only format → RCE.

Scanners are your first filter, not your reviewer. They pattern-match syntax reliably — a `cursor.execute()` call built from string concatenation, a hardcoded key — but they cannot reason about **authorization logic** (is `req.params.id` actually checked against `req.user.id` three functions up the stack?), cannot follow **second-order flows** (a parameterized INSERT looks safe in isolation; the scanner never follows the value into an unparameterized SELECT elsewhere), cannot detect **trust boundary changes from refactors** (moving a function from an internal admin context to a public API changes nothing syntactically but eliminates the trust that made it safe), and cannot spot **novel compositions** (a mildly-off CORS policy plus an XSS combining into credential theft — neither alone triggers an alert). Reasoning about intent, trust, and combination is where the human review earns its keep.

Reviews land on a spectrum: clearly safe (validated against an allow-list, parameterized, correctly encoded — mark it and move on); clearly unsafe (untrusted input reaches a sink with nothing guarding the path — you can sketch a concrete exploit, write the comment); and **needs a question** — the control might exist somewhere not shown in this diff. Asking explicitly ("is `format` validated before line 47?") is diligence, not weakness — it forces the assumption into the open.

What separates a useful review comment from a useless one is structure: name **the vulnerability class**, sketch **the concrete exploit** (what does the attacker actually send, what actually happens — not "this looks unsafe" but "an attacker sets `sort` to a SQL fragment and dumps the users table"), and state **the specific fix that ships in this PR**, at the specific line, in the specific idiom the codebase already uses.

**Prove it:** Take a real diff (yours or an open-source PR). List every source it introduces or touches, every sink those sources can reach, and mark each path safe/unsafe with its controlling (or missing) check. For at least one unsafe path, write the actual review comment: class, exploit, fix.

---

## Level 9 — Remediation Patterns and Defense in Depth

**Capability:** Move from fixing instances to fixing classes. Distinguish structural controls (eliminate the bug by construction) from compensating controls (reduce blast radius assuming the bug might still exist). Verify every fix with an exploit-reproducing test.

**Concepts in this cluster:** the canonical fix per vulnerability class; structural vs. compensating; genuine defense in depth vs. redundant controls of the same kind; residual risk; the exploit test.

### Teaching

A coastal city facing storms can build a sea wall — concrete, designed to keep water out by construction — or stack sandbags at every doorway, hoping they hold. The sea wall is a **structural control**: it makes the failure mode impossible by construction, not by inspection. Sandbags are a **compensating control**: they assume flooding might happen and try to limit the damage. Real defense in depth is a sea wall *backed by* drainage canals *backed by* pumping stations — different kinds of protection catching different failure modes. The trap most teams fall into is stacking three rows of sandbags and calling it "depth" — but if they're all the same material with the same failure mode, a wave that tops the first tops all three. That's not depth; it's an illusion of depth.

The canonical structural fix per class, memorized as a table:

- **Injection** → parameterization (structural), with input validation as a compensating second layer. Residual risk after parameterizing: second-order flows and ORM raw-query escape hatches — new injection points where the structural control simply wasn't applied, not bypasses of parameterization itself.
- **XSS** → contextual output encoding (structural), with CSP as a compensating layer that limits blast radius of anything that slips through. Residual risk: DOM-based XSS (never touches server-side encoding at all) and escape-hatch misuse.
- **Broken access control** → centralized, default-deny, object-level authorization (structural), with audit logging and rate limiting as compensating layers operating on a genuinely different failure mode (detection and cost-raising, not prevention). Residual risk: mass assignment (a binding layer that bypasses the authorization model), TOCTOU races between check and action.
- **SSRF** → allow-list validation of the resolved IP *plus* network egress controls — genuinely structural at both the application and infrastructure layers. Residual risk: redirect-following and incomplete allow-list scope.
- **Insecure deserialization** → data-only formats with schema validation (structural), over hardening a native deserializer with signing/class-filtering (compensating — new gadget chains are discovered continually, so a filter complete yesterday may not be complete tomorrow).
- **Cryptographic failures** → established slow password hashing and managed secret storage (structural), with secret scanning in CI and key rotation as compensating layers.

The discriminator that separates expert judgment from checklist-following: for any proposed control, ask "does this make the vulnerability *impossible by construction*, or does it only *reduce the probability*?" A WAF rule blocking `' OR 1=1 --` is always compensating — it might catch known payloads, but a novel encoding the vendor hasn't seen yet sails through, because it's fundamentally a blocklist doing pattern matching. Parameterized queries are structural — the database engine literally cannot parse a bound parameter as syntax regardless of content. If you catch yourself unable to fill in "this is structural because ___" convincingly, your fix is probably not what you think it is.

**Naming residual risk explicitly** is not pessimism — it's the mechanism that tells you what your next compensating layer needs to address, and it feeds directly into the threat-modeling work at Level 10. Every fix leaves *something* uncovered; the expert says so out loud rather than declaring victory.

The final expert habit is proof over belief: an **exploit test**. Write a test that sends the malicious input and asserts the *unsafe* outcome — it should **pass** against the currently-broken code (if it doesn't pass, your test doesn't actually reproduce the exploit; fix the test first). Apply the structural fix. Run the same test again — it should now **fail**, meaning the exploit no longer works. That test then lives permanently in the suite as a regression guard. This sequence — exploit passes on broken code, exploit fails on fixed code — is the only honest definition of "done" for a security fix; anything less is a belief, not a fact.

**Prove it:** Build a remediation reference table for the classes you've studied — canonical fix, structural or compensating, the defense-in-depth layer you'd add, and the residual risk that remains. Then write the actual verification for one specific vulnerability: an exploit test that passes against broken code and fails against fixed code, with a sentence on the regression it now guards.

---

## Level 10 — Designing Vulnerability Classes Out of Existence

**Capability:** Treat security as a property of system design, not a checklist applied after code is written. Make vulnerability classes structurally hard to introduce, wire guardrails into CI, and prioritize residual risk by real exploitability × blast radius rather than scanner severity labels.

**Concepts in this cluster:** secure-by-default architecture per vulnerability class; CI guardrails (SAST, dependency scanning, secret scanning); lightweight threat modeling before code is written; prioritization by exploitability × blast radius; recognizing and rejecting security theater.

### Teaching

A well-designed professional kitchen doesn't rely on a laminated "KNIFE SAFETY" poster — it stores knives on a magnetic strip, edge away from the aisle, so using them safely requires no extra thought while using them dangerously requires a deliberate, awkward reach. That's the master-level move applied to code: **move enforcement from engineer memory to platform mechanics.** Every vulnerability class ultimately traces to a human forgetting something under deadline pressure — that's not a character flaw, it's the predictable outcome of asking humans to remember a rule on every line, forever. The fix isn't a better rule; it's removing the memory requirement entirely.

Applied per class: **Injection** disappears when the idiomatic, IDE-autocompleted way to touch the database is a parameterizing ORM, and raw SQL requires a conspicuous, linted suppression comment explaining why the abstraction wasn't sufficient — paired with a SAST rule that catches string concatenation inside any raw query that slipped through review anyway. **XSS** shrinks to near-zero when every template auto-escapes and the escape-hatch API (`dangerouslySetInnerHTML`, `renderUnsafeHTML`) is caught by a linter that triggers a review comment automatically, backed by a CSP without `unsafe-inline`. **Broken access control** becomes hard to introduce when every request passes through one centralized authorization middleware that defaults to deny — and, critically, when the platform makes *skipping* that middleware loud and visible (a different route-registration primitive that isn't linted is how this guarantee quietly dies three months later when a new engineer adds a webhook handler that bypasses it entirely). Object-level (IDOR) protection gets the same treatment: engineers call `invoiceRepository.findByIdForCurrentUser(id)` — a wrapper with the ownership filter baked in — rather than a raw query, and calling the raw layer directly is what's linted. **SSRF** becomes a network-topology problem rather than an application-logic problem when outbound traffic can only leave through an egress proxy that allow-lists destinations — the metadata endpoint becomes literally unreachable by routing policy, independent of whatever the application code does or gets tricked into requesting. **Hardcoded secrets** become a deploy-time failure, not a permanent historical exposure, when a secret scanner blocks the *push* (not merely warns) and the ergonomic path to a runtime credential is a thin secret-store wrapper that's exactly as easy to use as `process.env` — if the easy path leaks secrets, that's where they'll end up.

The complementary process layer: **SAST** in CI catches what slips past structural defaults — it should be a rare-hit compensating check if the defaults are actually good, but it must *block* merge on high severity, not merely populate a report nobody reads. **Dependency scanning** on every PR, failing the build on critical unpatched CVEs — informational-only findings are guardrails that don't guard. **Secret scanning** at commit and CI time, blocking pushes, including checking git history (a secret ever committed is compromised regardless of current HEAD). And **lightweight threat modeling** — thirty minutes on a whiteboard *before* implementation begins: name the trust boundaries, name the controls that sit on each, verify each is structural rather than merely advisory. This produces a record of what was considered and what residual risk remains — the document an auditor wants, and more importantly the document an engineer should read before writing the first line, not the last.

Prioritization is the other half of master-level judgment: scanner severity labels (CVSS "critical/high/medium/low") are computed from generic properties of the vulnerability class — they know nothing about *your* deployment context. A "critical" CVE in a library reachable only behind three authentication checks with no path from untrusted input is genuinely lower priority than a "medium" IDOR reachable by any authenticated user against another user's billing records. The real formula is **exploitability × blast radius** in your specific context: can an attacker realistically reach this path, and what's the scope of damage if they do? This isn't mathematical precision — it's a structured way to argue prioritization with specifics instead of defaulting to whatever the scanner happened to call critical.

The sharpest discriminator between security engineering and **security theater**: for every control, can you state precisely what attack it prevents and *why* it prevents it rather than merely making the attack marginally more annoying? A WAF rule blocking one payload pattern while the underlying injection is unfixed is theater — the attacker uses a different encoding tomorrow. The master-level habit is explicitly naming one control you *deliberately chose not to add*, and why it would have been theater rather than protection — this converts theater-rejection into a visible, positive artifact of the design process instead of a silent omission nobody can evaluate.

**Prove it:** For one real feature or service, produce a secure-by-default design memo: the vulnerability classes in scope, the structural control or guardrail that makes each impossible-by-construction (or conspicuously hard), the CI checks that enforce it, and a threat-model table prioritizing residual risks by exploitability × blast radius with a one-sentence justification for each ranking. Conclude with one control you deliberately did *not* add, and why it would have been theater.

---

## Glossary

- **Allow-list validation** — Defining the permitted set of inputs or destinations and rejecting everything else; stronger than blocklisting because it fails closed against novel evasions.
- **Attack surface** — The total set of points where an attacker can interact with or supply data to a system.
- **Authentication** — Verifying who a principal is. A prerequisite for authorization but entirely distinct from it.
- **Authorization** — Determining what an authenticated principal is permitted to do or access; must be enforced server-side on every request.
- **Auto-escaping** — A framework default that encodes interpolated values for the output context automatically, unless a developer explicitly uses an escape hatch.
- **Blast radius** — The scope of damage an exploited vulnerability can cause; weighed alongside exploitability when prioritizing.
- **Blocklist** — A list of disallowed inputs/destinations; weaker than allow-listing because attackers route around it via new encodings, redirects, and edge cases.
- **Broken access control** — A flaw where a user performs an action or reads data they should not be permitted to; covers both horizontal and vertical privilege escalation.
- **Centralized authorization** — Routing every request through one deny-by-default authorization layer rather than scattering checks; a forgotten check fails safe.
- **Client-side validation** — Browser-side checks for UX only; the attacker controls the request and can bypass them entirely.
- **Cloud metadata endpoint** — An internal HTTP address cloud instances query for configuration and often short-lived credentials; a frequent SSRF target.
- **Command injection** — Injection where untrusted data becomes part of a shell command; avoided by passing arguments as arrays with no shell invoked.
- **Compensating control** — A control that assumes a vulnerability may still exist and limits the damage (CSP, WAF, egress proxy), rather than eliminating it by construction.
- **Content-Security-Policy (CSP)** — A response header restricting where scripts/styles/resources may load from; compensating for XSS, not a substitute for encoding; `unsafe-inline` largely negates it.
- **Contextual output encoding** — Encoding untrusted data per its exact output context (HTML body/attribute, JS string, URL, CSS); the primary structural fix for XSS.
- **CORS** — Browser rules governing which origins may read cross-origin responses; credentialed wildcard origins are a common, high-impact misconfiguration.
- **Cryptographic failure** — Mishandling secrets or crypto primitives: plaintext/fast-hashed passwords, hardcoded keys, weak algorithms, predictable randomness.
- **CSPRNG** — Cryptographically secure pseudo-random number generator; required for tokens, keys, and nonces. `Math.random()` and similar do not qualify.
- **Data-flow analysis** — Tracing data from sources to sinks to determine whether untrusted data can reach a dangerous operation unguarded.
- **Data-only format** — A serialization format (JSON, etc.) producing plain data rather than live objects, eliminating native-deserialization RCE risk; still needs schema validation.
- **Default-deny** — An authorization posture where access is refused unless explicitly granted; a missing check fails safe.
- **Defense in depth** — Layering controls of genuinely different kinds (structural core + compensating layers) so one bypass doesn't equal full compromise.
- **Dependency scanning** — Automated checking of third-party libraries against known-vulnerability databases, ideally gating CI.
- **DNS rebinding** — An SSRF evasion where a hostname resolves to a benign IP at check time and an internal IP at fetch time; defeated by resolving once and pinning the validated IP.
- **DOM-based XSS** — XSS occurring entirely client-side: JS reads an untrusted source and writes to a dangerous sink; server-side encoding cannot help.
- **Egress proxy** — A network chokepoint enforcing an outbound destination allow-list; makes SSRF structurally hard regardless of app-layer bypasses.
- **Escape hatch** — A framework API deliberately bypassing default safety (`dangerouslySetInnerHTML`, `bypassSecurityTrustHtml`, `| safe`); the most common XSS hiding place.
- **Escaping** — Transforming characters so an interpreter treats them as literal data; a useful secondary layer, weaker than parameterization/contextual encoding as a primary fix.
- **Exploit test** — A test reproducing an attack against vulnerable code (passes), then failing to exploit the fixed code; proof a fix actually works.
- **Exploitability** — How realistically a vulnerability can be exploited in practice; multiplied against blast radius for prioritization.
- **Function-level access control** — Authorization on whether a principal may invoke a particular operation at all, as opposed to object-level authorization on specific resources.
- **Gadget chain** — Classes already on an application's path that, when deserialized in a crafted order, chain into code execution; the mechanism behind most deserialization RCE.
- **Guardrail** — A platform/pipeline mechanism enforcing a safe practice automatically; one that only warns is not a guardrail.
- **Horizontal vs. vertical privilege** — Horizontal: another user's data at the same level. Vertical: escalating to a higher privilege level.
- **IDOR** — Insecure Direct Object Reference; exposing an identifier and acting on it without verifying the requester's access.
- **Injection** — Untrusted data changing a command's meaning/structure rather than serving as a plain value, across SQL, shell, NoSQL, template, or LDAP interpreters.
- **Insecure deserialization** — Deserializing attacker-controlled bytes with a native object format, enabling RCE via gadget chains.
- **Loopback** — The local-host interface (`127.0.0.1`, `::1`); a prized SSRF target for services assumed unreachable externally.
- **Mass assignment** — Binding a request body directly onto a model, letting an attacker set unintended fields; fixed with an explicit bindable-field allow-list.
- **NoSQL injection** — Injection where a request body is deserialized into a query object, letting an attacker inject operators instead of plain values.
- **ORM** — Object-Relational Mapper; parameterizes by default but reintroduces injection via raw-query escape hatches.
- **OWASP Top 10** — A periodically revised community list of the most impactful web security risk categories; a qualitative map, not a fixed specification.
- **Parameterized query / Prepared statement** — Query template and data values travel on separate channels; input can never be parsed as SQL syntax.
- **Password hashing function** — A deliberately slow, salted function (bcrypt/Argon2/scrypt/PBKDF2-category) for password storage; fast general-purpose hashes are unsafe here.
- **Path traversal** — Using crafted `../` sequences to escape an intended directory; fixed by resolving and verifying the final path stays within the intended root.
- **Principal** — The authenticated identity on whose behalf a request is made; authorization decisions evaluate against it.
- **Redirect** — An HTTP response pointing elsewhere; an SSRF/open-redirect evasion when destinations aren't re-validated.
- **Reflected XSS** — Payload included in the request and echoed in the immediate response.
- **Remediation** — The fix applied to close a vulnerability; classified structural (eliminates the class) or compensating (reduces risk).
- **Remote code execution (RCE)** — An attacker causing arbitrary code to run on the server; a possible outcome of deserialization or injection flaws.
- **Residual risk** — The risk remaining after a control is applied; naming it honestly is the discipline that separates expert remediation from theater.
- **Salt** — Unique random data combined with a password before hashing so identical passwords yield different hashes.
- **Sanitization** — Parsing untrusted markup and keeping only a vetted allow-list of tags/attributes; distinct from encoding.
- **SAST** — Static Application Security Testing; automated source scanning for vulnerability patterns, typically gating CI.
- **Schema validation** — Verifying parsed data's structure/types before use; pairs with data-only formats.
- **Second-order flow** — Untrusted input stored safely at one point, then retrieved and used unsafely elsewhere; commonly missed because entry and sink are in different code paths.
- **Secret management** — Storing credentials in a dedicated store rather than source/config, so hardcoding becomes a deploy-time failure.
- **Secret scanning** — Automated credential-pattern detection in commits/diffs, blocking before merge.
- **Secure by default** — Safe behavior is the default; the unsafe path requires conspicuous, flagged effort.
- **Security headers** — Response headers (CSP, HSTS, X-Content-Type-Options) enforcing protective browser behavior; missing them is a common low-effort-to-fix misconfiguration.
- **Security misconfiguration** — Vulnerabilities from insecure settings rather than logic errors: default creds, verbose errors, directory listing, permissive CORS, debug mode, unpatched components.
- **Security review** — Code review tracing untrusted data from sources to sinks, confirming a control guards each dangerous path.
- **Security theater** — Controls providing reassurance without meaningfully reducing risk; the master identifies and explicitly rejects these.
- **Server-side request forgery (SSRF)** — Coercing the server into requesting attacker-chosen destinations, abusing its trusted network position.
- **Server-side template injection** — Untrusted input evaluated by a template engine rather than rendered as literal text; potentially leads to code execution.
- **Server-side validation** — Authoritative re-verification on the server, independent of any client-side checks.
- **Sink** — A dangerous operation where untrusted data could cause harm (query execution, HTML render, deserialization, outbound fetch, redirect).
- **Source** — A place untrusted data enters the system: params, bodies, headers, cookies, files, webhooks, or previously stored user-supplied data.
- **SQL injection** — Injection into a SQL interpreter via concatenated queries; fixed structurally with parameterization.
- **Stored XSS** — Payload persisted server-side, executing for every subsequent viewer.
- **Structural control** — A control making a vulnerability impossible by construction (parameterization, contextual encoding, centralized default-deny authorization, egress allow-listing).
- **Taint** — A conceptual label marking data as untrusted; tracing it to sinks is the operational core of source-to-sink review.
- **Threat modeling** — A lightweight, up-front analysis of trust boundaries and required controls, done before code is written.
- **TOCTOU (Time-of-check to time-of-use)** — A race where a validated value differs by the time it's used; DNS rebinding is the canonical SSRF instance.
- **Trust boundary** — The seam where data crosses from untrusted to trusted context; every crossing requires a matching control.
- **Unsafe-inline** — A CSP keyword permitting inline scripts/styles; its presence largely negates CSP's XSS protection.
- **Untrusted input** — Any data the server did not produce itself, including previously stored user-supplied values.
- **Work factor** — A tunable cost parameter in a password-hashing function, raised over time as hardware gets faster.
- **XSS (Cross-site scripting)** — Injection of attacker-controlled script executing in another user's browser session; stored, reflected, or DOM-based.
