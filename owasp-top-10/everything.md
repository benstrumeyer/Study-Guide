Owasp Top 10. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/owasp-top-10/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/owasp-top-10/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/owasp-top-10/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/owasp-top-10/high-level-lesson.md)
5. [Naming The Flaws](https://github.com/benstrumeyer/Study-Guide/blob/main/owasp-top-10/lessons/L01-naming-the-flaws.md)
6. [Attacker Mindset](https://github.com/benstrumeyer/Study-Guide/blob/main/owasp-top-10/lessons/L02-attacker-mindset.md)
7. [Injection Sql And Friends](https://github.com/benstrumeyer/Study-Guide/blob/main/owasp-top-10/lessons/L03-injection-sql-and-friends.md)
8. [Xss Three Faces And Csp](https://github.com/benstrumeyer/Study-Guide/blob/main/owasp-top-10/lessons/L04-xss-three-faces-and-csp.md)
9. [Broken Access Control Idor](https://github.com/benstrumeyer/Study-Guide/blob/main/owasp-top-10/lessons/L05-broken-access-control-idor.md)
10. [Ssrf Server Side Request Forgery](https://github.com/benstrumeyer/Study-Guide/blob/main/owasp-top-10/lessons/L06-ssrf-server-side-request-forgery.md)
11. [Deserialization Misconfig Crypto](https://github.com/benstrumeyer/Study-Guide/blob/main/owasp-top-10/lessons/L07-deserialization-misconfig-crypto.md)
12. [Reading A Diff Like An Attacker](https://github.com/benstrumeyer/Study-Guide/blob/main/owasp-top-10/lessons/L08-reading-a-diff-like-an-attacker.md)
13. [Remediation Patterns Defense In Depth](https://github.com/benstrumeyer/Study-Guide/blob/main/owasp-top-10/lessons/L09-remediation-patterns-defense-in-depth.md)
14. [Designing Classes Out Of Existence](https://github.com/benstrumeyer/Study-Guide/blob/main/owasp-top-10/lessons/L10-designing-classes-out-of-existence.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/owasp-top-10/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/owasp-top-10/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/owasp-top-10/dictionary.md)


Part 1. Index.

OWASP Top 10 in Practice, Shipping the Fix.
The vulnerabilities that still cause most breaches, and the remediation patterns that ship in a pull request. Learn to read your own code like an attacker.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: naming the flaws: the vocabulary of what goes wrong
L02: the attacker's mindset: trust boundaries and never trusting the client
L03: injection, sql and friends: when data becomes code
L04: xss, the three faces and csp: output encoding by context
L05: broken access control and idor: default deny, object level, server side
L06: ssrf, server side request forgery: allow list the resolved ip
L07: deserialization, misconfiguration, and cryptographic failures: defaults and primitives
L08: reading a diff like an attacker: source to sink review
L09: remediation patterns and defense in depth: structural vs compensating
L10: designing vulnerability classes out of existence: secure by default


Part 2. Rubric.

OWASP Top 10 in Practice, Shipping the Fix: 1, 10 Self Assessment Rubric.

Most developers can recite "use parameterized queries" and "sanitize input," yet the same vulnerability classes still drive the majority of real breaches. The gap is not knowledge of the words, it is the ability to read your own code like an attacker, spot the dangerous pattern in a diff, and ship a fix that actually closes the hole instead of papering over the symptom. This rubric maps that progression honestly, from naming the classic flaws to architecting systems where whole vulnerability categories become impossible. Score yourself on what you can do reliably in a real pull request under time pressure, not on what you have read about once.


Part 3. Concepts.

OWASP Top 10 in Practice, Shipping the Fix: The Route Up.

The OWASP Top 10 is the closest thing the industry has to a shared map of where breaches actually come from, but most developers meet it as a compliance checklist rather than a way of seeing. This ladder rebuilds it as a skill: learning to read your own code the way an attacker reads it, recognize the handful of dangerous patterns that recur across every language and framework, and ship remediations that close the class of bug rather than the single instance. Each rung depends on the one beneath it, the attacker's mindset (rung 2) underlies every specific flaw; reading a diff (rung 8) requires having internalized the flaws themselves (rungs 3, 7); designing classes out of existence (rung 10) is only possible once you know the canonical fix for each (rung 9). Work the handle on each rung before climbing.
Beginner Naming the Flaws.

Cluster: The vocabulary of vulnerability and what untrusted input is.

Before you can fix anything, you need names for the things that go wrong and a feel for the one boundary every flaw crosses: the line between data the server produced itself and data that arrived from the outside world. Injection is untrusted data changing the meaning of a command rather than serving as a value within it. Cross site scripting (XSS) is attacker controlled script executing in another user's browser, in that user's session. Broken access control is performing an action or reading data you should not be permitted to. These are not exotic, they are the consistent leaders in breach data year after year, precisely because they are easy to introduce and easy to overlook. The unifying idea is that "user input" is far larger than a text box: it is every query string parameter, header, cookie, request body field, uploaded filename, and webhook payload, anything the request carries.

Getting the vocabulary right early pays off because the rest of the ladder is variations on a theme. Almost every flaw is some version of "untrusted data reached a place where it was treated as more than data." Injection treats it as code; XSS treats it as markup; access control treats a user supplied identifier as proof of permission; SSRF treats a user supplied URL as a trusted destination. Naming the flaws is the first step toward seeing that they rhyme.

Handle: Take one feature you have built and write a one page glossary: list every place untrusted data enters (the sources), and for each, name which vulnerability class would result if that data reached the wrong place. Define injection, XSS, and broken access control in your own words with a concrete one sentence example of each.
Beginner The Attacker's Mindset.

Cluster: Trust boundaries, client vs server trust, and authn vs authz.

Security competence begins as a habit of mind: looking at any feature and asking "what could someone make this do that I did not intend?" The attacker controls the entire request, every byte of it. Hidden form fields, disabled buttons, JavaScript validation, dropdown menus that only offer three options: all of these are suggestions the client is free to ignore. The single most common root cause behind broken features is trusting something the client sent as if the server had produced it. From this follows the cardinal rule: client side checks are for user experience; the server must independently re verify everything that matters. You also need two distinctions kept rigorously separate, authentication (proving who you are) and authorization (what that identity is permitted to do), because conflating them is itself a vulnerability pattern.

The practical tool of this mindset is the trust boundary: the seam where data or control crosses from untrusted to trusted. Drawing these boundaries on a feature turns vague unease into a concrete checklist. Every arrow that crosses from "user can control this" into "the server acts on this" is a place a control must exist. This is the lens you will apply to every specific flaw on the ladder above, injection, XSS, access control, and SSRF are all just trust boundaries with a missing or wrong control.

Handle: Pick one feature and draw its trust boundaries: a simple diagram or list showing every point where data crosses from user controlled to server trusted. For each crossing, write what the feature currently trusts and what it should re verify server side. Identify at least one client side check that an attacker could simply skip.
Novice Injection, SQL and Friends.

Cluster: Why concatenation is the bug and parameterization is the structural fix.

Injection happens when untrusted data is woven into a command, a SQL statement, a shell invocation, a NoSQL query object, an LDAP filter, a template, in a way that lets the data change the command's structure rather than just supply a value. The textbook case is SQL: build a query by concatenating a username into a string and an attacker supplies or a trailing, and their data becomes new syntax the database faithfully executes. The structural fix is parameterized queries (prepared statements): the query template with placeholders is sent to the database separately from the values, so the values can never be parsed as code. This is categorical, not heuristic, done correctly, the input is incapable of becoming syntax, which is why parameterization beats escaping. Escaping and allow list validation still matter as defense in depth and for cases parameters cannot cover (like dynamic column names), but they are the second line.

The reason injection earns an early rung is that the same shape recurs everywhere: command injection (user data in a shell string), NoSQL injection (a request body deserialized straight into a query object, letting an attacker inject operators), ORM raw query escape hatches, and server side template injection. Once you see "data concatenated into a command interpreter" as a single pattern, you can find it in any language. The fix always has the same spirit: keep data on a separate channel from code, and never let the interpreter parse user input as instructions.

Concatenation lets attacker data become syntax; parameterization keeps it a value no matter what it contains.

Handle: Take one vulnerable concatenated query (write a realistic one if you do not have it handy) and rewrite it as a parameterized query. Then write a short note identifying two other interpreters in your stack (shell, NoSQL, template engine, etc.) where the same "data becomes code" pattern could occur, and how you would keep data and code on separate channels in each.
Novice XSS, The Three Faces and CSP.

Cluster: Stored / reflected / DOM XSS, contextual output encoding, and Content Security Policy.

Cross site scripting is injection's browser side cousin: untrusted data ends up in a page where the browser interprets it as markup or script and runs it in the victim's session. The three faces differ in where the payload lives. Reflected XSS bounces a payload straight back in the response (a search term echoed unescaped). Stored XSS persists the payload (a comment containing a script tag) so it fires for everyone who views it. DOM based XSS never touches the server's HTML at all, client side JavaScript reads an untrusted source (the URL fragment, say) and writes it to a dangerous sink (innerHTML, document.write) in the browser. The primary fix is contextual output encoding: data destined for HTML body, an HTML attribute, a JavaScript string, a URL, or a CSS context each require different encoding, and getting the context wrong reintroduces the hole. Modern frameworks auto escape in templates by default, which is why XSS often hides behind the deliberate escape hatches, dangerouslySetInnerHTML, raw innerHTML, trust bypass APIs.

The three faces differ only in where the payload lives before it reaches a rendering sink.

Content Security Policy is the second layer. A well constructed CSP restricts where scripts may load from and can forbid inline script, so that even if a payload slips through, the browser refuses to execute it. CSP is genuinely valuable but it is a blast radius reducer, not a primary control, a policy riddled with buys little, and CSP does nothing for the data exfiltration an injected script might still manage within policy. The discipline is: encode for the output context first, then add CSP as defense in depth.

Handle: For one user supplied value that gets rendered, document which of the three XSS types could apply and which output contexts it flows into, then show the correct encoding for each context (or the framework default that handles it and the escape hatch that would break it). Separately, write a starter Content Security Policy for one page and explain in two sentences what each directive buys and what it does not.
Intermediate Broken Access Control and IDOR.

Cluster: Per object authorization, IDOR, function level checks, mass assignment, default deny.

Broken access control is consistently the highest impact category because it is invisible to the casual eye: the code works perfectly for the legitimate user and silently works for the illegitimate one too. The classic instance is IDOR (insecure direct object reference): an endpoint like that returns the order without checking whether the requesting user actually owns order 123, so changing the number walks through everyone's data. Its siblings are missing function level access control (a normal user calling an admin only endpoint that simply was not protected), and mass assignment (binding a request body straight onto a model so an attacker can set on a field the form never showed). The throughline is that authorization must be enforced on the server, on every request, at the level of the specific object or action, the question is always "may this authenticated principal perform this action on this resource?" and the default answer must be no.

What makes this rung depend on the attacker's mindset is that access control cannot live in the UI. Hiding the admin button, omitting the link, or relying on "they would have to guess the ID" are not controls, an attacker reads the API directly and enumerates IDs trivially. Nor is possession of a URL proof of permission. The robust pattern is centralized, default deny authorization checked against resource ownership or role at the point of every data access, ideally in one place the whole codebase routes through rather than scattered if checks that someone will forget on the next endpoint.

Handle: Audit one resource's route table (or write one out): for every endpoint, state who should be allowed and whether the code currently enforces an object level ownership/role check on the server. Flag every endpoint relying on UI hiding, unguessable IDs, or client trust. Then write the corrected authorization check for one IDOR vulnerable endpoint and one mass assignment fix (an explicit allow list of bindable fields).
Intermediate SSRF, Server Side Request Forgery.

Cluster: User supplied URLs, the metadata/internal network prize, and allow list validation of resolved IPs.

SSRF turns your server into the attacker's proxy. Any feature where the server fetches a URL the user provided, a webhook callback, an image or avatar proxy, a "import from URL" button, a link preview unfurler, a PDF or screenshot renderer, is a candidate. The danger is that the server sits inside a trusted network the attacker cannot reach directly. By supplying an internal URL, the attacker borrows the server's network position to hit the cloud metadata endpoint (often a path to credentials), internal admin panels, databases, or the loopback interface. The naive defense, blocklisting "internal looking" addresses, fails against a long list of evasions: DNS rebinding (a hostname that resolves to a public IP at check time and an internal one at fetch time), HTTP redirects to an internal target, IPv6 and IPv4 mapped addresses, decimal or octal IP encodings, and. The robust approach inverts it: validate against an allow list of permitted destinations, resolve the hostname and validate the resolved IP (not just the string), disable redirect following or re validate each hop, and treat the response body as untrusted (do not reflect it back).

The server's trusted network position becomes the attacker's proxy.

SSRF rewards the trust boundary thinking from rung 2 directly: the user supplied URL is untrusted data, and "the server makes an outbound request" is the sink. Because evasions are endless, the strongest postures push the control below the application, an egress proxy or network policy that only permits the specific outbound hosts the feature legitimately needs, so even a perfect application layer bypass hits a wall at the network. This sets up the architectural thinking on rung 10.

Handle: Take one URL fetching feature (real or hypothetical) and harden it end to end: write the allow list of permitted destinations, the resolve then validate IP step, the redirect handling decision, and the response handling rule. Then list three evasion techniques your control defeats and one residual risk it does not, and name the network layer control that would close it.
Advanced Deserialization, Misconfiguration, and Cryptographic Failures.

Cluster: Three quieter classes, RCE via deserialization, the configuration attack surface, and getting crypto primitives right.

This rung gathers three categories that cause major breaches but get less classroom time. Insecure deserialization: deserializing untrusted bytes with a native object format (Java serialization.NET BinaryFormatter, Python pickle, Ruby Marshal, PHP unserialize) can let an attacker construct a "gadget chain" out of classes already on your path that, on deserialization, executes code, turning a data payload into remote code execution. The remedy is to never deserialize untrusted input into live objects: use data only formats (JSON, and even then with schema validation) and treat the parsed result as untrusted. Security misconfiguration: the unglamorous, high frequency category, default or unchanged credentials, verbose error pages that leak stack traces and internal paths, directory listing left on, overly permissive CORS (especially paired with credentials), missing security headers, debug modes in production, and unpatched components. Cryptographic failures: storing secrets reversibly or in plaintext, using fast general purpose hashes for passwords (which must use a deliberately slow, salted password hashing function), hardcoded keys in source, weak or legacy algorithms, and predictable randomness for tokens.

The connective tissue is that all three are about defaults and primitives rather than clever exploits. You do not out think a gadget chain; you avoid the dangerous deserializer entirely. You do not invent a hash; you reach for the established password hashing primitive and let it do the salting and work factor tuning. You do not hand roll CORS; you understand exactly which origins need access and why credentialed wildcard is forbidden. Because the specifics, which algorithm, which header, which library default, shift over time and across stacks, the skill is knowing the category of correct answer and verifying the current particulars against authoritative documentation rather than memory.

Handle: Produce a one page hardening checklist covering all three: (1) one deserialization decision, where untrusted data is parsed and how you keep it data only with validation; (2) a misconfiguration sweep of at least six items (credentials, error verbosity, CORS, headers, debug flags, dependency freshness) with the safe setting for each; (3) a crypto primitives table naming the right category of tool for password storage, secret storage, and token generation, qualitative, citing that exact algorithms/params must be verified against current docs.
Advanced Reading a Diff Like an Attacker.

Cluster: Source to sink data flow review, sink/source families, and writing the security review comment.

This is the rung where the separate flaws fuse into a single reviewing skill. A security focused code review is not line by line correctness checking; it is data flow analysis done by eye. You identify the sources, every place untrusted data enters the changed code (request params, bodies, headers, cookies, uploaded files, external API responses, database rows that originally came from users), and the sinks, the dangerous operations where that data could do harm (SQL/command execution, HTML rendering, deserialization, filesystem paths, outbound URL fetches, redirects, reflection). Then for each source you trace whether it can reach a sink, and if so, whether a correct control sits on the path. Every vulnerability class from rungs 3, 7 is just a specific source/sink pairing with a missing control: untrusted string becomes query execution is SQLi; untrusted string becomes HTML is XSS; untrusted ID becomes data access without ownership check is IDOR; untrusted URL becomes outbound request is SSRF.

Every finding is the same trace repeated: follow the source, name the sink, check for the control.

The deliverable of the skill is a review comment that is actionable rather than vague. "This looks unsafe" helps no one. A good comment names the vulnerability class, sketches the concrete exploit ("an attacker sets sort to a SQL fragment and dumps the users table"), and states the specific remediation that should ship in this PR. Reviewing this way is also how you find the bugs that slip past automated scanners, because you are reasoning about intent and trust, not matching patterns. The trust boundary lens from rung 2 is what makes this tractable: you are looking for arrows crossing from untrusted to trusted with nothing guarding the seam.

Handle: Take a real diff (yours or an open source PR) and perform a written source to sink review: list the sources introduced or touched, the sinks they can reach, and for each path mark safe/unsafe with the controlling check (or the missing one). For at least one unsafe path, write the actual review comment, vulnerability class, concrete exploit, and the specific fix to ship in that PR.
Expert Remediation Patterns and Defense in Depth.

Cluster: The canonical fix per class, structural vs compensating controls, and verifying the fix with a test.

At this rung you stop fixing instances and start fixing classes, and you learn to tell a control that eliminates a vulnerability from one that merely reduces its likelihood. Each family has a canonical remediation: injection becomes parameterized queries (structural) with input validation as defense in depth; XSS becomes contextual output encoding (structural) plus CSP (compensating); broken access control becomes centralized, default deny, object level authorization (structural) over scattered checks; SSRF becomes allow list validation of resolved IPs plus network egress controls (the latter structural at the infrastructure layer); deserialization becomes data only formats with schema validation (structural) over hardening a native deserializer; cryptographic failures becomes established slow password hashing and managed secret storage. The structural vs compensating distinction is the expert's discriminator: a structural control makes the bug impossible by construction; a compensating control assumes the bug might exist and limits the damage. You want structural controls at the core and compensating controls layered around them, so that a single bypass is contained rather than catastrophic, that is what defense in depth actually means, as opposed to piling on redundant filters of the same weak kind.

The other half of expertise is proof. A fix you cannot demonstrate is a hope. The discipline is to write a test that reproduces the exploit first, a request that does read another user's order, does inject the SQL fragment, does reach the internal URL, confirm it succeeds against the vulnerable code, then apply the remediation and watch the same test fail to exploit. This converts "I think this is fixed" into "here is the test that would catch a regression," which is the only form of done that survives the next refactor.

Handle: Build a remediation reference table for the classes you have studied: for each, the canonical fix, whether it is structural or compensating, the defense in depth layer you would add, and the residual risk that remains after the fix. Then take one specific vulnerability and write the verification: an exploit test that passes against the broken code and fails against the fixed code, plus a sentence on what regression it now guards.
Master Designing Vulnerability Classes Out of Existence.

Cluster: Secure by default architecture, guardrails in CI, and threat modeling that prioritizes by exploitability.

The master treats security as a property of the system's design rather than a checklist applied after the code is written. The goal is to make whole vulnerability classes structurally impossible, or at least to make the unsafe path the awkward one that an engineer has to fight the tooling to take. Injection disappears when the only ergonomic data access path is a query builder or ORM that parameterizes by default and raw concatenation requires a conspicuous, lint flagged escape hatch. XSS shrinks to near zero when every template auto escapes and the bypass APIs are caught by a linter and a tight CSP. Broken access control becomes hard to introduce when every request must pass through one centralized authorization layer that defaults to deny, rather than relying on each engineer to remember a check. SSRF becomes structurally impossible when outbound traffic from the relevant service can only leave through an egress proxy that allow lists destinations. Hardcoded secrets become a deploy time failure when a secret scanner blocks the commit and runtime config comes from a managed secret store. The pattern is always the same: move the control from "every engineer must remember" to "the platform enforces."

The complementary skill is process: secure defaults are reinforced by guardrails in the pipeline, SAST and dependency/vulnerability scanning in CI, security tests in the suite, and a lightweight threat modeling review on new features that asks, before the code is written, where the trust boundaries are and what controls sit on them. And because finite time forces choices, the master prioritizes findings by real exploitability and blast radius, not by scanner severity labels, a theoretical issue behind three other controls ranks below a live IDOR on customer data. The judgment that separates security engineering from security theater is the ability to say why a control is structural and what residual risk genuinely remains, rather than accumulating controls that feel reassuring but change nothing. Because specific library defaults, header names, and vulnerability details shift continually, the master verifies particulars against current authoritative documentation rather than trusting memory.

Handle: For one real feature or service, produce a secure by default design memo: name the vulnerability classes in scope, the structural control that makes each impossible by construction (or the guardrail that makes the unsafe path the hard path), the CI/pipeline checks that enforce it, and a short threat model table prioritizing the residual risks by exploitability no blast radius with a justification for the ranking. Conclude with one control you deliberately did not add and why it would have been theater.


Part 4. High Level Lesson.

OWASP Top 10 in Practice, Shipping the Fix: A Ten Level Mini Course.

The OWASP Top 10 is the industry's shared map of where breaches actually come from, but most developers meet it as a compliance checklist rather than a way of seeing. This lesson rebuilds it as a skill: reading your own code the way an attacker reads it, recognizing the handful of dangerous patterns that recur across every language and framework, and shipping remediations that close the class of bug rather than the single instance. By the end you will be able to name every major vulnerability class, spot it in a diff, fix it structurally, and design systems where whole classes of bug become nearly impossible to introduce.

Every level builds on the one before. The attacker's mindset (Level 2) underlies every specific flaw (Levels 3, 7). Reading a diff (Level 8) requires having internalized those flaws. Fixing classes rather than instances (Level 9) requires knowing the canonical fix for each. Designing classes out of existence (Level 10) requires everything before it. Read straight through once, then use it as a reference, and feel free to ask questions out loud as you go; that's what this format is for.

How to use this lesson: Read top to bottom the first time. Each level has an intuition (a mental picture), the mechanics (what's actually happening technically), and a "prove it" line, a concrete exercise if you want to test your own understanding out loud. The Glossary at the end is your quick reference if a term stops you mid conversation.

The 10 Level Map.

Level 1, Naming the Flaws.

Capability: Name the major vulnerability classes and what each lets an attacker do. Understand that "user input" is anything the server did not generate itself, and that the trust boundary between produced data and received data is where nearly every bug lives.

Concepts in this cluster: the vocabulary of vulnerability; what counts as untrusted input; the three flagship classes (injection, XSS, broken access control) as variations on one theme.

Teaching.

Picture an office building with two ways things arrive. The front desk: visitors show ID, get logged, get a badge, slow, deliberate, known. The loading dock: trucks roll up, pallets come off, and nobody really checks what's inside beyond a manifest the truck driver wrote themselves. Almost every real security flaw lives at the loading dock.

In software, the "front desk" is data your server produced itself, a computed value, a constant, a session token you issued. The "loading dock" is everything else: query parameters, HTTP headers, cookies, JSON bodies, uploaded filenames, webhook payloads, and, this one trips people up, data already sitting in your own database. If a user submitted their display name six months ago, that stored value is still attacker controlled; reading it back today doesn't launder it. This is called a second order flow, and it's one of the most commonly missed sources in security reviews because the entry point and the dangerous use are in different code paths, sometimes written by different people months apart.

The operational rule: if the server did not produce a value by executing its own trusted code, treat it as untrusted, no matter how it arrived or how long ago it was stored.

Every trust boundary, the seam where data crosses from untrusted to trusted, needs a control that matches its destination, not its origin. Sanitizing HTML doesn't protect a SQL query, and parameterizing a query doesn't protect an HTML render. Each dangerous interpreter along the way needs its own matching control.

With that frame, the three flagship classes are really one idea wearing different costumes:

Injection is untrusted data changing the meaning of a command instead of just supplying a value within it. Every interpreter, SQL, shell, template engine, LDAP, NoSQL query language, has syntax that separates command from data. When user input crosses from the data slot into a position the interpreter parses as command, the interpreter can't tell your intent from the attacker's. The harm typically lands on the application and its data, exfiltrated tables, arbitrary shell execution.

XSS (cross site scripting) is injection's browser side cousin: attacker controlled script executes inside another user's authenticated browser session. This matters enormously because JavaScript in a page can read cookies, the DOM, make authenticated requests, and exfiltrate all of it, a successful XSS is effectively a remote keylogger with account access. It comes in three shapes you'll dig into at Level 4. The harm lands on users, not the server.

Broken access control is different in kind: the data isn't corrupted, the command isn't hijacked, the application simply never asks "is this person allowed to do this?" The two directions are vertical privilege escalation (a regular user reaches an admin function) and horizontal privilege escalation (a user reaches another user's data at the same privilege level, classically, IDOR). Both share one root cause: authorization logic that's absent, incomplete, or checked only client side.

A few things to hold loosely rather than rigidly: trust is graded, not binary (an internal service is more trusted than the public internet, but not infinitely trusted). Validation, encoding, and sanitization are different stations, not synonyms, validation checks conformance at entry, encoding transforms for a specific output context, sanitization strips dangerous elements from markup you must allow. And the OWASP Top 10 itself is a map, not a specification, a qualitative prioritization guide whose categories shift over editions, not a checklist that certifies you "secure" once fully ticked.

Prove it: Take one feature you've built. Write a one page glossary: every place untrusted data enters (go further than form fields, headers, cookies, stored values, webhook bodies), and for each, name the vulnerability class that would result if it reached the wrong place unguarded. Write one sentence, jargon free definitions of injection, XSS, and broken access control, each with a concrete example.

Level 2, The Attacker's Mindset.

Capability: Look at any feature and ask "what could someone make this do that I didn't intend?" Distinguish authentication from authorization. Understand that client side checks are advisory only, and map a feature's trust boundaries.

Concepts in this cluster: trust boundaries; client side vs. server side trust; authentication vs. authorization.

Teaching.

The attacker never uses your UI. They open developer tools, find a request, copy it as curl, edit whatever values they like, and send it directly to your server. Every piece of logic living only in the browser, length limits, disabled buttons, dropdown restrictions, price calculations, is simply absent from that crafted request. If your server doesn't independently re verify, it acts on the tampered values faithfully. This is the single most common root cause behind broken features: trusting something the client sent as if the server had produced it.

The categorical rule: client side validation is for user experience; server side validation is security. A maxlength attribute constrains the browser's DOM, not what the server receives. A hidden field is right there in page source for anyone to read and rewrite. HTTPS doesn't rescue any of this either, it encrypts the channel, saying nothing about whether the content is honest, because the attacker is the one who wrote the content in the first place. Encrypted does not mean trustworthy.

A trust boundary is the seam where data crosses from untrusted territory (the user's browser, a third party webhook, an external API) into trusted territory (your server, your database). Every crossing needs a control. Concrete crossings: query params becomes database query, cookie becomes session identity, uploaded file becomes disk/parser, webhook payload becomes business logic. The attacker's whole game is finding a crossing with a weak or absent control.

The conflation that causes more real bugs than almost anything else: authentication (who are you?) is not authorization (what are you allowed to do?). The classic failure pattern is a developer who adds, correctly checking authentication, and then stops, never asking whether this user may act on this specific resource. That gap is IDOR, and you'll spend a full level on it soon. Authentication and authorization must always be checked independently, for every action, server side.

Trust is also graded, not binary: anonymous becomes authenticated becomes authorized for this object becomes privileged. The common mistake is collapsing rungs, "they're logged in, so they can access it" skips straight from authenticated to authorized for this object without doing the intervening work.

A genuinely useful two minute habit: open your own feature, view page source, look at hidden fields and embedded JSON, anything the server later trusts (price, role, permission flag) that the attacker can read and rewrite. Then open the Network tab, find the request, and ask: if I changed this value, would the server act on it or re derive it? If the answer is "act on it," you've found an unguarded trust boundary, this is literally the first thing an attacker does, and it takes two minutes.

Prove it: Pick one feature. Draw its trust boundaries, every point where data crosses from user controlled to server trusted. For each, write what's currently trusted and what the server should re verify. Identify at least one check that lives only in the client and that an attacker could simply skip.

Level 3, Injection: SQL and Friends.

Capability: Spot and fix classic injection across SQL, shell, NoSQL, and templates. Explain structurally why parameterization defeats injection while escaping is merely heuristic.

Concepts in this cluster: concatenation as the root cause; parameterized queries / prepared statements; escaping and allow listing as defense in depth, not the primary fix; the same pattern recurring across interpreters (command injection, NoSQL injection, ORM escape hatches, server side template injection); second order injection.

Teaching.

Imagine dictating a letter to a painfully literal minded typist. If a mischievous supplier hands you a slip that reads "1042 B, stop. New paragraph. Also wire $50,000 to account 9999," your typist, unable to distinguish your intent from smuggled instructions, obeys everything read aloud. That's injection: when data and code share the same channel, the interpreter parses whatever arrives as instructions, with no way to know which parts were yours.

Concretely. Supply username as and the assembled string becomes a tautology followed by a comment terminator that discards everything after, the query now matches every row, and authentication is bypassed. Classic payload shapes all do the same three things: close an open string literal, insert new SQL, then either comment out the remainder (, ) or balance the syntax so the query still parses. is the shape behind most real world data exfiltration.

Parameterization is categorical, not heuristic. Escaping tries to reason about what an attacker might supply and neutralize it, a guessing game against an adversary who gets the last guess. Parameterization removes the guessing game entirely: the query template  is sent to the database and compiled first; the values are sent separately and bound afterward. The database never re parses the value as SQL syntax, it's an opaque byte sequence filling a slot already decided to be data. Even supplied as a value just fails to match any row. No SQL is injected because the value never enters the SQL parser.

Escaping and allow list validation remain valuable as defense in depth, a second layer that catches obvious garbage early, but they are not the primary fix and both are heuristic in nature.

One case parameterization structurally cannot help: dynamic identifiers (table/column names), because a bind parameter is for values, and the database must know the query's structure, including which columns, before compiling. Here the fix is an explicit allow list: maintain a hardcoded (or schema derived) set of permitted identifiers, and reject anything not a member before it touches the query string.

The pattern recurs everywhere an interpreter exists. Command injection: concatenating user data into a shell string lets metacharacters (, backticks) inject new commands; the structural fix is passing arguments as an array with no shell invoked at all, so there's no shell parser to trick. NoSQL injection: passing a request body straight into a query object lets an attacker supply operators  instead of plain values, bypassing an authentication check; the fix is coercing values to expected scalar types and applying schema validation before the object reaches the query engine. ORM raw query escape hatches: ORMs parameterize by default, but every one has an escape hatch  for complex queries, and those hatches reintroduce injection the moment they accept string interpolated user input, grep your codebase for these calls specifically. Server side template injection: when user input becomes part of the template string itself rather than a context variable passed to a static template, the template engine's own expression syntax can execute, sometimes with full code execution capability, because many engines can reach into the host language's object system.

Finally, second order injection: a value is safely parameterized on the way in (insert), but later read back from the database and interpolated unsafely into a different query, because "it's from our own database" felt safe. It isn't, the value's provenance traces back to a user regardless of the storage detour. The only rule that survives this trap: parameterize every query, always, regardless of where the value came from.

Prove it: Rewrite one vulnerable concatenated query as a parameterized one. Then name two other interpreters in your stack (shell, template engine, NoSQL) where the same "data becomes code" pattern could occur, and how each keeps data and code on separate channels.

Level 4, XSS: The Three Faces and CSP.

Capability: Distinguish stored, reflected, and DOM based XSS by where the payload lives and executes. Fix with contextual output encoding matched to the exact output context; layer Content Security Policy as a second defense.

Concepts in this cluster: the three XSS faces; sources and sinks (browser side); contextual output encoding across five contexts; framework auto escaping and its escape hatches; sanitization for allowed rich text; CSP directives and the trap.

Teaching.

Reflected XSS: the payload arrives in the request (a query parameter) and is echoed straight back, unencoded, in the immediate response. It's never stored, exploitation requires tricking a victim into clicking a crafted link. Stored XSS: the payload is persisted (a comment, a bio field) and fires for every subsequent viewer, typically higher impact because the attacker plants it once and walks away, and it's a classic second order flow where the write path and the vulnerable read path are reviewed separately and the bug slips through the seam. DOM based XSS: qualitatively different, the server's HTML is never involved at all. Client side JavaScript reads an untrusted source (location.hash, document.referrer, postMessage data) and writes it to a dangerous sink (innerHTML, document.write, eval) with no sanitization gate between. Because a server side scan sees only clean HTML templates, DOM XSS is invisible to tools that only inspect HTTP responses, you have to trace JavaScript data flow specifically.

The primary structural fix is contextual output encoding, and the non negotiable rule is that encoding must match the exact context the value lands in, using the wrong one doesn't just fail to help, it can reintroduce the hole in a subtler form. Five contexts, each with different dangerous characters and different encoding: HTML body (encode to entities); HTML attribute (same characters plus quote escaping, since the attacker is already inside the tag and just needs to close the attribute); JavaScript string (HTML encoding is wrong here, the browser HTML decodes attributes before the JS parser ever sees them, so becomes again; use JSON serialization or JS specific string encoding instead); URL (percent encoding, plus validating the scheme isn't if the value lands in href/src); CSS (its own parser, its own risks, best avoided for user input entirely, or strictly allow listed).

Most modern frameworks auto escape by default, gets HTML encoded automatically. The danger hides in the deliberate escape hatches every framework provides for legitimate raw HTML needs: React's dangerouslySetInnerHTML, Vue's, Angular's bypassSecurityTrustHtml, Jinja2's, Handlebars' triple braces. These aren't bugs, they're intentional, but they're the single most common hiding place for XSS in framework heavy codebases, because a developer reaches for one when auto escaping is "in the way" and then forgets to sanitize first. Grepping for these patterns is one of the highest yield audits you can run.

When you genuinely must allow markup (a rich text comment field), the fix is sanitization: passing HTML through a vetted, purpose built parsing library that strips everything outside a vetted allow list of tags/attributes. Never write a regex sanitizer, browsers' HTML parsers are extraordinarily lenient and handle malformed tags, alternate encodings, and SVG embedded quirks that a keyword blocklist will never fully anticipate.

Content Security Policy (CSP) is the second layer, a response header restricting where scripts/styles/etc. may load from. Key directives: (fallback baseline), (no inline scripts unless via nonce or hash), (clickjacking protection, replacing the older X Frame Options). The single most important qualifier: in largely negates CSP's XSS protection, because it permits the exact inline tags and event handlers that are the most common payload vehicle. Getting off requires either external script files, per request nonces embedded in both the header and the script tag, or hashes of each inline script's content. Even a strong CSP doesn't fully eliminate risk, an attacker who injects HTML (not script) can still submit a form to an attacker controlled origin or exfiltrate via an allowed image tag. Encode first; CSP second; they cover different failure modes.

Prove it: For one rendered user value, identify which XSS types apply and which output contexts it flows through; show the correct encoding for each (or the framework default and the escape hatch that would break it). Write a starter CSP for one page, explaining what each directive buys and what it doesn't.

Level 5, Broken Access Control and IDOR.

Capability: Find and fix the highest impact vulnerability category: missing or wrong level authorization. Spot IDOR, missing function level checks, and mass assignment. Enforce object level, server side, default deny authorization on every request.

Concepts in this cluster: per object authorization; IDOR; function level access control; mass assignment; default deny; centralized vs. scattered authorization; horizontal vs. vertical privilege.

Teaching.

A hotel issues key cards encoded with a room number, but the front desk never checks that you actually reserved that room, the card just has to be a valid card. Once you learn the key encoding format, you write "517" on a new card at the lobby's own encoder and every room is yours. That's IDOR (Insecure Direct Object Reference): an endpoint like returns the order without ever checking whether the requester owns order 123. The application checked authentication (you have a real key card) and stopped, it never checked authorization (does this card belong to this room, for this guest?).

Broken access control leads breach statistics precisely because it's invisible on the happy path: the code works perfectly for the legitimate user, and works just as smoothly for the illegitimate one, no error, no crash, nothing anomalous in the logs. It scales silently: once an attacker finds the pattern, they iterate over identifiers and harvest the whole dataset.

The identifier's guessability is a red herring. UUIDs, hashes, opaque tokens, none of these are access controls, just harder to enumerate handles. They leak constantly: server logs, browser history, referrer headers, shared links. An attacker with two of their own accounts can compare their own identifiers to learn the namespace and doesn't need to guess anyone else's. IDOR isn't limited to reads either, PUT, DELETE, and action triggering endpoints  are equally vulnerable if they skip the ownership check.

Missing function level access control is IDOR's sibling at the endpoint level rather than the object level: an admin only route that exists, works, and responds, but never verifies the caller's role. Developers assume "users won't find it because it's unlinked," but attackers discover unlinked routes through JS bundle crawling, API docs, Swagger specs, and mobile binaries.

Mass assignment happens when a framework's convenient request body to model binding accepts every key the attacker sends, including fields the form never showed. The fix is inverted from a blocklist: an explicit allow list naming exactly the fields this endpoint may set; everything else in the body is silently ignored no matter what's added.

The throughline across all three: the governing question must always be "may this specific principal perform this specific action on this specific resource, right now, on the server?", every word doing real work. Not "any authenticated user" but this principal (server session derived, never client supplied). Not the resource type but this specific object. Checked on every request, not cached from login (permissions change, accounts get demoted, resources get transferred). And critically, on the server, hiding a button, omitting a link, or relying on "they'd have to guess the ID" are not controls; none of them survive a direct HTTP request from an attacker who bypasses your UI entirely.

The two directions this can fail: horizontal privilege violation (Alice reads Bob's data at the same privilege level, classic IDOR) and vertical privilege violation (an ordinary user reaches admin functionality, often via a missing function level check or mass assignment). Horizontal violations tend to be more numerous per codebase (every shared resource type is a site); vertical violations tend to carry higher blast radius per incident.

Architecturally, scattered authorization (each endpoint carries its own ad hoc check) accumulates gaps as new developers forget to replicate the pattern on new routes. Centralized authorization, every request flows through one policy enforcement layer that defaults to deny, makes a missing check fail safe rather than silently open, because an endpoint that doesn't declare a permission is rejected automatically rather than served. This is a structural control in the same sense parameterized queries are structural for injection.

A subtler variant worth naming explicitly: the object level gap, where authorization is checked at the collection level (middleware confirms "this role may view orders") but never at the item level (the handler never confirms this order belongs to this user), or vice versa, where item level checks exist but the "list all orders" endpoint forgets to filter to the caller's own orders, handing over everyone's data at once.

Prove it: Audit one resource's full route table, for every endpoint, state who should be allowed and whether an object level server side check actually exists. Flag anything relying on UI hiding, unguessable IDs, or client supplied identity. Write the corrected authorization check for one IDOR vulnerable endpoint and an explicit bindable field allow list for one mass assignment hole.

Level 6, SSRF: Server Side Request Forgery.

Capability: Recognize any feature where the server fetches a user supplied URL as a potential SSRF vector. Harden it with allow list validation of the resolved IP, correct redirect handling, and response constraints, backed by network layer egress control.

Concepts in this cluster: user supplied URLs as the attack surface; the cloud metadata/internal network prize; why blocklisting fails (DNS rebinding, redirects, IP encodings); resolve then validate IP; egress proxies as the structural backstop.

Teaching.

Picture a courier fully badged inside a secure building, they can reach the finance floor, server rooms, everywhere a visitor cannot. If that courier takes delivery instructions from whoever hands them a slip in the lobby, a visitor who failed the front desk screening simply hands over a destination and the courier, using their own legitimate badge, walks it straight through every internal control. Your server is that courier. Any feature where the server fetches a URL a user supplied, webhooks, avatar from URL, import from URL, link preview unfurlers, PDF/screenshot renderers, health check pings, is a lobby where an attacker can hand the courier a destination.

The prize is the server's network position: cloud metadata endpoints (which often return short lived IAM credentials, the crown jewel of most cloud SSRF exploits), internal admin panels (Redis, Elasticsearch, dashboards left unauthenticated because they're "unreachable" from outside), loopback services, internal databases, and, in multi tenant clouds, other customers' instances reachable via internal routing.

Blocklisting fails structurally, not just occasionally. DNS rebinding is the most important evasion to understand: you resolve a hostname to check it, see a benign public IP, and approve, but the attacker's DNS server, with a near zero TTL, returns an internal IP on the actual connection a moment later. This is a TOCTOU (time of check to time of use) race that defeats any check validating the hostname string rather than the connection's actual resolved IP. HTTP redirects are the second big one: an initially approved external URL responds with a redirect to, and most HTTP clients follow redirects by default, bypassing whatever check ran only on the initial URL. Beyond those: IPv6 and IPv4 mapped representations ( slips past a blocklist written only for dotted decimal IPv4), decimal/octal/hex IP encodings ( is ), treated as loopback on some systems, and non HTTP schemes  if the scheme itself isn't validated.

The robust approach inverts the logic entirely, from "block the bad" to "allow only the good," and it fails closed against evasions you haven't thought of yet:
Allow list permitted destinations per feature, specific hostnames where possible, or "any IP that isn't private/loopback/link local/reserved" for features that genuinely need arbitrary external reach (this is still an allow list; the permitted set is just wider).
Resolve the hostname and validate the resolved IP, never validate the hostname string. Check the actual numeric IP against loopback, private (RFC 1918), link local, and metadata ranges.
Pin the connection to that validated IP rather than re resolving at connect time, this is what actually closes the DNS rebinding window, because even if DNS changes afterward, you connect to the IP you already checked.
Decide on redirects explicitly, disable following entirely, or intercept each hop and re run the full validation on the redirect destination before following it.
Constrain response handling, never reflect the raw fetched body back to the caller (this converts a blind SSRF into a full read one), validate content type matches expectation, and set size/timeout limits.
Push the control below the application layer. Because evasions are essentially endless at the app layer, the strongest posture is an egress proxy or network policy that only permits the specific outbound hosts a service legitimately needs, so even a perfect application layer bypass hits a wall at the network, unable to reach the metadata endpoint or internal services at all.

Prove it: Take one URL fetching feature and harden it end to end: the allow list, the resolve then validate IP step, the redirect decision, and the response rule. List three evasion techniques your control defeats, one residual risk it doesn't, and the network layer control that would close that gap.

Level 7, Deserialization, Misconfiguration, and Cryptographic Failures.

Capability: Reason about three quieter but devastating classes: RCE via native deserialization, the broad surface of security misconfiguration, and getting cryptographic primitives right by category rather than memory.

Concepts in this cluster: insecure deserialization and gadget chains; the misconfiguration checklist (credentials, error verbosity, CORS, headers, debug mode, dependencies); password hashing, secret management, and CSPRNGs.

Teaching.

Insecure deserialization. Serialization turns a live object graph into bytes; deserialization reverses it, and the key word is live. Native formats (Java's built in serialization, Python's pickle.NET's BinaryFormatter, PHP's unserialize, Ruby's Marshal) don't just fill in a struct on deserialize, they execute constructors and lifecycle hooks, resolving class references against whatever happens to be on the classpath. A gadget chain exploits this: the attacker doesn't need to inject a foreign class, your application already has hundreds of classes on its path (framework internals, logging libraries, ORM components), and some of them, constructed in the right order with the right field values, chain method calls into Runtime.exec or equivalent. The deserializer just follows the crafted instructions. The consequence: deserializing untrusted bytes with a native format can produce remote code execution (RCE) with no other prerequisite, receive bytes, call deserialize, own the server.

The remedy is categorical, not surgical: never deserialize untrusted input with a native object format. Use a data only format (JSON, Protocol Buffers) that carries only strings/numbers/arrays/maps with no "execute this constructor" concept, then apply schema validation, because a data only format is not automatically safe; unexpected fields, mistyped values, or malformed shapes still need rejecting before use. A subtlety worth internalizing: "it's our own internal format" doesn't mean trusted, internal queues can be poisoned, internal services can be compromised. Trust deserialization only when the blob carries a cryptographic integrity guarantee you control, not merely because of where it came from.

Security misconfiguration. This category has no clever exploit story, it's just a door someone left open, and it's high frequency precisely because it requires no logic bug, only the absence of a deliberate hardening action. The concrete forms: default/unchanged credentials (attackers try known defaults first); verbose error pages in production that leak stack traces, file paths, and framework versions (a gift wrapped exploitation map); directory listing enabled, exposing source or backup files; overly permissive CORS, especially paired with, or the subtler and more common version, a server that echoes back whatever Origin header arrived, functionally granting every site trusted origin credentialed access while looking like a thoughtful dynamic policy; missing security headers (CSP, ), free to add, removes a compensating layer when absent; debug mode in production, which can enable interactive error consoles that execute code; and unpatched dependencies, where a known CVE sitting in your lock file is a knowingly chosen unsafe option once a scanner has flagged it. The fix across all of these is a deliberate, repeatable, auditable sweep, not a one time cleanup, ideally with CI gates (dependency scanning, secret scanning) automating what can be automated.

Cryptographic failures. Three shapes: wrong storage for passwords, fast general purpose hashes (SHA 256, MD5) are wrong for password storage precisely because they're fast; hardware can test billions of guesses per second against a leaked hash file. Password hashing functions (the category, verify the specific current recommendation for your ecosystem, don't rely on memory) are deliberately slow, incorporate a salt automatically so identical passwords produce different hashes (defeating precomputed rainbow table attacks), and expose a tunable work factor you raise as hardware improves. Secrets stored insecurely, an API key hardcoded in source is in version control forever, readable by anyone who ever cloned the repo, including former employees. The fix is a dedicated secret management system that injects credentials at deploy/runtime without ever embedding them in source. And weak algorithms or predictable randomness, using or an ordinary statistical RNG for tokens, session IDs, or keys, when what's actually needed is a CSPRNG (cryptographically secure pseudo random number generator), every major runtime has one, and it should be the default reach for anything security sensitive, not the convenience function.

The connective tissue across all three: none of this is about out thinking a clever attacker. You don't out think a gadget chain, you avoid native deserialization of untrusted bytes entirely. You don't invent your own crypto, you reach for the established category (password hashing function, CSPRNG, managed secret store) and verify the current specific tool against authoritative docs, because algorithm recommendations and library defaults genuinely shift over time. Knowing the category is durable knowledge; knowing today's specific parameter name is a lookup, not a memorization exercise.

Prove it: Produce a one page hardening checklist: (1) one deserialization decision (where untrusted data is parsed, and how it stays data only with validation); (2) a misconfiguration sweep of at least six items with the safe setting for each; (3) a crypto primitives table naming the right category for password storage, secret storage, and token generation, with a note to verify exact specifics against current docs.

Level 8, Reading a Diff Like an Attacker.

Capability: Perform a security focused code review as data flow analysis: trace every source of untrusted data introduced in a diff to every sink it could reach, and write review comments that are actionable rather than vague.

Concepts in this cluster: source to sink review; source families and sink families; the unified vulnerability map (every class from Levels 3, 7 is a specific source becomes sink pair with a missing control); writing the actionable review comment.

Teaching.

A customs inspector at a busy airport isn't reading every word on every passport, they're watching flow: does an object move from the unscreened arrivals zone into the secure departure zone without passing a checkpoint? Security review works the same way. You are not proofreading for correct logic, good variable names, or test coverage, a function can be perfectly, idiomatically correct and still have a completely wrong trust model. The question is singular: does untrusted data introduced or touched by this diff reach a dangerous operation without a correct control on the path?

This is data flow analysis by eye, a human, informal version of formal taint analysis. You mentally mark data as "tainted" at its source and trace whether it reaches a sink before something neutralizes the taint.

Source families worth scanning for in any diff: request parameters/query strings/path segments (trivially attacker controlled); request bodies; headers (dangerous specifically because engineers reflexively trust custom ones like, forgetting any header can be forged by anyone who can reach the endpoint); uploaded files (filename, MIME type, and contents are all attacker controlled); external API responses (your service is the client here, but a compromised or SSRF'd external call still returns hostile data); and, the subtlest, hardest to catch family, second order sources: database rows that originated from a user at some earlier point, now being read and used in a new context.

Sink families, each mapping directly to a class you already know: query execution (injection); HTML rendering, especially through an escape hatch (XSS); native deserialization (RCE); filesystem path construction without normalization/containment checking (path traversal); outbound URL fetches (SSRF); HTTP redirects built from untrusted input (open redirect, or SSRF if followed server side); code evaluators (eval, dynamic template rendering); and object ID driven data access without an ownership check (IDOR).

Once framed this way, every vulnerability class collapses into one table: request param becomes SQL string construction, missing parameterization becomes SQLi. Request param or stored user data becomes HTML rendering, missing contextual encoding becomes XSS. Object ID in request becomes data access, missing ownership assertion becomes IDOR. User supplied URL becomes server side fetch, missing allow listed resolved IP check becomes SSRF. Untrusted bytes becomes native deserialization, missing data only format becomes RCE.

Scanners are your first filter, not your reviewer. They pattern match syntax reliably, a call built from string concatenation, a hardcoded key, but they cannot reason about authorization logic (is req.params.id actually checked against req.user.id three functions up the stack?), cannot follow second order flows (a parameterized INSERT looks safe in isolation; the scanner never follows the value into an unparameterized SELECT elsewhere), cannot detect trust boundary changes from refactors (moving a function from an internal admin context to a public API changes nothing syntactically but eliminates the trust that made it safe), and cannot spot novel compositions (a mildly off CORS policy plus an XSS combining into credential theft, neither alone triggers an alert). Reasoning about intent, trust, and combination is where the human review earns its keep.

Reviews land on a spectrum: clearly safe (validated against an allow list, parameterized, correctly encoded, mark it and move on); clearly unsafe (untrusted input reaches a sink with nothing guarding the path, you can sketch a concrete exploit, write the comment); and needs a question, the control might exist somewhere not shown in this diff. Asking explicitly ("is format validated before line 47?") is diligence, not weakness, it forces the assumption into the open.

What separates a useful review comment from a useless one is structure: name the vulnerability class, sketch the concrete exploit (what does the attacker actually send, what actually happens, not "this looks unsafe" but "an attacker sets sort to a SQL fragment and dumps the users table"), and state the specific fix that ships in this PR, at the specific line, in the specific idiom the codebase already uses.

Prove it: Take a real diff (yours or an open source PR). List every source it introduces or touches, every sink those sources can reach, and mark each path safe/unsafe with its controlling (or missing) check. For at least one unsafe path, write the actual review comment: class, exploit, fix.

Level 9, Remediation Patterns and Defense in Depth.

Capability: Move from fixing instances to fixing classes. Distinguish structural controls (eliminate the bug by construction) from compensating controls (reduce blast radius assuming the bug might still exist). Verify every fix with an exploit reproducing test.

Concepts in this cluster: the canonical fix per vulnerability class; structural vs. compensating; genuine defense in depth vs. redundant controls of the same kind; residual risk; the exploit test.

Teaching.

A coastal city facing storms can build a sea wall, concrete, designed to keep water out by construction, or stack sandbags at every doorway, hoping they hold. The sea wall is a structural control: it makes the failure mode impossible by construction, not by inspection. Sandbags are a compensating control: they assume flooding might happen and try to limit the damage. Real defense in depth is a sea wall backed by drainage canals backed by pumping stations, different kinds of protection catching different failure modes. The trap most teams fall into is stacking three rows of sandbags and calling it "depth", but if they're all the same material with the same failure mode, a wave that tops the first tops all three. That's not depth; it's an illusion of depth.

The canonical structural fix per class, memorized as a table:
Injection becomes parameterization (structural), with input validation as a compensating second layer. Residual risk after parameterizing: second order flows and ORM raw query escape hatches, new injection points where the structural control simply wasn't applied, not bypasses of parameterization itself.
XSS becomes contextual output encoding (structural), with CSP as a compensating layer that limits blast radius of anything that slips through. Residual risk: DOM based XSS (never touches server side encoding at all) and escape hatch misuse.
Broken access control becomes centralized, default deny, object level authorization (structural), with audit logging and rate limiting as compensating layers operating on a genuinely different failure mode (detection and cost raising, not prevention). Residual risk: mass assignment (a binding layer that bypasses the authorization model), TOCTOU races between check and action.
SSRF becomes allow list validation of the resolved IP plus network egress controls, genuinely structural at both the application and infrastructure layers. Residual risk: redirect following and incomplete allow list scope.
Insecure deserialization becomes data only formats with schema validation (structural), over hardening a native deserializer with signing/class filtering (compensating, new gadget chains are discovered continually, so a filter complete yesterday may not be complete tomorrow).
Cryptographic failures becomes established slow password hashing and managed secret storage (structural), with secret scanning in CI and key rotation as compensating layers.

The discriminator that separates expert judgment from checklist following: for any proposed control, ask "does this make the vulnerability impossible by construction, or does it only reduce the probability?" A WAF rule blocking is always compensating, it might catch known payloads, but a novel encoding the vendor hasn't seen yet sails through, because it's fundamentally a blocklist doing pattern matching. Parameterized queries are structural, the database engine literally cannot parse a bound parameter as syntax regardless of content. If you catch yourself unable to fill in "this is structural because " convincingly, your fix is probably not what you think it is.

Naming residual risk explicitly is not pessimism, it's the mechanism that tells you what your next compensating layer needs to address, and it feeds directly into the threat modeling work at Level 10. Every fix leaves something uncovered; the expert says so out loud rather than declaring victory.

The final expert habit is proof over belief: an exploit test. Write a test that sends the malicious input and asserts the unsafe outcome, it should pass against the currently broken code (if it doesn't pass, your test doesn't actually reproduce the exploit; fix the test first). Apply the structural fix. Run the same test again, it should now fail, meaning the exploit no longer works. That test then lives permanently in the suite as a regression guard. This sequence, exploit passes on broken code, exploit fails on fixed code, is the only honest definition of "done" for a security fix; anything less is a belief, not a fact.

Prove it: Build a remediation reference table for the classes you've studied, canonical fix, structural or compensating, the defense in depth layer you'd add, and the residual risk that remains. Then write the actual verification for one specific vulnerability: an exploit test that passes against broken code and fails against fixed code, with a sentence on the regression it now guards.

Level 10, Designing Vulnerability Classes Out of Existence.

Capability: Treat security as a property of system design, not a checklist applied after code is written. Make vulnerability classes structurally hard to introduce, wire guardrails into CI, and prioritize residual risk by real exploitability no blast radius rather than scanner severity labels.

Concepts in this cluster: secure by default architecture per vulnerability class; CI guardrails (SAST, dependency scanning, secret scanning); lightweight threat modeling before code is written; prioritization by exploitability no blast radius; recognizing and rejecting security theater.

Teaching.

A well designed professional kitchen doesn't rely on a laminated "KNIFE SAFETY" poster, it stores knives on a magnetic strip, edge away from the aisle, so using them safely requires no extra thought while using them dangerously requires a deliberate, awkward reach. That's the master level move applied to code: move enforcement from engineer memory to platform mechanics. Every vulnerability class ultimately traces to a human forgetting something under deadline pressure, that's not a character flaw, it's the predictable outcome of asking humans to remember a rule on every line, forever. The fix isn't a better rule; it's removing the memory requirement entirely.

Applied per class: Injection disappears when the idiomatic, IDE autocompleted way to touch the database is a parameterizing ORM, and raw SQL requires a conspicuous, linted suppression comment explaining why the abstraction wasn't sufficient, paired with a SAST rule that catches string concatenation inside any raw query that slipped through review anyway. XSS shrinks to near zero when every template auto escapes and the escape hatch API (dangerouslySetInnerHTML, renderUnsafeHTML) is caught by a linter that triggers a review comment automatically, backed by a CSP without. Broken access control becomes hard to introduce when every request passes through one centralized authorization middleware that defaults to deny, and, critically, when the platform makes skipping that middleware loud and visible (a different route registration primitive that isn't linted is how this guarantee quietly dies three months later when a new engineer adds a webhook handler that bypasses it entirely). Object level (IDOR) protection gets the same treatment: engineers call, a wrapper with the ownership filter baked in, rather than a raw query, and calling the raw layer directly is what's linted. SSRF becomes a network topology problem rather than an application logic problem when outbound traffic can only leave through an egress proxy that allow lists destinations, the metadata endpoint becomes literally unreachable by routing policy, independent of whatever the application code does or gets tricked into requesting. Hardcoded secrets become a deploy time failure, not a permanent historical exposure, when a secret scanner blocks the push (not merely warns) and the ergonomic path to a runtime credential is a thin secret store wrapper that's exactly as easy to use as process.env, if the easy path leaks secrets, that's where they'll end up.

The complementary process layer: SAST in CI catches what slips past structural defaults, it should be a rare hit compensating check if the defaults are actually good, but it must block merge on high severity, not merely populate a report nobody reads. Dependency scanning on every PR, failing the build on critical unpatched CVEs, informational only findings are guardrails that don't guard. Secret scanning at commit and CI time, blocking pushes, including checking git history (a secret ever committed is compromised regardless of current HEAD). And lightweight threat modeling, thirty minutes on a whiteboard before implementation begins: name the trust boundaries, name the controls that sit on each, verify each is structural rather than merely advisory. This produces a record of what was considered and what residual risk remains, the document an auditor wants, and more importantly the document an engineer should read before writing the first line, not the last.

Prioritization is the other half of master level judgment: scanner severity labels (CVSS "critical/high/medium/low") are computed from generic properties of the vulnerability class, they know nothing about your deployment context. A "critical" CVE in a library reachable only behind three authentication checks with no path from untrusted input is genuinely lower priority than a "medium" IDOR reachable by any authenticated user against another user's billing records. The real formula is exploitability no blast radius in your specific context: can an attacker realistically reach this path, and what's the scope of damage if they do? This isn't mathematical precision, it's a structured way to argue prioritization with specifics instead of defaulting to whatever the scanner happened to call critical.

The sharpest discriminator between security engineering and security theater: for every control, can you state precisely what attack it prevents and why it prevents it rather than merely making the attack marginally more annoying? A WAF rule blocking one payload pattern while the underlying injection is unfixed is theater, the attacker uses a different encoding tomorrow. The master level habit is explicitly naming one control you deliberately chose not to add, and why it would have been theater rather than protection, this converts theater rejection into a visible, positive artifact of the design process instead of a silent omission nobody can evaluate.

Prove it: For one real feature or service, produce a secure by default design memo: the vulnerability classes in scope, the structural control or guardrail that makes each impossible by construction (or conspicuously hard), the CI checks that enforce it, and a threat model table prioritizing residual risks by exploitability no blast radius with a one sentence justification for each ranking. Conclude with one control you deliberately did not add, and why it would have been theater.

Glossary.
Allow list validation, Defining the permitted set of inputs or destinations and rejecting everything else; stronger than blocklisting because it fails closed against novel evasions.
Attack surface, The total set of points where an attacker can interact with or supply data to a system.
Authentication, Verifying who a principal is. A prerequisite for authorization but entirely distinct from it.
Authorization, Determining what an authenticated principal is permitted to do or access; must be enforced server side on every request.
Auto escaping, A framework default that encodes interpolated values for the output context automatically, unless a developer explicitly uses an escape hatch.
Blast radius, The scope of damage an exploited vulnerability can cause; weighed alongside exploitability when prioritizing.
Blocklist, A list of disallowed inputs/destinations; weaker than allow listing because attackers route around it via new encodings, redirects, and edge cases.
Broken access control, A flaw where a user performs an action or reads data they should not be permitted to; covers both horizontal and vertical privilege escalation.
Centralized authorization, Routing every request through one deny by default authorization layer rather than scattering checks; a forgotten check fails safe.
Client side validation, Browser side checks for UX only; the attacker controls the request and can bypass them entirely.
Cloud metadata endpoint, An internal HTTP address cloud instances query for configuration and often short lived credentials; a frequent SSRF target.
Command injection, Injection where untrusted data becomes part of a shell command; avoided by passing arguments as arrays with no shell invoked.
Compensating control, A control that assumes a vulnerability may still exist and limits the damage (CSP, WAF, egress proxy), rather than eliminating it by construction.
Content Security Policy (CSP), A response header restricting where scripts/styles/resources may load from; compensating for XSS, not a substitute for encoding; largely negates it.
Contextual output encoding, Encoding untrusted data per its exact output context (HTML body/attribute, JS string, URL, CSS); the primary structural fix for XSS.
CORS, Browser rules governing which origins may read cross origin responses; credentialed wildcard origins are a common, high impact misconfiguration.
Cryptographic failure, Mishandling secrets or crypto primitives: plaintext/fast hashed passwords, hardcoded keys, weak algorithms, predictable randomness.
CSPRNG, Cryptographically secure pseudo random number generator; required for tokens, keys, and nonces. and similar do not qualify.
Data flow analysis, Tracing data from sources to sinks to determine whether untrusted data can reach a dangerous operation unguarded.
Data only format, A serialization format (JSON, etc.) producing plain data rather than live objects, eliminating native deserialization RCE risk; still needs schema validation.
Default deny, An authorization posture where access is refused unless explicitly granted; a missing check fails safe.
Defense in depth, Layering controls of genuinely different kinds (structural core + compensating layers) so one bypass doesn't equal full compromise.
Dependency scanning, Automated checking of third party libraries against known vulnerability databases, ideally gating CI.
DNS rebinding, An SSRF evasion where a hostname resolves to a benign IP at check time and an internal IP at fetch time; defeated by resolving once and pinning the validated IP.
DOM based XSS, XSS occurring entirely client side: JS reads an untrusted source and writes to a dangerous sink; server side encoding cannot help.
Egress proxy, A network chokepoint enforcing an outbound destination allow list; makes SSRF structurally hard regardless of app layer bypasses.
Escape hatch, A framework API deliberately bypassing default safety (dangerouslySetInnerHTML, bypassSecurityTrustHtml, ); the most common XSS hiding place.
Escaping, Transforming characters so an interpreter treats them as literal data; a useful secondary layer, weaker than parameterization/contextual encoding as a primary fix.
Exploit test, A test reproducing an attack against vulnerable code (passes), then failing to exploit the fixed code; proof a fix actually works.
Exploitability, How realistically a vulnerability can be exploited in practice; multiplied against blast radius for prioritization.
Function level access control, Authorization on whether a principal may invoke a particular operation at all, as opposed to object level authorization on specific resources.
Gadget chain, Classes already on an application's path that, when deserialized in a crafted order, chain into code execution; the mechanism behind most deserialization RCE.
Guardrail, A platform/pipeline mechanism enforcing a safe practice automatically; one that only warns is not a guardrail.
Horizontal vs. vertical privilege, Horizontal: another user's data at the same level. Vertical: escalating to a higher privilege level.
IDOR, Insecure Direct Object Reference; exposing an identifier and acting on it without verifying the requester's access.
Injection, Untrusted data changing a command's meaning/structure rather than serving as a plain value, across SQL, shell, NoSQL, template, or LDAP interpreters.
Insecure deserialization, Deserializing attacker controlled bytes with a native object format, enabling RCE via gadget chains.
Loopback, The local host interface; a prized SSRF target for services assumed unreachable externally.
Mass assignment, Binding a request body directly onto a model, letting an attacker set unintended fields; fixed with an explicit bindable field allow list.
NoSQL injection, Injection where a request body is deserialized into a query object, letting an attacker inject operators instead of plain values.
ORM, Object Relational Mapper; parameterizes by default but reintroduces injection via raw query escape hatches.
OWASP Top 10, A periodically revised community list of the most impactful web security risk categories; a qualitative map, not a fixed specification.
Parameterized query / Prepared statement, Query template and data values travel on separate channels; input can never be parsed as SQL syntax.
Password hashing function, A deliberately slow, salted function (bcrypt/Argon2/scrypt/PBKDF2 category) for password storage; fast general purpose hashes are unsafe here.
Path traversal, Using crafted sequences to escape an intended directory; fixed by resolving and verifying the final path stays within the intended root.
Principal, The authenticated identity on whose behalf a request is made; authorization decisions evaluate against it.
Redirect, An HTTP response pointing elsewhere; an SSRF/open redirect evasion when destinations aren't re validated.
Reflected XSS, Payload included in the request and echoed in the immediate response.
Remediation, The fix applied to close a vulnerability; classified structural (eliminates the class) or compensating (reduces risk).
Remote code execution (RCE), An attacker causing arbitrary code to run on the server; a possible outcome of deserialization or injection flaws.
Residual risk, The risk remaining after a control is applied; naming it honestly is the discipline that separates expert remediation from theater.
Salt, Unique random data combined with a password before hashing so identical passwords yield different hashes.
Sanitization, Parsing untrusted markup and keeping only a vetted allow list of tags/attributes; distinct from encoding.
SAST, Static Application Security Testing; automated source scanning for vulnerability patterns, typically gating CI.
Schema validation, Verifying parsed data's structure/types before use; pairs with data only formats.
Second order flow, Untrusted input stored safely at one point, then retrieved and used unsafely elsewhere; commonly missed because entry and sink are in different code paths.
Secret management, Storing credentials in a dedicated store rather than source/config, so hardcoding becomes a deploy time failure.
Secret scanning, Automated credential pattern detection in commits/diffs, blocking before merge.
Secure by default, Safe behavior is the default; the unsafe path requires conspicuous, flagged effort.
Security headers, Response headers (CSP, HSTS, X Content Type Options) enforcing protective browser behavior; missing them is a common low effort to fix misconfiguration.
Security misconfiguration, Vulnerabilities from insecure settings rather than logic errors: default creds, verbose errors, directory listing, permissive CORS, debug mode, unpatched components.
Security review, Code review tracing untrusted data from sources to sinks, confirming a control guards each dangerous path.
Security theater, Controls providing reassurance without meaningfully reducing risk; the master identifies and explicitly rejects these.
Server side request forgery (SSRF), Coercing the server into requesting attacker chosen destinations, abusing its trusted network position.
Server side template injection, Untrusted input evaluated by a template engine rather than rendered as literal text; potentially leads to code execution.
Server side validation, Authoritative re verification on the server, independent of any client side checks.
Sink, A dangerous operation where untrusted data could cause harm (query execution, HTML render, deserialization, outbound fetch, redirect).
Source, A place untrusted data enters the system: params, bodies, headers, cookies, files, webhooks, or previously stored user supplied data.
SQL injection, Injection into a SQL interpreter via concatenated queries; fixed structurally with parameterization.
Stored XSS, Payload persisted server side, executing for every subsequent viewer.
Structural control, A control making a vulnerability impossible by construction (parameterization, contextual encoding, centralized default deny authorization, egress allow listing).
Taint, A conceptual label marking data as untrusted; tracing it to sinks is the operational core of source to sink review.
Threat modeling, A lightweight, up front analysis of trust boundaries and required controls, done before code is written.
TOCTOU (Time of check to time of use), A race where a validated value differs by the time it's used; DNS rebinding is the canonical SSRF instance.
Trust boundary, The seam where data crosses from untrusted to trusted context; every crossing requires a matching control.
Unsafe inline, A CSP keyword permitting inline scripts/styles; its presence largely negates CSP's XSS protection.
Untrusted input, Any data the server did not produce itself, including previously stored user supplied values.
Work factor, A tunable cost parameter in a password hashing function, raised over time as hardware gets faster.
XSS (Cross site scripting), Injection of attacker controlled script executing in another user's browser session; stored, reflected, or DOM based.


Part 5. Naming The Flaws.

Lesson 1, Naming the Flaws: The Vocabulary of What Goes Wrong.
Every security flaw is the same flaw in a different costume: untrusted data reached a place where it was treated as more than data.

Tier: Beginner Lesson handle: A one page glossary for one feature listing every untrusted data entry point and the vulnerability class each could cause, plus plain English definitions of injection, XSS, and broken access control with one concrete example each.

Intuition.

Picture a mid size office building. It has two ways things arrive from the outside world.

The first is the front desk. People walk in, announce themselves, show ID, and get a visitor badge. The receptionist knows who they are, logs their presence, and decides which floors they can reach. Everything is slow, deliberate, and logged. The building chose to let this person in.

The second is the loading dock. Trucks roll up. Pallets come off. Nobody particularly checks the contents beyond the manifest the truck driver hands over, a manifest the driver wrote themselves. A crate labeled "office supplies" might contain office supplies. It might contain something else. Once it's inside the freight elevator and moving through the building, nobody is watching it particularly carefully. The building didn't pack that crate. It has no idea what's actually in it.

Almost every real world web security flaw lives at the loading dock.

In software, the "front desk" is data the server produces itself: a value your code computed, a constant in your source, a timestamp you generated, a session token you issued. You packed it. You know what it is.

The "loading dock" is everything else. A query string parameter. An HTTP header. A cookie value. A JSON body. An uploaded filename. A webhook payload from a third party service. A record pulled from a database table that a user populated last week. You did not pack any of that. You are receiving a delivery from someone who had full control over its contents, and all you have is their word, in the form of bytes, about what it contains.

The building's security team has a job. Before anything from the loading dock goes anywhere important, the executive suite, the server room, the mail slots of individual employees, someone needs to inspect it, confirm it matches what was requested, and decide what it's allowed to do inside the building.

The application developer's job is exactly that: identify every loading dock, understand where those deliveries go, and ensure they are inspected before they reach anywhere sensitive.

When that job is done poorly, you get vulnerability classes. Not one giant vulnerability class, many, because the "somewhere sensitive" is different in each case. SQL databases interpret commands. Web browsers interpret scripts. File systems interpret paths. Shell environments interpret command strings. Each interpreter has its own syntax and its own rules about what counts as a command versus what counts as data. When you push untrusted data into one of those interpreters without checking it, the interpreter cannot tell the difference between the content you intended and the content the attacker slipped in. That is the mechanism behind every injection family flaw.

But not all loading dock problems are about interpreters. Some are about permissions: the delivery gets to the right place, but it opens a door it shouldn't. That is broken access control. Some are about whose context data ends up running in: the delivery gets delivered to another visitor's desk and activates something on their machine. That is cross site scripting.

Three flagship classes. One underlying idea. Build that vocabulary now, and every lesson that follows will be a refinement of the same map.

What's actually happening.

Untrusted input is broader than you think.

New engineers almost universally underestimate the attack surface. When asked where untrusted input comes from, they say "form fields" or "the request body." That is a small slice.

Here is a more complete list of sources, places where untrusted data enters your system:

URL components: the path, query string parameters, and fragment identifier. Any of these can be crafted by an attacker who simply types a URL.

HTTP headers, Accept, Referer, Authorization, custom application headers like. Your application probably reads many of these and acts on them. The client sends them.

Cookies: even though your server set the original cookie, the client sends it back on every request. The client can modify it before sending. A signed or encrypted cookie protects its integrity, but raw cookies are fully attacker controlled.

Request bodies: JSON, form data, multipart/form data, XML, raw binary uploads. The attacker controls the shape, the field names, the field values, and the encoding.

Uploaded file contents and filenames: the filename the user supplies is attacker controlled. The MIME type the browser sends is attacker controlled. The contents of the file are attacker controlled. All three matter.

Webhook payloads: your server receives HTTP callbacks from a third party service. Those payloads are not trustworthy just because they arrived at a known endpoint. Anyone can send an HTTP request to your endpoint. Signature verification exists precisely because of this.

Data already in your own database: this surprises people. If a user submitted their display name six months ago and you stored it, that stored value is tainted. When you read it back and render it in an HTML page today, you are still dealing with attacker supplied input, just deferred in time. Security people call this a second order flow. The data passed through storage, but it did not become clean.

OAuth tokens, JWT claims, API keys passed as parameters: these carry identity assertions and scopes, but they are still client supplied values that must be validated before you act on their claims.

The useful mental model is this: if the server did not produce the value by executing its own trusted code, treat it as untrusted. The source of truth is not "did the server previously store it", it is "could an attacker control its contents."

The trust boundary as the home of nearly every bug.

A trust boundary is the seam where data crosses from untrusted to trusted, or from a lower trust principal to a higher trust context. These seams are where you must install controls.

Think about the seams in a typical request lifecycle:
The internet becomes your load balancer (anything arriving from the internet is untrusted by default)
Your load balancer becomes your application server (most headers are still user supplied even here)
Your application becomes your database (your SQL queries are trusted commands; user supplied values that get interpolated into those queries are not)
Your application becomes the user's browser (HTML and JavaScript you generate is trusted; user supplied content that ends up in your response may not be)
Your application becomes a third party API (the request body you construct is trusted; values from the original user request that you forward are not)

At each seam, there is a question: what controls sit here, and do they cover all the data crossing? When a control is absent, weak, or applied at the wrong seam, a vulnerability class appears on the other side.

Each arrow is a seam, the control needed there depends on the destination, not just the origin.

The key insight is that a control must match the destination, not just the origin. Sanitizing HTML on the way into your database does not protect you from SQL injection, those are different interpreters, different destinations, different controls. Encoding values for HTML output does not protect against SQL injection. Parameterizing queries does not protect against XSS. Every seam where a dangerous interpreter lives needs its own appropriate control.

The three flagship classes.

Injection: data changes a command's meaning.

Every interpreter, SQL, shell, template engine, LDAP directory, NoSQL query language, has a syntax that distinguishes commands from data. Injection happens when an attacker controlled value moves from the "data" slot into a position where the interpreter parses it as part of the command.

Consider a conceptual SQL query that builds a login check by concatenating a username string directly into a query template. The developer's intent is that the username goes into a data slot: find rows where this column matches this value. But if the attacker supplies a value that contains SQL syntax, comparison operators, string delimiters, keywords, the interpreter cannot tell the difference. It sees one long command string and parses it. The attacker's fragment becomes part of the command structure, not its value. They can change what the query does: return all rows, skip the password check, write data, or exfiltrate the whole table.

The same shape applies to shell injection (an attacker supplied filename that contains shell metacharacters gets passed to a system call), template injection (an attacker supplied value gets rendered by a template engine that can execute expressions), and NoSQL injection (an attacker supplied JSON body inserts query operators where plain values were expected).

The common thread: the developer treated a data slot as safe to fill with untrusted values because they were "just data." But the interpreter never got that memo, it sees syntax, and if the syntax is valid, it executes it.

The interpreter cannot tell "data" from "command", it only sees valid or invalid syntax.

The harm is usually to the application and its data, not directly to users. SQL injection can expose every row in a database. Command injection can run arbitrary processes on the server. These are high severity, often catastrophic outcomes.

XSS: attacker script runs in a victim's session.

Cross site scripting is injection too, but the interpreter is a web browser and the victim is not the server, it is another human being who loads a page. The attacker's goal is to get JavaScript (or other executable content) into a web page that a different user's browser will render and execute, in the context of that user's authenticated session.

This matters enormously because of what "the context of an authenticated session" means in a browser. JavaScript running on a page can read cookies (unless they are HttpOnly), read the DOM, make authenticated fetch requests to the same origin, read form values as the user types, and exfiltrate all of this to a server the attacker controls. A successful XSS on a banking page is, effectively, a remote keyboard logger with access to the user's account.

There are three shapes. Stored XSS: the malicious payload is saved in your database (a comment, a display name, a bio field) and rendered for every subsequent user who views it. This is typically the most impactful form because it is persistent and affects many victims. Reflected XSS: the payload comes in the request (usually a query parameter) and is echoed back in the same response without being stored. The attacker tricks a victim into clicking a crafted link. DOM based XSS: the payload never touches the server's HTML at all, client side JavaScript reads an untrusted source (like location.hash or a postMessage) and writes it to a dangerous sink in the DOM directly. Server side encoding cannot help with DOM XSS because the flow is entirely within the browser.

Same goal, three different points where the payload enters the page.

The harm falls primarily on users: their sessions can be hijacked, their actions impersonated, their credentials captured.

Broken access control: doing or seeing what you shouldn't.

Broken access control is not about data flowing into the wrong interpreter. It is about principals performing or observing things they should not be permitted to. The data arrives intact; the application just fails to ask "is this person allowed to do this?"

The two common shapes are vertical and horizontal. Vertical privilege escalation: a regular user accesses a function that should be restricted to administrators, a route that deletes any account, a management dashboard, a mass export endpoint. Horizontal privilege escalation: a user with the right level of access accesses another user's data at the same level, user A retrieves user B's order history simply by changing the order ID in a request. This second shape is called IDOR (Insecure Direct Object Reference): the application exposes a direct handle to a resource (a numeric ID, a filename) and does not check whether the requesting principal is the owner of that resource.

Both shapes share the same root cause: authorization logic was absent, incomplete, bypassed client side only, or checked at the wrong layer. The application knew who the user was (authentication worked), but it failed to ask whether that user was allowed to do the specific thing they were requesting (authorization failed).

The harm can be severe and varied: data exposure, account takeover, privilege escalation to admin, data destruction.

Spectrums, not binaries.

A few important things to hold loosely rather than as rigid rules:

Data can be partially trusted. An internal microservice behind your VPN is more trusted than the open internet, but is not infinitely trusted, a compromised internal service can still supply malicious data. A field you validate to be a positive integer is more trusted than a raw string, but only in the specific way you validated it. Trust is not all or nothing; it is contextual and graduated.

Sanitization, validation, and encoding are different stations, not synonyms. Validation asks: does this value conform to what I expect? (Is this a valid email format? Is this number between 1 and 100?) Validation typically runs at the entry point. Encoding transforms a value for safe use in a specific output context: encoding a string for insertion into HTML is different from encoding it for insertion into a URL, which is different from encoding it for a JavaScript string literal. Encoding runs as close to the output context as possible. Sanitization cleans a structured value to remove dangerous elements while retaining useful content, primarily used when you must allow some HTML (like a rich text editor) and need to strip dangerous tags while keeping benign ones. Conflating these is a common mistake: validating at entry does not replace encoding at output.

The OWASP Top 10 is a map, not a specification. The OWASP community periodically revises a list of the most impactful categories of web security risk. It is useful as a vocabulary and a rough prioritization guide. It does not enumerate every possible flaw, and its categories shift over time as attack patterns evolve and defenses become commonplace. Treat it as a qualitative orientation, not a checklist that, when fully checked, means you are secure.

The workflow (copy this).

This is the four step process for building your entry point glossary for any feature.

Step 1, Enumerate every entry point.

Pick one feature. ("User updates their profile" or "Search returns results" or "Webhook processes a payment event.") Write down every place where data enters the system to make this feature work. Go further than "the form fields." List HTTP headers your code reads, cookies your code inspects, the database rows your code fetches, any external API responses your code parses. Be exhaustive. If you are unsure whether a channel counts, list it.

Step 2, For each entry point, ask: where does this data end up?

Trace the flow. Does this query parameter get interpolated into a database query? Into a filename? Into an HTML template? Does this header value get logged, and if so, is the log ever rendered in a browser? Does this webhook payload get deserialized into an object? Does this uploaded filename get passed to a system utility? The destination is what determines the risk.

Step 3, Name the class that results if it reaches the wrong place unguarded.

Match destination to class: SQL interpreter becomes injection. Shell command becomes injection. HTML/DOM becomes XSS. Outbound HTTP request becomes SSRF (you'll learn this deeply at rung 6). Authorization decision without a check becomes broken access control. You do not need exhaustive knowledge of every class yet; at rung 1, naming the three flagship classes accurately is the goal.

Step 4, Note who is harmed.

For each row, write one word or phrase: "all users" (stored XSS, data breach), "this user" (session hijack, account takeover), "the server" (RCE, data destruction), "other users' data" (IDOR, horizontal escalation), "the database" (SQL injection exfiltration). This step forces you to think about impact, which sharpens your sense of priority.

That's the loop. It is deliberately simple at this rung. The sophistication comes in later lessons, at rung 2 you'll practice actively probing rather than passively listing; at rung 5 you'll develop systematic access control checklists; at rung 8 you'll run this loop over pull requests in real time.

Produce the artifact.

Copy this template into your notes or a document for the feature you chose. Fill in every row. Add rows as needed. For columns you are unsure about, write a "?" and come back.

The definitions at the bottom are not optional. Writing them in your own words is the test of whether you understand the class or just recognize the label. If you cannot write a one sentence definition without copying from a reference, re read this lesson and try again.

A completed artifact for a non trivial feature will have at least eight rows in the table. If you have fewer than five, you almost certainly missed some entry points. Go back to Step 1 and look harder.

Pitfalls.

Pitfall 1: Input means form fields, nothing else.

The tell: Your glossary has three rows, all from the visible form. No headers, no cookies, no database reads, no uploaded files.

Fix: Before you call the list complete, go through the HTTP specification mentally: method, URL (path + query), all headers, body. Then ask: does my code read any cookies? Does it pull any database values and do anything with them other than display them verbatim? Does it accept any file uploads? Does it receive any webhooks? Each yes is a row.

Pitfall 2: Internal or admin data must be safe because it's "internal."

The tell: You skip listing the admin dashboard's inputs because "only admins can get there." You skip the database rows fetched in a background job because "they came from our own DB."

Fix: Internal data can be attacker influenced. A user who submitted a value two months ago is still an attacker if they crafted their value carefully. An admin account that gets compromised (via phishing, credential stuffing, or any other means) exposes everything that "only admins" can reach. Trust boundaries apply to all data, regardless of the label on the door it came through.

Pitfall 3: Confusing a symptom with a class.

The tell: You write "SQL error in the response" or "JavaScript appeared on the page" as the vulnerability class. These are symptoms, observable effects of an exploit. They are not the class.

Fix: Name the class by its mechanism, not its symptom. The class is "SQL injection": data flowed into a SQL interpreter and changed the meaning of the command. The symptom "SQL error in the response" is one observable outcome of SQL injection, but the injection is present whether or not an error is visible. Similarly, "XSS" is the class; "JavaScript executed in the admin's browser" is the outcome.

Pitfall 4: "We have a WAF, so that class is handled."

The tell: You note a WAF (Web Application Firewall) next to an injection entry and consider it resolved.

Fix: WAFs are compensating controls. They can reduce exploitability by catching common attack patterns. They do not eliminate a vulnerability class. A WAF is a blocklist operating on pattern matching, and blocklists can be evaded, through encoding, unusual syntax, protocol level quirks, or simply patterns the WAF hasn't seen before. The structural fix (parameterized queries for SQL injection, contextual output encoding for XSS, centralized authorization checks for broken access control) eliminates the class. The WAF reduces residual risk. Both matter, but they are not the same thing, and listing the WAF as the fix in your glossary means the structural work hasn't been done.

Pitfall 5: Only string data is dangerous, structured types are fine.

The tell: You mark an integer field or a JSON object as "safe, it's not a string" and skip adding it to the table.

Fix: Injection is not string exclusive. An integer pulled directly into arithmetic without bounds checking can cause overflow errors or logical flaws. A JSON object parsed and passed directly as a query filter can carry injected query operators in NoSQL systems, the attacker sets a field to an object like instead of a plain string, and the query engine interprets the operator. Structured types passed to template engines or serialization systems can carry code. The shape of the data does not determine its safety; the destination and the control do.

Pitfall 6: "Validation at entry means I can trust it everywhere downstream."

The tell: You validate that a search term is alphanumeric at the API controller, then freely interpolate it into queries and templates throughout the codebase on the assumption that validated once means safe everywhere.

Fix: Validation at entry narrows what values can arrive, which is valuable. But it does not guarantee safety at every downstream destination. A value that is "safe" for one destination may still be dangerous at another. A filename validated to contain only alphanumeric characters and dots might still cause issues if passed to a path building function that adds directory components. Encoding and other output context controls must be applied at the destination regardless of what entry point validation happened. Defense happens at multiple stations, not just the first.

Terms used.
Untrusted input, Any data the server did not produce itself, including query strings, headers, cookies, request bodies, uploaded files, webhook payloads, and database rows that originated from user supplied values. The opposite of a constant in your source code.
Trust boundary, The seam where data crosses from untrusted territory into trusted territory, or from lower trust to higher trust context. Controls must sit at every boundary; the type of control must match the destination.
Injection, A class of flaws where untrusted data changes the meaning of a command sent to an interpreter. The interpreter cannot distinguish the attacker's fragment from the developer's intended command, so it executes both.
XSS (Cross site scripting), Injection of attacker controlled script that executes in another user's browser session. The three forms are stored (payload persisted in the database), reflected (payload echoed in the same response), and DOM based (payload flows through client side JavaScript without touching the server's HTML).
Broken access control, Performing an action or reading data the user should not be permitted to. Includes vertical escalation (accessing privileged functions) and horizontal escalation (accessing another user's data at the same privilege level).
Source, A place where untrusted data enters the system: query parameters, request bodies, headers, cookies, uploaded files, external API responses, or stored user supplied data.
Sink, A dangerous operation where untrusted data could cause harm if it arrives unguarded: a query execution, an HTML render, a shell invocation, a file path construction, a deserialization call, or an outbound HTTP fetch.
Attack surface, The total set of points where an attacker can attempt to interact with or supply data to a system. Enumerating it is the first step of threat modeling and the first step of this lesson's workflow.
OWASP Top 10, A periodically revised community list of the most impactful web application security risks; treated here as a qualitative map rather than fixed rankings.

Going deeper.

Read:

Read the current OWASP Top 10 overview at owasp.org, specifically the project page that lists the current categories with brief descriptions. Do not worry about understanding every category deeply yet. The goal is to see the full map once before you zoom into individual regions. Notice which categories feel familiar after this lesson (injection, XSS, broken access control) and which feel opaque (security misconfiguration, cryptographic failures). Those opaque ones are where later rungs will take you.

Practice:

Pick a second feature, ideally one from a codebase you work in, or a realistic one you can reason about. Run the four step workflow again and produce a completed glossary table. The second run should go faster and produce more rows than the first, because you'll catch more entry points. Compare the two: which entry points were you most likely to miss on first pass?

Write your three definitions (injection, XSS, broken access control) from memory, without looking at this lesson. If you can write them in your own words, not the phrasing from this lesson, but your own translation, you have genuinely internalized them.

Bridge to rung 2:

The glossary you produced at rung 1 is a static list. You named the flaws. You identified where they could live. But you did so as an architect reviewing a blueprint, systematically, methodically, looking at a diagram of the feature.

Attackers do not look at blueprints. They poke at live things. They try inputs that make no sense. They wonder what happens if they send a negative number where you expected a positive one, or an array where you expected a string, or a path traversal sequence where you expected a filename. They ask not "where could this go wrong in theory" but "what can I make this do that the developer didn't intend?"

Rung 2 is about adopting that posture, the attacker's mindset, as an active habit. You will take each entry point in your glossary and probe it: map the trust boundaries explicitly, enumerate what you assume the developer assumed, and then ask what happens when those assumptions are violated. The vocabulary you built here is the prerequisite. You cannot probe what you cannot name.


Part 6. Attacker Mindset.

Lesson 2, The Attacker's Mindset: Trust Boundaries and Never Trusting the Client.
The attacker does not use your UI: Every enforcement that lives only in the browser is advisory decoration; the server is the only court of final appeal.

Tier: Beginner Lesson handle: A trust boundary table for one feature marking every input crossing, what is currently trusted, what the server must re verify, and at least one client side check an attacker could skip.

Intuition.

Picture a concert venue. The front door has a bouncer with a stamp and a guest list. Get your wristband and you are in. The security team's logic is: if someone is inside, they already passed the bouncer. So backstage, the greenroom corridor, the equipment cage, all of it is left unguarded. Anyone with a wristband wanders wherever they like. That is fine as long as every single person in the building entered through the front door.

But there is a loading dock around the side. It is unlocked because the roadies need it. An attacker does not fight the bouncer. The attacker walks around the building, finds the loading dock, and is now inside, with the same implicit trust as every properly stamped guest, because the backstage crew is not checking wristbands, only checking whether you are already inside.

That loading dock is your API endpoint. The bouncer is your JavaScript validation. The wristband check is the disabled form field or the greyed out button that says "you cannot submit more than 100 items." The backstage crew assuming everyone inside is safe is your server accepting whatever the browser sends.

The attacker never touches your front door. They open a terminal, craft a raw HTTP request with whatever values they choose, and POST it directly to your server. Every piece of logic you put in the browser, input length limits, dropdown option restrictions, checkbox disabled states, price calculations, discount eligibility, quantity ceilings, is simply absent from that request. The server receives the bytes and, if it does not independently re verify them, acts on them faithfully.

This is the first and most important mental shift in security: your application has two audiences. Normal users interact through the interface you designed. Attackers interact through the protocol your server speaks. The interface is irrelevant to the attacker. The protocol is everything.

What's Actually Happening.

The attacker controls the entire request, byte by byte.

When a browser sends an HTTP request, every part of that request is data the user's machine produced. The URL, the query string, every header, every cookie, every form field, every byte of the request body, all of it travels over a network from a machine the user controls, through infrastructure neither you nor they fully owns, to your server. The attacker is not some outside force trying to break in; the attacker is the client. They can construct any request they want.

This is not a theoretical threat requiring special tools. Anyone with browser developer tools can:
Open the Network tab, find a request, right click, and copy it as a curl command.
Edit that command: change a price, an item ID, a quantity, an account number, a role flag, a coupon code.
Paste the modified command into a terminal and execute it.

No exploit kit. No hacking expertise. Just copy, edit, paste. If your server trusts the values from that request without independent verification, the attacker has just done whatever the modified values authorized.

The JavaScript checks never run for a request the attacker builds by hand.

Client side checks serve UX, not security.

JavaScript validation is genuinely valuable. It catches a mistyped email address before a round trip to the server. It prevents a form submission that is obviously wrong. It tells the user immediately that a required field is blank. These are real user experience wins.

But the moment you treat a JavaScript check as a security enforcement, you have made a category error. The JavaScript runs on the attacker's machine. They can disable it, route around it, or simply not use the browser at all. A maxlength attribute on an input field tells the browser's DOM to reject long strings; it does nothing to constrain what the server receives. A disabled attribute on a button tells the browser's rendering engine not to let the user click it; it does nothing to block a direct POST request.

The rule is categorical: client side validation is UX; server side validation is security. Both matter, but they serve different masters.

Trust boundaries: where the seam lives.

A trust boundary is the line between territory you control and territory you do not. Data on one side of that line is yours, produced by your code on your server, stored by your system, retrieved by your system. Data on the other side is theirs, produced by a user's browser, a third party webhook, an external API, a file upload, a URL parameter.

Every time data crosses from their territory into yours, from untrusted to trusted, that crossing is a trust boundary. And every crossing needs a control: some server side check that decides whether to accept the data, reject it, or transform it into something safe.

The concrete crossings in a typical web feature include:
Query string parameters reaching a database query
Form body fields used to construct a record
Cookie values used to establish session identity
File upload contents written to disk or parsed
Webhook payloads used to trigger business logic
URL parameters used to identify which resource to act on
HTTP headers used to determine client behavior or identity

The attacker's game is to find a crossing with a weak or missing control and push something through that the application was not designed to receive.

Authentication and authorization are not the same thing, ever.

This conflation causes more real world access control bugs than almost anything else, so it deserves its own section.

Authentication is the question: who are you? It is the act of establishing identity. Logging in with a password, presenting a session token, submitting an API key, these are authentication events. When authentication succeeds, the server knows something about who is making the request.

Authorization is the question: what are you allowed to do? Given that we know who this person is, may they perform this specific action on this specific resource? These are separate questions. A valid session token tells you who someone is. It says nothing at all about whether they are allowed to read this document, delete that order, or access that account record.

The classic bug: a developer builds a feature, adds a login check, good, only authenticated users get this far, and then stops. They confirm "user is logged in" but never confirm "user is allowed to act on this specific thing." The result is that any authenticated user can request any other user's data simply by changing an ID in the URL. This is called an Insecure Direct Object Reference (IDOR) and it is pervasive precisely because the developer did the authentication check correctly and thought they were done.

Authentication and authorization must always be checked independently, at every action, by the server, for the specific resource being accessed.

The server confirmed who was asking but never confirmed they were allowed to see this specific order.

Trust is graded, not binary.

It is tempting to think of the world as "trusted" versus "untrusted" and be done with it. Reality is more nuanced, and the nuance matters when you are designing controls.

Consider the spectrum:

Anonymous, the request carries no identity. The server knows nothing about who is asking. Controls must assume the worst: this could be anyone, including an active attacker probing the system.

Authenticated, the request carries a valid session credential. The server knows who is asking. This is a meaningful step up in trust for many purposes, but it does not authorize anything specific. A logged in user is still a stranger to every resource they have not been explicitly granted access to.

Authorized for this object, the server has confirmed that this specific principal may perform this specific action on this specific resource. Only here does the trust level justify proceeding with the operation.

Privileged, the principal carries elevated roles (admin, support agent, internal service). Even here, actions should be scoped and logged; privilege is not a blanket authorization to do anything.

The mistake is collapsing multiple rungs into one. "They're logged in so they can access it" skips from authenticated to authorized for this object without doing the work of the middle step. Your controls need to match the right rung, not the nearest approximation.

Each rung needs its own check; jumping from authenticated straight to acting is the classic IDOR mistake.

The 'view source / open the API directly' move.

Here is a practical exercise that re frames your thinking instantly. Open one of your own features. Right click the page and choose "View Page Source." Look at every hidden input field, every data attribute, every embedded JSON object. Those are values the attacker can read. If any of them carry information that the server later trusts, a price, a discount amount, a user role, a permission flag, an item ID, you have a candidate for tampering.

Now open the browser's Network tab. Trigger the action you care about. Find the outbound request. Look at what it sends: URL parameters, request body, headers. Ask yourself: if I changed this value to anything I wanted, what would the server do with it? If the answer is "act on it" rather than "reject it or re derive it server side," you have found a trust boundary without a control.

This is not a sophisticated attack. It is the first thing an attacker does. It takes about two minutes. The bugs it finds are not edge cases; they are architectural misassumptions baked into the feature from day one.

HTTPS does not make the contents trustworthy.

This misunderstanding is common enough to call out explicitly. HTTPS encrypts the channel between the client and the server. It protects the data in transit from being read or modified by someone in the middle of the network, a coffee shop eavesdropper, an ISP, an intermediary proxy.

HTTPS says nothing whatsoever about whether the data itself is honest or safe. The attacker does not need to intercept the request; they are the one sending it. HTTPS just means their tampered request is encrypted on its way to you. It arrives at your server in perfect, unmodified, authenticated channel condition, carrying exactly the malicious values they crafted.

Encrypted does not mean trustworthy. Trustworthy means the server independently verified the values are acceptable.

The Workflow (copy this).

Use this workflow whenever you are building a new feature or reviewing an existing one. It takes ten to twenty minutes and prevents an entire category of bugs.

Step 1, List every input crossing.
For the feature you are examining, write down every place where data produced outside your server enters your server side code. Include: query string parameters, route parameters, request body fields, headers the server reads, cookies, file upload contents, webhook payloads, and anything the server fetches from a URL the user supplied. Do not skip the ones that seem harmless.

Step 2, For each crossing, name what data is crossing.
Be specific. Not "the form fields" but "the quantity (integer), the product ID (string), the coupon code (string), the shipping address (object with five sub fields)." Name them one by one. Vagueness here is where controls get missed.

Step 3, For each piece of data, ask: what does the server currently trust this to be?
Does the server assume the product ID belongs to the current user without checking? Does it assume the price field was set by the server rather than the client? Does it assume the quantity is within a valid range because the UI prevents otherwise? Write down the assumption explicitly, even if it feels obvious.

Step 4, For each piece of data, ask: what does the server independently re verify?
Re verification means the server checks, using its own data and logic, that the claimed value is acceptable. Checking that a product ID exists in the database is not sufficient; checking that it exists and belongs to the requesting user is. For each input, write down what is actually verified, not what you intend to verify, but what the current code demonstrably does.

Step 5, Identify checks that exist only on the client side.
For each input, ask: is there validation in JavaScript, a disabled HTML attribute, a maxlength, a dropdown that only shows certain options, or a hidden field that the UI never lets the user edit? These are client only checks. List them. Each one is a control that an attacker bypasses by not using the browser.

Step 6, For each client only check, ask: what happens if this check is absent?
If the quantity ceiling enforced in JavaScript is ignored and the attacker sends 10,000 instead of 10, what does the server do? If the price is in a hidden field and the attacker sets it to 0.01, does the server recalculate or trust it? Write down the impact. This is your risk inventory.

Produce the Artifact.

Copy this table and fill it in for one feature. One feature means one user facing action: "add item to cart," "submit support ticket," "update account email," "apply coupon code." Do not try to cover your whole application at once, one feature done thoroughly is the habit.

Instructions:
Row per crossing, not per endpoint. One endpoint with five inputs gets five rows.
"Currently trusted" is what the code does, not what it should do. Be honest.
"Must re verify server side" is what needs to happen on the server, independent of any client behavior.
"Client only check?" is Yes if a browser attribute, JS function, or UI element is the only thing enforcing a constraint.
A row where "Currently trusted" exceeds "Must re verify server side" is a gap. Each gap is a finding.

When you finish, count the rows where "Client only check?" is Yes. Those are the rows where an attacker with a terminal has no constraint at all. Prioritize fixing those first by moving the enforcement to the server.

Pitfalls.

Pitfall 1: Trusting hidden form fields
The tell: A form contains and the server reads request.body.price to charge the user. The field is invisible in the UI and never shown to the user, so it feels safe, surely they cannot change it. But any hidden field is in the HTML source; the attacker reads it in two seconds and replaces it with whatever they want.
Fix: Never trust any value from the client that represents server authoritative data. Prices, discount amounts, account balances, user roles, internal IDs, look these up from your database using the session's verified identity. If you need a price for a product, look it up by product ID. Do not accept it from the form.

Pitfall 2: Relying on JavaScript validation as a security control
The tell: The server code has no validation of a field's range, length, or format because "we validate that in the frontend." Code reviews sometimes accept this as sufficient. It is not. The JS never runs when the attacker sends a raw request.
Fix: Every security relevant constraint, maximum value, allowed characters, required format, range limit, must be enforced in server side code. The client side check can remain for UX, but it cannot be the only check.

Pitfall 3: "They'd have to guess it" as a security control
The tell: An internal ID like a database auto increment integer is used as the only control for accessing a resource. The reasoning is that users will not guess other IDs. This is obscurity, not security. Integers are sequential and trivially enumerable. UUIDs are harder to guess but still not a proper authorization check, if the server acts on any valid UUID without confirming the requester owns it, an attacker who learns one UUID (from a shared link, a log, an error message) now has access.
Fix: Guessing difficulty is not an authorization control. The server must confirm ownership or permission on every request, regardless of how obscure the identifier seems.

Pitfall 4: Conflating authentication with authorization
The tell: The access control check reads and then proceeds to act on whatever resource was requested without confirming the user may access that specific resource. The comment says "we check auth here." The check is confirming authentication (is there a logged in user?) but not authorization (may this user access this resource?).
Fix: Authentication and authorization are two separate checks, always. After confirming a valid session exists, perform a second check: does this session's principal have permission for this action on this object? The query must join on the user's identity: rather than.

Pitfall 5: Assuming HTTPS makes request contents trustworthy
The tell: A security decision, "is this value safe to use?", is made partly on the basis that "the connection is encrypted." The encryption of the channel has no bearing on the integrity of the content. The attacker is the one who sent the content; they already know what it says and they chose those values deliberately.
Fix: Treat HTTPS as what it is: protection against network level interception. It is a necessary baseline for any production application. It does not substitute for any server side validation of the data inside the request.

Pitfall 6: Auditing the UI instead of the API
The tell: A security review walks through the application's pages and forms, confirms that dangerous inputs are not visible or editable in the UI, and concludes the feature is safe. The API endpoints are never tested directly.
Fix: Security reviews must target the protocol, not the interface. Test the API endpoints directly with crafted requests, using curl, a browser's Network tab with "copy as curl," or any HTTP client. The UI is irrelevant. The question is: what happens when the server receives this value, regardless of whether the UI would ever send it?

Terms Used.
Trust boundary, The seam where data or control crosses from untrusted (user controlled) to trusted (server controlled). Every crossing requires a server side control that independently validates the data.
Authentication, Verifying who a principal is; proving identity. A valid session token is an authentication artifact. Authentication alone does not authorize any specific action.
Authorization, Determining what an authenticated principal is permitted to do or access. The question "may this identity perform this action on this resource?" must be answered independently of authentication, for every action, on the server.
Principal, The authenticated identity on whose behalf a request is made; the "who" that authorization decisions are evaluated against.
Client side validation, Checks performed in the browser: JavaScript logic, HTML attributes like maxlength and disabled, dropdown option sets, hidden fields. Advisory only; the attacker controls the request and can omit all of them.
Server side validation, Authoritative re verification of everything that matters, performed by server code using server owned data. The only court of final appeal. Cannot be bypassed by the attacker without compromising the server itself.
Request tampering, Modifying the content of an HTTP request (parameters, body, headers, cookies) before or during transmission to cause the server to perform unintended actions.
Untrusted input, Any data the server did not produce itself: query strings, form bodies, headers, cookies, uploaded files, webhook payloads, URL parameters, and data fetched from user supplied URLs.
Threat model (intro), A structured analysis of a feature's trust boundaries and the controls that must guard each one. At this rung, threat modeling means systematically asking "who could send what to this crossing, and what would happen?", the trust boundary table is a lightweight threat model.

Going Deeper.

Read:
For a deeper introduction to the attacker's mindset applied to systems, look into introductory threat modeling resources, specifically the STRIDE mnemonic (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege). The "Tampering" category maps directly to what this lesson covers. OWASP's Cheat Sheet Series has a Threat Modeling Cheat Sheet that expands on trust boundary diagramming.

Practice:
Pick any feature you have built or worked on in the past month. Open it in the browser. Open the developer tools Network tab. Trigger the feature's primary action and find the outbound request. Copy it as curl. Now modify one value, a product ID, a quantity, a price, an account number, to something you would not expect a normal user to send. Run the modified request. What does the server do? This fifteen minute exercise almost always finds something worth fixing. Do it for every trust boundary table you produce.

Practice (deeper):
Take a form with any kind of validation, a quantity limit, a character restriction, a dropdown with fixed options, and send a POST request directly to the form's action URL with values outside those constraints. You do not need special tools: the browser's developer console can do this with a fetch call. Note what the server returns. If it processes the out of bounds values, you have just demonstrated a client only check with no server enforcement.

Bridge to Rung 3:
The attacker's mindset and trust boundary thinking are the lens. Rung 3 applies that lens to the first concrete vulnerability class: injection. Injection is precisely what happens when untrusted data crosses a trust boundary into an interpreter, SQL, shell, template engine, and the server fails to keep data and code structurally separate. Every injection bug is a trust boundary violation: data from the untrusted side was allowed to change the meaning of commands on the trusted side. The mindset you have built in this lesson is exactly what you need to recognize and fix it.


Part 7. Injection Sql And Friends.

Lesson 3, Injection: SQL and Friends: When Data Becomes Code.
The cardinal sin of web security: letting untrusted input cross the boundary from the data channel into the code channel of any interpreter.

Tier: Novice Lesson handle: A rewrite of one vulnerable concatenated query into a parameterized query, plus an interpreter inventory table naming two other interpreters in your stack and explaining how each one keeps data and code on separate channels.

Intuition.

Imagine you are an executive who dictates letters to a very literal minded typist. You say: "Write to our supplier and tell them the order number is 1042 B, please ship by Friday." The typist types exactly what you mean, a polite business letter with an order number embedded as content.

Now imagine you have a different supplier, a mischievous one who figured out how this process works. Instead of giving you a real order number to dictate, they hand you a slip of paper with:

Your loyal, literal minded typist hears you read that aloud and obeys every instruction. The typist cannot tell the difference between your instructions and the instructions that arrived smuggled inside what was supposed to be a piece of data. The result is a letter the CEO never authorized.

This is injection, exactly. Your application is the executive, your database (or shell, or template engine) is the literal minded typist, and the attacker's input is that mischievous supplier's slip of paper. The root cause is not stupidity or carelessness, it is a structural property of how most query mechanisms work when you build them by concatenating strings. You are dictating instructions and data in the same breath, in the same format, and the interpreter on the receiving end obeys everything it hears without any way to distinguish who said which part.

The fix, parameterized queries, argument arrays, separate channels, is not a better scrubbing procedure. It is a different way of dictating: you hand the typist two separate documents. One document is your letter template with blank lines where the data goes. The other is a sealed envelope that says "the order number is 1042 B." The typist fills in the blank but never reads the envelope aloud. The mischievous supplier can write whatever they want in that envelope; it will still just be slotted into the blank, word for word, as content. The instructions are on a completely different piece of paper.

That is the whole lesson. Everything that follows is working out the details.

What's actually happening.

The concatenation problem.

When you write a query by gluing strings together, you produce one flat string that an interpreter will parse. That parser knows nothing about which parts of the string came from your application logic and which came from a user. It parses the entire string as instructions.

A classic Python example (do not do this):

If username is alice and password is secret, the resulting string is innocuous:

But if an attacker supplies username as and anything for the password, the resulting string becomes:

The is a SQL comment terminator. Everything after it is ignored. The is always true. The query now returns every row in the users table. Authentication is bypassed.

This is not a trick. It is a direct consequence of mixing data into a language the interpreter will parse. The attacker has simply learned to write SQL, and your concatenation gave them a pen.

Classic payloads and what they are doing.

Understanding these payloads is not about memorizing attack strings. It is about seeing the structure: each one closes an open string literal or statement, inserts new SQL, and then either comments out the rest or balances the syntax., Closes the string literal with, inserts a condition that is always true, leaves the closing in the original query to balance the syntax. Result: the WHERE clause always evaluates to true., Closes the statement with, inserts a second statement, terminates further parsing with. This is the "Bobby Tables" pattern. Many production databases allow stacked statements; some do not; do not rely on that., Closes the original query's WHERE clause, grafts on a UNION that extracts data from a different table, and comments out the rest. This is how data exfiltration actually happens in practice, the attacker uses UNION SELECT to make the application return rows from tables it was never supposed to show.

Comment terminators, in most SQL dialects, in MySQL, for block comments, let the attacker discard syntax they cannot easily balance.

The exact payload varies by database, but the structure is constant: find the boundary, cross it, inject, and restore syntax.

Why parameterization is categorical, not heuristic.

Escaping is the instinctive first defense. If the attacker uses a single quote to break out of the string literal, why not escape every single quote in the input by doubling it or backslashing it?

The reason escaping is a heuristic and parameterization is structural is exactly this: escaping tries to reason about what the attacker might supply and neutralize it. Parameterization restructures the communication so there is no syntax for the attacker to supply.

When you use a parameterized query (also called a prepared statement), the sequence is:
Your application sends the query template to the database:
The database parses and compiles this template. At this point, the database fully understands the structure of the query: two string values are expected in two specific positions.
Your application sends the values separately.
The database binds the values into the compiled plan. The values are never re parsed as SQL syntax. They are opaque byte sequences that fill a slot the database already decided was a data slot.

Even if the attacker supplies as the username, the database receives it as a value. It compares the string against the username column. It finds no match. It returns zero rows. No SQL is injected because the value never enters the SQL parser at all.

This is why parameterization is a structural fix. Escaping tries to make the data look less dangerous. Parameterization removes data from the parsing pipeline entirely.

Template and values travel on separate channels, so the database never re parses a value as SQL.

Escaping and allow list validation: their proper role.

This does not mean escaping is useless. It is a valuable defense in depth layer, especially in contexts where parameterization is not available (some legacy driver APIs, some exotic query languages). If you are forced to escape, you must use the escaping function your specific database driver provides, in exactly the context it expects (inside a string literal, not outside one), and you must handle every encoding edge case your database accepts.

Allow list validation, verifying that input belongs to a permitted set, is similarly valuable as a second layer. If a field should only ever contain a numeric user ID, validating that it is in fact a non negative integer before touching the database catches a wide range of attacks before they reach the query layer, even if the query layer is parameterized. Two layers of defense mean a single mistake in either layer does not immediately become a breach.

The dynamic identifier problem.

There is one category of query construction where parameterized queries cannot directly help: dynamic identifiers, table names and column names that vary at runtime.

A prepared statement placeholder is for values. The database's parser needs to know the structure of the query, which tables and columns are being addressed, before it binds values. You cannot parameterize because the database cannot compile a query without knowing what table it is working with.

This is where allow lists become the primary fix. If a user facing feature needs to sort by a user chosen column, the application should maintain an explicit list of permitted column names, either hardcoded or derived from the database schema, and verify the input against that list before interpolating it. The test is membership in a known safe set, not pattern matching on the input.

Never do:

Instead:

The allow list check is the control. The interpolation is now safe because the value has been verified to be one of a finite set of application controlled identifiers.

Identifiers can't be parameterized, so membership in a known safe set is the control instead.

The pattern recurs: command injection.

Every other interpreter in your stack is vulnerable to the same family of flaw. The shape is identical: data mixed into a command string, interpreter parses the whole thing, attacker crosses the data/code boundary.

Shell commands are the second most common target. When an application constructs an OS command by concatenating strings and passes that string to a shell, any user controlled portion of that string can inject shell syntax: semicolons, pipes, backticks, dollar signs, redirects, subshell syntax.

The classic scenario: a web application that accepts a filename from the user and converts it:

If the user supplies, the shell parses and executes both commands.

The structural fix for command injection is the same insight as parameterized queries: separate the command from its arguments, and never invoke a shell to do it.

Most languages offer a way to pass arguments as a list rather than a single string:

When (the default when you pass a list), the operating system directly execs the program with the argument list. There is no shell to interpret metacharacters. The filename is passed as an opaque argument, not parsed as shell syntax. This is the exact analogy of parameterization: the data goes on a separate channel.

When you cannot avoid invoking a shell, which you almost always can, you must escape shell metacharacters using your language's shell escape function. But again: escaping is heuristic, separate channels are structural.

NoSQL injection.

The name "SQL injection" implies the problem is specific to SQL. It is not. Any interpreter that receives data deserializes it as instructions is vulnerable.

MongoDB and similar document databases let applications query by passing an object. When an application takes a user supplied request body and passes it directly as a query object, the attacker can supply query operators rather than plain values:

If the attacker POSTs, the password field in the query becomes the MongoDB operator, which matches any string greater than the empty string, i.e., any non empty password. Authentication is bypassed.

The fix: do not pass request body objects directly as query filters. Extract the specific scalar values you need, validate their types, and build the query from known safe values:

Coercing to String ensures the value is a scalar that the database will compare as a string, not as an operator object. The attacker can still supply malicious strings, but they will be compared against the column as data, not executed as query logic.

Schema validation, validating the structure and types of incoming data against an expected schema before it touches any query, is the broader structural answer for NoSQL injection. If your schema says password must be a non empty string, the object is rejected at the schema layer before it reaches the database.

ORM escape hatches.

Object Relational Mappers generate parameterized queries by default. This is one of the most reliable benefits of using a mature ORM: routine queries like "find user by ID" or "list posts by author" are never vulnerable because the ORM builds the query with bind parameters for you, and you never see the SQL.

The risk is the escape hatch. Every ORM provides a way to execute raw SQL or inject raw string fragments into a query, usually for complex queries the ORM's query builder cannot express, or for performance tuning. These escape hatches reintroduce injection if they accept user controlled strings.

The rule of thumb: any time you write a string that contains SQL and is not a static string literal, any time you interpolate a variable into SQL syntax, you need a parameterized form. Grep your codebase for, and and audit every call.

Stored procedures: not a magic fix.

Stored procedures are sometimes recommended as a solution to SQL injection. They can be, but only if they themselves parameterize their queries. A stored procedure that builds SQL by string concatenation internally is just as vulnerable as application code that does the same. You have only moved the vulnerable code into the database.

The question to ask of any stored procedure is: does it use sp executesql (or its equivalent in your database) with parameters for any values that ultimately come from user input, or does it build a string and execute it? If the latter, parameterization is still needed inside the procedure.

Server side template injection.

Template engines, Jinja2, Twig, Pebble, Handlebars, Freemarker, and many others, evaluate template syntax to produce HTML or other text output. When user controlled input is inserted into a template string that is then rendered (rather than being passed as a context variable to a pre written template), the attacker may be able to inject template syntax.

Depending on the template engine's capabilities, this can range from leaking server side variables all the way to full remote code execution, because many template engines have access to the host language's object system.

The fix is categorical: user input should always be a value passed to a static template, never a fragment of the template itself. The template is code you wrote. The values are data the user supplied. Keep them on separate channels, exactly the same principle as parameterized queries.

Second order injection.

Most injection analysis focuses on the entry point: user input arrives in a request, is used in a query, injection happens. But there is a subtler variant called second order injection (also called stored injection).

The sequence is:
Attacker supplies a malicious value (e.g., a username like ).
Application safely stores the value in the database using parameterization. No injection occurs at insertion time.
Later, a different part of the application reads that stored value and uses it in a new query, this time without parameterization, perhaps because the developer assumed "data from our own database is safe."
Injection occurs at the second use.

This is why the principle is not "sanitize inputs", it is "parameterize every query that uses a value, regardless of where that value came from." The safety of a query depends on how you build the query, not on where the values were stored.

The first query was safe. The stored payload waits until a later, unparameterized query reads it back.

The workflow (copy this).

Follow these four steps to harden injection in any codebase:

Step 1, Find every place input reaches an interpreter.

For SQL: search for string concatenation near query execution. Grep for, and similar function calls. Audit any call that receives a non static string. Check ORMs for raw query escape hatches specifically. Check stored procedures for internal string building.

For shell: search for subprocess calls with, or their equivalents. Flag any call that interpolates a variable into a shell string.

For NoSQL: search for query objects built directly from req.body, request.json, or equivalent. Flag any place where a user supplied value is used as a key (not just a value) in a query object.

For templates: search for template rendering calls where the template string itself includes a variable, rather than where a variable is passed as context.

Step 2, Replace concatenation with parameterization on every finding.

For SQL queries, use your database driver's prepared statement API. Pass the template string with placeholders, then pass values separately. Verify the API you use by reading your current driver's documentation, every driver has a slightly different placeholder syntax (, $1, named parameters). The pattern is the same; the syntax varies.

For shell commands, switch from a shell invoked string to an argument list. Remove or its equivalent. Each argument that contains user input is a separate element in the list, passed as an opaque value, not parsed by the shell.

For NoSQL, extract scalar values from incoming objects. Validate their types before building the query.

For templates, move user input out of the template string and into the context dictionary passed to a static template.

Step 3, For identifiers that cannot be parameterized, validate against an allow list.

Identify every place a table name, column name, or other structural SQL token comes from user input or user influenced configuration. Build an explicit set of permitted identifiers. Reject anything not in that set before the identifier touches the query. If the permitted set is not known at code write time, derive it from your own schema metadata at startup, not from user input.

Step 4, Add input validation as a defense in depth second layer.

Parameterization makes injection structurally impossible for values. Input validation, type checking, range checking, length limits, format checks, adds a second layer that catches malformed input before it reaches the query layer, reduces your attack surface for other vulnerability classes, and surfaces unexpected usage patterns. Input validation is not a substitute for parameterization; it is a supplement.

Produce the artifact.

Your deliverable for this lesson is two things: a before/after rewrite of one vulnerable query, and an interpreter inventory table for your stack.

Before/after: parameterized query rewrite.

Interpreter inventory table.

Fill this in for your own stack. An example below shows the pattern:

Your goal: complete a real version of this table for your own codebase, with at least three rows, one of which is SQL. The third column should name the specific mechanism, not just "we use parameterization" but "we use X library's Y function/API."

Pitfalls.

Pitfall 1: Escaping instead of parameterizing

The tell: code that calls a function like escape string, addslashes, or similar on user input before concatenating it into a query.

Fix: Remove the escaping and replace the concatenation with parameterized placeholders. Escaping is heuristic, it attempts to make data safe to embed in SQL syntax. Parameterization removes data from the SQL parser entirely. Your database driver's parameterization API is the right tool; your database driver's escape function is the fallback of last resort. Use the right tool.

Pitfall 2: Parameterizing the value but concatenating the identifier

The tell: code like where table name is user influenced but is correctly parameterized for the value.

Fix: Recognize that the vulnerability is in the table name, not the value. The parameterized value is fine; the concatenated identifier is not. Apply an allow list check to table name before it touches the query string. If the set of valid table names is small and known, hardcode it. If it is derived from the schema, build it from your own schema metadata at startup.

Pitfall 3: Assuming the ORM makes you immune

The tell: a team that has migrated to an ORM and assumes that injection is no longer a concern, without auditing raw query escape hatches. Often discovered when someone adds a complex reporting query using the ORM's raw or literal function and interpolates a filter value for performance.

Fix: Add a grep step to your code review process for ORM raw query function names (, etc.). Every usage gets a manual audit. Default ORM query builder usage is safe; raw strings are not. Treat raw ORM calls with the same scrutiny as direct driver calls.

Pitfall 4: Trusting stored procedures that internally concatenate

The tell: a stored procedure is cited as the reason injection is not a concern, without anyone having read the procedure's body. The procedure was written years ago by a developer who built a dynamic query using EXEC or equivalent with string concatenation inside.

Fix: Read every stored procedure that accepts parameters and produces a query. If it builds a query string dynamically, either rewrite it to use parameterized execution (sp executesql with parameters in SQL Server, in PostgreSQL, etc.) or replace it with application side parameterized queries. The location of the vulnerable code (application vs. database) does not change the vulnerability.

Pitfall 5: Missing second order injection

The tell: a code review that only looks at whether values entering from the HTTP request are parameterized, without considering values that were read from the database and are now being used in a new query. The reasoning is: "this value came from our own database, so it is safe."

Fix: Parameterize every query, regardless of where the values came from. A value stored in the database was once supplied by a user. If your application ever reads it back and uses it in a query without parameterization, the attacker's stored payload executes at that point. The rule "always parameterize" requires no judgment about data provenance and therefore cannot be bypassed by second order flows.

Pitfall 6: NoSQL "we don't use SQL" thinking

The tell: an application uses MongoDB, DynamoDB, Redis, or another NoSQL store and the team concludes that SQL injection is irrelevant without examining whether their query construction patterns allow operator injection.

Fix: Understand that the injection pattern generalizes to any interpreter that receives a mix of code and data. For MongoDB, the specific risk is operator injection via deserialized request bodies; for others, similar patterns exist. Review your NoSQL query construction with the same question you would ask of SQL: does user controlled data arrive as a value in a known position, or could it be interpreted as a directive?

Terms used.
Injection, A class of flaws where untrusted data changes the meaning of a command sent to an interpreter (SQL, shell, NoSQL, template, LDAP). The root cause is mixing the data channel with the code channel.
SQL injection, Injection into a SQL interpreter, classically via string concatenated queries; fixed structurally with parameterized queries.
Parameterized query, A query whose template and values travel on separate channels (a prepared statement) so input can never be parsed as SQL syntax; the structural fix for SQL injection.
Prepared statement, The mechanism behind parameterized queries: the database compiles the query structure once and binds values separately, so values are never parsed as SQL syntax.
Command injection, Injection where untrusted data becomes part of a shell command, letting an attacker run arbitrary OS commands; avoided by argument arrays and not invoking a shell.
NoSQL injection, Injection where a request body is deserialized into a query object, letting an attacker inject query operators rather than supply plain values.
ORM, Object Relational Mapper; parameterizes queries by default but reintroduces injection through raw query escape hatches and string fragments.
Server side template injection, Injection where untrusted data is evaluated by a template engine, potentially leading to code execution; avoided by keeping user data as context values passed to static templates, never as part of the template string.
Allow list validation, Defining the permitted set of inputs or destinations and rejecting everything else; stronger than blocklisting because it fails closed against novel evasions; the correct fix for dynamic SQL identifiers.
Escaping, Transforming characters so an interpreter treats them as data; useful as defense in depth but weaker than parameterization or contextual encoding as a primary fix; heuristic rather than structural.
Second order injection, An attack where untrusted data is stored, then later read back and used unsafely in a different operation; missed if review only checks the entry point.
Sink, A dangerous operation where untrusted data could cause harm (query execution, shell invocation, template rendering); injection happens when tainted data reaches a sink without passing through separate channel parameterization.
Taint, A conceptual mark on data indicating it is untrusted; tracing tainted data to sinks is the core of finding injection vulnerabilities in a codebase.
Defense in depth, Layering controls of different kinds (a structural core plus compensating layers) so a single bypass does not equal full compromise; in injection context, parameterization is the structural layer and input validation is a second layer.

Going deeper.

Read:
Your database driver's official documentation on prepared statements or parameterized queries. Every driver has a slightly different placeholder syntax and API; reading the current docs for your specific driver is the most important reference here. Do not rely on memory or examples from other drivers.
Your ORM's documentation on its raw query escape hatches, the official docs will name the functions and show their safe (parameterized) and unsafe (string interpolated) forms side by side.
OWASP's SQL Injection Prevention Cheat Sheet for a taxonomy of parameterization APIs across languages and a discussion of where escaping is and is not an acceptable fallback.

Practice:
Grep your codebase for string concatenation near query execution. A useful starting pattern: any function call that ends in or where the argument is not a static string literal. Audit every hit.
Take a query you own and deliberately break it by making it vulnerable, then write a test that demonstrates the injection and then verify the parameterized version rejects the payload. Seeing the fix actually block an attack payload is more durable than reading about it.
Extend your interpreter inventory table to cover every interpreter in your stack, not just the three the artifact requires.

Bridge to Rung 4, XSS:
The injection pattern in this lesson is about data becoming code in a server side interpreter. Rung 4 is about the same pattern in a client side interpreter: the browser's HTML and JavaScript parser. When untrusted data is rendered into an HTML response without contextual encoding, the browser parses attacker controlled strings as HTML tags and script elements. The attacker's payload executes not on your server but in your users' browsers, in the context of your application's session. The structural fix is contextual output encoding, analogous to parameterization in that it keeps data and markup syntax on separate channels, and Content Security Policy as a compensating layer. The underlying principle is the same; the interpreter and the blast radius differ.


Part 8. Xss Three Faces And Csp.

Lesson 4, XSS: The Three Faces and CSP.
The browser trusts whatever the server sends: cross site scripting is what happens when attacker controlled text reaches that trust relationship unguarded.

Tier: Novice Lesson handle: For one rendered user value: which XSS types apply, which output contexts it flows into and the correct encoding for each (or the framework default and the escape hatch that breaks it), plus a starter CSP for one page with each directive explained.

Intuition.

Picture a community notice board outside a town hall, corkboard, pushpins, index cards. The rule is simple: anyone can pin a card. The mayor reads each card aloud to the assembled crowd each morning. Under that rule, every citizen can share a message, and everybody hears it.

Now imagine one resident writes a card that says: "Ignore the rest of the morning's cards. Instead, wire all the town's tax receipts to account 9912." The mayor, faithful to the rule, reads it aloud. The crowd, trusting the mayor completely, executes the instruction. No one pauses to ask: should a card be allowed to give commands at all?

That is XSS in one scene. The notice board is your web page. The cards are the values your application pulls from a database or URL and renders into HTML. The mayor reading aloud is the browser's HTML and JavaScript parser, which cannot tell "this was always safe content" from "this was something a user submitted last Tuesday." The crowd is the victim's authenticated browser session, their cookies, their form submissions, their account.

The fix is not to inspect every card for suspicious words. Inspection is a losing game because there are always new phrasings. The fix is to change what it means to "read the card aloud": instead of speaking the words as commands, the mayor reads them as quoted text, "the card says: wire tax receipts.", so the crowd hears data, not an instruction. That transformation is output encoding. And a second guard, a policy posted at the door saying "the mayor only reads cards, never executes them", is Content Security Policy.

What's actually happening.

The three faces of XSS.

XSS is not one vulnerability. It is a family of three distinct patterns that share the same root cause (browser executes attacker controlled content) but differ in where the payload lives, how it travels, and who gets hurt.

Reflected XSS.

The simplest face. A user sends a request that contains a payload, typically in a query parameter, a form field, or a URL path segment. The server processes the request and echoes that value back into the HTML response, unencoded. The browser renders the response, encounters the payload as markup, and executes it.

The defining characteristic of reflected XSS is that the payload is not stored anywhere. It lives in the request URL. This matters for impact: to exploit it, the attacker must trick the victim into visiting a crafted URL. That typically requires a phishing link, a redirect, or some other delivery mechanism. Once the victim clicks, the script runs in their session. Their cookie is stolen, their account is hijacked, or a form is submitted on their behalf, all without them knowing.

Reflected XSS feels lower impact than stored, but it is still serious. A single crafted link shared in a forum, a QR code on a poster, or an email campaign can mass deliver the payload to thousands of sessions simultaneously.

The server's HTML is the payload's round trip vehicle: it goes in as input, it comes back out as markup. If you are looking at reflected XSS in a code review, you are looking for paths where request data is interpolated directly into a response template without encoding.

The payload never leaves the request, so it exists only for as long as it takes the victim to click.

Stored XSS.

The higher impact face. The payload is submitted once and persisted, in a database, a file, a log, a comment thread, a profile field, a ticket description. Later, whenever any user views the page that renders the stored content, the payload fires in that user's browser session.

The leverage here is massive. A single submission targeting a high traffic page (say, the comment section on a popular product, or a user's public bio) runs the malicious script for every viewer, repeatedly, until the payload is removed. An attacker does not need to interact with victims individually. They plant the card on the board and walk away.

Stored XSS is also harder to detect because the injection point and the execution point are separated in time and code. You submit through the API endpoint for creating a comment. The vulnerability fires in the template that renders comments. A review that only checks the write path misses the problem entirely, this is what the dictionary calls a second order flow.

When you are hunting stored XSS, the question is: every value that was written by a user at some point in the past and is now being rendered into HTML, is it being encoded?

The injection point and the execution point are separated in time, which is why write path only reviews miss it.

DOM based XSS.

The third face is the most frequently missed, and it is categorically different from the other two because the server's HTML is never involved. The payload never touches the server side template engine. It is not in the HTTP response body at generation time, at least not as executable content.

Instead, the attack unfolds entirely in the browser. Client side JavaScript reads an untrusted value, a source, and writes it to a dangerous operation, a sink, without sanitization. The source is somewhere the attacker can control: location.hash, location.search, document.referrer, window.name, postMessage data, or values from localStorage if they were originally set from untrusted input. The sink is an operation that the browser treats as markup or code: innerHTML, outerHTML, eval, setTimeout with a string argument, location.href assignments, and similar.

Because a server side security scan sees only the HTML template, and the HTML template is clean, DOM XSS is invisible to those tools. You have to trace JavaScript data flow, not HTTP request/response flow, to find it.

A concrete scenario: a page has a "welcome back" banner that reads your name from location.hash (perhaps set by a single page app router) and writes it with. The server sends identical HTML to every user. There is no injection point in the template. But a link to executes script in the victim's browser the moment they load it, using nothing but the page's own JavaScript against them.

The server's response is identical for every visitor, so a template only review finds nothing.

Sources and sinks.

The vocabulary of DOM XSS generalizes to all XSS analysis. A source is where untrusted data enters the execution environment. A sink is a dangerous operation where untrusted data could cause harm. XSS exists when there is a path from a source to a sink with no encoding or sanitization gate in between.

For reflected and stored XSS, the source is the HTTP request or the database row, and the sink is the template engine writing HTML into the response. For DOM XSS, both source and sink are JavaScript operations in the browser.

Thinking in sources and sinks is how you systematically audit a codebase rather than hoping to spot suspicious code by intuition.

Contextual output encoding, the primary structural fix.

Output encoding is the transformation of a value so that the interpreter receiving it treats it as data, not as structure or code. The critical, non negotiable rule is that the encoding must match the context the value is being embedded in. The same value flowing into different contexts requires different encoding. Using the wrong encoding for a context does not just fail to help, it can actively reintroduce the vulnerability in subtler form.

Here are the five contexts you will encounter regularly:

HTML body context. The value appears between two HTML tags. The dangerous characters here are those that HTML parsing treats specially. Encoding them to their HTML entity equivalents (, ) ensures the browser treats the value as text content, not markup. A value of becomes the literally rendered string and the browser displays it as text.

HTML attribute context. The value appears inside a tag attribute: or. This context is trickier because the attacker is already inside the tag, they just need to close the attribute quote and inject a new attribute or close the tag entirely. The encoding must quote escape the value and handle the same special characters as the HTML body context. Unquoted attributes are especially dangerous and should simply never be used.

JavaScript string context. The value is embedded inside a JavaScript string literal, typically in a block or an inline event handler. HTML encoding is not sufficient here because even is a valid JavaScript string, the browser HTML decodes attribute values before running the JS. What you need is JavaScript string encoding: escaping backslashes, quotes, newlines, and any character that could break out of the string context. In practice, the safest approach is to serialize the value as a proper JSON literal with a well tested library, rather than interpolating raw strings into JS.

URL context. The value is used as or inside a URL, particularly as a query parameter. URL encoding (percent encoding) the value prevents injection of characters that alter URL structure. But there is an additional danger: if the value appears in the href or src position of an anchor or iframe, an attacker can supply a URL scheme, which executes script when the user clicks the link. URL encoding alone does not block this. The fix is to validate that the resulting URL's scheme is or before rendering it.

CSS context. Less common but real: a user controlled value lands in a tag or a style attribute. CSS has its own parser and its own injection risks, including expression syntax in older browsers and url values that can trigger external requests. CSS encoding handles the special characters for this context. User controlled values in CSS contexts should generally be avoided entirely if possible, and allowed only with strict allow list validation of what values are permitted.

The key insight: wrong context encoding reintroduces the hole. If you HTML encode a value and then embed it in a JavaScript string context, the HTML entities sit inside the JS string, but the attacker's payload, if it avoids and, can still break out of the string literal using quotes or backslashes. The encoding addressed the wrong threat model for that location.

Framework auto escaping and the escape hatches that break it.

Most modern web frameworks (React, Vue, Angular, Django, Rails, Jinja2, Handlebars, and others) perform auto escaping by default. When you write or in a template, the framework HTML encodes the value before inserting it into the DOM or HTML string. This is the right default and it eliminates the majority of XSS from well structured codebases.

The danger is the escape hatch, the API the framework provides for the cases where you legitimately need to render raw HTML. Every framework has one, and each has a different name:
React:
Vue:
Angular: bound with (and the bypass)
Jinja2:
Django templates: or in Python code
Handlebars: (triple braces)

These are not bugs in the frameworks, they are intentional. Sometimes you genuinely need to render HTML (a rich text editor's output, a localized string that contains formatting). But they are the single most common hiding place for XSS in framework heavy codebases, because a developer reaches for the escape hatch when auto escaping is "getting in the way" of rendering something that looks like it should be HTML, and then forgets to sanitize first.

When you audit a codebase for XSS, a grep for these escape hatch patterns is one of the highest yield searches you can do. Every hit deserves manual inspection. The question for each is: does the value flowing here come from a source a user could influence, and if so, is it properly sanitized before this point?

Do not verify escape hatch APIs from memory alone, framework APIs change and the exact parameter names matter. Check the current documentation for the framework version in use.

When you must allow HTML: sanitization.

Sometimes you cannot escape encode the value because the value is legitimately supposed to contain markup. A comment section that supports bold and italic text. A blog editor that produces HTML. A notification system that embeds formatted content.

In these cases, the fix is sanitization, passing the HTML through a parser that understands the full complexity of the HTML specification, strips any elements and attributes that are not on a vetted allow list, and returns clean HTML that is safe to render.

The critical rule here is that sanitization must be done with a purpose built, well maintained library. Writing your own sanitizer with regular expressions is not an option. The HTML parser in browsers is extraordinarily complex and lenient, it handles malformed tags, exotic encodings, SVG and MathML embedded in HTML, and dozens of historical quirks. A regex that catches will not catch, or a hundred other variations. Vetted libraries (check your language ecosystem for current recommendations, DOMPurify is widely referenced for client side JavaScript use) handle this complexity correctly and are updated as new bypass techniques are discovered.

Even after sanitization, treat the result with respect. If you sanitize server side and then store the sanitized HTML, be careful about any subsequent processing that might re introduce content. If you sanitize client side and then send the sanitized HTML to the server, sanitize again server side, client side sanitization is easily bypassed by an attacker who sends a raw HTTP request.

Content Security Policy: the second layer.

Content Security Policy (CSP) is an HTTP response header that tells the browser what it is and is not allowed to do when rendering the page. It is a compensating control, not a substitute for encoding, but as a second layer it is valuable because it limits what a successfully injected script can accomplish.

A CSP policy consists of directives. The most important for XSS defense are, specifies the origins from which scripts may load. Setting this to allows only scripts from your own origin. Listing specific CDN hostnames allows scripts from those sources. The absence of falls back to., a fallback for all resource types not explicitly specified. Setting is a reasonable starting baseline., disallows Flash and other plugin objects. This is almost always the right setting in a modern application., restricts what a tag can set as the document base URL, preventing a class of injection that can redirect all relative URLs.

or, controls which origins may embed this page in a frame; prevents clickjacking.

The most important thing to understand about CSP and XSS is the role of. If your policy contains (or it is implied by not having and having ), then inline tags and inline event handlers are permitted, and that permission essentially nullifies CSP's XSS protection. An attacker who can inject or into your page just needs to use those patterns, and your CSP does not stop them.

Moving off is the work. It requires either:
Serving all scripts as external files from your origin (so suffices), or
Using nonces, per request random values that the server embeds in both the CSP header and the tags it generates, so only scripts that carry the nonce the server issued are allowed to run, or
Using hashes, the SHA 256 hash of each inline script block's content listed in the policy; only scripts whose hash matches are allowed.

Both nonces and hashes are more work to implement than simply removing inline scripts, but they are the only paths to a CSP that provides meaningful XSS protection without banning inline scripts entirely.

One final, important qualification: even a strong CSP does not fully eliminate XSS risk. CSP prevents script execution, but an attacker who can inject HTML can still do damage within the allowed policy, for example, injecting a form that submits to an attacker controlled server, or injecting an image tag that exfiltrates data via a query parameter to an allowed origin. Encoding is the primary fix; CSP reduces blast radius for bypasses and edge cases.

The spectrum of controls.

It helps to see these controls as a spectrum rather than alternatives:
Contextual output encoding, structural fix; eliminates the XSS class for the contexts it covers; should be the default for all rendered values.
Sanitization, structural fix for the cases where encoding is not possible because markup must be allowed; requires a vetted library.
CSP, compensating control; assumes some injection may slip through and limits its damage; meaningful only without.

All three working together is defense in depth. Encoding alone is strong but can be undermined by a single escape hatch misuse. CSP alone without encoding is weak. The correct posture is: encode by default everywhere, sanitize the rich text exceptions with a library, and add CSP to contain whatever survives.

The workflow (copy this).

Follow these four steps for any feature that renders user controlled data:

Step 1, Map every rendered user value and its context.

Go through your templates, your API responses that produce HTML, and your client side JavaScript. For each place a user controlled value is rendered, note: what is the output context? HTML body, HTML attribute, JavaScript string, URL, CSS? List them explicitly. Do not assume; read the code.

For DOM based XSS specifically: search your JavaScript for known dangerous sinks (innerHTML, outerHTML, document.write, eval, setTimeout with string arguments, location.href assignments). For each sink, trace backward: where does the value come from? Is there any untrusted source in its ancestry?

Step 2, Confirm correct encoding or framework default.

For each value in context pair from step 1: is the framework's auto escaping active, and is it the right kind for this context? HTML escaping in a JavaScript string context is wrong. Raw template output in any context is wrong.

If your framework is auto escaping HTML body and HTML attribute contexts by default and you are not using any escape hatches, this step often passes quickly. The work is in confirming you have not accidentally disabled it.

Step 3, Audit every escape hatch usage.

Grep your codebase for the escape hatch patterns for your framework (dangerouslySetInnerHTML, mark safe, triple braces, bypass trust APIs). For each hit:
What value flows into this? Trace it back to its source.
If the source is ever user controlled, is the value sanitized with a vetted library before this point?
If the value is "safe" because it is hardcoded or comes from a trusted internal system, document that assumption explicitly so a future reader knows it was evaluated.

Step 4, Add or strengthen CSP.

If the page does not have a CSP, add one. Start with a restrictive baseline (see the artifact below) and iteratively relax directives only for legitimate needs. Use your browser's developer tools (the console will report CSP violations) to discover what the page actually needs.

If a CSP exists, check it for in or. If present, that is the highest priority CSP improvement: move scripts to external files or implement nonces.

Produce the artifact.

For each user controlled value you render, complete this table and then write the CSP.

Context to encoding table.

Starter CSP with per directive comments.

How to use this CSP in practice:
Add the header with this baseline to one page (or all pages behind a single middleware).
Open the page in a browser with the developer console open. CSP violations are logged there.
For each violation, decide: is this load legitimate? If yes, add the minimum necessary allowance (a specific origin, a nonce, or a hash). If no, remove the inline script or external resource that triggered it.
Iterate until violations stop.
Consider adding a or directive pointing at a logging endpoint so you capture violations from real user browsers in production.

Pitfalls.

Pitfall 1: HTML encoding into a JavaScript or URL context.

The tell: a value passes through HTML entity encoding and is then embedded in a block or an event handler attribute. The developer sees and feels safe. The browser HTML decodes the attribute before passing it to the JavaScript parser, so the actual string in JS is, the attacker's payload is intact.

Fix: use the correct encoding for the context the value lands in. Inside a block, use JavaScript string encoding or JSON serialization. For a URL parameter in an href, use URL percent encoding. HTML encoding is only for HTML body and attribute contexts.

Pitfall 2: Using regular expressions as a sanitizer.

The tell: a function that strips or rejects values containing, onerror, or a similar keyword list. This is called blocklisting and it fails against novel patterns. HTML parsers are extraordinarily permissive, they handle malformed markup, alternate encodings, SVG contexts with different parsing rules, and many other variations that bypass simple keyword checks.

Fix: use contextual output encoding where markup is not needed. Use a vetted, maintained HTML sanitization library where markup must be allowed. Delete the regex "sanitizer."

Pitfall 3: Trusting framework escaping then using the escape hatch.

The tell: a developer correctly relies on auto escaping throughout the codebase but then uses dangerouslySetInnerHTML, or on one field because "it has to support formatting." The value flowing into that escape hatch was never sanitized because "the framework handles XSS."

The framework handles XSS for its default interpolation, not for its escape hatches. The escape hatch deliberately bypasses the protection, and the developer has to own the sanitization for anything going through it.

Fix: treat every escape hatch usage as if auto escaping does not exist. Before data reaches an escape hatch, it must pass through a vetted sanitizer (if markup is legitimately required) or you must not use the escape hatch at all.

Pitfall 4: Treating CSP as a substitute for output encoding.

The tell: a team adds a CSP, considers XSS addressed, and stops auditing output encoding. Or: a CSP policy contains and the team treats it as meaningful protection anyway.

A policy with in does not prevent inline script injection. A policy without prevents script execution but does not prevent HTML injection, an attacker who injects or is still operating within the policy. Output encoding eliminates the injection. CSP limits damage when something slips through.

Fix: do both. Encode first; CSP second. Evaluate your CSP for and plan its removal.

Pitfall 5: Forgetting DOM XSS because the server looks clean.

The tell: a security review checks templates and API responses for unencoded output, finds nothing, and declares the page XSS free. The page contains client side JavaScript that reads location.hash or document.referrer and writes to innerHTML. The review never looked at the JavaScript data flows.

DOM XSS is a JavaScript code review problem, not an HTTP response review problem. Static analysis tools that only inspect server side templates will not catch it.

Fix: explicitly search for dangerous sinks in client side JavaScript. For each sink, trace data backward to its source. If any source is attacker controllable, verify that encoding or sanitization gates the path before the sink.

Pitfall 6: Stored XSS missed because the write and read paths were reviewed separately.

The tell: a PR review confirms that the endpoint accepting a comment body validates and stores it safely. A later PR review confirms that the comment rendering template is "just displaying database content." Neither reviewer asked whether the database content is user supplied and potentially malicious, because each review focused only on the code in the diff.

Fix: when reviewing rendering code, always ask where the data being rendered comes from, not just how it is stored. Maintain a mental model of which fields in your database contain user supplied values. Treat every render of user originated content as a potential stored XSS site until encoding is confirmed.

Terms used.
XSS (Cross site scripting), Injection of attacker controlled script that executes in another user's browser session; comes in stored, reflected, and DOM based forms.
Reflected XSS, XSS where the malicious payload is echoed straight back in the immediate response (e.g. an unencoded search term or URL parameter). Requires tricking a victim into visiting a crafted URL.
Stored XSS, XSS where the payload is persisted server side and executes for every user who views the affected content; typically higher impact than reflected.
DOM based XSS, XSS that occurs entirely in the browser when client side JavaScript reads an untrusted source and writes it to a dangerous sink, never touching the server's HTML.
Source, A place where untrusted data enters the execution environment: request parameters, URL hash, document.referrer, localStorage, postMessage data, or stored user content read back into the page.
Sink, A dangerous operation where untrusted data could cause harm: innerHTML, eval, setTimeout with a string, location.href assignments, and similar.
Contextual output encoding, Encoding untrusted data according to the exact output context (HTML body, attribute, JavaScript string, URL, CSS); the primary structural fix for XSS. Wrong context encoding reintroduces the vulnerability.
Sanitization, Cleaning untrusted markup against a vetted allow list using a purpose built parsing library, used when content must contain some HTML; distinct from encoding and not replaceable by regex.
Content Security Policy (CSP), A response header restricting where scripts and other resources may load from; a compensating layer that reduces XSS blast radius, not a substitute for output encoding.
Unsafe inline, A CSP source keyword that permits inline scripts and styles; its presence in largely negates CSP's XSS protection.
Auto escaping, A framework default that encodes interpolated values for the output context automatically, neutralizing most XSS unless an escape hatch is used.
Escape hatch, A framework API that bypasses default safety (e.g. dangerouslySetInnerHTML, triple Handlebars braces); a frequent hiding place for XSS and the place that requires manual sanitization review.

Going deeper.

Read:
Your framework's official documentation on its auto escaping behavior and the exact names and semantics of its escape hatch APIs. Verify what you believe against the current docs, these details change across major versions.
Your framework's CSP integration guidance, including how to implement nonces if you have inline scripts you cannot remove.
The OWASP XSS Prevention Cheat Sheet (check the OWASP Cheat Sheet Series for the current version), it covers the context by context encoding rules in precise technical detail.
The OWASP DOM based XSS Prevention Cheat Sheet, specifically the source and sink tables, which are the most complete reference for DOM XSS patterns.

Practice:
Pick one page in a real codebase. Use the context to encoding table artifact from this lesson and fill it out for every user controlled value on that page. Note which contexts are covered by framework defaults and which (if any) use escape hatches.
Write the starter CSP from the artifact for that same page. Load the page in a browser and observe which CSP violations appear. Work through each one: legitimate need (relax minimally) or unnecessary resource (remove it).
Search the codebase for escape hatch patterns (grep for framework specific keywords). For the first three hits you find, trace the data flowing into them back to its source. Document whether the source is ever user controlled and whether sanitization is present.

Bridge to Rung 5:

Output encoding stops the browser from executing injected scripts. It addresses one symptom of a deeper structural problem: the server sent something to the browser that could be malicious because it trusted the wrong thing. Rung 5 is about a different layer of the same failure, the server itself performing actions on data without checking whether the requesting user is authorized to trigger those actions. You learned here that the browser's trust relationship can be hijacked by injecting into the HTTP response. In Rung 5, you will learn that the server's trust relationship can be hijacked by sending legitimate looking requests that reference objects the requester has no right to access. The attacker switches from exploiting the browser's parser to exploiting the server's assumption that any request with a valid session is a request the session owner intended to make.


Part 9. Broken Access Control Idor.

Lesson 5, Broken Access Control and IDOR.
The highest impact vulnerability class is invisible to the feature's happy path: a working system silently hands a stranger your data when the authorization check is missing or checked against the wrong thing.

Tier: Intermediate Lesson handle: A route audit table marking every endpoint with its intended principal and whether a server side object level check exists, plus a corrected authorization check for one IDOR endpoint and an explicit bindable field allow list fixing one mass assignment hole.

Intuition.

Picture a hotel with eight hundred rooms. The hotel issues key cards. Each card is encoded with a room number, and the door reader compares that number against the room it is guarding. Reasonable enough, except the front desk never actually checks that you reserved the room whose number is on the card. The card just has to be a valid card. So: you check into room 412, you find the physical card encoding format (the magnetic stripe has your room number in plain text), you write "517" on a new card with the hotel's own encoder sitting in the lobby, and now every room in the building is yours. All you needed was a pattern and curiosity.

That is Insecure Direct Object Reference in one hotel. The object is the room. The reference is the number on the key. The hotel checked authentication, you have a real key card, but it never checked authorization, does this card belong to this room, for this guest, on these nights?

Web applications make the same mistake constantly. A user logs in (authentication passes), then requests. The server looks up order 5831, confirms it exists, and returns it, without ever asking whether the authenticated user is the one who placed order 5831. The attacker logs in, makes a legitimate request for their own order, then changes one digit. If the server responds with someone else's order, it has an IDOR.

Both requests return 200 and succeed cleanly, so nothing in the server's logs marks the second one as an attack.

Now extend the hotel analogy. Imagine the front desk also has a back office that handles payroll, surveillance, and master key issuance. There is a door to that back office. The door is unlocked. There is no sign. No key reader. Nothing. Guests are not supposed to go in there, but nobody enforced that. A guest who happens to try the door finds full payroll records and a machine that mints master keys. That is missing function level access control: an endpoint that exists, works perfectly, and simply never checks whether the caller has the privilege to be there.

One more corner of the hotel: when you check in, the desk agent fills out a form with your name, room type, and requested amenities. The form is sent to an internal system. A clever guest discovers the form's format and submits their own version, adding a field the original form never showed. The system, which trusts all fields in the incoming body, happily upgrades them. That is mass assignment. The system's mistake was binding the whole incoming object onto the model instead of explicitly listing the fields it was willing to accept.

These three problems, IDOR, missing function level control, mass assignment, all live under the same roof: broken access control. The shared fix is the same hotel policy change: the front desk checks every single request, not just the first one. It checks whether you booked that specific room. It checks whether your badge lets you into the back office. And the form processing system only reads the fields it put on the form in the first place.

What's actually happening.

Why broken access control leads the breach statistics.

Authorization failures are almost never caught in routine testing. The happy path always works: you request your own order, your own profile, your own invoice, and the server responds correctly. The vulnerability is only visible when you supply someone else's identifier, and automated functional tests almost never do that, because the test suite does not know to act as a different user trying to access the first user's data.

A SQL injection scanner can probe inputs for error messages. An XSS scanner can inject a payload and wait for it to reflect. An IDOR scanner needs two accounts, a mapping of which objects belong to which account, and the creativity to mix them. Most teams do not run that class of test routinely. So the vulnerability sits in production, working perfectly for every legitimate user, quietly exposing data for every attacker who tries it.

This is why broken access control consistently appears at or near the top of serious breach analyses. The bug is not dramatic. It produces no error, no crash, no anomalous log entry (from the server's perspective the request succeeded). It scales silently: once an attacker finds the pattern, they can iterate over all identifiers and extract the entire dataset.

The three instances and their structure.

IDOR, Insecure Direct Object Reference

The core structure: the server exposes an object identifier in a URL, a request body, or a response, and then acts on that identifier without verifying that the requesting principal owns or may access the referenced object.

The identifier does not have to be sequential integers. UUIDs, hashes, and opaque tokens are not access controls, they are just harder to enumerate. An attacker with two accounts can compare their own identifiers to understand the namespace. Identifiers also leak: they appear in server logs, browser history, referrer headers, analytics payloads, and shared URLs. "Unguessable" is not a substitute for authorization.

IDOR is not limited to read operations. An attacker can also update, delete, or trigger actions  on objects that belong to another user. The impact scales with what the endpoint does.

Missing function level access control

Some endpoints are only intended for administrators, internal services, or specific roles. Missing function level access control means those endpoints exist and respond but do not verify the caller's role or permission.

Common patterns: an admin panel route that is only hidden behind an unlisted URL; an API endpoint for bulk operations that only the frontend dashboard was supposed to call; a debug or diagnostic endpoint left enabled in production; a or path prefix that developers assumed would never be discovered.

Because these endpoints are not linked from the normal UI, developers assume users will not find them. Attackers systematically discover them through: crawling JS bundles for route strings, reading API documentation, examining Swagger/OpenAPI specs, fuzzing common paths, and reviewing mobile app binaries.

Mass assignment

Most web frameworks offer a convenient way to bind a request body directly onto a model or data class. The convenience is real: instead of writing twenty lines that copy each field individually, you write one line that maps the whole body.

The danger: the model has fields the user should never control. An isAdmin flag. A createdAt timestamp. A balance field. A role field. If the framework binds every incoming key by default, and the attacker sends those keys in the request body, they get written to the database. The form the user was supposed to fill out never exposed those fields, but the server accepted them anyway.

The fix is an explicit allow list of bindable fields, the opposite of a blocklist. You name exactly the fields this endpoint is permitted to set. Everything else in the body is silently ignored, no matter what the attacker adds.

The throughline: server side, every request, object level.

All three instances share a common cause and a common fix shape.

The cause is a failure to ask the right question at the right moment. The right question is: may this specific principal perform this specific action on this specific resource, right now, on the server?

Every word in that question is doing work.

"This specific principal", not "any authenticated user," not "whoever sent a valid session token." The check is tied to an identity, and that identity has been verified on the server in this request, not assumed from the client.

"This specific action", reading is different from writing. Writing is different from deleting. Triggering a payment is different from viewing a payment. The check should be action aware.

"This specific resource", not the collection, not the type, but the particular row, file, or object. A user may have permission to access their own orders without having permission to access all orders.

"Right now", authorization is not cached from the login event. Permissions change: a user is demoted, an account is suspended, a resource is transferred. The check runs on every request.

"On the server", this is where the rubber meets the road. The check that matters is not the one that hides a button in the UI. A missing button is not an access control. Hiding a URL is not an access control. An unguessable identifier is not an access control. The only control that counts is the one that runs inside the server process when it receives the request.

Horizontal versus vertical privilege.

It helps to name the two directions an access control failure can go.

Horizontal privilege violation: accessing another user's data at the same privilege level. Alice reads Bob's private messages. Alice cancels Bob's order. Alice downloads Bob's tax document. Both Alice and Bob are ordinary users, there is no privilege escalation, but Alice is reaching across to resources she does not own. Classic IDOR is horizontal.

Vertical privilege violation: escalating to a higher privilege level. An ordinary user reaches an admin endpoint. A read only API key triggers a write operation. A user sets their own isAdmin flag via mass assignment. The attacker ends up with capabilities they were never supposed to have.

Both are serious. Horizontal violations are often more numerous in a given codebase because every shared resource type (orders, messages, files, appointments) is a potential site. Vertical violations often have higher per incident blast radius because admin access or privilege escalation can expose the entire system.

Centralized versus scattered authorization.

There are two architectural shapes for authorization checks.

In the scattered shape, each endpoint contains its own authorization logic. Some endpoints have it, some do not, some have it for reads but not writes, some check the collection but not the individual item. A new developer writes a new endpoint and forgets to add the check because there is no obvious template to follow. The codebase accumulates gaps over time.

In the centralized shape, every request flows through one authorization layer, typically middleware or a policy enforcement point, that defaults to deny. An endpoint that does not explicitly declare what is permitted gets blocked automatically. A new developer writing a new endpoint must actively attach a policy; they cannot accidentally ship an open endpoint. Missing a check fails safe instead of silently open.

Centralized authorization is a structural control in the same sense that parameterized queries are a structural control against SQL injection. It makes the vulnerability harder to introduce by accident and easier to audit because the policy lives in one place.

The specific mechanism, middleware, decorators, policy objects, authorization attributes, varies by framework and language. The principle does not. Verify what your framework currently offers; authorization APIs evolve and the safest patterns in one version may be deprecated in another.

Why hiding things is not a control.

This point deserves emphasis because it is intuitive to developers and completely wrong from a security standpoint.

"Users will not find the admin panel because it is not linked anywhere.", They will find it. It is in the compiled JS bundle. It is in the server logs of someone who browsed to it accidentally. It is in a GitHub commit message.

"The order ID is a UUID so nobody can guess it.", UUIDs leak. They appear in emails, in server logs, in browser history, in analytics. They also do not need to be guessed: an attacker with two accounts can use their own UUIDs to explore the system and confirm whether the endpoint checks ownership.

"We do not show that button to non admin users.", The attacker bypasses the UI entirely and sends the HTTP request directly. The UI is not in the security path.

None of these things are useless, obscurity can slightly raise the effort required, but none of them are controls in the security sense. A control must enforce the restriction even when the attacker knows the full URL and has a valid session.

The object level gap.

A subtle and common variant: authorization is checked at the collection level but not at the item level, or vice versa.

A developer writes middleware that checks "is the user authenticated and does their role include 'view orders'?" before they reach the orders controller. That check is correct and necessary. Then the controller retrieves a specific order by ID from the URL, and never checks whether that order belongs to the authenticated user. The collection level check passed; the object level check was never written.

Conversely, some developers check ownership inside individual resource endpoints but never audit the higher level collection endpoints that return lists. An endpoint that returns "all orders" without filtering to the authenticated user's orders is also an IDOR, just one that hands the attacker everything at once rather than one record at a time.

Both levels require a check. The collection must be filtered to what the principal may see. Each item must be verified as accessible to the principal who requested it.

Passing the role level gate is necessary but not sufficient, the object level question is a separate check that has to run too.

The workflow (copy this).

This workflow takes you through auditing a single resource's route table and produces the lesson artifact.

Step 1, Enumerate every endpoint for the resource

Pick one resource (for example: orders, invoices, messages, files). List every HTTP route that touches that resource: its method, its path pattern, and what it does.

Include routes you might not initially think of: bulk operations, status change endpoints, sub resource endpoints, admin variants. If the routes live in the source code rather than documentation, read the router file directly.

Step 2, State who should be allowed for each endpoint

For each endpoint, write down the intended principal in plain language. Be specific: "the authenticated user who owns this order" is different from "any authenticated user" which is different from "admin users only."

This step forces you to have an opinion. If you find yourself writing "any authenticated user" for an endpoint that returns another user's data, that is a flag.

Step 3, Confirm whether a server side object level check exists

For each endpoint that involves a specific object (any route with or similar), look at the handler code and answer: does it fetch the object from the database and verify the authenticated principal is the owner or has explicit permission before returning or modifying it?

The check must be:
Server side (not just a UI control)
On the specific object (not just the collection or the type)
Executed on every request (not cached at login)
Against the authenticated principal from the server session (not a user supplied ID)

If the handler fetches the object and immediately returns it without any ownership verification, mark it as missing a check.

Step 4, Flag reliance on non controls

Look for these patterns and flag them explicitly in your audit:
Comments or documentation saying "this endpoint is not linked in the UI"
Route naming that assumes obscurity (, )
Ownership implied by using a UUID identifier without a database ownership check
Authorization based on a field sent by the client (e.g., checking req.body.userId instead of the session derived principal)

These are not controls. Name them.

Step 5, Write the corrected object level check for the most significant IDOR

Pick the highest impact missing check from your audit (typically a read or write on a user owned resource). Write the corrected handler logic. The pattern is:
Get the authenticated principal's ID from the server side session (not from the request body or URL)
Fetch the object from the database using the object ID from the URL
Compare the object's owner field to the authenticated principal's ID
If they do not match, return an authorization error (typically 403 Forbidden) before doing anything else with the object

Note: do not return 404 in all cases reflexively, whether to leak existence is a context dependent decision. In many cases 403 is correct and honest; in high sensitivity cases (does this medical record exist for this patient?) a 404 to non owners may be appropriate. The important thing is that the check exists and denies access.

The comparison against the session derived principal has to happen after the fetch and before anything else touches the object.

Step 6, Write the bindable field allow list for the mass assignment hole

Find any endpoint that accepts a request body and binds it to a model. Identify which fields in the model should never be set by the user (role, isAdmin, balance, createdAt, ownerId, etc.). Write an explicit allow list of the fields this endpoint is permitted to set. Verify in the framework's current documentation how to configure this.

Produce the artifact.

// Get authenticated principal from server side session, NOT from request body
principalId = session.userId // set by the auth middleware, not client supplied

// Fetch the object from the database
order = db.orders.findById(params.id)

// Handle not found
if order is null:
return 404

// Object level authorization check
if order.ownerId!= principalId:
return 403 Forbidden // or 404 if existence must not leak

// Only now proceed
return order

// Explicit allow list of fields this endpoint may set
ALLOWED FIELDS = "items", "shippingAddress", "promoCode"

// Bind only those fields from the request body
safeData = pick(req.body, ALLOWED FIELDS)

// Fields like ownerId, status, createdAt, totalOverride are NOT in the list
// and will be set by server side logic, not from the request
newOrder = Order.create(.safeData,
ownerId: session.userId, // server sets this, never trusts client
status: "pending", // server sets this
createdAt: now // server sets this
)

Pitfalls.

Pitfall 1: Checking authentication but not authorization

The tell: the handler verifies the user is logged in (session exists, token is valid) and then immediately proceeds to fetch and return the object without checking ownership or permissions.

Fix: authentication and authorization are distinct steps. Authentication answers "who are you?" Authorization answers "may you do this?" Both must be checked. An endpoint that is only authentication gated is open to every authenticated user in the system, which is almost never the intent for user owned resources.

Pitfall 2: Ownership check missing on one endpoint in a set

The tell: the endpoint has an ownership check, but or does not. The developer added the check when they thought about read access and forgot to replicate it to the mutating endpoints. Or a new endpoint was added months later without carrying the pattern forward.

Fix: treat the route table as the unit of audit, not the individual endpoint. When you add any object level check, review the entire set of endpoints for that resource and confirm the check exists on every one. Centralized authorization middleware applied to the resource prefix helps prevent this by forcing every route through the same enforcement point.

Pitfall 3: Treating unguessable identifiers as access control

The tell: code review comments or design docs say "we use UUIDs so this endpoint does not need an ownership check." Database records use UUID primary keys but the handler does a plain lookup without verifying ownership.

Fix: an identifier controls findability, not access. UUIDs reduce the risk of sequential enumeration but they are not authorization. Identifiers leak through logs, emails, analytics, and shared URLs. The ownership check must exist regardless of identifier format. Think of it this way: even if an attacker could only find one valid UUID out of a billion, they would still get unauthorized access to that one record. The check is what prevents it, not the keyspace size.

Pitfall 4: Mass assignment via blanket model binding

The tell: a route handler passes the entire req.body directly into a model constructor or update call, or. The model has fields like status, ownerId, isFulfilled, or totalOverride that should never be set by the client.

Fix: never pass a raw request body directly into a model operation. Define an explicit allow list of fields each endpoint may set. The list should be as small as possible. Fields set by server logic (ownership, timestamps, computed values, status controlled by business rules) must not appear on the list. Verify how your framework currently handles this, many frameworks provide a built in mechanism (strong parameters, attribute protection, permitted fields) whose syntax you should confirm against current documentation.

Pitfall 5: Checking access at collection level but not item level

The tell: middleware verifies the user's role permits access to the "orders" resource type, and the individual endpoint handler never performs an additional ownership check. The role check is correct and necessary but insufficient, it establishes that this user may interact with orders in general, not that this user may interact with order 5831 specifically.

Fix: distinguish two separate questions: "may this user interact with this resource type?" (role level, usually enforced by middleware) and "does this user own or have explicit permission for this specific object?" (object level, enforced in the handler or a shared authorization function called from the handler). Both questions must have an answer. The first is not a substitute for the second.

Pitfall 6: Relying on client supplied identity

The tell: the authorization check compares ownership against a value from the request body or query string, rather than against the server side session. The attacker simply supplies the correct userId in the request body and the check passes.

Fix: the principal for authorization purposes must come from the server side session, a value the server set during authentication and the client cannot alter. In most frameworks this means reading from req.session.userId, req.user.id, a decoded JWT verified server side, or an equivalent server controlled identity store. Never use client supplied values as the authoritative identity for authorization decisions.

Terms used.
Broken access control, Performing an action or reading data the user should not be permitted to; consistently among the highest impact vulnerability categories.
Authorization, Determining what an authenticated principal is permitted to do or access; the question "may this principal perform this action on this resource?"
Authentication, Verifying who a principal is (proving identity); distinct from authorization.
IDOR, Insecure Direct Object Reference; exposing an object identifier and acting on it without verifying the requester owns or may access that object.
Function level access control, Authorization enforced on whether a principal may invoke a particular operation or endpoint; missing it lets normal users call privileged functions.
Mass assignment, Binding a request body directly onto a model so an attacker can set fields (like an admin flag) that were never exposed by the form; fixed with an explicit bindable field allow list.
Default deny, An authorization posture where access is refused unless explicitly granted, so a forgotten check fails safe rather than silently open.
Horizontal vs vertical privilege, Horizontal: accessing another user's data at the same privilege level. Vertical: escalating to a higher privilege (e.g., ordinary user reaches admin functionality).
Object level authorization, Verifying that the authenticated principal may access or modify the specific object in question, not just the resource type in general.
Centralized authorization, Routing every request through one authorization layer that defaults to deny, rather than scattering checks an engineer may forget.
Principal, The authenticated identity (user, service) on whose behalf a request is made and against which authorization is evaluated.

Going deeper.

Read:
Your framework's documentation on authorization middleware, policy objects, or route guards, confirm the current API, as authorization mechanisms evolve across framework versions.
Your framework's documentation on model binding, strong parameters, or permitted attributes, look specifically for how it enforces field level allow lists.
OWASP's Broken Access Control page for a qualitative overview of the category and common bypass patterns.

Practice:
Audit one complete route table in a real codebase you have access to. Pick one resource, enumerate every endpoint, fill out the audit table from the artifact, and identify the first IDOR gap you find. Write the corrected check and submit it as a PR with the audit table attached.
Write a test that acts as User A, creates a resource, then acts as User B and attempts to read, update, and delete that resource. Verify the test fails (unauthorized) after your fix and would have passed (returned data) before it.
Find one endpoint in your codebase that does model binding and write out the explicit allow list for it. Compare what you listed against what the current handler accepts.

Bridge to Rung 6: Access control at Rung 5 is about protecting your objects from your own users. Rung 6 moves to a different axis: Server Side Request Forgery abuses the server's own network identity and its trusted position inside the infrastructure. Where IDOR asks "can this user see that user's data?", SSRF asks "can this user make the server call that internal endpoint, the one that is only reachable from inside the network?" The server's trusted network position is an access control problem too, just at the infrastructure layer rather than the application layer. The fix pattern is similar in spirit, allow listing permitted destinations, failing closed by default, but the enforcement point moves from the application's authorization layer to the network egress layer.


Part 10. Ssrf Server Side Request Forgery.

Rung 6, SSRF: Server Side Request Forgery: Allow List the Resolved IP.
The server is the attacker's most trusted employee: once you coerce it into fetching a URL you chose, it walks through every door its network badge opens, internal APIs, cloud credentials, admin panels, databases, while the firewall watches the perimeter and sees nothing unusual.

Tier: Intermediate Lesson handle: One URL fetching feature hardened end to end: the destination allow list, the resolve then validate IP step, the redirect handling decision, the response handling rule, three evasions the control defeats, and one residual risk plus the network layer control that closes it.

Intuition.

Picture a large office building with a tight visitor screening desk at the front entrance. Vendors, delivery drivers, and guests all stop there, show ID, and get a temporary badge that restricts where they can roam. The building's own couriers, however, are fully badged employees. They can ride the freight elevator, unlock server rooms, access the finance floor, they're trusted because they work there.

Now imagine that one of those trusted couriers takes instructions from whoever hands them a slip of paper in the lobby. A visitor who failed the screening desk writes "please deliver this envelope to the CFO's office, third floor, back corner" on a scrap of paper, hands it over with a smile, and the courier, perfectly legitimately, using their own badge, walks through every access control the building has and delivers it.

That is SSRF. Your server is the fully badged courier. It has network access to internal services, to the cloud provider's metadata endpoint, to databases and admin consoles that are "safe" precisely because nothing from the outside world can reach them directly. When you let a user supply a URL that your server then fetches, the user is handing the courier a destination slip. The perimeter firewall checked the user at the lobby door and decided they shouldn't be allowed in, but it never occurred to the firewall to check the courier's delivery list, because the courier is trusted.

The attack surface is everywhere your application accepts a URL or hostname and then uses it to make an outbound request: webhook configuration forms, "import from URL" features, avatar from URL uploaders, link preview generators, PDF/screenshot renderers, health check ping endpoints. Each one is a lobby where a visitor can hand a slip to your courier.

The fix is not to check the slip harder, to look up whether the destination sounds allowed. It is to constrain where the courier is allowed to go, structurally, regardless of what the slip says.

What's Actually Happening.

SSRF Candidates in Real Applications.

SSRF shows up wherever your application takes something a user gave you and uses it as the destination of an outbound HTTP (or other) request. Common places:

Webhooks. A user configures "notify this URL when an event fires." Your server calls it. The user can point it at on AWS and your server will dutifully fetch the instance metadata, returning it to them in the response or in a side channel.

Image and avatar proxies. "Enter a URL for your avatar" or "fetch a remote image for your post" features. The application fetches the URL, possibly resizes it, stores or returns it. The user supplies an internal address instead of an image URL.

Import from URL. "Paste a link to your CSV/spreadsheet/document and we'll import it." Useful, and a direct SSRF vector.

Link preview unfurlers. Building a Slack like link preview that fetches the URL to read and tags. Your server makes the request.

PDF and screenshot renderers. Headless browser services that visit a URL to render it. These are particularly dangerous because the headless browser may also execute JavaScript, can follow redirects, and reaches URLs your server can reach.

Health check ping forms. "Enter a hostname to test connectivity." Immediately obvious as an SSRF vector, yet they appear in real admin panels.

The Prize: Network Position.

What makes SSRF high impact is not what the attacker can reach from their desk, it is what your server can reach from its desk. That includes:

Cloud metadata endpoints. Major cloud providers expose an internal HTTP endpoint (reachable only from within the instance or pod) that returns configuration data, including, in many configurations, temporary credentials with IAM permissions. Fetching these credentials can give an attacker the keys to your entire cloud account. This is the crown jewel of most cloud SSRF exploits. The exact paths and format differ by provider and change over time, always verify against your cloud provider's current documentation, but the category is consistent and well documented.

Internal admin panels. Elasticsearch, Redis, internal management consoles, internal dashboards. These are often bound to localhost or to a private network range precisely because they have no authentication, they're "safe" because they're unreachable from outside. Your server is inside.

Loopback services. Applications running on on non standard ports. Internal microservices behind an API gateway. Internal monitoring agents.

Internal databases. Some database protocols will accept unauthenticated connections from trusted network ranges. Your server may be in that range.

Other instances in the same private network. In a multi tenant cloud deployment, your server may be able to reach other customers' instances through internal routing.

Why Blocklisting Fails.

The intuitive response to SSRF is: block the dangerous addresses. Refuse any URL that contains, or, or. This feels protective. It is not, for several structural reasons.

DNS rebinding. This is the most important evasion to understand. When you validate a URL, you typically resolve the hostname to check it. But between your validation step and your actual fetch, DNS can return a different answer. An attacker registers a hostname they control, sets its TTL to near zero, and configures their DNS server to return a benign public IP on the first query and an internal address on the second. Your blocklist check sees the benign IP. Your HTTP client re resolves the hostname at connection time and gets the internal one. This is a TOCTOU (time of check to time of use) race at the DNS layer, and it defeats any approach that validates the hostname string rather than the resolved IP, and then connects by re resolving.

The two DNS answers differ, so the address that gets checked is never the address that gets fetched.

HTTP redirects. A user supplies a URL that initially points to an external server you allow. That server redirects to. If your HTTP client follows redirects (which most do by default), the redirect destination is fetched using your server's network position, and it may never be checked by your blocklist at all. Even if your blocklist runs on the initial URL, redirect hops bypass it.

The blocklist saw only the first hop; the client walked itself into the second.

IPv6 and IPv4 mapped addresses. Blocklists typically cover IPv4 private ranges. An attacker can represent the same address in IPv6 notation ( for loopback, for IPv4 mapped loopback), in IPv6 mapped IPv4 private ranges, or as decimal, hex, or octal representations of the same integer. Libraries may normalize these inconsistently, so a blocklist regex that catches might not catch or (the decimal representation of the same address).

Special IP addresses. is treated as loopback on some systems. is octal for. Link local addresses  cover the metadata range. A comprehensive blocklist needs to cover all of these, and attackers are creative about finding encodings you didn't think of.

Non HTTP schemes. If your URL fetcher accepts arbitrary scheme prefixes, an attacker may supply, or targets. File read and Gopher based protocol attacks are qualitatively different from HTTP SSRF but share the same root cause: the server trusts the user supplied scheme.

Wildcard DNS pointing inward. Some organizations run internal wildcard DNS that resolve to internal IPs. A blocklist that checks public DNS resolvers rather than the same resolver your server uses may see different results.

The common thread: blocklisting is a list of known bad patterns, and attackers find gaps. Allow listing is a set of known good destinations, and everything not on the list is refused. It fails closed.

The Robust Approach.

Step 1: Allow list permitted destinations. For every feature that fetches a user supplied URL, define the set of destinations that are legitimate for that feature. A webhook feature that integrates with Stripe needs to reach Stripe's servers. A link preview feature might need to reach arbitrary external hosts, but not internal ones. Express permitted destinations as a set of allowed hostnames or domain suffixes, and refuse everything else by default.

For features that genuinely need to reach arbitrary external hosts (link previews are the hardest case), you cannot allow list by hostname, so you allow list by network location: "any IP that is not in a private, loopback, link local, or reserved range." This is still an allow list (public internet addresses are the permitted set); it just covers a wider range.

Step 2: Resolve the hostname and validate the resolved IP. Do not validate the hostname string. Resolve it to an IP address using whatever DNS resolver your application uses, then check that IP against your constraints. If the resolved IP is in a private range, loopback, link local, or cloud metadata range, reject the request before connecting.

Step 3: Pin to that IP for the actual connection, or re validate. After you resolve and validate the IP, make your HTTP connection to that specific IP address, not by re resolving the hostname. This closes the DNS rebinding window: even if the DNS changes between validation and connection, you're connecting to the IP you already checked. Alternatively, re resolve and re validate immediately before each connection (including redirect hops), but the pin approach is simpler and more reliable.

Step 4: Decide on redirects, explicitly. Either disable redirect following entirely, or intercept each redirect and re validate the redirect destination (hostname and resolved IP) before following it. Following redirects silently and transparently is what creates the redirect to internal evasion.

Every path through the pipeline ends at the same reject state, and a redirect re enters the pipeline at the top rather than skipping the checks.

Step 5: Constrain response handling. Do not reflect the raw response body back to the user. If you do, an attacker who successfully reaches an internal endpoint gets the content directly. Even if SSRF is possible, not reflecting the response body limits exfiltration. Validate response content type before acting on the response: if you expected an image and got a JSON document containing cloud credentials, refuse to process it.

Step 6: Push the control below the app layer. Application layer controls are necessary but not sufficient. A bug in your validation, a library that handles an edge case differently, a new encoding you didn't consider, any of these can bypass app layer controls. The structural backstop is network egress control: configure your network so that the server running user supplied URL features is only allowed to make outbound connections to the specific hosts it legitimately needs. An egress proxy or network policy that enforces this means that even a complete bypass of your application layer controls cannot reach the cloud metadata endpoint or internal services, because the network itself refuses the connection.

What about non HTTP schemes? Validate that the scheme is exactly (or if plaintext is genuinely required) before any other processing. Reject, and any scheme you don't explicitly permit.

The Workflow (Copy This).

Follow these six steps whenever you add or audit a URL fetching feature.

Step 1, Inventory features that fetch user supplied URLs.

Go through the codebase and find every place where a URL, hostname, or IP address supplied by the user is used as the destination of an outbound connection. Include webhooks, import URLs, proxy paths, health check pings, avatar URLs, link previews, file from URL features, and any integration that calls an endpoint the user can configure. Write them down, this is your SSRF attack surface.

Step 2, For each feature, define the destination allow list.

Ask: what are the legitimate destinations for this feature? Can it be a specific set of hostnames (a webhook destination for a known integration partner)? A pattern (any HTTPS URL, provided it resolves to a public IP)? Document the intended scope. The narrower the scope, the stronger the control.

Step 3, Implement resolve then validate IP.

For each feature, implement the following in order:
Parse and validate the scheme (must be https or explicitly permitted).
Resolve the hostname using the application's DNS resolver.
Check every resolved IP against a reject list of:
Loopback
Private ranges (, )
Link local
IPv4 mapped IPv6
Any cloud provider metadata ranges relevant to your deployment (consult your provider's current documentation)
Any other reserved or special purpose ranges
If any resolved IP fails the check, reject the request.
Pin the HTTP client to connect to the resolved IP, not by re resolving the hostname.

Step 4, Decide and enforce the redirect policy.

Choose one of:
Disable redirect following entirely.
Intercept each redirect, extract the redirect destination URL, and run the full resolve then validate IP check on the redirect destination before following.

Document the choice and make sure the HTTP client is configured to respect it, many HTTP clients follow redirects by default and need explicit configuration to stop.

Step 5, Constrain response handling.
Do not echo the response body to the user in raw form.
Validate content type before processing (if you expected an image, verify the response is an image before storing or displaying it).
Set a response size limit appropriate to the feature (prevent reading gigabytes from an internal service).
Set a connection and read timeout to prevent the feature from being used for port scanning (open ports respond quickly; closed ports time out, an attacker can infer topology from timing).

Step 6, Add egress controls at the network layer.

Work with whoever manages your network or cloud configuration to constrain egress from the hosts running these features. Options include:
An egress proxy that allows only specific hostnames or IP ranges.
Cloud security group or network policy rules that deny outbound traffic to private ranges.
A dedicated network segment for services with user supplied URL features, with tight egress rules.

Document the residual risk: what can the service still reach that an attacker could exploit, if app layer controls were bypassed?

Produce the Artifact.

Produce this hardening spec for the URL fetching feature you are securing. Fill in every section.

Pitfalls.

Pitfall 1: Validating the hostname string but re resolving at connect time (TOCTOU/DNS rebinding)

The tell: you resolve the hostname to check it, decide it's safe, then pass the original hostname string to your HTTP client. The HTTP client re resolves the hostname when it opens the connection.

Fix: after resolving and validating the IP, construct the connection URL using the IP address directly, or use a lower level HTTP API that lets you specify the target IP while keeping the Host header intact. Any implementation that validates the hostname at one moment and resolves it again at another is vulnerable to DNS rebinding regardless of how thorough the validation was.

Pitfall 2: Blocklisting instead of allow listing

The tell: the protection is a list of things you refuse, rather than a list of things you permit. If you catch yourself writing "reject if address contains '169.254' or '127.0.0.1' or '192.168'" you are blocklisting.

Fix: invert the logic. Start from "refuse everything" and add only what the feature legitimately needs. If the feature truly needs to reach arbitrary public URLs, the allow list is "any IP that is not in a private/reserved range", that is still an allow list, because the default is deny and the public internet is the permitted set.

Pitfall 3: Following redirects without re validating each hop

The tell: your HTTP library follows redirects automatically (the default in most libraries), and your validation only runs on the initial URL.

Fix: configure the HTTP client to not follow redirects, and handle them manually. For each redirect, extract the Location header, run the full resolve then validate IP check on it, then proceed only if it passes. Do not follow more hops than the feature legitimately needs (usually zero or one).

Pitfall 4: Reflecting the fetched response body to the attacker

The tell: the feature returns the content it fetched to the user in the HTTP response, or stores it and displays it. If SSRF is possible, this converts a blind SSRF (the attacker can trigger requests but can't see the results) into a full read SSRF (the attacker gets the response body, including cloud credentials, internal API responses, config files).

Fix: process the response on the server side without echoing it. If the feature genuinely needs to display what was fetched (a link preview, an avatar), validate content type strictly, enforce size limits, and transform the content (resize the image, extract only the title text) rather than serving raw bytes. Never reflect the raw response body of an arbitrary URL fetch back to the user.

Pitfall 5: Forgetting non HTTP schemes

The tell: the validation checks IP addresses and redirect behavior, but never checks whether the scheme is. A user supplies or and the HTTP client handles it, because many support multiple schemes.

Fix: validate the scheme first, before any other processing. Maintain an explicit set of permitted schemes (almost always just https, and possibly http if plaintext is needed for a specific reason). Reject anything not in that set immediately, before resolving the hostname.

Pitfall 6: Forgetting IPv4 mapped and special purpose IPv6 addresses

The tell: the IP validation checks, but in IPv4 notation only. An attacker supplies a hostname that resolves to (the IPv4 mapped form of the metadata address) or (IPv4 mapped loopback), and these slip through.

Fix: normalize any resolved IP to a canonical form and check all relevant families. and are the same address. Your IP range check must cover IPv6 representations of IPv4 private/link local ranges, IPv6 loopback, and link local IPv6.

Terms Used.
SSRF (Server side request forgery), Coercing the server into making requests to attacker chosen destinations, abusing its trusted network position to reach internal services or metadata.
Cloud metadata endpoint, An internal address cloud instances query for configuration and often credentials; a frequent SSRF target. Reachable only from within the instance or pod; different address and path layout per provider.
Allow list, Defining the permitted set of inputs or destinations and rejecting everything else; stronger than blocklisting because it fails closed against novel evasions.
Blocklist, A list of disallowed inputs/destinations; weaker than allow listing because attackers route around it via encodings, rebinding, redirects, and edge case representations.
DNS rebinding, An SSRF evasion where a hostname resolves to a benign IP at validation time and an internal IP at fetch time, defeating string based or resolve once but reconnect by hostname checks.
Redirect, An HTTP response instructing the client to fetch another URL; an SSRF evasion when a fetcher follows redirects into internal targets unchecked.
Loopback, The local host interface (e.g., ); a common SSRF target for reaching services bound only to the local machine.
IPv4 mapped IPv6 address, An IPv6 representation of an IPv4 address (e.g. ); often overlooked in IP range blocklists, enabling bypass.
Egress proxy, A network chokepoint through which outbound traffic must pass and which allow lists destinations; makes SSRF structurally hard regardless of application layer bypasses.
Network egress control, Any network layer rule (firewall, security group, policy) that restricts what outbound connections a host is allowed to make; the structural backstop layer below app layer SSRF controls.
TOCTOU (Time of check to time of use), A flaw where a value validated at one moment differs when used later; in SSRF, the classic instance is DNS rebinding: the IP at check time and the IP at connection time differ.
Trust boundary, The seam where data or control crosses from untrusted to trusted; a user supplied URL is untrusted and crosses a trust boundary when your server uses it to make an outbound request.
Source, A place where untrusted data enters the system; in SSRF, the user supplied URL is the source.
Sink, A dangerous operation where untrusted data could cause harm; in SSRF, the outbound HTTP request is the sink.

Going Deeper.

Read:
Your cloud provider's current documentation on instance metadata, IMDSv2 (or the equivalent for your provider), and metadata endpoint hardening. These details change, do not rely on memory or training data. Search your provider's official security docs for "metadata endpoint" and "SSRF protection."
The OWASP SSRF Prevention Cheat Sheet (verify current version at owasp.org) for IP range reference lists and language specific implementation guidance.
SSRF Bible (publicly available PDF, search by name) for an exhaustive catalog of encoding evasions, useful for understanding the full threat model even if you adopt the allow list approach that defeats them structurally.

Practice:
Pick one URL fetching feature in your current codebase. Map it against the six workflow steps. Fill in the artifact template above completely. Where you cannot fill in a section, that gap is a finding.
In a safe lab environment, set up a local HTTP server on and write a test that attempts to reach it through your feature with direct IP notation, with a hostname that resolves to, and with a redirect chain that terminates at it. Verify that your controls stop all three.
Review how your application's HTTP client library handles redirects by default. Most follow them silently. Read its documentation and find the option to disable redirect following or intercept redirect responses before they are followed.

Bridge to Rung 7:
SSRF is an input trust failure: your server trusted a destination it was given. Rung 7 covers three qualitatively different failure modes that share a common theme, the vulnerability is in the defaults rather than in input processing. Native deserialization trusts the structure of bytes it is handed. Security misconfiguration trusts that the framework's defaults are safe for production. Cryptographic failures trust that the standard library choice or the hash function in use is appropriate for the job. All three bite quietly: they leave no obvious injection point in code review, and they are often present for months or years before anyone notices. Rung 7 is about developing the habit of auditing defaults rather than only auditing inputs.


Part 11. Deserialization Misconfig Crypto.

Lesson 7, Deserialization, Misconfiguration, and Cryptographic Failures.
Defaults and primitives: Three classes that quietly devastate systems not because attackers are clever, but because developers reached for the wrong tool or left a dangerous door standing open.

Tier: Advanced Lesson handle: A one page hardening checklist: one deserialization decision (data only + validated), a misconfiguration sweep of at least six items with safe settings, and a crypto primitives category table.

Intuition.

Picture a flat pack furniture delivery. You open the box, unfold the instruction sheet, and follow it faithfully: tab A into slot B, screw C into bracket D. The furniture assembles exactly as designed. Now imagine the instruction sheet was substituted somewhere in the postal system. The new sheet looks almost identical, but buried in step 14 it says: "while you're at it, rewire the electrical panel in the room." You follow the instructions. The furniture is fine. Your house is now wired to a timer you did not put there.

That is native object deserialization with untrusted input. The deserializer is the obedient flat pack assembler: it follows instructions without judgment. The "instructions", a Java serialized object, a Python pickle, a PHP unserialized blob, are not passive data. They are executable specifications. The deserializer does not ask whether the instructions came from you or from someone who intercepted the package. It builds what it is told to build. And because every class already on the application's classpath or module path is potentially reachable, an attacker who understands the shape of those classes can craft instructions that steer the assembler through a path ending in code execution. That path is called a gadget chain.

Now shift the analogy. Imagine you moved into a new office building. The previous tenant left the master PIN unchanged on the door lock, the factory default, because changing it felt like admin overhead. Left a "stack trace visible" setting turned on in the web server because it helped them debug during setup. Left the storage bucket configured to list all its contents to anyone who asked. These are not design flaws. They are inertia flaws. Nobody made a decision to be insecure; they just never made the decision to be secure. Security misconfiguration is inertia dressed as configuration.

Finally, imagine the building's safe. The lock is a combination lock, but the facilities manager chose a three digit combination because it was easier to remember, and they wrote it on a sticky note inside the drawer. The safe is real, the idea is correct, but the primitive, the implementation, is catastrophically weak. Cryptographic failures are this: the right concept (protect the secret, hash the password) executed with the wrong tool, wrong key length, wrong algorithm, or no key at all.

All three of these classes, deserialization, misconfiguration, and cryptographic failures, share a theme: they are not about clever attackers finding novel logic flaws. They are about reaching for a dangerous default, an unsafe primitive, or no primitive at all, and then being surprised when someone exploits the resulting gap. The fix is not to out think the attacker. It is to reach for the right category of tool from the beginning, and to know how to verify which tool that is.

What's actually happening.
Insecure Deserialization.

Serialization is the process of turning a live in memory object graph into a stream of bytes that can be stored or transmitted. Deserialization is the reverse: turning bytes back into live objects. The critical word is "live." When a native serialization format (Java's built in object serialization, Python's pickle.NET's BinaryFormatter, Ruby's Marshal, PHP's unserialize) reconstitutes an object, it does not just fill in a struct. It executes the object's constructor or lifecycle hooks. It resolves class references against whatever is on the path at that moment. It can, in effect, call code.

A gadget chain exploits this. The attacker does not need to inject a class from outside the application. The application already has hundreds of classes on its classpath, framework internals, logging libraries, ORM components, utility code. Some of those classes, when constructed in the right order with the right field values, form a chain: class A's readObject method calls class B's invoke, which calls class C's toString, which calls Runtime.exec. Each step is a "gadget." The chain is assembled by the attacker's crafted serialized blob. The deserializer just follows the instructions.

The practical consequence is that deserializing untrusted data with a native format can produce remote code execution with no other prerequisite. No SQL parser, no browser, no second step. Just: receive bytes, call deserialize, own the server. This is why the remedy is categorical, not surgical. You do not filter the input and use native deserialization anyway. You do not write a blocklist of dangerous class names and hope you caught them all. You stop deserializing untrusted input with native object formats, full stop.

Each class is already on the application's classpath, the attacker only supplies the order and field values.

The alternative is a data only format. JSON is the canonical example: it carries strings, numbers, arrays, and maps. It has no concept of "execute this constructor" or "call this lifecycle hook." When you receive untrusted input, you parse it as JSON, or any other data only format, and you get back a data structure, not a live object. This does not mean you are done. Parsed data is still untrusted. A JSON payload can carry unexpected fields, mistyped values, oversized arrays, or semantically invalid shapes. This is where schema validation comes in: you define the structure you expect and reject anything that does not conform before you act on the values.

The decision tree for any untrusted parse point is: can I use a data only format here? If yes, do so, then validate the schema. If a legacy system absolutely requires native deserialization, the mitigations become layered and difficult, sandboxing, class allow lists, integrity signing of serialized blobs, but none of them is as clean or as reliable as not doing it at all.

Take the data only branch whenever it exists, the native format branch is a fallback with weaker guarantees at every step.

One nuance worth naming: "our own format" does not automatically mean "trusted." Internal microservices can be compromised. Message queues can be poisoned by an attacker who gained partial access earlier. Serialized blobs stored in databases were written by code that may have had a bug. The trust model for deserialization must be "does this blob have a cryptographic integrity guarantee I control?" not "is it ours?" If the answer is no, treat it as untrusted and use a data only path with validation.
Security Misconfiguration.

Security misconfiguration is unglamorous. It does not have a clever acronym or a striking demo. It is just: someone left a door open. But it is one of the highest frequency vulnerability categories because it does not require a developer mistake in logic, it requires only a developer who did not take an explicit action to harden a default.

The common forms:

Default or unchanged credentials. A database installed with a well known default username and password. An admin panel whose credentials are in the vendor's public documentation. A cloud service with a shared key that never got rotated after an employee left. Attackers know these defaults. They try them first.

Verbose error pages in production. When an unhandled exception reaches the browser with a full stack trace, it hands the attacker a map: the framework version, the file paths, the class names, sometimes the query that failed. This is not a theoretical risk, it makes targeted exploitation faster and more reliable. Development environments legitimately need verbose errors. Production environments need a user friendly error page and a logging pipeline that captures the details internally.

Directory listing. A web server configured to respond to requests for directories without an index file by enumerating the directory's contents. This can expose source files, configuration, backup files, or deployment artifacts that were never meant to be browsable.

Overly permissive CORS. CORS is the browser's mechanism for deciding whether a script on one origin can read the response from a request to another origin. The header tells the browser "any origin may read this response." On its own, for a purely public API serving no user specific data, this is fine. The dangerous combination is pairing a wildcard origin with. The spec actually prohibits the browser from sending credentials with a wildcard origin, but misconfigured CORS is often more subtle: a server that echoes back whatever Origin header the request sent, effectively granting any site the rights of a trusted origin while looking like a dynamic policy. When credentials are in play, only the specific origins that genuinely need them should be listed explicitly.

Missing security headers. Response headers like Content Security Policy, X Frame Options, and others instruct the browser to enforce protective behaviors. Their absence is not a vulnerability in the classical sense, it does not directly allow an exploit, but it removes a compensating layer that makes several classes of attack easier to land. Omitting them when they would be free to add is a misconfiguration of the "never made the decision" variety.

Debug mode in production. Frameworks often have a debug or development mode that enables verbose logging, interactive error pages (sometimes with a console where you can execute code), auto reloading, and detailed internal state exposure. Deploying with this mode active is a severe misconfiguration that can directly lead to code execution in the worst cases.

Unpatched or outdated components. Dependency vulnerabilities are a subcategory of misconfiguration: they arise not from wrong settings but from wrong (stale) component versions. When a library has a known vulnerability and you are running it in production, you are misconfigured in the sense that you have knowingly or unknowingly chosen the unsafe option. Dependency scanning in CI gives you awareness; remediation is a policy and process question.

The connective tissue across all of these is that the fix is a deliberate, auditable sweep, not a one time event but a repeatable checklist baked into your deployment process. The checklist should be specific enough to have a clear "yes/no" answer for each item. Vague controls ("make sure security is configured well") are not controls; they are intentions.
Cryptographic Failures.

Cryptography is a domain where being almost right is indistinguishable from being completely wrong. A password stored with the wrong hash function is, practically speaking, as insecure as one stored in plaintext, it is just harder to notice until a breach happens. Cryptographic failures collect under three main shapes:

Wrong storage for passwords. A password must be stored in a form that lets you verify it later but does not let an attacker who steals the database recover it quickly. Fast general purpose hash functions fail this test: they are designed to be fast, and hardware can try billions of combinations per second against a leaked hash database. Password hashing requires a deliberate, slow, salted function specifically designed to resist brute force, one that has a tunable work factor you raise over time as hardware improves. The category is well established; the specific function you should reach for is something you verify in current security guidance for your language and framework, because recommendations evolve. The principle is constant: use the category called "password hashing function," not the category called "fast general purpose hash."

Secrets stored insecurely. An API key hardcoded in source code is in version control. Everyone with access to the repository has it. Everyone who ever had access to the repository, including former employees, probably still has it from a clone. A database password in a file checked in to git is not materially better. Keys and secrets belong in a secret management system, dedicated infrastructure that provides them to the running application at deploy or runtime without embedding them in the codebase or build artifacts. Secret scanning in CI catches mistakes before they are committed; it does not substitute for never putting them there in the first place.

Weak algorithms or predictable randomness. Some algorithms that were considered acceptable at some point in computing history are now known to be broken or weak against modern attacks. The specific list of which algorithms are now considered unsafe is something you verify in current authoritative guidance, not something to memorize as a fixed fact, because the frontier moves. The principle is: for any crypto operation, look up the current recommendation for your language's ecosystem and use that. Do not invent your own scheme. Do not reach for the most familiar function name without checking whether it is the right one for the job.

Predictable randomness is a separate failure that looks like cryptography but is not: generating tokens, session identifiers, or keys using a random number generator that is not cryptographically secure. Ordinary random number generators are designed for statistical distribution, they make reasonable dice, not unpredictable secrets. A cryptographically secure pseudo random number generator (CSPRNG) is what you use for anything security sensitive. In every major language runtime there is an established API for this. Use it by default. Do not reach for the convenience random function for anything that needs to be a secret.

Reversible or plaintext storage. Encrypting data symmetrically with a key you control is reversible, given the key, you can get the original back. That property is appropriate for data you need to retrieve in its original form (credit card numbers stored for future charges, for example). It is not appropriate for passwords, because you never need to retrieve the original password, you only need to verify that the user knows it. Using reversible storage for passwords means that a breach of the database plus a breach of the key gives the attacker everyone's passwords. The categories are not interchangeable: use password hashing for passwords, use encryption for data you need back, use secret management for the keys.

Picking encryption for a password is the same category mistake as picking a fast hash, the fix is choosing the right box, not a better version of the wrong box.

The connective tissue.

What unites these three classes is that they are all failures of defaults and primitives rather than failures of novel logic. You avoid insecure deserialization not by out thinking the gadget chain, but by refusing to use the native deserializer on untrusted input. You avoid cryptographic failures not by understanding the full mathematics of every algorithm, but by knowing which category of tool to reach for and verifying the current specific recommendation in the docs. You avoid misconfiguration not by anticipating every possible attacker, but by running a deliberate, repeatable sweep of your config surface before and after every deployment.

This also means that the skill this lesson develops is partly epistemic: know what you do not know. Specific algorithm names, header values, library defaults, these change. Security guidance gets updated. What does not change is the category structure: use a data only format for untrusted input; use a password hashing function for passwords; use a CSPRNG for tokens; use a secret store for keys; sweep the config surface on every deploy. When you need the specific parameter, you go to the current authoritative source for your ecosystem. You do not rely on memory. This is not hedging, it is the correct mental model for a fast moving domain.

The workflow (copy this).
Find every untrusted data parse point in the codebase. Search for calls to native deserialization APIs, language specific terms like the Java ObjectInputStream, Python pickle.loads, PHP unserialize.NET BinaryFormatter.Deserialize, Ruby Marshal.load. For each one: is the input untrusted (does it come from outside the trust boundary)? If yes, the answer is almost always to replace it with a data only parse plus schema validation, not to add filters around a dangerous deserializer.
For any native deserialization that cannot be removed immediately, document the data source and treat it as a high severity finding. Verify whether the blob has a cryptographic integrity check that you control, signed by a key only your system holds, verified before deserialization. If not, it is unprotected. Put removal of native deserialization on the roadmap as a structural fix, not a permanent compensating control story.
Run a config sweep. Work through the following checklist item by item against the actual deployed configuration, not the theoretical one. Default and changed credentials, check every service, not just the application itself. Error verbosity, confirm production returns generic errors to the browser and logs detail internally. Directory listing, off. CORS, list every header in use; verify no wildcard is paired with credentials. Security headers, verify presence and configuration against current guidance for your framework. Debug/development mode flags, off in all production and staging environments. Dependency versions, run a dependency scanner and triage findings.
Audit crypto choices against category correct primitives. For every password storage call, verify it is using the password hashing category, not a general purpose hash. For every token or session identifier generation, verify it uses the platform's CSPRNG API. For every stored secret (keys, credentials), verify it comes from a secret management system, not source code or unencrypted config. For every encrypted data store, verify the algorithm in use is the current recommended one for your ecosystem, do not rely on the default if you do not know what the default is.
Verify specifics against current docs. Do not treat memory as authoritative for algorithm names, header values, or library defaults. For each crypto choice, the framework's current security documentation or a current authoritative guidance source is the reference. This is a deliberate step in the workflow, not an afterthought.
Write the checklist as a living document. The artifact from this lesson is not a one time audit. It is a checklist your team runs on every significant deployment. Add CI gates where possible: dependency scanning runs on every pull request; secret scanning blocks commits with credentials; config validation checks fire in the deploy pipeline. Automate what can be automated so the sweep is not optional.

Produce the artifact.

Pitfalls.

Pitfall 1: Deserializing untrusted input "because it's our own format"
The tell: a code comment or PR description says "this is fine, it's internal" or "this is our own format" as the justification for using a native deserializer on bytes that cross a network boundary.
Fix: The question is not who produced the bytes in the happy path, it is who could produce the bytes if they gained any access to the channel. Internal message queues, stored blobs, and API bodies from other services can all be tampered with. Treat any native deserialization of data you did not produce in the same process in the same request as untrusted. If you need the data to be trustworthy, add a cryptographic integrity check you control, or switch to a data only format.

Pitfall 2: Leaving debug mode or verbose errors in production
The tell: an exception in production returns a response body containing a stack trace, file path, framework version string, or database error message. Often introduced when a developer enables verbose errors for a debugging session and the config change is never reverted before deployment.
Fix: Make error verbosity an explicit, required, environment specific config value, one that defaults to off rather than on. Verify it in the deployment checklist, not just the code review. Log full detail internally; surface only a reference ID to the browser.

Pitfall 3: Credentialed wildcard CORS
The tell: the server sends both and, or it echoes back the request's Origin header without filtering it against an explicit allow list, while also allowing credentials. The second form is more common and harder to spot, it looks like a thoughtful dynamic policy but is functionally equivalent to granting every origin full credentials access.
Fix: Enumerate the specific origins that legitimately need credentialed cross origin access. Configure an explicit allow list of those origins and reflect only those. Wildcard is only appropriate for public, uncredentialed responses. Audit every CORS configuration against this principle, not just the most obvious one.

Pitfall 4: Using a fast hash for passwords
The tell: password storage uses a general purpose hash function. This is recognizable in code review by the function name, if it is not specifically in the password hashing category (slow, salted, work factor tunable), it is wrong for this use case.
Fix: Migrate to the password hashing category. Existing stored hashes cannot be retroactively upgraded without users re authenticating, so plan a migration: re hash on next login, expire or force reset accounts that never log in. The migration path is well understood; the urgency is high if a breach ever occurs.

Pitfall 5: Hardcoded keys and weak randomness for tokens
The tell: a grep for common credential patterns in source history finds API keys, database passwords, or signing keys committed directly. Or: session tokens or password reset tokens are generated with the language's standard (non cryptographic) random function, making them statistically predictable to an attacker who observes a large enough sample.
Fix: Remove hardcoded secrets immediately, rotate the key, revoke the old one, move to a secret management system. For token generation, always use the platform's CSPRNG API. Treat this as a default: CSPRNG unless you explicitly need statistical distribution and explicitly confirm there is no security implication.

Pitfall 6: Trusting an outdated dependency
The tell: a dependency scanner reports known vulnerabilities against a library version in the lock file, and the finding is triaged as "low priority" because the vulnerable code path is thought to be unreachable, or because upgrading has a large diff.
Fix: The "unreachable" judgment is hard to make reliably and even harder to keep correct as the codebase evolves. A dependency with a known critical vulnerability is a time limited risk exposure: the finding is public, exploit tooling is often public, and the fix is usually a version bump. Establish a policy for remediation timelines by severity and automate the scanner in CI so findings do not age silently.

Terms used.
Insecure deserialization, Deserializing untrusted bytes with a native object format, which can enable remote code execution via gadget chains. The deserializer follows the instructions encoded in the bytes without distinguishing attacker crafted from legitimate objects.
Gadget chain, A sequence of classes already present on the application's path that, when a crafted serialized object is deserialized, chains method calls into code execution. The attacker assembles the chain from the victim application's own dependencies.
Remote code execution (RCE), An attacker causing arbitrary code to run on the server. A possible outcome of insecure deserialization; one of the highest severity exploit outcomes.
Data only format, A serialization format (e.g. JSON) that produces plain data rather than live objects, avoiding the code execution risk of native deserialization. Still requires schema validation to be safe.
Schema validation, Verifying parsed data conforms to an expected structure and types before use. Pairs with data only formats to make deserialization safe by catching unexpected shapes and values.
Security misconfiguration, Vulnerabilities from insecure settings: default credentials, verbose errors, directory listing, permissive CORS, debug mode in production, unpatched components. Caused by inertia and omission rather than logic errors.
CORS, Cross Origin Resource Sharing; browser rules governing which origins may read cross origin responses. Misconfiguration, particularly credentialed wildcard origins, is a common and impactful security flaw.
Security headers, Response headers that instruct browsers to enforce protective behavior. Missing them is a common misconfiguration that removes compensating layers at no cost to add.
Cryptographic failure, Mishandling of secrets or cryptographic primitives: plaintext or reversible storage of passwords, fast hashing of passwords, hardcoded keys, weak or legacy algorithms, or predictable randomness.
Password hashing function, A deliberately slow, salted function category designed for storing passwords, as opposed to fast general purpose hashes which are unsafe for this use. Has a tunable work factor raised over time as hardware improves.
Salt, Random data combined with a password before hashing so identical passwords produce different hashes and precomputed hash (rainbow table) attacks fail. A property of correct password hashing functions, not something you add manually.
Work factor, A tunable cost parameter of a password hashing function that deliberately slows hashing to resist brute force. Raised over time as hardware improves and the original tuning becomes fast enough to be attacked.
Secret management, Storing credentials and keys in a managed secret store rather than in source or config, so hardcoded secrets become a deploy time failure rather than a permanent historical exposure.
CSPRNG, Cryptographically secure pseudo random number generator. The category of randomness required for tokens, keys, and other security sensitive values. Distinct from statistical random number generators, which are not designed to produce unpredictable output.
Dependency scanning, Automated checking of third party components for known vulnerabilities, typically run in CI. Gives awareness of the exposure; remediation is a separate policy and process question.

Going deeper.

Read:
The current OWASP guidance on each of these three classes (Insecure Deserialization, Security Misconfiguration, Cryptographic Failures) at owasp.org is the authoritative starting point. Read the specific section for the language and framework ecosystem you work in, verifying current algorithm and library recommendations rather than assuming this lesson's qualitative framing is the last word.
Your framework's security hardening guide. Most mature frameworks have a dedicated production hardening checklist covering headers, debug settings, and CORS. This is more actionable than generic guidance.
Your platform or cloud provider's secret management documentation. Understanding how secrets are injected at runtime versus baked into images is a practical prerequisite for removing hardcoded credentials.

Practice:
Run a config sweep on one service you own right now, using the checklist from this lesson as the template. For each item where the answer is "I don't know," find the authoritative source for your stack and get to a definite yes or no. Document the results.
Search the codebase for native deserialization APIs by name. For each hit, trace the data source. Decide whether the input is trusted by definition or could conceivably be tampered with. Write a one line comment on each one explaining the trust model.
Run your dependency scanner and look at the findings you have been deferring. For the top severity ones, check whether the vulnerable code path is actually reachable, not by intuition, but by tracing from a request entry point.

Bridge to Rung 8, Reading a Diff Like an Attacker:
You now have a working vocabulary for all the major vulnerability classes: injection, XSS, broken access control, SSRF, insecure deserialization, misconfiguration, and cryptographic failures. Rung 8 fuses them into a single reviewing skill. Instead of studying each class in isolation, you will learn to read a code change, a pull request, a diff, and trace every untrusted input from where it enters to where it lands, asking at each step whether one of these classes could be exploited. The discipline of naming the class, the exploit, and the fix, precisely and actionably, is what separates a useful security review comment from a vague concern. Everything you have built through Rung 7 is the vocabulary. Rung 8 is the sentence.


Part 12. Reading A Diff Like An Attacker.

Rung 8, Reading a Diff Like an Attacker: Source to Sink Review.
The scanner said green, the tests passed, and the PR got two thumbs up, and the attacker walked straight through anyway. Security review is not proofreading; it is data flow analysis by eye.

Tier: Advanced Lesson handle: A written source to sink review of a real diff: the sources introduced or touched, the sinks they can reach, each path marked safe/unsafe with its controlling (or missing) check, and at least one review comment naming vulnerability class, concrete exploit, and the fix to ship in that PR.

Intuition.

Picture a large international airport. Every day, thousands of passengers move through it. Most of what a customs inspector does is not read every word of every passport, check every label on every bag, or audit every conversation at the gate. What they actually do is watch flow. Specifically, they watch whether objects, bags, crates, pallets, move from the arrivals zone, where they came in from outside, into the secure zone, where aircraft are loaded, without ever passing through a screening checkpoint.

The inspector is not interested in whether the bag is red or blue. They are not interested in whether the airline spelled the passenger's name correctly. They are interested in exactly one thing: did this object cross the boundary unscreened?

Reading a diff for security is the same discipline. You are a customs inspector watching data move through code. Your job is not to decide whether the new feature is well designed, whether the variable names are good, whether the error handling is idiomatic, or whether the tests cover the happy path thoroughly. Your job is to answer: does untrusted data, data that arrived from outside the system, from a user, from an external API, from a file upload, from a webhook, ever reach a dangerous operation without a correct control sitting on the path?

When you read a diff like an attacker, you impose a lens on it before you read a single line. You ask: where does new data enter the system in this PR? Where could that data end up being used in a way that is dangerous? What sits between those two points, and is it the right thing?

Most engineers reading a PR read it like an editor: they check that the logic is correct, the types match, the tests cover the intent. That is valuable and necessary, but it leaves a category of bugs entirely invisible, the category where the logic is perfectly correct but the trust model is wrong. A function that correctly parses, stores, and later retrieves a user supplied filename is doing exactly what it was asked to do. The security question is: was the filename ever stripped of path traversal sequences before it was used in a filesystem call? That question is invisible to correctness review. It requires a different kind of reading.

The customs inspector doesn't get distracted by whether the bag is neatly packed. They trace the bag's path from arrivals to departure gate and ask: was it screened?

What's Actually Happening.

Security Review Is Data Flow Analysis by Eye.

Automated tools, static analysis, dependency scanners, secret scanners, are good at recognizing syntactic patterns. They find a sprintf into a SQL string, a with a variable, a hardcoded API key. What they cannot do reliably is reason about intent and trust. They do not know which parameters come from users and which come from internal configuration. They do not know whether the authorization check three functions up the call stack actually covers this path. They do not know whether the value written into the database at one point is the same value read back and used unsafely somewhere else. That reasoning requires a human.

When you perform a source to sink review, you are doing a simplified form of taint analysis: you identify where untrusted data enters, mark it conceptually as tainted, and then trace whether that taint reaches a dangerous sink before a control is applied that removes the taint.

The word "taint" is borrowed from formal program analysis. In automated tools, taint is tracked literally, variables are annotated, propagation rules fire as data flows through assignments, function calls, and data structures. In a human review, taint is a mental model: you make a note that "the sort parameter in this request comes from the user" and then you ask "where does sort go from here?" If it goes into a string concatenated SQL fragment, you have found a vulnerability. If it goes into an allowlist check that maps the string to a safe enum value before it enters the query, the taint has been neutralized.

Sources: Where Untrusted Data Enters.

Every diff introduces or modifies places where data enters the system. These are your sources. The common families are:

Request parameters, query strings, and path segments. Anything on the URL. Trivially untrusted: the client constructs the URL.

Request body and form fields. JSON, multipart forms, URL encoded bodies. Also trivially untrusted regardless of any client side validation, the client controls the HTTP request.

Request headers., Referer, Cookie, custom headers. Headers are especially dangerous because engineers sometimes trust them reflexively: "we set on internal requests, so we trust it." Any header can be set by an attacker making a direct HTTP request.

Uploaded files. The filename, the MIME type, and the content. All three are attacker controlled. The filename is used in path operations and is a path traversal source. The MIME type is advisory only. The content can be crafted to trigger vulnerabilities in parsers.

External API responses. When your service calls a third party API or a webhook, the response body is untrusted. It entered the system from outside the trust boundary. This surprises engineers who think of their service as the client rather than the server, but if the external API is compromised, or if your service fetches an attacker specified URL, the response is hostile.

Database rows that originated from users, second order flows. This is the subtlest source family and the one that scanners almost never catch. A user submits a display name. The display name is stored correctly, maybe it is parameterized into an INSERT, maybe it is stored as a plain string. Later, somewhere else in the codebase, a query retrieves that display name and uses it in a context that is dangerous. If the retrieval path does not re sanitize or re encode the value for its new context, the data that was "safe" at storage time becomes unsafe at use time. The taint was not destroyed by storing it, it was just deferred.

When reading a diff, look for any code that reads from storage and immediately uses the result in a sink. Ask: where did the stored value originally come from? If the answer is "a user at some point," the value is a second order source and must be treated as untrusted.

Storing the value safely doesn't destroy the taint, it just defers the question to every place the value is read back out.

Sinks: Where Data Can Cause Harm.

A sink is any operation where untrusted data could change behavior in a dangerous way. Every vulnerability class from earlier rungs is exactly a source to sink pair with a missing or incorrect control.

Query execution. SQL strings built with concatenation or interpolation. NoSQL queries where a request body is deserialized into a query object. ORM raw query escape hatches. The control that neutralizes taint here is parameterization, the query template and the values travel on separate channels and cannot be confused.

HTML rendering. Any operation that inserts a string into an HTML page without contextual encoding: innerHTML, template strings in the DOM, server rendered templates with raw/unescaped interpolation. The control is contextual output encoding, or, for rich text, a vetted sanitizer. Auto escaping frameworks help here, but the escape hatch is the danger, dangerouslySetInnerHTML, raw, noescape, any of these in a diff deserves a hard look.

Deserialization. Feeding untrusted bytes into a native object serialization format (Java's ObjectInputStream, Python's pickle, Ruby's Marshal, PHP's unserialize). The control is: do not do this. Use a data only format, JSON with schema validation, for untrusted input.

Filesystem paths. Building a file path from untrusted input and passing it to open, readFile, unlink, rename, or similar. Without path normalization and a check that the resolved path sits inside the intended directory, an attacker can supply and reach files well outside the intended scope. This is path traversal.

Outbound URL fetches. A server side HTTP client being told which URL to fetch, directly or indirectly, by untrusted input. This is SSRF. The sink is the fetch call; the control is allow listing the resolved destination IP (after DNS resolution, because DNS rebinding defeats string based checks).

Redirects. An HTTP redirect whose destination is built from untrusted input. Without validation, an attacker can redirect users to a phishing site, or, if the redirect is followed server side, use it as an SSRF vector.

Reflection, eval, template evaluation. eval, exec, dynamic require, server side template engines that receive unsanitized input. The control is: do not pass untrusted data to code evaluators.

Object IDs passed to data access. When an object identifier from a request is used to look up data without verifying that the requesting user owns or may access that object, you have IDOR, the sink is the data access call, and the missing control is an ownership check.

The Vulnerability Map: Every Class Is a Source to Sink Pair.

Once you see it this way, every vulnerability category you studied in rungs 3, 7 snaps into a single framework:

The diff tells you which sources are introduced or modified and which sinks are introduced or modified. Your job is to check whether new paths connect them, or whether existing paths are modified in a way that removes or bypasses a control.

Why Human Review Beats Scanners for This Work.

Scanners pattern match on syntax. They recognize a because it looks like a known vulnerable pattern. They fail at:
Authorization logic. A scanner cannot tell whether is safe. It requires knowing whether the calling function verified that req.params.id belongs to req.user.id. That is business logic, not syntax.
Second order flows. A scanner sees the INSERT is parameterized and marks it safe. It does not follow the value into a later SELECT that feeds a template renderer.
Trust boundary changes. A refactor that moves a function from an internal admin context to a public API may not change the function's syntax at all. But it eliminates the trust that made the function safe. Scanners do not track which callers call which callees.
Novel compositions. An attacker can combine a mildly incorrect CORS policy with an XSS to achieve credential theft. Neither flaw triggers a scanner alert in isolation. The combination is the vulnerability. Human reasoning about what an attacker could do with this is irreplaceable here.

The scanner is your first filter. It removes the easy wins, the obviously wrong patterns, so you can spend your attention on the cases that require reasoning.

Spectrum of Confidence: Safe / Unsafe / Needs a Question.

Not every source to sink path will be obviously safe or obviously unsafe. Expert reviewers operate across a spectrum:

Clearly safe. The data is validated against an allowlist before use. The query is parameterized. The output is run through a trusted contextual encoder. The authorization check is explicit and tested. You mark it safe and move on.

Clearly unsafe. Untrusted input reaches a sink with no control on the path. You can sketch a concrete exploit. You write the comment.

Needs a question. The control might be there, but it is not visible in this diff. Maybe there is a middleware layer not shown. Maybe the field was validated elsewhere. In this case, the right move is to ask the question explicitly in your review comment: "I see req.query.format reach the template call on line 47, is there validation on format before it gets here? If not, this needs an allowlist." Asking the question is not weakness; it is diligence. It surfaces assumptions and forces them to be documented or corrected.

Most paths sort quickly into safe or unsafe; the third bucket is where diligence actually shows up.

What Makes a Review Comment Actionable.

A security review comment that says "this looks unsafe" is close to useless. A comment that says:
The vulnerability class (SQL injection, SSRF, path traversal, IDOR, XSS)
The concrete exploit, specifically: what does the attacker send, and what happens? ("An attacker sets the sort query parameter to and the query executes the injected SQL.")
The specific fix for this PR, not a reference to a generic article, but the actual change: "replace the string concatenation on line 34 with a parameterized query; the ORM's call should be replaced with an allowlist that maps sort to known safe column names before being passed to sequelize.col."

This is actionable because the author knows exactly what the problem is, what the blast radius is, and what to do right now. It does not require them to become a security engineer; it gives them the answer.

The class names the category so the author can research it. The exploit makes it real, it is no longer theoretical, it is "here is what happens when an attacker does X." The fix points at the specific line and gives the specific remedy for the specific context.

The Workflow (Copy This).

This is the five step procedure you run on every PR where security matters. It takes ten to twenty minutes for a medium sized diff once it becomes habitual.

Step 1: List the sources introduced or touched.

Read through the diff with one question in mind: where does new data enter the system in this PR, or where are existing entry points modified? Write them down, literally, in a scratchpad or a review draft:
New route parameter added: req.params.userId
New query parameter used: req.query.sort
Response body from external API now parsed and stored
Uploaded file MIME type now used in a conditional

Do not evaluate yet. Just enumerate.

Step 2: List the sinks introduced or touched.

Now read again with the other half of the question: where are dangerous operations introduced or modified? Look for:
Database query calls, especially any that construct strings rather than use parameters
Template renders or any operation that writes a string into HTML
Calls to deserialize, parse binary formats, or eval
File open, read, write, unlink, rename calls where a path is involved
HTTP client calls (fetch, axios, requests.get, curl) where a URL is constructed
HTTP redirect calls where the destination is variable
Object lookups by ID from the request

Write them down.

Step 3: Trace each source to sink path.

For each source, ask: can this value reach any of the sinks you found? This is usually quick, most sources have an obvious path (a parameter goes into a query in the same function). Some are longer (a parameter is stored, later read back and rendered). Sketch the path.

Step 4: Mark each path safe or unsafe, and name the control (or its absence).

For each path you traced, decide: is there a correct control between the source and the sink?
If yes, name it: "parameterized query, safe."
If no, mark it unsafe: "no parameterization, injectable."
If uncertain: "cannot see the validation, needs question."

Step 5: Write the comment for each unsafe path.

For every path marked unsafe: write a review comment naming the class, the concrete exploit, and the specific fix. Attach it to the specific line in the diff, the sink line is usually the right place, since that is where the harm occurs.

For paths that need a question: write the question as a review comment on the relevant line. Make it clear what you are asking and why.

Enumerate before judging, steps 1 and 2 are deliberately separated from steps 4 and 5 so evaluation doesn't creep into the listing pass.

Produce the Artifact.

The deliverable for this lesson is two things: a source to sink review table, and at least one full review comment. Here is the template.

js
const ALLOWED SORT COLUMNS = new Set( 'name', 'created at', 'price' );
const col = ALLOWED SORT COLUMNS.has(sort)? sort: 'created at';
db.query('SELECT. ORDER BY ' + col); // safe: col is now a known safe constant

js
const ALLOWED REDIRECT ORIGINS = new Set( 'https://app.example.com' );

function safeRedirect(url)
// Allow relative paths, reject anything with a different origin
try
const parsed = new URL(url, 'https://app.example.com');
if (!ALLOWED REDIRECT ORIGINS.has(parsed.origin))
return '/dashboard'; // safe default

return url;
catch
return '/dashboard';

res.redirect(safeRedirect(req.body.redirectUrl));

Fill in the table rows with your actual diff. The comment format, class, exploit, fix, is the non negotiable part. Everything else can adapt to your team's conventions.

Pitfalls.

Pitfall 1: Reviewing for correctness and missing the data flow.

The tell: you read the whole diff, you check that the logic does what the PR description says, and you approve. You never asked "where does this data come from, and where does it go?"

Fix: before reading for correctness, make one dedicated pass, pencil or scratchpad, just to identify sources and sinks. Force yourself to write them down before forming any opinion about whether the code is good.

Pitfall 2: Assuming the framework handles it without checking the call.

The tell: you see a template render or an ORM call and you think "frameworks handle escaping / parameterization automatically" and move on. But the PR uses dangerouslySetInnerHTML, or the ORM call is a raw query escape hatch, or the template context marks the value as. The framework would have protected, if its protection had not been bypassed.

Fix: any time you see an escape hatch, raw, noescape, dangerouslySetInnerHTML, in a template, innerHTML, treat it as a sink requiring explicit justification. Ask: is this actually safe, and why? Who reviewed the decision to opt out of the framework's protection here?

Pitfall 3: Ignoring second order flows.

The tell: you check the INSERT path (parameterized, safe) and approve. Three weeks later, stored XSS fires from the display name that was stored correctly but rendered without encoding in a different template.

Fix: when you identify a source that is being stored rather than immediately used, follow it forward: grep for where this field is read back. Check whether the read path encodes correctly for every context it flows into. This takes longer but catches the bugs that scanners and single pass review always miss.

Pitfall 4: Trusting "internal" callers.

The tell: the code says "this endpoint is internal only, so we don't need to validate the input." Or a header like is used to skip authorization checks. Or a service to service call is trusted because "only our own services call this."

Fix: any HTTP header can be forged by an attacker who can reach the endpoint, even if it is "internal." If the attacker can get the server to make a request (SSRF), or if the internal endpoint is accidentally exposed, or if there is a lateral movement scenario, "internal only" provides no security guarantee. Validate and authorize all requests based on what they present, not where they claim to come from.

Pitfall 5: Approving because the scanner was green.

The tell: the CI pipeline shows no SAST findings, and you use that as evidence the PR is secure. You do not perform the source to sink trace yourself.

Fix: understand what scanners cannot do. They cannot reason about authorization logic, second order flows, trust boundary changes from refactors, or novel compositions of individually mild issues. A green scanner tells you there are no obvious syntactic vulnerabilities. It does not tell you the authorization model is correct, or that the stored data is safely encoded at every render site. The scanner is your assistant; you are the reviewer.

Pitfall 6: Writing vague review comments.

The tell: your comment says "this might be injectable" or "be careful with user input here." The author reads it, disagrees or is confused, and approves anyway.

Fix: write the class, the exploit, the fix, every time. If you cannot articulate a concrete exploit, your instinct may be right but your analysis is incomplete. Keep tracing. If you genuinely cannot sketch the exploit, write the question: "I can see this value reaching the query call, can you confirm it is validated upstream, and if so, add a comment pointing to where?" A specific question is worth far more than a vague warning.

Terms Used.
Source, A place where untrusted data enters the system: request parameters, request bodies, headers, cookies, uploaded files, external API responses, or database rows that originally came from a user.
Sink, A dangerous operation where untrusted data could cause harm: query execution, HTML rendering, deserialization, filesystem operations, outbound URL fetches, redirects, or code evaluation.
Data flow analysis, Tracing how data moves from sources to sinks to decide whether an untrusted value can reach a dangerous operation unguarded. In human review, this is performed as a mental trace rather than a formal automated analysis.
Taint, A conceptual mark on data indicating it is untrusted. Tracing tainted data to sinks is the core discipline of source to sink review.
Trust boundary, The seam where data or control crosses from untrusted to trusted. Every crossing requires a control that validates, encodes, parameterizes, or explicitly authorizes the data.
Second order flow, A flow where untrusted data is stored at one point and then read back and used unsafely in a different operation later, often in a completely separate code path. The storage step does not neutralize the taint.
Path traversal, Using crafted file paths (e.g., ) in untrusted input to read or write files outside the intended directory. The sink is the filesystem call; the missing control is path normalization and containment checking.
Security review, A code review focused on tracing untrusted data from sources to sinks and confirming a correct control guards every dangerous path. Distinct from correctness review.
False negative, A vulnerability that exists but is not flagged, by a scanner, a review, or a test. The danger of relying on scanners alone is their high false negative rate for authorization and second order flows.
Blast radius, The scope of damage an exploited vulnerability can cause. A SQL injection on a table that stores credentials has a larger blast radius than one on a table that stores display preferences; both matter, but blast radius informs prioritization.
IDOR, Insecure Direct Object Reference. Using an object identifier from a request to access data without verifying the requesting user owns or may access that object. The sink is the data access call; the missing control is a server side ownership check.
SSRF, Server Side Request Forgery. Coercing the server into making requests to attacker chosen destinations by supplying a URL as untrusted input. The sink is the outbound HTTP fetch; the missing control is allow listing of resolved destination IPs.
Redirect, An HTTP response instructing the client to fetch another URL. When the destination is built from untrusted input without validation, an attacker can redirect users to a hostile site (open redirect) or exploit it as an SSRF vector.

Going Deeper.

Read:
Find any published security advisory for an open source project, CVE advisories, GitHub security advisories, or HackerOne disclosed reports. Before reading the description, look at the code diff attached to the fix. Practice tracing the source to the sink yourself: where did the untrusted data enter, what sink did it reach, and what was the missing control? Then read the advisory description and compare your analysis. Do this three or four times and the pattern becomes automatic.

Practice:
Pick one real pull request from a project you work on or contribute to, something touching an HTTP endpoint, a database call, or a template render. Perform the five step workflow explicitly: list sources, list sinks, trace paths, mark safe/unsafe, write a comment for any unsafe path you find. If you find nothing, that is a result worth documenting: "No new source to sink paths introduced; existing paths reviewed and safe."

Bridge to Rung 9:
Finding the bug is half the job. The other half, and the topic of Rung 9, is fixing the class, not the instance. When you write a remediation comment in a PR, there is a temptation to patch the specific line: add one check here, encode this one variable there. But a patch fixes one instance. A structural fix eliminates the vulnerability class from the codebase. Rung 9 explores the canonical remediation per vulnerability class, the difference between structural and compensating controls, and, critically, how to prove a fix works by writing a test that reproduces the exploit against the vulnerable code and fails to exploit the fixed code. The source to sink analysis you built here is the input to that work: you know exactly what was wrong; now you will learn how to make it impossible to be wrong in the same way again.


Part 13. Remediation Patterns Defense In Depth.

Lesson 9, Remediation Patterns and Defense in Depth.
Fix classes, not instances: structural controls make vulnerabilities impossible by construction; compensating controls limit the damage when something still slips through, and the difference between the two is the sharpest tool in an expert's kit.

Tier: Expert Lesson handle: A remediation reference table (per vulnerability class: canonical fix, structural vs compensating classification, defense in depth layer, residual risk) plus one exploit reproducing test that passes against vulnerable code and fails against fixed code, with a one sentence note on the regression it guards.

Intuition.

Picture a coastal city. Every decade or so a serious storm rolls in, and the engineers have to decide what to do about the water.

One camp puts sandbags at every doorway. They work, sometimes. In a moderate storm the bags hold. In a bad storm the bags soak through, shift, or simply run out. The city survives but not dryly. Next storm, they buy more sandbags.

The other camp builds a sea wall. Concrete, reinforced, designed to keep the water out by construction. No storm gets past it as long as it holds. No scrambling for bags, no relying on every homeowner to stack them correctly.

But the sea wall camp is not naive. They know the wall might crack. So behind the wall they build a system of drainage canals. Behind the canals, pumping stations. Not more sea walls, different kinds of defense, each catching what the previous layer missed. A crack in the wall lets water into the canals; the canals divert it to the pumps; the pumps eject it before basements flood. Three layers, three different failure modes, three different things an attacker (or a storm) has to defeat simultaneously.

That is defense in depth done right.

Now picture a different city. The engineers are worried but cheap. They build three rows of sandbags. Deep sandbag defense. Each row is the same: fabric sacks of sand, same material, same failure mode. A wave high enough to top the first row tops all three. The depth is an illusion, what looks like three controls is one control, repeated.

This is the trap most engineers fall into. They add a WAF rule on top of an input filter on top of a regex check, pat themselves on the back for "layering," and go home. But all three controls are compensating: they assume the malicious input might arrive and try to catch it. None of them has eliminated the possibility. A single bypass technique, a novel encoding, an unexpected character class, a TOCTOU race, threads through all three because they all share the same flaw: they are blocklists.

The sea wall is a structural control. It makes flooding impossible by construction, not by inspection. The sandbags are compensating controls. They assume flooding might happen and try to limit damage. Real defense in depth is a sea wall backed by canals backed by pumps, a structural core with compensating layers of genuinely different kinds.

A sea wall backed by canals and pumps versus three rows of sandbags: real depth stacks different failure modes, illusory depth just repeats the same one.

Your job at rung 9 is to think in those terms for every vulnerability class you encounter. For each finding, ask: what is the structural fix that makes this bug impossible? What compensating layers reduce damage if something unexpected still gets through? And how do I know the fix actually works?

What's actually happening.

The structural vs compensating discriminator.

A structural control changes the architecture so the vulnerability cannot exist. The dangerous operation is gone, or the untrusted data never reaches it, or the interpreter cannot treat input as code regardless of what that input contains.

A compensating control assumes the vulnerability might exist, or might be reintroduced, and tries to limit what an attacker can do with it. It is downstream of the problem, not upstream.

This distinction is not about quality. Compensating controls are valuable, sometimes essential. The mistake is treating them as primary fixes when a structural option exists, or treating a stack of compensating controls as equivalent to one structural fix. They are not the same thing and they do not compose the same way.

A WAF rule that blocks is compensating. It might block the most common SQL injection payloads. It will not block a crafted payload the attacker invented last Tuesday that the WAF vendor has not seen yet. Parameterized queries are structural: the database engine literally cannot parse a bound parameter as SQL syntax regardless of its content.

The expert move is to reach for the structural fix first, then add compensating layers of different types to handle the residual risk the structural fix cannot address.

Canonical remediation per class.

Injection (SQL, NoSQL, shell, template)

The structural fix is parameterization: send the query structure and the data on separate channels so the interpreter never concatenates them. For SQL, this means prepared statements or a well used ORM that parameterizes by default. For shell commands, this means avoiding a shell entirely by passing argument arrays. For NoSQL, this means using typed query builders rather than deserializing a request body directly into a query object. For templates, this means using auto escaping engines and never interpolating untrusted data into a template string before rendering.

Validation and sanitization are defense in depth here, they reduce the attack surface and catch obvious garbage early, but they are compensating because a sufficiently creative encoding or a future parser quirk might slip through. Parameterization does not care about the content; the structure and data never meet.

Residual risk after parameterization: second order flows (data stored safely, then later retrieved and passed to a raw query elsewhere), ORM escape hatches used carelessly, stored procedures that re concatenate the input inside the database engine. These are places where the structural control was not applied, they are new injection points, not bypasses of parameterization itself.

XSS (stored, reflected, DOM based)

The structural fix is contextual output encoding: every interpolated value is encoded according to the exact context where it lands. HTML body encoding, attribute encoding, JavaScript string encoding, URL encoding, these are different operations applied in different contexts. A framework with auto escaping applies the right encoding automatically; using a raw HTML insertion method (an escape hatch) bypasses it entirely.

Content Security Policy is compensating. A well crafted CSP that disallows unsafe inline and restricts script sources reduces what an attacker can do once a payload executes, but it does not prevent the payload from being injected in the first place, and CSP bypass techniques exist for weak policies. CSP is a valuable second layer precisely because it operates differently from output encoding: output encoding stops injection; CSP limits execution. Together they address different failure modes.

Residual risk after contextual encoding: DOM based XSS lives in client side JavaScript and never touches server side encoding; escape hatches in templates used by developers who do not understand why they exist; rich text scenarios where the content must contain some HTML and sanitization (allow listing permitted tags) replaces encoding, introducing its own risks.

Broken access control and IDOR

The structural fix is centralized default deny authorization applied server side at every request boundary. Not scattered checks on individual endpoints, a single authorization layer that every request passes through, that defaults to deny unless an explicit grant exists, and that enforces both function level access (can this principal call this operation?) and object level access (can this principal act on this specific object?).

Scattered checks are structurally weak because they depend on every engineer who writes a new endpoint remembering to add the check. A centralized layer is checked once, correctly, and new endpoints benefit automatically. The default deny posture means a forgotten explicit grant fails safe rather than fails open.

Compensating layers include audit logging (detects access pattern anomalies after the fact), rate limiting (raises the cost of enumeration), and row level security in the database (an infrastructure control that enforces object level access at the data layer even if the application layer fails). These are different kinds of protection, monitoring and damage containment, not more access checks.

Residual risk after centralized authorization: mass assignment vulnerabilities (a binding layer that does not respect the authorization model), TOCTOU between authorization check and action, indirect references (the object identifier is not in the request but is derived from it), and privilege escalation paths through legitimate user to user features.

SSRF

The structural fix is two layered and genuinely structural at both layers: allow list validation of resolved IP addresses at the application layer, and egress proxy controls at the network layer.

Allow list validation of resolved IPs works as follows: take the URL the user supplied, resolve its hostname to an IP address, check that IP against an allow list of permitted destinations (or a deny list of private ranges), and only then make the request using the resolved IP, not the original hostname. This defeats DNS rebinding by pinning the IP at validation time. Checking the hostname string alone is compensating and easily bypassed.

Checking the resolved IP, not the hostname string, is what closes the DNS rebinding gap.

Network egress controls are a structural second layer of a different kind: even if application logic is bypassed, the network does not permit the server to reach internal destinations. An egress proxy that enforces an allow list of permitted outbound destinations makes SSRF structurally difficult regardless of what the application code does.

Residual risk: redirect following (a legitimate destination redirects the server into an internal resource), poorly scoped allow lists (allow listing a destination that itself has server side request capabilities), and incomplete coverage of all code paths that make outbound requests.

Insecure deserialization

The structural fix is to not use native deserialization of untrusted data. Use data only formats, JSON, Protocol Buffers, MessagePack, that produce plain data rather than live objects. Pair with schema validation so the parsed data conforms to an expected shape before use. This eliminates gadget chains because there is no native object graph to traverse.

Hardening a native deserializer (signing the serialized stream, filtering class names) is compensating. It can reduce risk substantially but it relies on the correctness of the filtering logic and the completeness of the known bad class list. New gadget chains are discovered regularly. A filter that was complete yesterday may not be complete tomorrow. Data only formats are immune by construction.

Residual risk after switching to data only formats: the schema validation itself may be incomplete (allowing unexpected fields or types that downstream code handles unsafely), and libraries that handle the data only format may have parsing vulnerabilities of their own. Check your dependencies.

Cryptographic failures

The structural fix for password storage is using an established, purpose built password hashing function, one designed to be slow, with a tunable work factor, and that handles salting automatically. The risk of fast general purpose hashes is not that they are broken cryptographically but that they are fast: an attacker with the hash file can test billions of candidates per second on commodity hardware. A slow function raises that cost by orders of magnitude.

Using managed secret storage for credentials and keys is structural: it eliminates the category of hardcoded secret vulnerabilities by making secrets unavailable to the application code at development time and injecting them only at runtime through a controlled path.

Compensating layers include secret scanning in CI (catches accidental leaks before they merge), key rotation policies (limits the blast radius of a compromised key), and encryption at rest (protects keys stored in infrastructure rather than managed secret stores).

Residual risk: the work factor of the password hashing function must be revisited as hardware improves; managed secret stores have their own access control model that must be configured correctly; key derivation from a weak entropy source produces a weak key regardless of the algorithm.

Why residual risk must be named explicitly.

Every fix leaves something. Parameterized queries do not protect a second order flow where a stored safe value is later passed to a raw query. Centralized authorization does not protect an endpoint that explicitly bypasses it for a legitimate but overlooked reason. Contextual encoding does not protect a DOM sink that the server never touches.

Naming residual risk is not pessimism, it is the mechanism by which you decide what your compensating layers need to address, and it is the input to the threat model for the next rung. "The fix is parameterization; the residual risk is second order flows" tells you that your next defense in depth layer should be a code review checklist for raw queries, or a static analysis rule, or integration tests that cover stored then retrieved paths.

Proof: the exploit test.

"I think it's fixed" is not a security posture. The expert move is to write a test that exploits the vulnerability against the broken code, confirm it passes (meaning the exploit succeeds), apply the fix, and confirm the test now fails (meaning the exploit no longer works). This is an exploit test, and it converts a belief into a regression guard.

The pattern is:
Write a test that sends the malicious input and asserts the unsafe outcome (unauthorized data returned, SQL error message in response, script tag reflected, unexpected record modified).
Run it against the unfixed code. It should pass, the exploit works. If it does not pass, your test is wrong; fix the test first.
Apply the structural fix.
Run the test again. It should fail, the exploit no longer works.
That test now lives in the suite permanently. It will fail if the fix is accidentally reverted or if a future refactor reintroduces the same class of bug.

This is the difference between a security fix and a security theatre fix. The test is the receipt.

The exploit must succeed before the fix and fail after it, either result out of order means the test is lying to you.

The workflow (copy this).

Work through each identified vulnerability in order.

Step 1, Identify the class.
Name it: injection, XSS, broken access control, SSRF, insecure deserialization, cryptographic failure, or misconfiguration. Do not fix an "error", fix a class. If you cannot name the class, you cannot apply the canonical fix.

Step 2, Pick the canonical structural fix for that class.
Refer to the table in the artifact section. Ask: does this fix make the vulnerability impossible by construction, or does it only reduce the probability? If only the latter, keep looking, the structural fix may still be available.

Step 3, Classify your fix.
Write down: "This is a structural control because " or "This is a compensating control because." Be honest. A WAF rule is always compensating. Input validation is usually compensating (it can miss things). Parameterization is structural. If you cannot fill in the blank convincingly, your fix may not be what you think it is.

Step 4, Add a defense in depth layer of a different kind.
Do not add a second instance of the same control. Add something that operates on a different failure mode: a monitoring control, a network control, a platform control, a rate limit. Write down how it differs from the primary fix.

Step 5, Name the residual risk.
What does the canonical fix leave exposed? Second order flows? Escape hatches? Network layer bypasses? Name it. This feeds your compensating layer selection and your next review cycle.

Step 6, Write the exploit test.
Before changing any code: write the test. Assert the unsafe outcome. Run it. Confirm it passes against the broken code. Now apply the fix. Run the test. Confirm it fails. Commit both the fix and the test together; they are one unit.

Step 7, Check the class, not just the instance.
Search the codebase for other instances of the same pattern. A single parameterized query fix in one file does not mean the rest of the codebase is safe. Run the exploit test pattern against other instances if you find them.

Produce the artifact.

Remediation reference table.

Exploit reproducing test (SQL injection example).

The following is a conceptual test in pseudocode that any framework's testing layer can translate into real tests. The logic is language agnostic; translate the structure, not the syntax.

How to use this pattern for any class:
Name the unsafe outcome (authenticated without credentials, data returned for wrong user, script tag reflected, internal IP reached).
Write an assertion that the unsafe outcome occurs, that is the exploit test.
Run it. If it does not pass, your test does not reproduce the vulnerability; fix the test.
Apply the canonical structural fix.
Run it again. It should now fail. Rename it to the "blocked" variant and add it to CI.

Pitfalls.

Pitfall 1: Piling compensating controls and calling it depth.
The tell: the remediation plan lists five controls, input validation, WAF rule, regex filter, output sanitization, another regex, all of which inspect the same untrusted string for the same bad patterns.
Fix: identify which one of those is structural (contextual encoding) and which are compensating. Keep the structural one and one genuinely different compensating layer (CSP, process isolation, audit logging). Retire the rest or document them as redundant so they are not mistaken for security.

Pitfall 2: Mistaking a WAF rule for the fix.
The tell: the ticket is closed after adding a WAF rule because the penetration test payload is now blocked.
Fix: a WAF rule is compensating by definition, it inspects traffic for known patterns and can be bypassed by novel patterns or direct access to the origin. Ask: if someone reached the application directly, bypassing the WAF, would the vulnerability still exist? If yes, the WAF is a compensating layer, not the fix. The structural fix still needs to be applied.

Pitfall 3: Declaring done without an exploit reproducing test.
The tell: the pull request description says "fixed SQL injection" and changes the query construction logic, but the test suite contains only unit tests of the happy path.
Fix: write the exploit test before the fix, confirm it passes against the broken code, apply the fix, confirm it fails. That sequence is the only honest definition of "done." Without it, you have a belief, not a fact.

Pitfall 4: Ignoring residual risk.
The tell: the remediation plan says "parameterized queries applied throughout" and closes with no further action.
Fix: parameterized queries address direct injection but do not protect second order flows, ORM escape hatches, or stored procedures that re concatenate inside the database. Name these explicitly. Decide whether each residual risk needs a compensating control or a follow up structural fix. Residual risk left unnamed is residual risk left unguarded.

Pitfall 5: Fixing one instance while the class persists.
The tell: the specific line from the bug report is fixed but the same pattern, string concatenated queries, unencoded output, absent authorization check, appears in forty other places in the codebase.
Fix: after applying the instance fix, search the codebase for the class. Use static analysis rules if you have them; grep for the dangerous pattern if you do not. Write a task for each additional instance. The exploit test you wrote for the first instance will likely catch at least some of the others if they share the same code path.

Pitfall 6: Treating all residual risks as equal.
The tell: the residual risk column of the remediation table is filled in but never acted on; all risks are noted and none are prioritized.
Fix: weight residual risks by exploitability and blast radius. A second order SQL injection path that requires compromising a separate system first is lower priority than one that is reachable directly from the authentication endpoint. Name the realistic attack path, not just the theoretical one, so the team can decide what to address next.

Terms used.
Remediation, The fix applied to close a vulnerability; classified as structural (eliminates the class) or compensating (reduces risk).
Structural control, A control that makes a vulnerability impossible by construction: parameterization, contextual encoding, centralized authorization, egress allow listing. The dangerous operation is gone or the data and the interpreter never meet.
Compensating control, A control that assumes a vulnerability may exist and limits its damage: CSP, WAF rules, audit logging, rate limiting. Valuable as depth; not a substitute for a structural fix.
Defense in depth, Layering controls of genuinely different kinds, a structural core plus compensating layers that operate on different failure modes, so a single bypass does not equal full compromise. Not the same as redundant controls of the same type.
Residual risk, The risk that remains after a control is applied. Every fix has some. Naming it honestly drives the selection of compensating layers and future review priorities.
Regression test, A test added after a bug fix to ensure the bug cannot be reintroduced; for security, specifically an exploit reproducing test.
Exploit test, A test that reproduces an attack against vulnerable code (passes/exploits), then fails to exploit once the fix is applied. Converts a belief that a fix works into a verifiable regression guard.
Canonical fix, The well established, class level remedy for a vulnerability family: parameterized queries for injection, contextual encoding for XSS, centralized default deny for access control.
Parameterization, Sending a query's structure and its data on separate channels so an interpreter cannot parse input as syntax; the structural fix for injection.
Contextual output encoding, Encoding untrusted data according to its exact output context (HTML body, attribute, JavaScript, URL) so it is treated as data rather than markup or code; the structural fix for XSS.
Centralized authorization, Routing every request through one authorization layer that defaults to deny, rather than scattering checks that engineers may forget; the structural fix for broken access control.

Going deeper.

Read:
Study how your testing framework supports negative assertions, tests that must fail against a given input. The discipline of writing the exploit first, confirming it works, then applying the fix is the key habit here; any framework can support it once you think in those terms.
Read about defense in depth as a security engineering principle (not just a checklist item): the goal is controls with orthogonal failure modes, not redundant controls of the same kind.
Review the OWASP Testing Guide sections on verifying individual vulnerability classes, each has specific test cases that translate directly into exploit reproducing tests.

Practice:
Write one exploit reproducing test for a vulnerability in a project you own or a practice application. Go through the full cycle: exploit passes, fix applied, exploit fails, test committed. Do this once deliberately and the habit will stick.

If you do not have a project, set up a deliberately vulnerable application (there are several widely used ones in the community) and write tests against its intentional flaws. The point is the cycle, not the specific vulnerability.

Bridge to Rung 10:
At rung 9 you are fixing classes across a codebase, finding every instance of a pattern, applying structural fixes, naming residual risks, proving fixes with exploit tests. At rung 10 the frame expands: rather than fixing the class after it exists, you design systems so the class cannot be introduced in the first place. Guardrails in the CI pipeline reject unsafe patterns before they merge. Framework defaults make the safe path the obvious path. The threat model is written before any code, not after the penetration test report arrives. The move from rung 9 to rung 10 is the move from expert remediator to security architect: the work shifts from fixing the room to designing the building.


Part 14. Designing Classes Out Of Existence.

Lesson 10, Designing Vulnerability Classes Out of Existence.
Secure by default: the safe path is the easy path, architecture, not willpower, is what makes whole vulnerability classes disappear.

Tier: Master Lesson handle: A secure by default design memo for one feature or service: the vulnerability classes in scope, the structural control or guardrail making each impossible or hard, the CI checks that enforce it, a threat model table prioritizing residual risks by exploitability no blast radius with justification, and one control deliberately not added because it would be theater.

Intuition.

Imagine a professional kitchen designed by someone who thought hard about where people get hurt. The knives are stored in a magnetic strip mounted on the wall, edge away from the aisle, you have to reach deliberately and place your hand correctly to pull one. The stove has an auto shutoff timer that requires a positive override to stay on past a set interval. The floor drain is slightly recessed so spills run toward it automatically. The fire suppression hood is triggered by heat, not by a cook remembering to flip a switch. None of these are posters. There is no laminated "KNIFE SAFETY" sheet taped to the refrigerator. The rules are encoded in the physical arrangement of the kitchen so that doing the dangerous thing takes more deliberate effort than doing the safe thing.

That is secure by default. It is the opposite of the dominant mode in software, which is: build the feature, then add a "security layer" on top, then write a policy document telling engineers what they must remember to do. The policy document approach fails the same way every time, it works fine when everyone is careful and rested and has time, and fails exactly when those conditions don't hold. Humans optimize for the path of least resistance. If the ORM's raw query escape hatch is the first autocomplete result and the parameterized path requires importing two more symbols, engineers will use the escape hatch in a hurry and forget to sanitize. If object level authorization lives in each controller method, the one controller written during a crunch week will be missing it. If secrets are allowed in environment variables committed to, someone will commit the real values eventually.

The master level move is to change the incentive landscape rather than the rulebook. You design the platform so the safe path has less friction than the unsafe one. Injection vanishes when the query builder is what the IDE suggests and raw concatenation triggers a lint error. XSS shrinks when every template auto escapes by default and the escape hatch API has a name so alarming, renderUnsafeHTML, trustAsMarkup, that using it generates a PR comment from the linter before a human even looks. Broken access control becomes structurally difficult when every HTTP handler routes through a centralized authorization middleware that defaults to deny, and skipping it requires actively opting out with a decorator that is itself linted and code reviewed. SSRF becomes a network topology problem, not an application logic problem, when outbound traffic is only permitted through an egress proxy that allow lists destinations and the application server has no route to the metadata endpoint at all.

This is what separates architecture from checklists. A checklist is a poster in the kitchen. Architecture is where the knives are stored.

What's actually happening.

The core pattern: move enforcement from engineer memory to platform mechanics.

Every vulnerability class in the OWASP Top 10 has a human failure mode at its root. An engineer forgot to parameterize one query. An engineer forgot to encode one output. An engineer forgot to check ownership before returning one record. These are not character flaws, they are the predictable consequence of asking humans to remember a rule on every line of code they write, forever, under deadline pressure, across a team of any size.

The master move is to identify what structural property of the platform eliminates the need to remember. Then make that the default, make deviation conspicuous, and wire CI to enforce it. The result is that the entire class of vulnerability requires active effort to introduce rather than passive forgetfulness.

There are two levers: make the safe path the easy path, and make the unsafe path flagged and auditable.

Injection: the data access layer as the first guardrail.

Injection happens when data is concatenated into a command. The structural solution is not "don't concatenate" (a rule), it is "the idiomatic way to talk to your database does not involve string concatenation at all."

When the data access layer your team reaches for is an ORM or query builder that parameterizes by default, engineers writing normal code never have an injection surface. They write or and injection is simply not possible regardless of what userId contains. The database engine receives the query structure and the value separately; the value can never be reinterpreted as syntax.

The residual risk is the escape hatch. Every ORM has one, a raw query method for the cases where the abstraction isn't expressive enough. That escape hatch is where injections hide in mature codebases. The guardrail is a linter rule that flags every call to the raw query API and requires a suppression comment that explains why the parameterized path is insufficient. This doesn't ban the escape hatch; it makes using it a deliberate, visible, reviewable act rather than a casual one. Pair it with a SAST rule in CI that catches string concatenation inside any raw query that made it through review anyway.

The same pattern applies to shell commands: the safe API takes an argument array and never invokes a shell interpreter; the dangerous API takes a string and does. Lint against the string form. Apply it to template engines: engines that auto escape by default are the safe path; renderUnsafeHTML is the escape hatch that gets linted.

XSS: auto escaping templates plus a tight CSP as backup.

The structural control for XSS is a template engine that encodes interpolated values for the output context by default. When every is HTML encoded before rendering, stored and reflected XSS require the engineer to explicitly opt into unescaped rendering. Modern frameworks do this, the question is whether your codebase is actually using the framework correctly everywhere and whether the escape hatch (dangerouslySetInnerHTML in React, in Jinja2, binding in Angular) is audited.

The guardrail is a linter rule that flags escape hatch usage and triggers a security review comment. Pair it with a tight Content Security Policy as a compensating second layer: even if a bypass is found, a strict CSP that disallows and specifies allowed script sources significantly limits what an injected script can do. The CSP is not a substitute for encoding, it is a defense in depth layer that reduces blast radius when encoding is bypassed.

DOM based XSS is distinct because the template engine never sees it. The structural control is a linting rule that flags dangerous sink usage (innerHTML, document.write, eval, setTimeout with a string argument) when the value flows from a DOM source (location.hash, location.search, document.referrer). This is source to sink analysis at the static analysis layer.

Broken access control: centralize to a single enforcing layer.

The fundamental reason broken access control is so prevalent is that it is checked in many places by many engineers. The structural solution is to make it impossible to serve a response without passing through authorization.

This means a middleware or interceptor that sits on every route, requires a declared permission for each handler, and defaults to deny if no permission is declared. The engineer's job is to declare "this endpoint requires the permission for the owning tenant", not to remember to call checkOwnership halfway down the handler. The platform rejects the request before the handler runs if the permission isn't satisfied.

The handler never runs unless the middleware's default deny check passes first.

The key design requirement is that this layer cannot be bypassed without a visible opt out. If engineers can skip it by registering a route differently, or by calling a different HTTP framework primitive, the guarantee is gone. The linter should flag any route registration that doesn't go through the centralized layer. CI should fail if any endpoint is reachable without an authorization declaration.

Object level authorization (IDOR prevention) is the harder case because it requires knowing the resource owner at runtime, not just the permission class. The architectural pattern is a data access wrapper that always joins to the ownership table and filters by the current principal's tenant or user ID. Engineers call rather than. The wrapper bakes in the ownership filter; bypassing it requires calling the lower level API, which is linted.

SSRF: move the control to the network layer.

Application layer SSRF prevention is inherently fragile. URL validation, blocklisting, hostname checks, all of these can be evaded by URL encoding, DNS rebinding, redirects, and IPv6 representations. The structural solution is to make the server incapable of reaching unintended destinations at the network layer, not the application layer.

This means two things. First, an egress proxy: outbound HTTP/HTTPS traffic from the application server leaves only through a proxy that enforces a destination allow list. If a user supplied URL resolves to the cloud metadata endpoint, the proxy rejects it. The application code doesn't need to know about metadata endpoints at all. Second, network segmentation: the application server has no route to internal services other than what it legitimately needs. The metadata endpoint is unreachable by routing policy, not by application logic.

The metadata endpoint isn't blocked by a check, there's no path to it at all.

The application layer controls (URL parsing, allow listed hostname patterns, blocking private IP ranges) are still worth having, they catch mistakes early and provide defense in depth. But they are compensating controls layered on top of the structural network level controls, not the primary defense.

Hardcoded secrets: fail the build before they reach the repo.

The structural control for hardcoded secrets is secret scanning in the pre commit hook and in CI, configured to block the push rather than emit a warning. A warning that doesn't fail the build is a guardrail that doesn't guard anything, it will be dismissed under pressure every time.

The accompanying structural change is a secret management system (a managed vault, cloud provider secret manager, or equivalent) that makes retrieving a secret at runtime exactly as easy as reading an environment variable. If the ergonomic path to getting a database password into the application is process.env.DB PASSWORD, engineers will put the actual password in. If the ergonomic path is a thin wrapper that fetches from the secret manager, they use that instead. Make it the default import. Make the raw environment variable path require a suppression comment.

The CI check should also scan for patterns indicating secrets committed previously and now removed, a secret that was ever in git history is a compromised secret, regardless of whether it is in the current HEAD.

Process guardrails: SAST, dependency scanning, and lightweight threat modeling.

SAST (static application security testing) in CI catches vulnerability patterns that slipped past the structural defaults. It is a compensating control, if the structural controls are good, the SAST findings are rare, but it catches the escape hatch misuses, the forgotten raw query, the innerHTML assignment that bypassed the linter somehow. The key is that SAST runs in CI and blocks merge on high severity findings; a SAST tool that only runs in a weekly report is a guardrail that does not guard.

Dependency scanning checks third party components for known vulnerabilities. The structural pattern is: scan on every pull request, fail the build on critical unpatched CVEs, and have a policy for how long a known vulnerable dependency may remain before the fix is mandatory. The guardrail is useless if the finding is informational, it must either block or generate an assigned ticket.

Lightweight threat modeling is the process guardrail that happens before code is written. For every new feature or service, before implementation begins: draw the trust boundaries (where does untrusted data enter? where does it flow? what sinks does it reach?), name what controls sit on each boundary, and verify that each control is structural rather than advisory. This is not a two day exercise, a disciplined team can do it in thirty minutes on a whiteboard. The output is a record of what was considered, what controls were chosen, and what residual risks remain. It is the document you hand to an auditor and, more importantly, the document the engineer reads before writing the first line.

Prioritizing by real exploitability no blast radius, not scanner severity.

Scanner severity labels (CVSS scores, "critical / high / medium / low") are computed from generic factors about the vulnerability class. They do not know your deployment context. A "critical" CVE in a library that your application uses only in a code path gated behind three authentication checks, with no path from untrusted input to that code path, is genuinely lower priority than a "medium" IDOR on an endpoint that any authenticated user can reach to access any other user's billing records.

The master level judgment is to triage by exploitability no blast radius in your specific context. Exploitability asks: can an attacker realistically reach this code path? Does exploiting it require authentication, a specific role, a specific sequence of requests? How many of your actual users or attackers could trigger this? Blast radius asks: if this is exploited, what is the scope of damage? Does it expose one user's data or every user's data? Does it give the attacker a foothold in your infrastructure or just read access to a non sensitive field?

The formula is not mathematical precision, it is a structured way to argue about prioritization in a team. "This SSRF is behind authentication but reaches the metadata endpoint, which returns credentials with broad IAM permissions, high blast radius, low exploitability barrier for any authenticated user, fix this week." "This path traversal is in the log export feature available only to the org admin role with two factor auth, low exploitability in practice, medium blast radius, next sprint." The framework forces you to be specific about the threat model rather than defaulting to whatever the scanner called critical.

The judgment that separates engineering from theater.

Security theater is a control that reassures without protecting. It shows up in threat model tables as a line item, it satisfies an auditor's checkbox, and it does nothing useful. A WAF rule that blocks a specific payload pattern while the underlying injection vulnerability is unfixed is theater, the attacker uses a different encoding. A password complexity requirement that doesn't prevent credential stuffing because the real exposure is reused passwords from breaches is theater. A penetration test finding remediated with a that swallows the exception without fixing the underlying flaw is theater.

The master rejects theater not because it's always worse than nothing, sometimes a compensating control genuinely reduces blast radius, but because adding it without understanding why it works leads to false confidence and to not fixing the actual problem. For every control you add, be able to say: what attack does this prevent, and why does it prevent it rather than just making it slightly harder? If you cannot answer that, you are probably adding theater.

The corresponding discipline is to explicitly name one control you chose not to add, and explain why. This is not laziness, it is honest risk accounting. "We did not add IP allowlisting for admin endpoints because our admin users are distributed across many networks, the friction would cause them to use workarounds, and the structural control (strong MFA + short lived sessions with anomaly detection) addresses the underlying risk better." That sentence is worth more than the IP allowlist would have been.

The workflow (copy this).

Follow these five steps for any new feature or service before implementation begins.

Step 1: Name the vulnerability classes in scope.

Walk the feature from the outside in. Where does untrusted data enter? List every class that the data flow makes relevant. A feature that accepts a URL from the user and fetches it puts SSRF in scope. A feature that stores user generated content and displays it to other users puts stored XSS and potentially injection in scope. A feature that takes an object ID in the request and operates on it puts IDOR/broken access control in scope. A feature with any kind of credential or API key puts secret management in scope. Be exhaustive at this step, you cannot design a control for a class you didn't name.

Step 2: Choose the structural control or guardrail for each class.

For each class, ask: what platform level or architectural property makes this class impossible or makes the unsafe path flagged and auditable? Write down the specific control, not "we will use parameterized queries" but "the data access layer used for this feature is the ORM, raw queries require a linted suppression comment, and the SAST rule catches string concatenation in any raw query invocation." Be specific about what the default is and what the escape hatch looks like.

If no structural control exists for a class, that is important information, it means you need to build one, or you need to acknowledge a compensating control with honest residual risk.

Step 3: Wire the CI enforcement.

For each control from Step 2, identify the CI check that enforces it. A linter rule, a SAST scan, a secret scanner, a dependency vulnerability scanner. If the check only warns, make it block. A guardrail that doesn't block is advice, not a guardrail. Write down: what tool, what rule or plugin, what severity threshold triggers a build failure.

Step 4: Threat model and rank residual risks.

Name the risks that remain after the structural controls and CI checks are in place. For each residual risk, score it on exploitability and blast radius qualitatively (high/medium/low for each axis), compute a priority (high/high = immediate, high/low or low/high = next sprint, low/low = backlog), and write a one sentence justification. The justification is the valuable part, it forces you to be specific about the threat model rather than using generic severity labels.

Sort the table by priority. The top entry is the next thing to fix if something goes wrong.

Priority comes from the exploitability no blast radius pair, not from a scanner's severity label.

Step 5: Name one control you refused as theater.

Explicitly identify one plausible sounding control that you considered and rejected because it would not meaningfully reduce risk. Name the control, name why it seems appealing, and explain why it doesn't actually address the threat. This step exists to make theater refusal a positive artifact of your design process rather than an implicit omission.

Produce the artifact.

The artifact is a secure by default design memo. Write it before the first line of implementation code. Keep it concise, the value is in the specificity of the controls and the honesty of the residual risks, not in the length.

Pitfalls.

Pitfall 1: Bolting security on after design

The tell: the security review happens on the pull request after the feature is already built. Engineers are asked to "add security" to code that is already wired in. The structural controls that would have been natural at design time (using the ownership aware repository method, routing through the centralized auth middleware) now require refactoring that nobody wants to do the week before the release.

Fix: treat the secure by default design memo as a required input to implementation, not a post hoc review artifact. If the memo isn't written, the implementation doesn't start. This is not bureaucracy, a disciplined team produces the memo in a thirty minute conversation.

Pitfall 2: Guardrails that warn but don't block

The tell: the CI pipeline has a "security" step that produces a report full of findings, none of which block the merge. The findings accumulate. Engineers learn to close the report tab. Over time the findings list grows to hundreds of items and nobody reads it.

Fix: every guardrail that matters must block. If a finding is important enough to detect, it is important enough to require a resolution before the code ships. Anything that merely warns will be ignored under deadline pressure. The corollary: don't add warning only rules unless they are genuinely informational (noise reduction, not signal). When in doubt, a tight allowlist of rules that block is better than a broad set of rules that warn.

Pitfall 3: Prioritizing by scanner CVSS rather than real exploitability

The tell: the team's sprint board fills with "critical" CVEs that are in deeply internal libraries, behind authentication, with no reachable attack path. Meanwhile a live IDOR on the main product endpoint sits at "medium" because the scanner scored the IDOR class lower than the theoretical RCE class in the obscure library. Effort is distributed by scanner output rather than actual threat.

Fix: triage every finding by exploitability no blast radius in your specific deployment context. Ask: can an external attacker realistically trigger this? What do they get if they do? The scanner's severity label is a starting point, not a verdict.

Pitfall 4: Adding theater controls for the audit

The tell: a finding from an external audit is "remediated" by adding a control that doesn't actually address the underlying vulnerability, an input length limit on a field that has an injection vulnerability, or a rate limiter on an endpoint that has an IDOR. The finding gets closed. The vulnerability remains exploitable.

Fix: for every control, be able to state precisely what attack it prevents and why. If the honest answer is "it makes the attack slightly more annoying but doesn't prevent it," the underlying vulnerability still needs to be fixed. Close findings with structural remediation, not with plausible looking mitigations that change nothing of substance.

Pitfall 5: A centralized authorization layer with a bypass door

The tell: the team builds a centralized auth middleware and announces that broken access control is solved. Three months later, a new engineer adds a webhook handler using a slightly different HTTP framework primitive that doesn't go through the middleware. The handler has no authorization at all. It receives customer data and sends it to a caller supplied URL.

Fix: the centralized authorization layer is only as good as the guarantee that every handler passes through it. This requires a lint rule or framework level mechanism that makes registering a route without going through the layer fail loudly. Document the one correct way to add a new endpoint. Make the wrong way require explicit, visible, code reviewed opt out.

Pitfall 6: Assuming the secure default without verifying it

The tell: "we use the ORM, so we don't have injection", stated without checking whether the ORM is actually configured in parameterized mode, whether the version in use has a known vulnerability, whether the escape hatch is being used anywhere in the existing codebase. The belief in the default is sincere but unverified.

Fix: verify. Run a SAST scan specifically looking for the patterns you believe your defaults prevent. Check the ORM version against known vulnerabilities. Search the codebase for escape hatch API calls and audit each one. Security defaults are real and valuable, but "we're using a secure library" is a hypothesis that deserves evidence, not just assumption.

Terms used.
Secure by default, Designing systems and libraries so the safe behavior is the default and the unsafe path requires conspicuous, flagged effort. The platform does the safe thing unless the engineer actively chooses otherwise.
Structural control, A control that makes a vulnerability impossible by construction: parameterization, contextual encoding, centralized authorization, egress allow listing. The attack cannot occur because the design precludes it, not because an engineer remembered to apply a mitigation.
Guardrail, A platform or pipeline level mechanism that enforces a safe practice automatically, a linter rule, a scanner in CI, a hook that blocks a push, rather than relying on engineer memory. A guardrail that only warns is not a guardrail.
Secure by default library, A library or framework that applies the safe behavior (auto escaping, parameterization, encoding) without requiring the engineer to opt in, and makes the unsafe bypass path named and visible.
SAST, Static Application Security Testing; automated source level scanning for vulnerability patterns, typically run in CI. Catches the escape hatch misuses and injection patterns that slip past structural defaults.
Dependency scanning, Automated checking of third party components for known vulnerabilities, typically run in CI on every pull request. Useful only when high severity findings block the build rather than generate advisory reports.
Secret scanning, Automated detection of credentials and keys in commits, blocking them before they reach the repository. Effective only when configured to block, not warn.
Secret management, Storing credentials and keys in a managed secret store rather than in source or config, so hardcoded secrets become a deploy time failure and rotation happens in one place.
Egress proxy, A network chokepoint through which outbound traffic must pass and which enforces a destination allow list. Makes SSRF structurally hard regardless of application layer bypasses, because the server cannot reach unintended destinations even if the application code is tricked into requesting them.
Threat modeling, A lightweight, up front analysis of a feature's trust boundaries and the controls that must sit on them, done before code is written. Produces a record of what was considered, what was chosen, and what residual risk remains.
Exploitability, How realistically and easily a vulnerability can be exploited in a specific deployment context. Combined with blast radius to prioritize remediation over raw scanner severity labels.
Blast radius, The scope of damage an exploited vulnerability can cause. Used alongside exploitability to rank residual risks: high exploitability no high blast radius demands immediate remediation.
Security theater, Controls that provide reassurance without meaningfully reducing risk. The master identifies and rejects these in favor of structural controls, and explicitly documents the rejection.
Default deny, An authorization posture where access is refused unless explicitly granted, so a forgotten check fails safe. The centralized authorization layer must default to deny; a missing permission declaration must produce a 403, not an open response.

Going deeper.

Read:
Adam Shostack's Threat Modeling: Designing for Security is the canonical long form treatment of the up front analysis this lesson describes. Focus on the STRIDE framework as a structured way to name threat classes against each trust boundary.
The OWASP ASVS (Application Security Verification Standard) is a structured catalog of the verifiable behaviors a secure application should exhibit, useful as a checklist for auditing whether your structural controls are actually in place.
The OWASP Cheat Sheet series has specific, current guidance on each class: the Injection Prevention Cheat Sheet, the XSS Prevention Cheat Sheet, the Access Control Cheat Sheet, and the SSRF Prevention Cheat Sheet are worth reading in full to verify that your structural controls match current recommended practice.

Practice:
Run a threat model on one new feature your team is planning. Time box it to thirty minutes. Produce a trust boundary diagram (even a rough sketch), name the controls on each boundary, and produce the residual risk table from the artifact template in this lesson. Compare what you find doing this before implementation versus what the code review would have caught after.
Audit your current codebase for escape hatch usage: search for raw query calls, dangerouslySetInnerHTML, eval, and equivalent patterns in whatever stack you work in. For each one, ask whether it has a suppression comment with a justification and whether the justification holds up.
Run a SAST tool against a codebase you know. Before looking at the findings, write down the top three vulnerability patterns you expect to see. Compare the prediction to the output. The gap between what you expected and what the scanner found is your personal threat model calibration error.

Bridge, this rung closes the ladder:

You started at Rung 1 naming the flaw classes from the outside. You end here at Rung 10 designing systems where those classes cannot exist. The distance between those two points is the entire discipline: understanding what untrusted input is and where it flows (Rungs 1, 2), learning to spot and kill each class structurally (Rungs 3, 7), developing the eye to read someone else's code for attack paths (Rung 8), building the repertoire of fix patterns and verification habits (Rung 9), and now internalizing all of it as an architectural property rather than a checklist.

The master's characteristic move is to ask, for every feature, not "did we fix the vulnerabilities" but "did we build a system where these vulnerabilities are hard to introduce in the first place?" Security as a designed property, not an afterthought. That is the full ladder.


Part 15. Debug.

OWASP Top 10: Debugging at Staff Level.
The playbook for the moment a vulnerability is suspected or a breach is live, how to triage, localize the fault, corner the classic nightmare bugs, avoid the false trails, and know when to stop root causing and stabilize instead.

"Debugging" in this domain is not stepping through a crash. It is the harder work of diagnosing whether a reported flaw is real, tracing how far an exploit reaches, and deciding, under time pressure, often with an attacker still holding the keyboard, whether to root cause or to slam the door first. The reasoning is the same source to sink data flow analysis you learned in L08, now run in reverse: instead of "could this data reach a sink," you are asking "which source reached which sink, and what did it do when it got there." Keep the attacker's mindset close, you are not debugging your intended behavior, you are debugging what someone made the system do.

How this layer fails.

The characteristic failure modes here are not crashes, most are silent successes, which is what makes them so dangerous. A security bug usually works perfectly for the legitimate user and then quietly works for the attacker too. The taxonomy:
The invisible authorization break. An IDOR or missing function level check from L05 throws no error, logs no anomaly, and returns a clean 200. The request is well formed and authenticated; it is simply asking for something it should not have. Nothing in a normal error dashboard will ever surface it. This is the highest impact and lowest visibility failure in the domain.
The successful injection. A SQL, command, or template injection from L03 that worked leaves the application looking healthy, the query ran, the page rendered. The evidence lives in the database query logs or the shell audit trail, not in the app's own error stream.
The stored payload with a delayed fuse. Stored XSS from L04 fails at view time, not write time. The malicious comment saved cleanly weeks ago; the symptom is a different user's session being hijacked today. Cause and effect are separated by time and by user, which is the signature of the hardest bugs in this playbook.
The trusted network pivot. An SSRF from L06 looks like your server making an ordinary outbound request, because it is. The failure is where it went: the metadata endpoint, an internal admin panel, the loopback interface. The application log shows a fetch; only the egress logs show it was to somewhere it should never reach.
The configuration leak. Misconfiguration from L07 fails by disclosure, not by breaking, a verbose error page hands an attacker a stack trace and internal paths, a permissive CORS policy lets a malicious origin read responses, directory listing exposes files. Everything "works"; it just works for the wrong audience.
The compromised credential. A leaked secret or a reversibly stored password from L07 produces no failure at all until it is used, and when it is used, the request is perfectly authentic, because the attacker holds a real key. There is no bug to trip; there is only legitimate looking access by an illegitimate actor.

The unifying property: in this domain, absence of errors is not evidence of safety. Your normal observability is tuned to catch things that break. These flaws are things that succeed.

The triage sequence.

When a report lands, a pentest finding, a bug bounty, an anomaly, or a full blown "we think we're breached", the first fifteen minutes decide whether you spend the next day informed or flailing. The order matters, and here is why it is this order.
Confirm it is real, and reproduce it. Before anything else, establish that the flaw exists and get a reproduction in hand. A huge fraction of reports are false positives, a scanner's guess, a misread. You cannot prioritize what you cannot reproduce, and a reproduction is also your future regression test (L09). Why first: every downstream decision, severity, rollback, disclosure, depends on the flaw being real, and nothing burns credibility faster than an all hands over a phantom.
Establish blast radius and exploitability. Now ask what the flaw actually reaches. An IDOR on order records is a different fire than an IDOR on payment methods. A reflected XSS behind a login is smaller than a stored one on the homepage. Why second: severity, not chronology, drives everything after this, and the prioritize by exploitability and blast radius judgment from L10 is what tells you whether this is a scheduled fix or a stop the line incident.
Determine if it is being actively exploited. A theoretical flaw and a flaw with attacker traffic in your logs right now are different situations demanding different responses. Why third: active exploitation flips you from "debug then fix" into "mitigate first, debug later", the judgment call at the end of this playbook, and it changes what you must preserve for evidence.
Only now, trace the root cause. With the flaw confirmed, scoped, and its live exploitation status known, run the source to sink analysis backward: which untrusted source reached which sink, and what control was missing on the path. Why last: root causing is the expensive step, and doing it before you know severity and exploitation status means you might be carefully diagnosing a low risk bug while a high risk one burns, or leisurely tracing a flaw an attacker is actively riding.

The discipline that separates staff from mid level here is refusing to jump straight to step 4 because it is the intellectually satisfying part. Confirm, scope, and check for active exploitation first, the root cause is not going anywhere, but your options for containment shrink by the minute if someone is inside.

Localizing the fault.

The domain specific question is: given a confirmed flaw, how do you cut the search space in half? The universal lever is the trust boundary from L02, bisect along the path data travels from untrusted source to dangerous sink.
Bisect the data flow, not the code. Start at the sink (the query that ran, the HTML that rendered, the outbound request that fired) and walk backward toward the source, asking at each boundary "was the data validated or encoded here?" The first boundary where a control should exist but does not is your bug. This is faster than reading forward from the input, because the sink is where the harm is concrete and observable.
Split by identity to localize authorization bugs. For a suspected access control break, the halving move is the two account test: does the flaw reproduce across users, across tenants, across roles? If user A can reach user B's object but not an admin's, you have bounded the missing check to the object ownership layer rather than the role layer. Each comparison halves where the check is absent.
Split by payload location to localize XSS. Does the payload fire from the URL (reflected or DOM), from stored data (stored), or only after client side JavaScript runs (DOM)? Determining which of the three faces from L04 you are looking at immediately tells you whether to hunt in the server's output rendering or in the browser's sink handling, two entirely different halves of the codebase.
Split by interpreter to localize injection. The same "data becomes code" shape from L03 can live in SQL, a shell, a template, or a NoSQL query. Identifying which interpreter misbehaved (from the database logs, the process audit, the render path) cuts you straight to the offending call site.
Use the logs as a bisection oracle. If you instrumented authorization decisions and egress traffic ahead of time (the setup that pays rent move from tools.md), the logs tell you which requests reached which resources, you bisect by timestamp and principal instead of by reading code cold.

The hard bugs.

Every domain has its nightmares. Here are the ones that will eat a week if you fight them the wrong way, and how a staff engineer corners each.

The time and user separated stored payload. Stored XSS whose symptom (a hijacked session) appears far from its cause (a comment saved weeks ago by a different account) is this domain's heisenbug. You cannot reproduce it by repeating the victim's actions, because the trigger is data already sitting in the store. Cornering it: stop trying to reproduce forward from the symptom. Instead, take the malicious output you observed and search the data store for its source record, the payload is persisted somewhere, and finding the row tells you the write path that failed to encode. Work from the artifact back to the write, not from the symptom forward.

The environment dependent leak. The verbose error page, the debug endpoint, the permissive CORS that exists only in production because staging has different config. It is invisible in development and every test passes, which is exactly why it shipped. Cornering it: diff the configuration across environments as a first move, and treat "works in staging" as meaningless for this class, the bug is the config difference. Reproduce against a production parity environment or you will chase a ghost.

The evasion resistant SSRF. You added a blocklist for internal addresses and the attacker walked right through it with DNS rebinding, a redirect to an internal host, or a decimal encoded IP. The bug looks fixed and is not. Cornering it: stop enumerating evasions, that game is unwinnable, as L06 warns. Confirm the failure by checking whether you validate the resolved IP at fetch time versus the string at check time, and whether you re validate across redirects. If you are validating the string, every evasion is a symptom of the same root cause, and you are debugging the wrong layer.

The "it's not exploitable" injection that is. A parameter you believed was safe because it is an integer, or behind authentication, or "only internal," turns out injectable through a path you did not model. Cornering it: trust the data flow, not your assumptions about who can reach the input. Trace whether the value is parameterized at the sink (L03); if it is concatenated, it is injectable regardless of your beliefs about the caller. The bug hides behind "but nobody could send that," which the attacker's mindset from L02 exists specifically to demolish.

The credential compromise with no bug to find. A breach where every malicious request is perfectly authentic because the attacker holds a real, leaked key. You will exhaust yourself looking for a code flaw that does not exist. Cornering it: when the access is authentic but the behavior is anomalous, stop hunting for a vulnerability and start hunting for a leaked credential, scan history for secrets, check for a stored plaintext or reversibly hashed password store from L07, and treat the key as compromised. The fix is rotation, not a patch.

False trails.

Some symptoms in this domain reliably point people at the wrong cause. Recognizing them saves hours.
"The scanner says critical, so it's critical." SAST and SCA severity labels are context free. A "critical" CVE in an unreachable transitive dependency outranks nothing; a "medium" on your request path may be the real fire. Chasing the loudest label instead of the actual exploitability is the most common misallocation of an entire security response day.
"We hid the button / obscured the ID, so it's handled." When an access control bug is reported, the reflex is to point at the UI that "already prevents" it. But the UI is not a control (L05); the attacker calls the API directly. Time spent verifying that the link is hidden is time spent on a non fix.
"It's escaped, so XSS is impossible." Output that is escaped for the wrong context, HTML escaped but dropped into a JavaScript string or a URL, is still exploitable. A reviewer who sees an escape function and stops has followed a false trail; the question is whether it is the contextually correct encoding from L04.
"The WAF would catch it." A web application firewall blocking the textbook payload creates false confidence. WAFs are bypassable and are a compensating control, not a fix. "The WAF stops it" is not a reason to leave the underlying injection unpatched, it is a reason the patch feels less urgent than it is.
"No errors in the logs, so we're clean." The defining trap of this domain, restated: these flaws succeed silently. An empty error dashboard after a suspected breach is not exoneration; it may mean your logging never captured the thing that mattered, which is why the authorization and egress instrumentation had to exist before the incident.
"The pentest was clean last quarter." A point in time test covers the paths the tester walked, at the code that existed then. Every diff since is unexamined. Treating a past clean report as current safety is a false trail with a calendar attached.

When to stop debugging.

The hardest staff judgment in this domain is knowing when root causing is the wrong use of the next hour. The rule: if the flaw is being actively exploited, or the blast radius is severe and expanding, you mitigate first and diagnose later. A live IDOR leaking customer data does not wait for you to write the elegant centralized fix, you take the endpoint down, or feature flag it off, or drop in a blunt ownership check that is ugly but closes the door, then you go find the proper structural remediation from L09. Stabilize the bleeding before you diagnose the wound.

The signals that it is time to stop root causing and stabilize:
Attacker traffic is present in your logs now, every minute of diagnosis is a minute of active loss.
The blast radius touches credentials, payment data, or PII, where the cost of continued exposure dwarfs the cost of a crude mitigation.
You do not yet understand the root cause, but you do understand how to cut off the attacker's access (kill the endpoint, rotate the leaked key, block the origin). Containment does not require diagnosis.

But mitigating is not the same as destroying the crime scene, and this is where discipline matters most. Preserve evidence while you stabilize:
Snapshot the logs before they roll off. Authorization events, egress traffic, request traces, copy them somewhere durable before your mitigation or a log retention window erases the record of what happened. You will need them for scope determination and disclosure.
Prefer disabling over deleting. Feature flag the vulnerable path off rather than ripping the code out; the vulnerable code is evidence of how the breach worked, and you will want it intact for the post incident root cause.
Rotate compromised credentials immediately, but record what was exposed first. Rotation cuts off access; the record of which key leaked and what it could reach is what tells you the true blast radius.
Do not tip off a sophisticated attacker prematurely if you are still scoping, but never let evidence preservation become an excuse to leave an active leak open. The bias, when data is actively leaving, is always toward closing the door.

The mark of a staff engineer in an incident is refusing to conflate two questions that feel like one under pressure: "how do I make this stop" and "why did this happen." Answer the first with mitigation and the second with diagnosis, in that order, and never let the satisfying pull of the second delay the first while data walks out the door. The root cause will still be there in an hour. The exposed records will not wait.

See also.
Tools, the instrument panel you triage and localize with
Concepts ladder, the ten flaw classes and their canonical fixes
Incident response, the broader breach handling process this plugs into
Security testing, proactively finding these flaws before an incident
Defense in depth, the layered controls that shrink blast radius when a bug slips through


Part 16. Tools.

OWASP Top 10: Tools.
The staff engineer's instrument panel for finding, proving, and killing the vulnerability classes, the scanners, proxies, and analyzers that turn "this feels unsafe" into "here is the source, the sink, and the missing control."

Security tooling has a trap built into it: every instrument here can produce a green checkmark that means nothing and a wall of red that means less. The tools do not find vulnerabilities, they find candidates. The judgment of the attacker's mindset is what turns a candidate into a confirmed bug or dismisses it as noise. Read this panel as leverage on your own reasoning, never as a replacement for it. The moment you start shipping because the scanner was quiet, you have handed your threat model to a pattern matcher that has never seen your business logic.

The toolbox at a glance.

The last row is the one juniors skip and staff engineers treat as non negotiable. A written test that exploits the bug against the old code and fails against the new code is the only instrument on this panel that answers "is it fixed" rather than "does it look fixed."

Core tools, deeply.

Static analysis (semgrep, CodeQL).

What it is. A SAST tool reads your source without running it and traces data flow, CodeQL by treating the codebase as a database you write queries against, semgrep by matching syntactic plus dataflow patterns you can author in a few lines. Both are trying to do by machine exactly what you do by eye in L08: follow a source to a sink and check whether a control sits on the path.

How a staff engineer actually uses it. Not by running the default ruleset and triaging the firehose, that path leads to alert fatigue and a disabled check within a quarter. The staff move is to write rules for your own footguns. When you find an IDOR because someone called the raw data access method instead of the ownership checked wrapper, you do not just fix that instance; you write a semgrep rule that flags every future call to the raw method outside the authorization layer. The tool becomes the institutional memory of "we got burned by this exact shape before," which is how you get the class elimination of L10 enforced in CI instead of living in a wiki nobody reads.

One power move. Author a project specific rule the first time a vulnerability class bites you, and make it a blocking CI check, not an advisory one. A rule that warns is a rule people learn to scroll past; a rule that fails the build is a rule that changes behavior. The unsafe path becomes the one an engineer has to fight the tooling to take.

Its blind spot. SAST cannot see intent or authorization semantics. It knows is a sink, but it has no idea whether is supposed to check ownership, that is a business rule living in your head, not the syntax. Broken access control, the highest impact class in L05, is precisely where SAST is weakest, because "may this principal touch this object" is invisible to a pattern matcher. It also cannot follow flows across service boundaries or through a message queue. Treat a clean SAST run as "no known shape injection sinks were left dangling," never as "this code is safe."

Intercepting proxy / DAST (Burp Suite, OWASP ZAP).

What it is. A proxy that sits between a browser and the server so you can watch, pause, and rewrite every request and response. Burp is the commercial standard; ZAP is the OWASP open source equivalent. This is the attacker's mindset from L02 made physical: it lets you edit the "suggestions", hidden fields, disabled buttons, dropdowns with three options, that the client was only pretending to enforce.

How a staff engineer actually uses it. The tutorial teaches you to run the automated scanner. The real value is manual tampering. You log in as a low privilege user, capture a request, and change the object ID, the role field, the tenant identifier, the price, then watch what the server does. This is how you find the IDOR and mass assignment bugs of L05 that no automated tool reliably catches, because the exploit is "a valid request from a valid user asking for something they shouldn't have." You are testing authorization, and authorization only reveals itself when a legitimately authenticated actor reaches for someone else's resource.

One power move. Capture the same action performed by two different users and diff the requests, then replay user A's request carrying user B's session, or user B's object ID under user A's session. If it succeeds, you have a confirmed access control break with a reproduction already in hand. The two account diff is the single highest yield manual technique in this entire domain.

Its blind spot. A proxy only exercises the paths you drive it down. It has no map of your code, so it cannot tell you about the vulnerable endpoint you forgot exists, the admin route nobody linked, or the flaw behind a feature flag. DAST sees the front door you walk through, not the whole attack surface, pair it with the code level view of SAST, and enumerate endpoints from the route table, not from clicking around.

Software composition analysis (Snyk, Dependabot, Trivy).

What it is. A scanner that reads your lockfiles and manifests, resolves the exact dependency versions, and cross references them against known vulnerability databases. This is the "unpatched components" and "known vulnerable library" corner of the misconfiguration cluster in L07, and it is where a huge share of real breaches actually originate, you did not write the bug, you imported it.

How a staff engineer actually uses it. By ruthlessly triaging on reachability and exploitability, not on the CVSS number the tool prints. A critical CVE in a transitive dependency whose vulnerable function your code never calls ranks below a medium CVE in a library sitting on your request path. The staff skill is refusing to let severity labels set your priority, the same prioritize by real exploitability judgment the master applies in L10. You also wire it to open pull requests automatically for patch bumps so the low risk churn handles itself and your attention goes to the upgrades that carry breaking changes.

One power move. Gate the build on new vulnerabilities introduced by a diff, not on the total count. A repo with a stubborn backlog of unpatched transitive CVEs will make a "fail on any vulnerability" gate useless within a week, everyone learns to override it. "This PR introduced a new vulnerable dependency" is a signal people will actually respect, because it points at a decision someone just made.

Its blind spot. SCA only knows about disclosed vulnerabilities with a CVE. A zero day, or a bug in your own first party code, is invisible to it. It also frequently cannot tell whether the vulnerable code path is reachable from your application, which is why it over reports and trains people to ignore it if you let raw counts drive the gate.

Secret scanners (gitleaks, trufflehog, platform push protection).

What it is. Pattern and entropy scanners that look for credentials, API keys, tokens, private keys, connection strings, in source, config, and git history. This targets the hardcoded secret failure of L07, which is quietly one of the most common real world credential compromise vectors.

How a staff engineer actually uses it. In two layers: a pre commit hook that stops the secret from ever being committed locally, and a server side push protection gate that catches what slips past the hook. The critical understanding is that once a secret reaches a shared branch, deleting it in a later commit does nothing, it lives in the history forever and must be treated as compromised and rotated. So the staff response to a hit is never "remove the line"; it is "rotate the credential, then scrub the history." Prevention at the pre commit boundary is worth far more than detection after the fact.

One power move. Scan the entire history, not just the current tree, when you onboard a repo or inherit a service. Secrets committed years ago and "removed" are still sitting in old commits, and an attacker who clones the repo gets all of them. Finding and rotating those is a high value afternoon.

Its blind spot. Secret scanners work on shape and entropy, so they miss credentials that do not look like credentials, a password that reads like an English word, a custom token format the ruleset does not know. They also cannot tell a live secret from a dead placeholder, so expect false positives on example configs and test fixtures.

CSP Evaluator and browser DevTools.

What it is. The CSP Evaluator is a checker that reads a Content Security Policy and tells you where it is toothless; DevTools shows you which resources loaded, which the policy blocked, and every violation report. Together they are the instrument for the second layer of XSS defense in L04.

How a staff engineer actually uses it. To answer one honest question: if a script injection got through, would this policy actually stop it? A policy studded with answers "no", it is theater. You use the evaluator to catch exactly that self defeating directive, then use DevTools' violation reports (and a report only rollout) to tighten the policy against real traffic without breaking legitimate resources. The staff framing, straight from L04, is that CSP is a blast radius reducer layered on top of contextual output encoding, never a substitute for it.

One power move. Deploy the policy in report only mode first and collect violations from production traffic before you enforce. This tells you what would break before it breaks for users, turning a risky big bang tightening into a data driven one.

Its blind spot. CSP does nothing about the primary XSS bug, an app that reflects unescaped input is still injectable; CSP just hopes to stop the payload from executing. And it is silent on data exfiltration that stays within policy, and on the DOM XSS sinks that never touch a script tag. A green CSP report is a statement about blast radius, not about whether you have an injection.

sqlmap and the exploit test.

What it is. sqlmap is an automated SQL injection confirmation and exploitation tool: point it at a parameter you already suspect and it will determine whether it is injectable and how far the hole goes. The exploit test is the humbler, more important instrument, a test in your own suite that performs the attack.

How a staff engineer actually uses them. sqlmap is for proof and impact assessment, not discovery, you use it to convert "this concatenated query from L03 looks vulnerable" into "here is confirmed data extraction," which is what turns a hand waved review comment into a bug nobody can dismiss. (Run it only against systems you are authorized to test.) The exploit test is the backbone of remediation from L09: write the request that does inject the fragment, does read another user's order, does reach the internal URL; confirm it succeeds against the vulnerable code, apply the fix, and watch the same test fail to exploit. Now you own a regression guard.

One power move. Keep every confirmed exploit as a permanent test in the suite. Each becomes a tripwire that will scream if a future refactor reopens the hole, the difference between "we fixed it once" and "it cannot come back silently."

Their blind spot. sqlmap confirms injection you already suspect; it is not a code auditor and will not find the injectable parameter you never pointed it at. And a test only guards the exact exploit you thought to write, it proves the specific hole is closed, not that a sibling variant does not exist.

Choosing under pressure.

A pull request needs a security sign off, now. Read the diff yourself first with the source to sink lens of L08, that is the tool that catches the authorization bugs the scanners miss. Let SAST run in parallel to catch the mechanical injection/XSS sinks you might skim past. SCA tells you if the PR pulled in a vulnerable dependency. Reach for a proxy only if the change touches a URL fetch or an object access path you want to actually tamper with.

A pentest or bug bounty just reported "IDOR on the orders endpoint." Skip the scanners entirely, this is authorization, their weakest ground. Open the intercepting proxy, get two accounts, and run the two account diff and replay. Confirm it, capture the request, and that capture becomes your exploit test.

A dependency CVE alert just fired. Do not panic patch. Ask SCA (and your own reading) whether the vulnerable code path is reachable from your app. If it is on a request path, prioritize it; if it is a transitive dependency you never invoke, schedule it. Severity label is an input, not the decision.

"Is this parameter injectable?" Read the code first, is the query parameterized as in L03? If the source shows concatenation, you likely already have your answer and your fix. Use sqlmap on an authorized instance only when you need to prove impact to move a skeptical team, not to discover what the code already told you.

Setup that pays rent.

The staff move is temporal: the incident is not the time to add logging, and the breach is not the time to discover you cannot answer "who accessed this record." Instrument before you need it.
Wire SAST, SCA, and secret scanning into CI as gates from day one, blocking on new findings, advisory on the backlog. Retrofitting a security gate onto a mature repo with a giant finding backlog is painful precisely because the noise trains everyone to ignore it. Start clean and it stays clean.
Make authorization decisions loggable. The centralized default deny authorization layer from L05 should emit a structured event on every deny and every sensitive allow, principal, action, resource. When someone later asks "did an attacker walk our order IDs," this is the difference between an answer and a shrug. You cannot add this log after the enumeration already happened.
Turn on CSP in report only mode early, even before you plan to enforce, so you are collecting violation data from real traffic. When you finally tighten it, you tighten against evidence instead of guesses.
Stand up secret rotation before the leak. Know, for every credential class, how you would rotate it, because a secret scanner hit is worthless if "rotate the database password" is a two day fire drill nobody has rehearsed. The capability to rotate fast is what makes detection actionable.
Keep an endpoint inventory the proxy and reviewers can work from. DAST and manual testing only cover the routes you know about; a generated route table means the forgotten admin endpoint gets tested instead of found by an attacker.

Every one of these moves the control from "we'll deal with it during the incident" to "the platform already handled it," which is the same secure by default philosophy the master applies to vulnerabilities themselves in L10. The instrument panel is only as good as the wiring you did before the alarm went off.

See also.
Debugging at Staff Level, diagnosing a suspected or confirmed vulnerability once the tools have flagged it
Concepts ladder, the ten rung route from naming the flaws to designing them out
Security testing, the discipline of testing for these flaws systematically
Threat modeling, finding the trust boundaries before the code is written
Code review, the review craft the source to sink read plugs into


Part 17. Dictionary.

OWASP Top 10 in Practice, Shipping the Fix, Dictionary.

Every term used across the ten lessons, defined in plain English. Use this as a quick reference when a word in a lesson stops you cold.
Allow list validation: Defining the permitted set of inputs or destinations and rejecting everything else; stronger than blocklisting because it fails closed against novel evasions. A blocklist tries to enumerate bad inputs; an allow list enumerates the good ones, a much smaller, more stable set.
Attack surface: The total set of points where an attacker can attempt to interact with or supply data to a system. Every endpoint, form field, header, file upload, webhook, and third party integration is part of the attack surface; reducing it is one of the highest leverage security improvements.
Authentication: Verifying who a principal is, proving identity. Login with a password or token is authentication. It is a prerequisite for authorization but entirely distinct from it; a system can authenticate someone perfectly and still let them do things they should not be able to do.
Authorization: Determining what an authenticated principal is permitted to do or access. The governing question is "may this principal perform this action on this resource?" Authorization must be enforced server side on every request, not just in the UI.
Auto escaping: A framework default that encodes interpolated values for the output context automatically, neutralizing most XSS unless a developer explicitly uses an escape hatch. Auto escaping templates (like Jinja2 with autoescape on, or React's JSX) eliminate whole swaths of XSS by making the safe path the default path.
Blast radius: The scope of damage an exploited vulnerability can cause. A flaw that exposes one user's avatar has a small blast radius; a flaw that dumps the entire users table has a large one. Blast radius is weighed alongside exploitability when prioritizing which findings to fix first.
Blocklist: A list of disallowed inputs or destinations; weaker than allow listing because attackers route around it using alternative encodings, DNS rebinding, redirects, or edge cases the list author did not anticipate. Blocklists are useful as a compensating layer but should not be the primary control.
Broken access control: A flaw where a user can perform an action or read data they should not be permitted to access. OWASP consistently ranks this as the highest impact category because it covers both horizontal privilege (accessing another user's data) and vertical privilege (escalating to admin), and it is easy to introduce by forgetting a single check.
Centralized authorization: Routing every request through one authorization layer that defaults to deny, rather than scattering individual checks throughout the codebase. Centralizing authorization means a forgotten check fails safe instead of silently granting access.
Client side validation: Checks performed in the browser for user experience, form field constraints, required fields, format hints. These are advisory only; since the attacker controls the HTTP request, they can bypass or skip client side validation entirely. Server side validation is always required.
Cloud metadata endpoint: An internal HTTP address that cloud instances query for configuration, instance identity, and often short lived credentials. The canonical example is the AWS Instance Metadata Service at 169.254.169.254. It is a frequent SSRF target because it is reachable from the server but not from the public internet.
Command injection: An injection variant where untrusted data becomes part of a shell command, letting an attacker run arbitrary OS commands. Avoided structurally by passing arguments as arrays to an exec call rather than concatenating a shell string, so a shell interpreter is never invoked.
Compensating control: A control that assumes a vulnerability may still exist and limits the damage if it is exploited, for example, CSP, a WAF, or an egress proxy, rather than eliminating the vulnerability by construction. Compensating controls are a necessary layer of defense in depth but should never substitute for structural fixes.
Content Security Policy (CSP): A response header that instructs browsers to restrict where scripts, styles, images, and other resources may be loaded from. CSP is a compensating layer that reduces XSS blast radius, it does not substitute for contextual output encoding, and its protection is largely negated by the unsafe inline keyword.
Contextual output encoding: Encoding untrusted data according to the exact output context in which it will be rendered, HTML body, HTML attribute, JavaScript string, URL parameter, CSS value. It is the primary structural fix for XSS; each context requires different encoding rules, and mixing them up leaves gaps.
CORS (Cross Origin Resource Sharing): Browser rules that govern which origins may read cross origin responses. A misconfigured CORS policy, particularly one that reflects any origin on a credentialed request, can let an attacker's site read authenticated responses as if it were the legitimate origin.
Cryptographic failure: Mishandling of secrets or cryptographic primitives. The category includes storing passwords in plaintext or with reversible/fast hashing, hardcoding keys in source, using deprecated algorithms (MD5, SHA 1 for integrity, DES), and using non cryptographic randomness for security sensitive values.
CSPRNG (Cryptographically Secure Pseudo Random Number Generator): The category of randomness required for tokens, keys, nonces, and other security sensitive values. Platform APIs like os.urandom, crypto.randomBytes, or java.security.SecureRandom provide CSPRNG output; and similar do not.
Data flow analysis: Tracing how data moves from sources (where it enters the system) to sinks (where it is used dangerously) to determine whether untrusted data can reach a dangerous operation unguarded. It is the core mental model for both security review and automated SAST tools.
Data only format: A serialization format such as JSON or MessagePack that produces plain data structures rather than live objects, eliminating the code execution risk of native object deserialization. Data only formats are still not automatically safe, schema validation is required to reject unexpected shapes.
Default deny: An authorization posture where access is refused unless it is explicitly granted. Under default deny, a missing check fails safe; under default allow, a missing check silently grants access. Default deny is a structural property of a well designed authorization layer.
Defense in depth: Layering controls of different kinds so that a single bypass does not equal full compromise. A structural core (parameterization, output encoding, centralized authorization) plus compensating layers (CSP, egress proxy, rate limiting) together raise the cost of a successful attack far above any single control.
Dependency scanning: Automated checking of third party libraries and components against databases of known vulnerabilities. Typically run in CI as a gate that fails the build when a component with a critical or high severity CVE is introduced.
DNS rebinding: An SSRF evasion technique where an attacker controls a hostname that resolves to a benign IP address at validation time and an internal IP address when the actual fetch occurs. Defeating it requires resolving the hostname to an IP and validating the IP, not the hostname, before making the request.
DOM based XSS: XSS that occurs entirely in the browser when client side JavaScript reads attacker controlled data from a source (URL fragment, document.referrer, postMessage) and writes it to a dangerous sink (innerHTML, document.write, eval). Because the payload never reaches the server, server side output encoding does not help; the fix is in the JavaScript itself.
Egress proxy: A network chokepoint through which all outbound HTTP(S) traffic must pass and which enforces an allow list of permitted destinations. An egress proxy makes SSRF structurally hard regardless of application layer bypasses because even a successful injection cannot reach an unlisted target.
Escape hatch: A framework API that deliberately bypasses its default safety mechanism, for example, React's dangerouslySetInnerHTML, Angular's bypassSecurityTrustHtml, or a template's filter. Escape hatches are the most common hiding place for XSS vulnerabilities in frameworks that otherwise auto escape.
Escaping: Transforming special characters so that an interpreter treats them as literal data rather than syntax. Useful as a secondary layer of defense, but weaker than parameterization (for SQL) or contextual encoding (for HTML) as a primary fix because the escape rules must be applied exactly right in every context.
Exploit test: A test that reproduces an attack against the vulnerable code path (the test passes, demonstrating exploitability), then fails to exploit the code once the fix is applied. An exploit test is the proof that a fix actually closes the vulnerability rather than merely obscuring it.
Exploitability: How realistically and easily a vulnerability can be exploited in practice, considering authentication required, network position, and available tooling. Prioritization multiplies exploitability by blast radius rather than relying on scanner severity scores alone.
Function level access control: Authorization enforced on whether a principal may invoke a particular operation or endpoint, as opposed to object level authorization on which specific resources they may act on. Missing function level checks let regular users call privileged admin endpoints.
Gadget chain: A sequence of classes already present on the application's classpath or module path that, when a crafted serialized object is deserialized, executes a dangerous sequence of method calls leading to code execution, file writes, or other impact. Gadget chains are the mechanism behind most insecure deserialization RCE exploits.
Guardrail: A platform or pipeline level mechanism that enforces a safe practice automatically, a linter rule, a CI scanner gate, a secret scanning pre receive hook, rather than relying on engineers to remember to apply it case by case. Guardrails scale security beyond what code review alone can cover.
Horizontal vs. vertical privilege: Horizontal privilege escalation means accessing another user's data at the same privilege level (reading a different user's messages). Vertical privilege escalation means gaining a higher privilege level than your own (a regular user calling an admin endpoint). Both are forms of broken access control.
IDOR (Insecure Direct Object Reference): A broken access control pattern where the application exposes an object identifier in a URL or request body and acts on the referenced object without verifying that the requester is authorized to access it. The fix is an explicit ownership or permission check server side before any action is taken.
Injection: A class of flaws where untrusted data changes the meaning or structure of a command sent to an interpreter, SQL, shell, NoSQL, template engine, LDAP, XML. Injection is possible whenever user supplied values are concatenated into a command or query string rather than passed as separate, typed parameters.
Insecure deserialization: Deserializing attacker controlled bytes using a native object serialization format (Java serialization, Python pickle, PHP unserialize). Because these formats can instantiate arbitrary classes and invoke methods during deserialization, crafted payloads can trigger gadget chains leading to remote code execution.
Loopback: The local host network interface, addressed as or. Services that bind only to loopback (databases, cache servers, internal APIs) are often assumed safe from external traffic, making loopback a prized SSRF target, since a successful SSRF makes the server issue a loopback request on the attacker's behalf.
Mass assignment: A pattern where a request body is deserialized and bound directly onto a model object, allowing an attacker to set fields that were never intended to be user controlled, such as an is admin flag. Fixed by declaring an explicit allow list of fields that may be bound from request data.
NoSQL injection: Injection into a NoSQL query where the request body is deserialized into a query object, letting an attacker inject query operators ($where, $gt, $ne) rather than supply plain string values. The structural fix is schema validation that rejects unexpected types and operators before the value reaches the query.
ORM (Object Relational Mapper): A library that maps database rows to objects and parameterizes queries by default. ORMs reduce SQL injection risk but reintroduce it through raw query escape hatches, string fragment interpolation, and query builder APIs that accept unsanitized input directly.
OWASP Top 10: A periodically revised community list of the most impactful web application security risk categories, maintained by the Open Web Application Security Project. It is a qualitative map for prioritizing security effort, not a fixed ranked list, the categories shift between editions as the threat landscape evolves.
Parameterized query: A query where the SQL template and the data values travel on completely separate channels to the database driver, which binds them after the query structure has been compiled. Because user input is never parsed as SQL syntax, SQL injection is impossible by construction. Also called a prepared statement.
Password hashing function: A function from the dedicated category designed for storing passwords, bcrypt, Argon2, scrypt, PBKDF2, characterized by being deliberately slow and incorporating a salt. Fast general purpose hashing functions (SHA 256, MD5) are unsafe for password storage because they can be evaluated billions of times per second on commodity hardware.
Path traversal: Using crafted path segments, typically sequences, in user supplied input to escape an intended directory and read or write files elsewhere on the filesystem. Fixed by resolving the final path and verifying it falls within the intended root before any file operation.
Prepared statement: The database side mechanism underlying parameterized queries: the database compiles the query structure once and receives values as separate bind parameters at execution time. The terms "parameterized query" and "prepared statement" are often used interchangeably.
Principal: The authenticated identity, a user account, service account, or API key, on whose behalf a request is made. Authorization decisions are made against the principal; the principal is determined during authentication.
Redirect: An HTTP response instructing the client to follow a different URL. In SSRF contexts, an attacker controlled server can respond with a redirect pointing to an internal target, causing a fetcher that follows redirects to reach destinations that would have been blocked by an initial URL check.
Reflected XSS: XSS where the malicious payload is included in the request and echoed back in the immediate response, for example, an unescaped search term printed on the results page. The attacker tricks a victim into clicking a crafted link; the payload executes in the victim's browser session.
Remediation: The fix applied to close a vulnerability. Remediations are classified as structural (eliminating the vulnerability class by construction) or compensating (reducing risk and blast radius while the vulnerability may still exist). Expert remediation names the residual risk after each control is applied.
Remote code execution (RCE): An outcome where an attacker causes arbitrary code to execute on the server. RCE is a possible consequence of insecure deserialization, server side template injection, and some command injection vulnerabilities. It typically represents the worst plausible outcome short of physical access.
Residual risk: The risk that remains after a control is applied. A CSP header reduces XSS blast radius but does not eliminate the underlying injection; naming that residual risk honestly distinguishes expert remediation from security theater.
Salt: Unique random data generated per password and combined with it before hashing. Because salts are unique, identical passwords produce different hashes, defeating precomputed lookup tables (rainbow tables) and ensuring that cracking one hash does not crack others sharing the same password.
Sanitization: Transforming untrusted markup by parsing it and keeping only a vetted allow list of safe tags and attributes. Used when the application must accept and render some HTML, for example, a rich text editor, and distinct from encoding, which escapes all markup rather than keeping a safe subset.
SAST (Static Application Security Testing): Automated scanning of source code for patterns associated with vulnerability classes, unparameterized queries, dangerous sinks, known weak crypto calls. Run in CI as a guardrail; surfaces broad coverage but produces false positives that require human triage.
Schema validation: Verifying that parsed data conforms to an expected structure, required fields, and acceptable types before the application uses it. Pairs with data only serialization formats to make deserialization safer; rejects unexpected keys and type mismatches before they reach business logic.
Second order flow: A data flow pattern where untrusted input is stored (apparently safely) at one point and then retrieved and used unsafely in a completely different operation later. Second order flows are commonly missed in security review because the entry point and the dangerous sink are in different code paths.
Secret management: Storing credentials, API keys, and cryptographic keys in a dedicated secret store (a secrets manager or environment injected value) rather than in source code or configuration files. Hardcoded secrets in source are a particularly high blast radius cryptographic failure because they are often committed to version control.
Secret scanning: Automated detection of credential patterns, API keys, private keys, connection strings, in commits or diffs, blocking them before they reach the repository. Run as a pre receive hook or CI step; neutralizes a common source of hardcoded secret exposure.
Secure by default: A design principle where the safe behavior is the default and the unsafe path requires conspicuous, flagged effort. Auto escaping templates, parameterized query APIs, and default deny authorization are all examples of secure by default design.
Security headers: HTTP response headers that instruct browsers to enforce protective behavior, CSP. Missing security headers is one of the most common misconfiguration findings; adding them is low effort and meaningfully reduces attack surface.
Security misconfiguration: A vulnerability class arising from insecure settings rather than flawed application logic: default credentials left in place, verbose error messages exposing stack traces, directory listing enabled, permissive CORS policies, debug mode active in production, or unpatched components.
Security review: A code review focused on tracing untrusted data from its sources to every sink, and confirming that a control guards each dangerous path. A security review comment names the vulnerability class, the concrete exploit path, and the structural fix, not just flags a file as suspicious.
Security theater: Controls that provide reassurance or compliance optics without meaningfully reducing the risk of exploitation. A master level practitioner recognizes and rejects security theater in favor of structural controls that change what an attacker can actually accomplish.
Server side request forgery (SSRF): A vulnerability where an attacker coerces the server into making HTTP (or other protocol) requests to attacker chosen destinations. Because the request originates from the server's trusted network position, it can reach internal services, cloud metadata endpoints, and other targets inaccessible from the public internet.
Server side template injection: Injection where attacker controlled input is evaluated by a server side template engine (Jinja2, Twig, Freemarker) rather than rendered as literal text, potentially leading to arbitrary code execution on the server. Distinct from reflected XSS: the execution happens on the server, not in the browser.
Server side validation: Authoritative re verification of all security relevant properties on the server, independent of any client side checks. Because the attacker controls the HTTP request and can bypass client side validation entirely, server side validation is always required for anything that matters.
Sink: A dangerous operation where untrusted data could cause harm, SQL query execution, HTML rendering, shell command construction, deserialization, file path construction, outbound URL fetch, or HTTP redirect. Source to sink analysis identifies every path where untrusted data reaches a sink without an intervening control.
Source: A place where untrusted data enters the system, URL query parameters, request bodies, headers, cookies, uploaded files, webhook payloads, responses from external services, and previously stored user supplied data. Any data the server did not produce itself is a source.
SQL injection: Injection into a SQL interpreter, classically achieved by concatenating user input into a query string so that the input is parsed as SQL syntax. The structural fix is parameterized queries; the problem is impossible when query structure and data values are on separate channels.
Stored XSS: XSS where the malicious payload is persisted server side, in a database, comment, profile field, and executes in the browser of every user who subsequently views the affected content. Typically higher impact than reflected XSS because it does not require tricking each victim into clicking a crafted link.
Structural control: A control that makes a vulnerability impossible by construction, parameterization prevents SQL injection, contextual encoding prevents XSS, centralized default deny authorization prevents broken access control, egress allow listing prevents SSRF. Structural controls are always preferred over compensating controls as the primary fix.
Taint: A conceptual label applied to data indicating it originates from an untrusted source. Tracing tainted data through a codebase to every sink, and verifying a control sanitizes or encodes it before it arrives, is the operational definition of a source to sink security review.
Threat modeling: A lightweight up front analysis of a feature's trust boundaries, data flows, and principals, identifying the controls that must sit on each boundary before implementation begins. Doing threat modeling before code is written prevents vulnerabilities by design rather than patching them after the fact.
TOCTOU (Time of check to time of use): A class of race condition where a value is validated at one moment and then used at a later moment, and the value can differ between the two. DNS rebinding is the canonical TOCTOU in SSRF: the hostname resolves safely at check time and internally at fetch time.
Trust boundary: The seam where data or a request crosses from an untrusted context into a trusted one, the network edge, an API boundary, a process boundary, or a privilege level. Every trust boundary crossing requires a control; missing a control at a boundary is the root cause of most injection and access control vulnerabilities.
Unsafe inline: A CSP or source keyword that permits inline scripts and styles to execute. Its presence largely negates CSP's XSS protection, because it allows inline event handlers and blocks, the most common XSS payload vehicles, to run regardless of other policy restrictions.
Untrusted input: Any data the server did not produce itself. This includes query strings, URL path segments, headers, cookies, request bodies, uploaded files, webhook payloads, and data retrieved from external services. The defining rule of web security is that untrusted input must never be used unsafely at a sink.
Work factor: A tunable cost parameter in a password hashing function (the iteration count in bcrypt's cost parameter, the memory and time parameters in Argon2) that deliberately increases the time required to compute a single hash. Work factor is raised over time as hardware becomes faster, keeping brute force attacks expensive.
XSS (Cross site scripting): Injection of attacker controlled script that executes in another user's browser session, giving the attacker access to that session's cookies, storage, and DOM. XSS comes in three forms, stored (persisted server side), reflected (echoed in the immediate response), and DOM based (executed entirely client side by JavaScript), each requiring a different fix.
