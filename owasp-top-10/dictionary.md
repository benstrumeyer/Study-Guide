# OWASP Top 10 in Practice — Shipping the Fix — Dictionary

Every term used across the ten lessons, defined in plain English. Use this as a quick reference when a word in a lesson stops you cold.

---

- **Allow-list validation**: Defining the permitted set of inputs or destinations and rejecting everything else; stronger than blocklisting because it fails closed against novel evasions. A blocklist tries to enumerate bad inputs; an allow-list enumerates the good ones — a much smaller, more stable set.

- **Attack surface**: The total set of points where an attacker can attempt to interact with or supply data to a system. Every endpoint, form field, header, file upload, webhook, and third-party integration is part of the attack surface; reducing it is one of the highest-leverage security improvements.

- **Authentication**: Verifying who a principal is — proving identity. Login with a password or token is authentication. It is a prerequisite for authorization but entirely distinct from it; a system can authenticate someone perfectly and still let them do things they should not be able to do.

- **Authorization**: Determining what an authenticated principal is permitted to do or access. The governing question is "may this principal perform this action on this resource?" Authorization must be enforced server-side on every request, not just in the UI.

- **Auto-escaping**: A framework default that encodes interpolated values for the output context automatically, neutralizing most XSS unless a developer explicitly uses an escape hatch. Auto-escaping templates (like Jinja2 with autoescape on, or React's JSX) eliminate whole swaths of XSS by making the safe path the default path.

- **Blast radius**: The scope of damage an exploited vulnerability can cause. A flaw that exposes one user's avatar has a small blast radius; a flaw that dumps the entire users table has a large one. Blast radius is weighed alongside exploitability when prioritizing which findings to fix first.

- **Blocklist**: A list of disallowed inputs or destinations; weaker than allow-listing because attackers route around it using alternative encodings, DNS rebinding, redirects, or edge cases the list author did not anticipate. Blocklists are useful as a compensating layer but should not be the primary control.

- **Broken access control**: A flaw where a user can perform an action or read data they should not be permitted to access. OWASP consistently ranks this as the highest-impact category because it covers both horizontal privilege (accessing another user's data) and vertical privilege (escalating to admin), and it is easy to introduce by forgetting a single check.

- **Centralized authorization**: Routing every request through one authorization layer that defaults to deny, rather than scattering individual checks throughout the codebase. Centralizing authorization means a forgotten check fails safe instead of silently granting access.

- **Client-side validation**: Checks performed in the browser for user experience — form field constraints, required fields, format hints. These are advisory only; since the attacker controls the HTTP request, they can bypass or skip client-side validation entirely. Server-side validation is always required.

- **Cloud metadata endpoint**: An internal HTTP address that cloud instances query for configuration, instance identity, and often short-lived credentials. The canonical example is the AWS Instance Metadata Service at 169.254.169.254. It is a frequent SSRF target because it is reachable from the server but not from the public internet.

- **Command injection**: An injection variant where untrusted data becomes part of a shell command, letting an attacker run arbitrary OS commands. Avoided structurally by passing arguments as arrays to an exec call rather than concatenating a shell string, so a shell interpreter is never invoked.

- **Compensating control**: A control that assumes a vulnerability may still exist and limits the damage if it is exploited — for example, CSP, a WAF, or an egress proxy — rather than eliminating the vulnerability by construction. Compensating controls are a necessary layer of defense in depth but should never substitute for structural fixes.

- **Content-Security-Policy (CSP)**: A response header that instructs browsers to restrict where scripts, styles, images, and other resources may be loaded from. CSP is a compensating layer that reduces XSS blast radius — it does not substitute for contextual output encoding, and its protection is largely negated by the unsafe-inline keyword.

- **Contextual output encoding**: Encoding untrusted data according to the exact output context in which it will be rendered — HTML body, HTML attribute, JavaScript string, URL parameter, CSS value. It is the primary structural fix for XSS; each context requires different encoding rules, and mixing them up leaves gaps.

- **CORS (Cross-Origin Resource Sharing)**: Browser rules that govern which origins may read cross-origin responses. A misconfigured CORS policy — particularly one that reflects any origin on a credentialed request — can let an attacker's site read authenticated responses as if it were the legitimate origin.

- **Cryptographic failure**: Mishandling of secrets or cryptographic primitives. The category includes storing passwords in plaintext or with reversible/fast hashing, hardcoding keys in source, using deprecated algorithms (MD5, SHA-1 for integrity, DES), and using non-cryptographic randomness for security-sensitive values.

- **CSPRNG (Cryptographically Secure Pseudo-Random Number Generator)**: The category of randomness required for tokens, keys, nonces, and other security-sensitive values. Platform APIs like `os.urandom`, `crypto.randomBytes`, or `java.security.SecureRandom` provide CSPRNG output; `Math.random()` and similar do not.

- **Data-flow analysis**: Tracing how data moves from sources (where it enters the system) to sinks (where it is used dangerously) to determine whether untrusted data can reach a dangerous operation unguarded. It is the core mental model for both security review and automated SAST tools.

- **Data-only format**: A serialization format such as JSON or MessagePack that produces plain data structures rather than live objects, eliminating the code-execution risk of native object deserialization. Data-only formats are still not automatically safe — schema validation is required to reject unexpected shapes.

- **Default-deny**: An authorization posture where access is refused unless it is explicitly granted. Under default-deny, a missing check fails safe; under default-allow, a missing check silently grants access. Default-deny is a structural property of a well-designed authorization layer.

- **Defense in depth**: Layering controls of different kinds so that a single bypass does not equal full compromise. A structural core (parameterization, output encoding, centralized authorization) plus compensating layers (CSP, egress proxy, rate limiting) together raise the cost of a successful attack far above any single control.

- **Dependency scanning**: Automated checking of third-party libraries and components against databases of known vulnerabilities. Typically run in CI as a gate that fails the build when a component with a critical or high-severity CVE is introduced.

- **DNS rebinding**: An SSRF evasion technique where an attacker controls a hostname that resolves to a benign IP address at validation time and an internal IP address when the actual fetch occurs. Defeating it requires resolving the hostname to an IP and validating the IP — not the hostname — before making the request.

- **DOM-based XSS**: XSS that occurs entirely in the browser when client-side JavaScript reads attacker-controlled data from a source (URL fragment, `document.referrer`, `postMessage`) and writes it to a dangerous sink (`innerHTML`, `document.write`, `eval`). Because the payload never reaches the server, server-side output encoding does not help; the fix is in the JavaScript itself.

- **Egress proxy**: A network chokepoint through which all outbound HTTP(S) traffic must pass and which enforces an allow-list of permitted destinations. An egress proxy makes SSRF structurally hard regardless of application-layer bypasses because even a successful injection cannot reach an unlisted target.

- **Escape hatch**: A framework API that deliberately bypasses its default safety mechanism — for example, React's `dangerouslySetInnerHTML`, Angular's `bypassSecurityTrustHtml`, or a template's `| safe` filter. Escape hatches are the most common hiding place for XSS vulnerabilities in frameworks that otherwise auto-escape.

- **Escaping**: Transforming special characters so that an interpreter treats them as literal data rather than syntax. Useful as a secondary layer of defense, but weaker than parameterization (for SQL) or contextual encoding (for HTML) as a primary fix because the escape rules must be applied exactly right in every context.

- **Exploit test**: A test that reproduces an attack against the vulnerable code path (the test passes, demonstrating exploitability), then fails to exploit the code once the fix is applied. An exploit test is the proof that a fix actually closes the vulnerability rather than merely obscuring it.

- **Exploitability**: How realistically and easily a vulnerability can be exploited in practice — considering authentication required, network position, and available tooling. Prioritization multiplies exploitability by blast radius rather than relying on scanner severity scores alone.

- **Function-level access control**: Authorization enforced on whether a principal may invoke a particular operation or endpoint — as opposed to object-level authorization on which specific resources they may act on. Missing function-level checks let regular users call privileged admin endpoints.

- **Gadget chain**: A sequence of classes already present on the application's classpath or module path that, when a crafted serialized object is deserialized, executes a dangerous sequence of method calls leading to code execution, file writes, or other impact. Gadget chains are the mechanism behind most insecure deserialization RCE exploits.

- **Guardrail**: A platform- or pipeline-level mechanism that enforces a safe practice automatically — a linter rule, a CI scanner gate, a secret-scanning pre-receive hook — rather than relying on engineers to remember to apply it case by case. Guardrails scale security beyond what code review alone can cover.

- **Horizontal vs. vertical privilege**: Horizontal privilege escalation means accessing another user's data at the same privilege level (reading a different user's messages). Vertical privilege escalation means gaining a higher privilege level than your own (a regular user calling an admin endpoint). Both are forms of broken access control.

- **IDOR (Insecure Direct Object Reference)**: A broken access control pattern where the application exposes an object identifier in a URL or request body and acts on the referenced object without verifying that the requester is authorized to access it. The fix is an explicit ownership or permission check server-side before any action is taken.

- **Injection**: A class of flaws where untrusted data changes the meaning or structure of a command sent to an interpreter — SQL, shell, NoSQL, template engine, LDAP, XML. Injection is possible whenever user-supplied values are concatenated into a command or query string rather than passed as separate, typed parameters.

- **Insecure deserialization**: Deserializing attacker-controlled bytes using a native object serialization format (Java serialization, Python pickle, PHP `unserialize`). Because these formats can instantiate arbitrary classes and invoke methods during deserialization, crafted payloads can trigger gadget chains leading to remote code execution.

- **Loopback**: The local-host network interface, addressed as `127.0.0.1` or `::1`. Services that bind only to loopback (databases, cache servers, internal APIs) are often assumed safe from external traffic — making loopback a prized SSRF target, since a successful SSRF makes the server issue a loopback request on the attacker's behalf.

- **Mass assignment**: A pattern where a request body is deserialized and bound directly onto a model object, allowing an attacker to set fields that were never intended to be user-controlled — such as an `is_admin` flag. Fixed by declaring an explicit allow-list of fields that may be bound from request data.

- **NoSQL injection**: Injection into a NoSQL query where the request body is deserialized into a query object, letting an attacker inject query operators (`$where`, `$gt`, `$ne`) rather than supply plain string values. The structural fix is schema validation that rejects unexpected types and operators before the value reaches the query.

- **ORM (Object-Relational Mapper)**: A library that maps database rows to objects and parameterizes queries by default. ORMs reduce SQL injection risk but reintroduce it through raw-query escape hatches, string-fragment interpolation, and query-builder APIs that accept unsanitized input directly.

- **OWASP Top 10**: A periodically revised community list of the most impactful web application security risk categories, maintained by the Open Web Application Security Project. It is a qualitative map for prioritizing security effort, not a fixed ranked list — the categories shift between editions as the threat landscape evolves.

- **Parameterized query**: A query where the SQL template and the data values travel on completely separate channels to the database driver, which binds them after the query structure has been compiled. Because user input is never parsed as SQL syntax, SQL injection is impossible by construction. Also called a prepared statement.

- **Password hashing function**: A function from the dedicated category designed for storing passwords — bcrypt, Argon2, scrypt, PBKDF2 — characterized by being deliberately slow and incorporating a salt. Fast general-purpose hashing functions (SHA-256, MD5) are unsafe for password storage because they can be evaluated billions of times per second on commodity hardware.

- **Path traversal**: Using crafted path segments — typically `../` sequences — in user-supplied input to escape an intended directory and read or write files elsewhere on the filesystem. Fixed by resolving the final path and verifying it falls within the intended root before any file operation.

- **Prepared statement**: The database-side mechanism underlying parameterized queries: the database compiles the query structure once and receives values as separate bind parameters at execution time. The terms "parameterized query" and "prepared statement" are often used interchangeably.

- **Principal**: The authenticated identity — a user account, service account, or API key — on whose behalf a request is made. Authorization decisions are made against the principal; the principal is determined during authentication.

- **Redirect**: An HTTP response instructing the client to follow a different URL. In SSRF contexts, an attacker-controlled server can respond with a redirect pointing to an internal target, causing a fetcher that follows redirects to reach destinations that would have been blocked by an initial URL check.

- **Reflected XSS**: XSS where the malicious payload is included in the request and echoed back in the immediate response — for example, an unescaped search term printed on the results page. The attacker tricks a victim into clicking a crafted link; the payload executes in the victim's browser session.

- **Remediation**: The fix applied to close a vulnerability. Remediations are classified as structural (eliminating the vulnerability class by construction) or compensating (reducing risk and blast radius while the vulnerability may still exist). Expert remediation names the residual risk after each control is applied.

- **Remote code execution (RCE)**: An outcome where an attacker causes arbitrary code to execute on the server. RCE is a possible consequence of insecure deserialization, server-side template injection, and some command injection vulnerabilities. It typically represents the worst plausible outcome short of physical access.

- **Residual risk**: The risk that remains after a control is applied. A CSP header reduces XSS blast radius but does not eliminate the underlying injection; naming that residual risk honestly distinguishes expert remediation from security theater.

- **Salt**: Unique random data generated per password and combined with it before hashing. Because salts are unique, identical passwords produce different hashes, defeating precomputed lookup tables (rainbow tables) and ensuring that cracking one hash does not crack others sharing the same password.

- **Sanitization**: Transforming untrusted markup by parsing it and keeping only a vetted allow-list of safe tags and attributes. Used when the application must accept and render some HTML — for example, a rich-text editor — and distinct from encoding, which escapes all markup rather than keeping a safe subset.

- **SAST (Static Application Security Testing)**: Automated scanning of source code for patterns associated with vulnerability classes — unparameterized queries, dangerous sinks, known-weak crypto calls. Run in CI as a guardrail; surfaces broad coverage but produces false positives that require human triage.

- **Schema validation**: Verifying that parsed data conforms to an expected structure, required fields, and acceptable types before the application uses it. Pairs with data-only serialization formats to make deserialization safer; rejects unexpected keys and type mismatches before they reach business logic.

- **Second-order flow**: A data-flow pattern where untrusted input is stored (apparently safely) at one point and then retrieved and used unsafely in a completely different operation later. Second-order flows are commonly missed in security review because the entry point and the dangerous sink are in different code paths.

- **Secret management**: Storing credentials, API keys, and cryptographic keys in a dedicated secret store (a secrets manager or environment-injected value) rather than in source code or configuration files. Hardcoded secrets in source are a particularly high-blast-radius cryptographic failure because they are often committed to version control.

- **Secret scanning**: Automated detection of credential patterns — API keys, private keys, connection strings — in commits or diffs, blocking them before they reach the repository. Run as a pre-receive hook or CI step; neutralizes a common source of hardcoded-secret exposure.

- **Secure by default**: A design principle where the safe behavior is the default and the unsafe path requires conspicuous, flagged effort. Auto-escaping templates, parameterized query APIs, and default-deny authorization are all examples of secure-by-default design.

- **Security headers**: HTTP response headers that instruct browsers to enforce protective behavior — CSP, `X-Content-Type-Options`, `Strict-Transport-Security`, `X-Frame-Options`. Missing security headers is one of the most common misconfiguration findings; adding them is low-effort and meaningfully reduces attack surface.

- **Security misconfiguration**: A vulnerability class arising from insecure settings rather than flawed application logic: default credentials left in place, verbose error messages exposing stack traces, directory listing enabled, permissive CORS policies, debug mode active in production, or unpatched components.

- **Security review**: A code review focused on tracing untrusted data from its sources to every sink, and confirming that a control guards each dangerous path. A security review comment names the vulnerability class, the concrete exploit path, and the structural fix — not just flags a file as suspicious.

- **Security theater**: Controls that provide reassurance or compliance optics without meaningfully reducing the risk of exploitation. A master-level practitioner recognizes and rejects security theater in favor of structural controls that change what an attacker can actually accomplish.

- **Server-side request forgery (SSRF)**: A vulnerability where an attacker coerces the server into making HTTP (or other protocol) requests to attacker-chosen destinations. Because the request originates from the server's trusted network position, it can reach internal services, cloud metadata endpoints, and other targets inaccessible from the public internet.

- **Server-side template injection**: Injection where attacker-controlled input is evaluated by a server-side template engine (Jinja2, Twig, Freemarker) rather than rendered as literal text, potentially leading to arbitrary code execution on the server. Distinct from reflected XSS: the execution happens on the server, not in the browser.

- **Server-side validation**: Authoritative re-verification of all security-relevant properties on the server, independent of any client-side checks. Because the attacker controls the HTTP request and can bypass client-side validation entirely, server-side validation is always required for anything that matters.

- **Sink**: A dangerous operation where untrusted data could cause harm — SQL query execution, HTML rendering, shell command construction, deserialization, file path construction, outbound URL fetch, or HTTP redirect. Source-to-sink analysis identifies every path where untrusted data reaches a sink without an intervening control.

- **Source**: A place where untrusted data enters the system — URL query parameters, request bodies, headers, cookies, uploaded files, webhook payloads, responses from external services, and previously stored user-supplied data. Any data the server did not produce itself is a source.

- **SQL injection**: Injection into a SQL interpreter, classically achieved by concatenating user input into a query string so that the input is parsed as SQL syntax. The structural fix is parameterized queries; the problem is impossible when query structure and data values are on separate channels.

- **Stored XSS**: XSS where the malicious payload is persisted server-side — in a database, comment, profile field — and executes in the browser of every user who subsequently views the affected content. Typically higher-impact than reflected XSS because it does not require tricking each victim into clicking a crafted link.

- **Structural control**: A control that makes a vulnerability impossible by construction — parameterization prevents SQL injection, contextual encoding prevents XSS, centralized default-deny authorization prevents broken access control, egress allow-listing prevents SSRF. Structural controls are always preferred over compensating controls as the primary fix.

- **Taint**: A conceptual label applied to data indicating it originates from an untrusted source. Tracing tainted data through a codebase to every sink — and verifying a control sanitizes or encodes it before it arrives — is the operational definition of a source-to-sink security review.

- **Threat modeling**: A lightweight up-front analysis of a feature's trust boundaries, data flows, and principals, identifying the controls that must sit on each boundary before implementation begins. Doing threat modeling before code is written prevents vulnerabilities by design rather than patching them after the fact.

- **TOCTOU (Time-of-check to time-of-use)**: A class of race condition where a value is validated at one moment and then used at a later moment, and the value can differ between the two. DNS rebinding is the canonical TOCTOU in SSRF: the hostname resolves safely at check time and internally at fetch time.

- **Trust boundary**: The seam where data or a request crosses from an untrusted context into a trusted one — the network edge, an API boundary, a process boundary, or a privilege level. Every trust boundary crossing requires a control; missing a control at a boundary is the root cause of most injection and access-control vulnerabilities.

- **Unsafe-inline**: A CSP `script-src` or `style-src` source keyword that permits inline scripts and styles to execute. Its presence largely negates CSP's XSS protection, because it allows inline event handlers and `<script>` blocks — the most common XSS payload vehicles — to run regardless of other policy restrictions.

- **Untrusted input**: Any data the server did not produce itself. This includes query strings, URL path segments, headers, cookies, request bodies, uploaded files, webhook payloads, and data retrieved from external services. The defining rule of web security is that untrusted input must never be used unsafely at a sink.

- **Work factor**: A tunable cost parameter in a password-hashing function (the iteration count in bcrypt's cost parameter, the memory and time parameters in Argon2) that deliberately increases the time required to compute a single hash. Work factor is raised over time as hardware becomes faster, keeping brute-force attacks expensive.

- **XSS (Cross-site scripting)**: Injection of attacker-controlled script that executes in another user's browser session, giving the attacker access to that session's cookies, storage, and DOM. XSS comes in three forms — stored (persisted server-side), reflected (echoed in the immediate response), and DOM-based (executed entirely client-side by JavaScript) — each requiring a different fix.
