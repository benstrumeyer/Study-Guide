# Lesson 10 — Designing Vulnerability Classes Out of Existence

> **Secure by default**: the safe path is the easy path — architecture, not willpower, is what makes whole vulnerability classes disappear.

**Tier:** Master  ·  **Lesson handle:** A secure-by-default design memo for one feature or service: the vulnerability classes in scope, the structural control or guardrail making each impossible or hard, the CI checks that enforce it, a threat-model table prioritizing residual risks by exploitability × blast radius with justification, and one control deliberately not added because it would be theater.

---

## Intuition

Imagine a professional kitchen designed by someone who thought hard about where people get hurt. The knives are stored in a magnetic strip mounted on the wall, edge away from the aisle — you have to reach deliberately and place your hand correctly to pull one. The stove has an auto-shutoff timer that requires a positive override to stay on past a set interval. The floor drain is slightly recessed so spills run toward it automatically. The fire suppression hood is triggered by heat, not by a cook remembering to flip a switch. None of these are posters. There is no laminated "KNIFE SAFETY" sheet taped to the refrigerator. The rules are encoded in the physical arrangement of the kitchen so that doing the dangerous thing takes more deliberate effort than doing the safe thing.

That is secure by default. It is the opposite of the dominant mode in software, which is: build the feature, then add a "security layer" on top, then write a policy document telling engineers what they must remember to do. The policy document approach fails the same way every time — it works fine when everyone is careful and rested and has time, and fails exactly when those conditions don't hold. Humans optimize for the path of least resistance. If the ORM's raw-query escape hatch is the first autocomplete result and the parameterized path requires importing two more symbols, engineers will use the escape hatch in a hurry and forget to sanitize. If object-level authorization lives in each controller method, the one controller written during a crunch week will be missing it. If secrets are allowed in environment variables committed to `.env.example`, someone will commit the real values eventually.

The master-level move is to change the incentive landscape rather than the rulebook. You design the platform so the safe path has less friction than the unsafe one. Injection vanishes when the query builder is what the IDE suggests and raw concatenation triggers a lint error. XSS shrinks when every template auto-escapes by default and the escape-hatch API has a name so alarming — `renderUnsafeHTML`, `trustAsMarkup` — that using it generates a PR comment from the linter before a human even looks. Broken access control becomes structurally difficult when every HTTP handler routes through a centralized authorization middleware that defaults to deny, and skipping it requires actively opting out with a decorator that is itself linted and code-reviewed. SSRF becomes a network topology problem, not an application logic problem, when outbound traffic is only permitted through an egress proxy that allow-lists destinations and the application server has no route to the metadata endpoint at all.

This is what separates architecture from checklists. A checklist is a poster in the kitchen. Architecture is where the knives are stored.

---

## What's actually happening

### The core pattern: move enforcement from engineer memory to platform mechanics

Every vulnerability class in the OWASP Top 10 has a human-failure mode at its root. An engineer forgot to parameterize one query. An engineer forgot to encode one output. An engineer forgot to check ownership before returning one record. These are not character flaws — they are the predictable consequence of asking humans to remember a rule on every line of code they write, forever, under deadline pressure, across a team of any size.

The master move is to identify what structural property of the platform eliminates the need to remember. Then make that the default, make deviation conspicuous, and wire CI to enforce it. The result is that the entire class of vulnerability requires active effort to introduce rather than passive forgetfulness.

There are two levers: make the safe path the easy path, and make the unsafe path flagged and auditable.

### Injection: the data-access layer as the first guardrail

Injection happens when data is concatenated into a command. The structural solution is not "don't concatenate" (a rule) — it is "the idiomatic way to talk to your database does not involve string concatenation at all."

When the data-access layer your team reaches for is an ORM or query builder that parameterizes by default, engineers writing normal code never have an injection surface. They write `User.findOne({ where: { id: userId } })` or `db.query('SELECT * FROM users WHERE id = $1', [userId])` and injection is simply not possible regardless of what `userId` contains. The database engine receives the query structure and the value separately; the value can never be reinterpreted as syntax.

