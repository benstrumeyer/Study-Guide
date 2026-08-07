---
title: "Input Validation & Output Encoding — Dictionary"
type: dictionary
tags: [security, input-validation, output-encoding, dictionary]
---

# Dictionary

**Allowlist (positive validation)** — Defining the permitted set of inputs by type, length, range, or format and rejecting everything outside it, rather than trying to enumerate every bad value. It fails closed against inputs nobody anticipated, which is why it beats blocklisting as a primary control.

**Argv-array execution** — Invoking a program by passing its arguments as a list of discrete strings directly to the OS exec call, rather than building one command string and handing it to a shell. Because no shell parses the string, shell metacharacters in an argument can never be interpreted as syntax — command injection becomes structurally impossible.

**Auto-escaping** — A templating framework's default behavior of encoding interpolated values for the surrounding output context automatically, so a developer doesn't have to remember to call an encoder by hand. Most XSS in auto-escaping frameworks hides in the explicit escape hatches that opt out of this default.

**Blocklist / denylist** — A list of known-bad inputs or patterns to reject; weaker than an allowlist because it only stops the specific bad inputs its author thought of, and attackers routinely find an encoding, alias, or edge case the list didn't anticipate.

**Canonical-path containment check** — Resolving a user-influenced file path to its final, fully-resolved absolute form (following `..` segments, symlinks, and relative components) and verifying that resolved path still falls inside the intended root directory before any file operation runs. The structural fix for path traversal.

**Canonicalization** — Resolving a value to one single, normalized representation — decoding all encoding layers, normalizing Unicode form, resolving path segments — before validating or comparing it. Skipping this step lets an attacker smuggle a payload past a validator in a form it doesn't recognize, then have it re-expand to the dangerous form downstream.

**Command injection** — An injection variant where untrusted data becomes part of a shell command string, letting an attacker append or substitute their own commands. Closed structurally by argv-array execution rather than by escaping shell metacharacters.

**Content-Security-Policy (CSP)** — A response header that restricts which sources a browser may load scripts, styles, and other resources from. It's a compensating control that shrinks XSS blast radius if a payload slips through — it does not substitute for context-aware output encoding, and policies with `unsafe-inline` provide little protection.

**Context-aware output encoding** — Encoding a value according to the exact destination it's being written into — HTML body, HTML attribute, JS string, CSS, URL — because each context has different characters that carry special meaning and therefore different escaping rules. Using the wrong context's encoder (or none) is how encoding gaps hide even in codebases that "do encoding."

**Double encoding** — Applying an encoding transformation (URL-encoding, HTML-entity encoding) more than once, or leaving multiple decode layers between the point a validator runs and the point the value is actually consumed. An attacker can encode a payload so it looks benign to the validator, then rely on a downstream decode step to re-expose the dangerous characters.

**Escape hatch** — A framework API that deliberately bypasses its own default safety behavior — `dangerouslySetInnerHTML`, `v-html`, raw `innerHTML`, a template's `|safe` filter. Escape hatches are the most common place injection vulnerabilities hide in codebases that otherwise auto-escape or auto-parameterize.

**Exploit-then-fix regression test** — A test written to first demonstrate that an exploit succeeds against the vulnerable code (it passes, proving exploitability), then confirmed to fail once the fix is applied. Converts "I think this is fixed" into a regression test the suite will catch if anyone reintroduces the hole.

**Fuzz testing** — Feeding a validator or encoder large volumes of randomized, malformed, or adversarial input automatically, looking for crashes, exceptions, or logic that lets a dangerous value through. Proves a boundary holds under inputs no one thought to write by hand, instead of trusting it by inspection.

**Homoglyph** — A character that renders visually identically, or nearly identically, to another character but has a different underlying code point (Cyrillic "а" vs. Latin "a"). Homoglyphs let an attacker construct a string that looks like a permitted value to a human reviewer or a naive string-comparison check while actually being a different value.

**Log injection / log forging** — Writing untrusted data into a log line without neutralizing characters that have special meaning to the log format or the tools that parse it — newlines that fake a second log entry, or fields that break a structured-log parser. Used to forge audit trails, hide an attacker's real actions, or exploit vulnerable log-processing pipelines.

**NoSQL operator injection** — Passing a raw, deserialized request body directly into a NoSQL query filter, letting an attacker supply query operators (`$gt`, `$where`, `$ne`) instead of a plain value and change the query's logic. Fixed by extracting and type-checking scalar values, or validating the whole payload against a schema, before it reaches the query.