The residual risk is the escape hatch. Every ORM has one — a raw query method for the cases where the abstraction isn't expressive enough. That escape hatch is where injections hide in mature codebases. The guardrail is a linter rule that flags every call to the raw-query API and requires a suppression comment that explains why the parameterized path is insufficient. This doesn't ban the escape hatch; it makes using it a deliberate, visible, reviewable act rather than a casual one. Pair it with a SAST rule in CI that catches string concatenation inside any raw query that made it through review anyway.

The same pattern applies to shell commands: the safe API takes an argument array and never invokes a shell interpreter; the dangerous API takes a string and does. Lint against the string form. Apply it to template engines: engines that auto-escape by default are the safe path; `renderUnsafeHTML` is the escape hatch that gets linted.

### XSS: auto-escaping templates plus a tight CSP as backup

The structural control for XSS is a template engine that encodes interpolated values for the output context by default. When every `{{ variable }}` is HTML-encoded before rendering, stored and reflected XSS require the engineer to explicitly opt into unescaped rendering. Modern frameworks do this — the question is whether your codebase is actually using the framework correctly everywhere and whether the escape hatch (`dangerouslySetInnerHTML` in React, `| safe` in Jinja2, `[innerHTML]` binding in Angular) is audited.

The guardrail is a linter rule that flags escape-hatch usage and triggers a security review comment. Pair it with a tight Content-Security-Policy as a compensating second layer: even if a bypass is found, a strict CSP that disallows `unsafe-inline` and specifies allowed script sources significantly limits what an injected script can do. The CSP is not a substitute for encoding — it is a defense-in-depth layer that reduces blast radius when encoding is bypassed.

DOM-based XSS is distinct because the template engine never sees it. The structural control is a linting rule that flags dangerous sink usage (`innerHTML`, `document.write`, `eval`, `setTimeout` with a string argument) when the value flows from a DOM source (`location.hash`, `location.search`, `document.referrer`). This is source-to-sink analysis at the static analysis layer.

### Broken access control: centralize to a single enforcing layer

The fundamental reason broken access control is so prevalent is that it is checked in many places by many engineers. The structural solution is to make it impossible to serve a response without passing through authorization.

This means a middleware or interceptor that sits on every route, requires a declared permission for each handler, and defaults to deny if no permission is declared. The engineer's job is to declare "this endpoint requires the `read:invoice` permission for the owning tenant" — not to remember to call `checkOwnership()` halfway down the handler. The platform rejects the request before the handler runs if the permission isn't satisfied.

```mermaid
sequenceDiagram
    participant Client
    participant Middleware as Auth Middleware
    participant Handler

    Client->>Middleware: Request to /invoices/42
    Middleware->>Middleware: Look up declared permission for this route
    alt Permission declared and satisfied
        Middleware->>Handler: Forward request
        Handler-->>Client: 200 response
    else No permission declared, or check fails
        Middleware-->>Client: 403 Forbidden
    end
```

*The handler never runs unless the middleware's default-deny check passes first.*

The key design requirement is that this layer cannot be bypassed without a visible opt-out. If engineers can skip it by registering a route differently, or by calling a different HTTP framework primitive, the guarantee is gone. The linter should flag any route registration that doesn't go through the centralized layer. CI should fail if any endpoint is reachable without an authorization declaration.

Object-level authorization (IDOR prevention) is the harder case because it requires knowing the resource owner at runtime, not just the permission class. The architectural pattern is a data-access wrapper that always joins to the ownership table and filters by the current principal's tenant or user ID. Engineers call `invoiceRepository.findByIdForCurrentUser(id)` rather than `db.query('SELECT * FROM invoices WHERE id = ?', [id])`. The wrapper bakes in the ownership filter; bypassing it requires calling the lower-level API, which is linted.

### SSRF: move the control to the network layer

Application-layer SSRF prevention is inherently fragile. URL validation, blocklisting, hostname checks — all of these can be evaded by URL encoding, DNS rebinding, redirects, and IPv6 representations. The structural solution is to make the server incapable of reaching unintended destinations at the network layer, not the application layer.

This means two things. First, an egress proxy: outbound HTTP/HTTPS traffic from the application server leaves only through a proxy that enforces a destination allow-list. If a user-supplied URL resolves to the cloud metadata endpoint, the proxy rejects it. The application code doesn't need to know about metadata endpoints at all. Second, network segmentation: the application server has no route to internal services other than what it legitimately needs. The metadata endpoint is unreachable by routing policy, not by application logic.

```mermaid
flowchart TD
    A[Application server] -->|user-supplied URL| B[Egress proxy]
    B --> C{"Destination on allow-list?"}
    C -->|Yes| D[Allowed destination, e.g. CDN origin]
    C -->|No| E[Request rejected]
    A -.->|No route exists| F["Cloud metadata endpoint (unreachable by network policy)"]
```

*The metadata endpoint isn't blocked by a check — there's no path to it at all.*

The application-layer controls (URL parsing, allow-listed hostname patterns, blocking private IP ranges) are still worth having — they catch mistakes early and provide defense in depth. But they are compensating controls layered on top of the structural network-level controls, not the primary defense.

### Hardcoded secrets: fail the build before they reach the repo

The structural control for hardcoded secrets is secret scanning in the pre-commit hook and in CI, configured to block the push rather than emit a warning. A warning that doesn't fail the build is a guardrail that doesn't guard anything — it will be dismissed under pressure every time.

The accompanying structural change is a secret management system (a managed vault, cloud-provider secret manager, or equivalent) that makes retrieving a secret at runtime exactly as easy as reading an environment variable. If the ergonomic path to getting a database password into the application is `process.env.DB_PASSWORD`, engineers will put the actual password in `.env`. If the ergonomic path is a thin wrapper that fetches from the secret manager, they use that instead. Make it the default import. Make the raw environment variable path require a suppression comment.

The CI check should also scan for patterns indicating secrets committed previously and now removed — a secret that was ever in git history is a compromised secret, regardless of whether it is in the current HEAD.

### Process guardrails: SAST, dependency scanning, and lightweight threat modeling

SAST (static application security testing) in CI catches vulnerability patterns that slipped past the structural defaults. It is a compensating control — if the structural controls are good, the SAST findings are rare — but it catches the escape-hatch misuses, the forgotten raw query, the `innerHTML` assignment that bypassed the linter somehow. The key is that SAST runs in CI and blocks merge on high-severity findings; a SAST tool that only runs in a weekly report is a guardrail that does not guard.

Dependency scanning checks third-party components for known vulnerabilities. The structural pattern is: scan on every pull request, fail the build on critical unpatched CVEs, and have a policy for how long a known-vulnerable dependency may remain before the fix is mandatory. The guardrail is useless if the finding is informational — it must either block or generate an assigned ticket.

Lightweight threat modeling is the process guardrail that happens before code is written. For every new feature or service, before implementation begins: draw the trust boundaries (where does untrusted data enter? where does it flow? what sinks does it reach?), name what controls sit on each boundary, and verify that each control is structural rather than advisory. This is not a two-day exercise — a disciplined team can do it in thirty minutes on a whiteboard. The output is a record of what was considered, what controls were chosen, and what residual risks remain. It is the document you hand to an auditor and, more importantly, the document the engineer reads before writing the first line.

### Prioritizing by real exploitability × blast radius, not scanner severity

Scanner severity labels (CVSS scores, "critical / high / medium / low") are computed from generic factors about the vulnerability class. They do not know your deployment context. A "critical" CVE in a library that your application uses only in a code path gated behind three authentication checks, with no path from untrusted input to that code path, is genuinely lower priority than a "medium" IDOR on an endpoint that any authenticated user can reach to access any other user's billing records.

The master-level judgment is to triage by exploitability × blast radius in your specific context. Exploitability asks: can an attacker realistically reach this code path? Does exploiting it require authentication, a specific role, a specific sequence of requests? How many of your actual users or attackers could trigger this? Blast radius asks: if this is exploited, what is the scope of damage? Does it expose one user's data or every user's data? Does it give the attacker a foothold in your infrastructure or just read access to a non-sensitive field?

The formula is not mathematical precision — it is a structured way to argue about prioritization in a team. "This SSRF is behind authentication but reaches the metadata endpoint, which returns credentials with broad IAM permissions — high blast radius, low exploitability barrier for any authenticated user, fix this week." "This path traversal is in the log export feature available only to the org admin role with two-factor auth — low exploitability in practice, medium blast radius, next sprint." The framework forces you to be specific about the threat model rather than defaulting to whatever the scanner called critical.