**Parameterized query / prepared statement** — A query sent to a database as a static template with placeholders, with the actual values bound separately after the database has already compiled the query's structure. Because values are never re-parsed as SQL syntax, SQL injection becomes impossible by construction rather than merely unlikely.

**Parser differential** — A gap between how two different components (a validator and the actual consumer, or a proxy and a backend) interpret the same raw bytes — one decodes an encoding layer the other doesn't, or normalizes Unicode differently. Attackers exploit the gap by crafting input that one parser sees as safe and the other sees as the dangerous payload.

**Path traversal** — Using crafted path segments, typically `../`, in user-supplied input to make a file operation resolve outside the directory it was meant to be confined to. Closed by canonicalizing the path and checking that the resolved result is still contained within the intended root before the file operation runs.

**Property-based testing** — Testing code against a stated invariant ("this validator never accepts a string containing `<script>`") using a library that generates many varied inputs automatically and shrinks any failing case to a minimal reproduction. Complements example-based tests by covering input space a human wouldn't think to write by hand.

**Residual risk** — The risk that remains after a control has been applied. Naming it honestly — "CSP reduces XSS blast radius but does not eliminate the underlying injection" — is what separates real defense-in-depth reasoning from stacking controls that feel reassuring but don't change what an attacker can do.

**Sandboxed template engine** — A template engine configured or designed so that template expressions cannot reach arbitrary host-language objects, methods, or the filesystem, restricting SSTI's worst-case impact even if an attacker gets template syntax to evaluate. Distinct from a "logic-full" engine that exposes the full power of the host language to template authors.

**Sanitization vs encoding** — Sanitization parses untrusted markup and keeps only a vetted allowlist of safe tags and attributes, used when some HTML must be preserved (a rich-text field). Encoding transforms every special character into its safe representation regardless of content, used when no markup should survive. Using sanitization where encoding is called for, or vice versa, is a common source of gaps.

**SAST (static application security testing)** — Automated scanning of source code for patterns associated with known vulnerability classes — unparameterized queries, dangerous sinks, weak crypto calls — usually run as a CI gate. Broad coverage, but produces false positives that need human triage and won't catch everything a fuzz test or a security review would.

**Secure by default** — A design principle where the safe behavior is what happens automatically, and the unsafe path requires conspicuous, deliberate effort to reach — auto-escaping templates, parameterized-query-only ORM APIs, an argv-array-only exec wrapper. Moves the burden of remembering from every individual engineer to the platform itself.

**Security theater** — Controls that create the appearance of protection without meaningfully reducing what an attacker can actually accomplish — a compensating control added instead of, rather than alongside, the structural fix a team is avoiding. Recognizing it requires naming the residual risk a control leaves behind, not just counting how many controls exist.

**Server-side template injection (SSTI)** — Injection where attacker-controlled input is evaluated as template syntax by a server-side template engine rather than rendered as literal text, because the input became part of the template itself instead of being passed in as a context variable. Depending on the engine, impact ranges from information disclosure to full remote code execution.

**Source / sink** — A source is any place untrusted data enters a system (request params, headers, uploaded files, third-party API responses); a sink is any dangerous operation that data could reach (query execution, shell exec, HTML rendering, file path construction, log write). Source-to-sink tracing is the core method of both boundary mapping and security code review.

**Structural control vs compensating control** — A structural control eliminates a vulnerability by construction — parameterization makes SQL injection impossible for the values it covers. A compensating control assumes the vulnerability might still exist and limits the blast radius if it's exploited — CSP, a WAF, egress filtering. Compensating controls belong in the second layer; they must never substitute for the structural fix.

**Trust boundary** — The seam where data or control crosses from a context an attacker can influence into a context the system treats as authoritative — the network edge, a request handler, a template render call, a shell exec. Every crossing needs an explicit control; a missing one at a boundary is the root cause of most injection and encoding bugs.

**Unicode normalization (NFC/NFD)** — Resolving a Unicode string to one canonical composed (NFC) or decomposed (NFD) form before comparing or validating it, since the same visual character can be represented by multiple different byte sequences. Comparing or filtering un-normalized strings lets visually identical inputs slip past a check that only recognizes one representation.

**XML external entity (XXE)** — A vulnerability in XML parsers configured to resolve external entity references, letting an attacker's XML document make the parser read local files, issue outbound requests (an SSRF vector), or exhaust resources. Fixed by disabling external entity resolution and DTD processing in the parser configuration — a config default, not a per-document check.