### The judgment that separates engineering from theater

Security theater is a control that reassures without protecting. It shows up in threat model tables as a line item, it satisfies an auditor's checkbox, and it does nothing useful. A WAF rule that blocks a specific payload pattern while the underlying injection vulnerability is unfixed is theater — the attacker uses a different encoding. A password complexity requirement that doesn't prevent credential stuffing because the real exposure is reused passwords from breaches is theater. A penetration test finding remediated with a `try/catch` that swallows the exception without fixing the underlying flaw is theater.

The master rejects theater not because it's always worse than nothing — sometimes a compensating control genuinely reduces blast radius — but because adding it without understanding why it works leads to false confidence and to not fixing the actual problem. For every control you add, be able to say: what attack does this prevent, and why does it prevent it rather than just making it slightly harder? If you cannot answer that, you are probably adding theater.

The corresponding discipline is to explicitly name one control you chose not to add, and explain why. This is not laziness — it is honest risk accounting. "We did not add IP allowlisting for admin endpoints because our admin users are distributed across many networks, the friction would cause them to use workarounds, and the structural control (strong MFA + short-lived sessions with anomaly detection) addresses the underlying risk better." That sentence is worth more than the IP allowlist would have been.

---

## The workflow (copy this)

Follow these five steps for any new feature or service before implementation begins.

**Step 1: Name the vulnerability classes in scope.**

Walk the feature from the outside in. Where does untrusted data enter? List every class that the data flow makes relevant. A feature that accepts a URL from the user and fetches it puts SSRF in scope. A feature that stores user-generated content and displays it to other users puts stored XSS and potentially injection in scope. A feature that takes an object ID in the request and operates on it puts IDOR/broken access control in scope. A feature with any kind of credential or API key puts secret management in scope. Be exhaustive at this step — you cannot design a control for a class you didn't name.

**Step 2: Choose the structural control or guardrail for each class.**

For each class, ask: what platform-level or architectural property makes this class impossible or makes the unsafe path flagged and auditable? Write down the specific control — not "we will use parameterized queries" but "the data-access layer used for this feature is the ORM, raw queries require a linted suppression comment, and the SAST rule catches string concatenation in any raw query invocation." Be specific about what the default is and what the escape hatch looks like.

If no structural control exists for a class, that is important information — it means you need to build one, or you need to acknowledge a compensating control with honest residual risk.

**Step 3: Wire the CI enforcement.**

For each control from Step 2, identify the CI check that enforces it. A linter rule, a SAST scan, a secret scanner, a dependency vulnerability scanner. If the check only warns, make it block. A guardrail that doesn't block is advice, not a guardrail. Write down: what tool, what rule or plugin, what severity threshold triggers a build failure.

**Step 4: Threat-model and rank residual risks.**

Name the risks that remain after the structural controls and CI checks are in place. For each residual risk, score it on exploitability and blast radius qualitatively (high/medium/low for each axis), compute a priority (high/high = immediate, high/low or low/high = next sprint, low/low = backlog), and write a one-sentence justification. The justification is the valuable part — it forces you to be specific about the threat model rather than using generic severity labels.

Sort the table by priority. The top entry is the next thing to fix if something goes wrong.

```mermaid
flowchart TD
    A{"Exploitability?"} -->|High| B{"Blast radius?"}
    A -->|Low| C{"Blast radius?"}
    B -->|High| P1["Priority: Immediate"]
    B -->|Low| P2["Priority: Next sprint"]
    C -->|High| P2
    C -->|Low| P3["Priority: Backlog"]
```

*Priority comes from the exploitability × blast radius pair, not from a scanner's severity label.*

**Step 5: Name one control you refused as theater.**

Explicitly identify one plausible-sounding control that you considered and rejected because it would not meaningfully reduce risk. Name the control, name why it seems appealing, and explain why it doesn't actually address the threat. This step exists to make theater-refusal a positive artifact of your design process rather than an implicit omission.

---

## Produce the artifact

The artifact is a secure-by-default design memo. Write it before the first line of implementation code. Keep it concise — the value is in the specificity of the controls and the honesty of the residual risks, not in the length.

```markdown
# Secure-by-Default Design Memo
**Feature / Service:** <name>
**Author:** <name>
**Date:** <date>

---

## Vulnerability Classes in Scope

| Class | Why in scope |
|---|---|
| SQL Injection | Feature queries the invoices table using a user-supplied filter |
| IDOR / Broken Access Control | Operates on invoice records identified by URL parameter |
| Stored XSS | Invoice note field rendered in HTML to other users |
| SSRF | Invoice PDF generation fetches a URL from the invoice record |
| Secret exposure | Feature requires a third-party API key at runtime |

---

## Structural Controls and Guardrails

**SQL Injection**
- Control: All queries via the team ORM. Raw queries forbidden without suppression comment `// sec:raw-query <reason>`.
- Guardrail: eslint-plugin-security rule `no-unsafe-query` fails CI on string concatenation in any raw query call.

**IDOR / Broken Access Control**
- Control: All invoice lookups via `invoiceRepository.findByIdForPrincipal(id, ctx.user)` — ownership join is baked in; bypassing requires calling the base query layer, which is linted.
- Guardrail: Custom lint rule flags direct `db.invoices.findOne` calls outside the repository module. Every route requires a declared permission in the centralized auth middleware; undeclared routes return 403.

**Stored XSS**
- Control: Note field rendered via auto-escaping template; `dangerouslySetInnerHTML` / `| safe` banned in this component by lint rule.
- Guardrail: `eslint-plugin-react` `no-danger` rule set to error. CSP deployed with `default-src 'self'`; no `unsafe-inline`.

**SSRF**
- Control: PDF generator runs in a separate execution context with egress permitted only to the CDN origin via network policy. URL input from the invoice record is restricted to the same allow-listed origin.
- Guardrail: Network policy blocks all other egress from the PDF worker. Application-layer URL validation is defense-in-depth only.

**Secret Exposure**
- Control: API key retrieved at startup from the managed secret store, never from environment variables or config files.
- Guardrail: `gitleaks` pre-commit hook and CI step block pushes containing secrets matching API key patterns. Secret references in code require a linted import from the secret-store client, not `process.env`.

---

## CI Enforcement Summary

| Check | Tool | Threshold |
|---|---|---|
| ORM escape hatch audit | Custom ESLint rule | Error = blocks merge |
| Dangerous sink / DOM XSS | eslint-plugin-security | Error = blocks merge |
| Secret scanning | gitleaks | Any match = blocks push |
| SAST injection patterns | semgrep (rule set: owasp-top-ten) | High severity = blocks merge |
| Dependency CVEs | dependency scanning in CI pipeline | Critical severity = blocks merge |

---

## Threat Model: Residual Risks

| Risk | Exploitability | Blast Radius | Priority | Why |
|---|---|---|---|---|
| IDOR via raw query in an unreviewed edge-case migration script | Medium | High (all invoices for a tenant) | **Immediate** | Migration scripts bypass the repository layer; they have broad DB access and are sometimes written under time pressure. |
| XSS via a future CSP bypass (e.g. jsonp endpoint on allowed origin) | Low | Medium (current user's session) | **Next sprint** | CSP is strict, no known allowed-origin jsonp; risk is future configuration drift. |
| SSRF if PDF worker network policy is misconfigured in a new environment | Low | High (internal network access) | **Next sprint** | Network policy correctness is an infra concern; application-layer URL validation is in place as backup, but if both fail the blast radius is large. |
| API key leaked via verbose error response | Low | Medium (third-party API access) | **Backlog** | Error responses are sanitized in production middleware; risk is a misconfigured dev environment reaching prod error handling. |

---

## Control Deliberately Not Added

**Control considered:** IP allowlisting for the invoice PDF generation endpoint.

**Why it was rejected:** The PDF generation is initiated server-side (not directly by user IP), so IP allowlisting the endpoint would protect against direct external calls but not against the actual threat (SSRF or injection in the PDF worker). It would add operational complexity (deploy pipeline, developer laptops, CI runners all need to be allowlisted) while doing nothing to reduce the real residual risks. The structural control — network-level egress restriction on the PDF worker — addresses the actual threat model. The IP allowlist would be theater.
```

---

## Pitfalls

**Pitfall 1: Bolting security on after design**

The tell: the security review happens on the pull request after the feature is already built. Engineers are asked to "add security" to code that is already wired in. The structural controls that would have been natural at design time (using the ownership-aware repository method, routing through the centralized auth middleware) now require refactoring that nobody wants to do the week before the release.

Fix: treat the secure-by-default design memo as a required input to implementation, not a post-hoc review artifact. If the memo isn't written, the implementation doesn't start. This is not bureaucracy — a disciplined team produces the memo in a thirty-minute conversation.

**Pitfall 2: Guardrails that warn but don't block**

The tell: the CI pipeline has a "security" step that produces a report full of findings, none of which block the merge. The findings accumulate. Engineers learn to close the report tab. Over time the findings list grows to hundreds of items and nobody reads it.

Fix: every guardrail that matters must block. If a finding is important enough to detect, it is important enough to require a resolution before the code ships. Anything that merely warns will be ignored under deadline pressure. The corollary: don't add warning-only rules unless they are genuinely informational (noise reduction, not signal). When in doubt, a tight allowlist of rules that block is better than a broad set of rules that warn.

**Pitfall 3: Prioritizing by scanner CVSS rather than real exploitability**

The tell: the team's sprint board fills with "critical" CVEs that are in deeply internal libraries, behind authentication, with no reachable attack path. Meanwhile a live IDOR on the main product endpoint sits at "medium" because the scanner scored the IDOR class lower than the theoretical RCE class in the obscure library. Effort is distributed by scanner output rather than actual threat.

Fix: triage every finding by exploitability × blast radius in your specific deployment context. Ask: can an external attacker realistically trigger this? What do they get if they do? The scanner's severity label is a starting point, not a verdict.

**Pitfall 4: Adding theater controls for the audit**

The tell: a finding from an external audit is "remediated" by adding a control that doesn't actually address the underlying vulnerability — an input length limit on a field that has an injection vulnerability, or a rate limiter on an endpoint that has an IDOR. The finding gets closed. The vulnerability remains exploitable.

Fix: for every control, be able to state precisely what attack it prevents and why. If the honest answer is "it makes the attack slightly more annoying but doesn't prevent it," the underlying vulnerability still needs to be fixed. Close findings with structural remediation, not with plausible-looking mitigations that change nothing of substance.

**Pitfall 5: A centralized authorization layer with a bypass door**

The tell: the team builds a centralized auth middleware and announces that broken access control is solved. Three months later, a new engineer adds a webhook handler using a slightly different HTTP framework primitive that doesn't go through the middleware. The handler has no authorization at all. It receives customer data and sends it to a caller-supplied URL.

Fix: the centralized authorization layer is only as good as the guarantee that every handler passes through it. This requires a lint rule or framework-level mechanism that makes registering a route without going through the layer fail loudly. Document the one correct way to add a new endpoint. Make the wrong way require explicit, visible, code-reviewed opt-out.

**Pitfall 6: Assuming the secure default without verifying it**

The tell: "we use the ORM, so we don't have injection" — stated without checking whether the ORM is actually configured in parameterized mode, whether the version in use has a known vulnerability, whether the escape hatch is being used anywhere in the existing codebase. The belief in the default is sincere but unverified.

Fix: verify. Run a SAST scan specifically looking for the patterns you believe your defaults prevent. Check the ORM version against known vulnerabilities. Search the codebase for escape-hatch API calls and audit each one. Security defaults are real and valuable, but "we're using a secure library" is a hypothesis that deserves evidence, not just assumption.

---

## Terms used

- **Secure by default** — Designing systems and libraries so the safe behavior is the default and the unsafe path requires conspicuous, flagged effort. The platform does the safe thing unless the engineer actively chooses otherwise.

- **Structural control** — A control that makes a vulnerability impossible by construction: parameterization, contextual encoding, centralized authorization, egress allow-listing. The attack cannot occur because the design precludes it, not because an engineer remembered to apply a mitigation.

- **Guardrail** — A platform- or pipeline-level mechanism that enforces a safe practice automatically — a linter rule, a scanner in CI, a hook that blocks a push — rather than relying on engineer memory. A guardrail that only warns is not a guardrail.

- **Secure-by-default library** — A library or framework that applies the safe behavior (auto-escaping, parameterization, encoding) without requiring the engineer to opt in, and makes the unsafe bypass path named and visible.

- **SAST** — Static Application Security Testing; automated source-level scanning for vulnerability patterns, typically run in CI. Catches the escape-hatch misuses and injection patterns that slip past structural defaults.

- **Dependency scanning** — Automated checking of third-party components for known vulnerabilities, typically run in CI on every pull request. Useful only when high-severity findings block the build rather than generate advisory reports.

- **Secret scanning** — Automated detection of credentials and keys in commits, blocking them before they reach the repository. Effective only when configured to block, not warn.

- **Secret management** — Storing credentials and keys in a managed secret store rather than in source or config, so hardcoded secrets become a deploy-time failure and rotation happens in one place.

- **Egress proxy** — A network chokepoint through which outbound traffic must pass and which enforces a destination allow-list. Makes SSRF structurally hard regardless of application-layer bypasses, because the server cannot reach unintended destinations even if the application code is tricked into requesting them.

- **Threat modeling** — A lightweight, up-front analysis of a feature's trust boundaries and the controls that must sit on them, done before code is written. Produces a record of what was considered, what was chosen, and what residual risk remains.

- **Exploitability** — How realistically and easily a vulnerability can be exploited in a specific deployment context. Combined with blast radius to prioritize remediation over raw scanner severity labels.

- **Blast radius** — The scope of damage an exploited vulnerability can cause. Used alongside exploitability to rank residual risks: high exploitability × high blast radius demands immediate remediation.

- **Security theater** — Controls that provide reassurance without meaningfully reducing risk. The master identifies and rejects these in favor of structural controls, and explicitly documents the rejection.

- **Default-deny** — An authorization posture where access is refused unless explicitly granted, so a forgotten check fails safe. The centralized authorization layer must default to deny; a missing permission declaration must produce a 403, not an open response.

---

## Going deeper

**Read:**

- Adam Shostack's *Threat Modeling: Designing for Security* is the canonical long-form treatment of the up-front analysis this lesson describes. Focus on the STRIDE framework as a structured way to name threat classes against each trust boundary.
- The OWASP ASVS (Application Security Verification Standard) is a structured catalog of the verifiable behaviors a secure application should exhibit — useful as a checklist for auditing whether your structural controls are actually in place.
- The OWASP Cheat Sheet series has specific, current guidance on each class: the Injection Prevention Cheat Sheet, the XSS Prevention Cheat Sheet, the Access Control Cheat Sheet, and the SSRF Prevention Cheat Sheet are worth reading in full to verify that your structural controls match current recommended practice.

**Practice:**

- Run a threat model on one new feature your team is planning. Time-box it to thirty minutes. Produce a trust boundary diagram (even a rough sketch), name the controls on each boundary, and produce the residual risk table from the artifact template in this lesson. Compare what you find doing this before implementation versus what the code review would have caught after.
- Audit your current codebase for escape-hatch usage: search for raw query calls, `dangerouslySetInnerHTML`, `| safe`, `eval`, and equivalent patterns in whatever stack you work in. For each one, ask whether it has a suppression comment with a justification and whether the justification holds up.
- Run a SAST tool against a codebase you know. Before looking at the findings, write down the top three vulnerability patterns you expect to see. Compare the prediction to the output. The gap between what you expected and what the scanner found is your personal threat-model calibration error.

**Bridge — this rung closes the ladder:**

You started at Rung 1 naming the flaw classes from the outside. You end here at Rung 10 designing systems where those classes cannot exist. The distance between those two points is the entire discipline: understanding what untrusted input is and where it flows (Rungs 1–2), learning to spot and kill each class structurally (Rungs 3–7), developing the eye to read someone else's code for attack paths (Rung 8), building the repertoire of fix patterns and verification habits (Rung 9), and now internalizing all of it as an architectural property rather than a checklist.

The master's characteristic move is to ask, for every feature, not "did we fix the vulnerabilities" but "did we build a system where these vulnerabilities are hard to introduce in the first place?" Security as a designed property, not an afterthought. That is the full ladder.
