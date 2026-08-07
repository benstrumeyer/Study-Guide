# L02 — Reading a SAST Report Like an Engineer

**One-line:** Understand taint tracking well enough to know which findings are real without running the code.

## Intuition

A SAST (Static Application Security Testing) tool is a very fast, very literal reader. It never runs your app, never sends a request, never sets a breakpoint. It reads source text, builds a model of your code (an AST, a call graph, sometimes a simplified dataflow graph), and asks one repeating question: *if I trace this value from where it enters the program to where it gets used dangerously, does anything stand between the two?*

Think of it like a copy editor who has memorized every sentence pattern that has ever caused a car crash — "if a sentence starts with an unverified claim and ends in a command, flag it" — but who has never actually driven the car and has no idea whether the road is closed, whether there's a guardrail, or whether that sentence is even reachable from the front page. Most of what it flags is *structurally plausible danger*, not *proven danger*. Some of it is real. Some of it is a pattern that looks dangerous but is guarded three lines up by code the tool didn't understand. Some of it is dead code nobody has called since 2019.

The job of an engineer reading a SAST report is not to trust the tool's verdict — it's to trust the tool's *pointer*. It found a source (attacker-controlled input) and a sink (a dangerous operation) that are connected by *some* path. Your job is to walk that path yourself, in your head, and decide: is this path actually open, and does anything sanitize the value along the way? That single skill — reading a taint flow and mentally executing it — is what separates an engineer who can triage a 200-finding SAST report in an afternoon from one who either rubber-stamps everything "false positive" to make the pipeline green, or panics and reopens tickets for code that's been provably safe since the last refactor.

## What's actually happening

Every SAST finding is built from three ingredients:

- **Source** — a point where attacker-influenced data enters your program. HTTP request params/body/headers, query strings, file uploads, environment variables in some threat models, data read back from a database that was itself written by an untrusted actor (second-order/stored injection).
- **Sink** — a dangerous operation: building a SQL query, writing to `innerHTML`/rendering unescaped HTML, opening a file path, spawning a shell command, deserializing an object, making an outbound HTTP request from a URL you don't control.
- **Taint flow** — the sequence of assignments, function calls, and returns connecting source to sink. Somewhere in that flow there may be a **sanitizer** (parameterized query binding, HTML-escaping, an allowlist regex, `path.resolve` + prefix check, schema validation) that neutralizes the taint. If a sanitizer sits between source and sink, the finding is a false positive — *if* the tool doesn't already know about that sanitizer.

Tools differ in how faithfully they model this:

- **Pattern-matching / lightweight taint** (Semgrep in its default and `taint-mode` rules, ESLint security plugins) does mostly syntactic matching plus a shallow, often single-function taint model. Fast, easy to run in CI on every PR, but it over-approximates: any function call it doesn't recognize as a sanitizer, it treats as taint-preserving. This produces a lot of false positives on codebases with custom validation helpers.
- **Interprocedural dataflow analysis** (CodeQL, Checkmarx, Fortify, Coverity) builds a real call graph and tracks values across function and even file boundaries, and ships models for common frameworks (Express, Django, Spring) so it knows, for example, that `res.json()` auto-escapes but `res.send(html)` doesn't. Higher fidelity, but slower, and it still misses dynamic dispatch, reflection, and anything resolved at runtime (config-driven routing, `eval`, dynamically required modules).

Neither tool "knows" your app's actual reachability from the internet, your auth model, or your deployment topology. That's why a finding is not automatically a vulnerability — it's a **candidate**.

| Tool style | Examples | Analysis depth | Speed | Typical false-positive rate |
|---|---|---|---|---|
| Pattern/syntactic | Semgrep (default rules), ESLint security plugins | Local, mostly single-function | Seconds, runs on every PR | High on codebases with custom sanitizers |
| Lightweight taint mode | Semgrep taint-mode, Bandit (Python) | Shallow interprocedural | Seconds–minutes | Medium |
| Full interprocedural dataflow | CodeQL, Checkmarx, Fortify, Coverity | Cross-file call graph, framework-aware sinks/sources | Minutes, often run async off the PR path | Lower, but non-zero on dynamic dispatch and reflection |

The practical upshot: fast/syntactic tools are what you run as a blocking PR check because they're cheap; deep/interprocedural tools are what you run nightly or weekly because they're expensive but catch more of the flow. Neither tier removes the need for the triage skill in this lesson — it only changes how much of the tracing work the tool has already done for you before you start reading.

### Findings vs. CWE vs. severity

A finding is the tool's structured claim: *rule X matched at file:line, and it maps to CWE-Y*. CWE (Common Weakness Enumeration) is the *class* of bug — CWE-89 is SQL Injection, CWE-79 is Cross-Site Scripting, CWE-22 is Path Traversal, CWE-78 is OS Command Injection, CWE-918 is SSRF, CWE-502 is Insecure Deserialization. CWE tells you *what kind* of bug it is, not how bad it is in your app.

Severity, as printed by the SAST tool, is usually a static property of the rule (SQL injection rules are almost always "High/Error"; a missing `X-Content-Type-Options` header rule is "Low/Info") combined with the tool's confidence in the match (did it see a clean, unbroken taint path, or did it have to guess across a branch it couldn't fully resolve?). This is different from CVSS, which is the scoring system used for *known, disclosed* vulnerabilities — mostly relevant to dependency findings (see L03) — because CVSS needs a specific exploit scenario to score, and a raw SAST finding in your own first-party code doesn't have one yet. What you actually need to prioritize on is **severity × reachability × exposure**, not the tool's severity column alone: a "High" SQL injection rule firing on an admin-only internal script that only runs against a hardcoded input is a lower real-world priority than a "Medium" reflected-XSS finding sitting on your public login page.

## The workflow

1. **Run the scanner against the repo.** Example with Semgrep, using a security-focused ruleset:
   ```
   semgrep scan --config p/security-audit --config p/owasp-top-ten --json --output report.json .
   ```
2. **Open one finding at a time.** Each finding gives you: file, line, rule ID, a CWE tag, a message describing source and sink, and a severity/confidence pair. A raw entry looks like this:
   ```json
   {
     "check_id": "javascript.express.security.audit.express-sqli.express-sqli",
     "path": "routes/reports.js",
     "start": { "line": 24 },
     "extra": {
       "message": "Detected string concatenation with a non-literal variable in a SQL statement.",
       "metadata": { "cwe": ["CWE-89: SQL Injection"], "owasp": ["A03:2021 - Injection"] },
       "severity": "ERROR"
     }
   }
   ```
3. **Trace backward from the sink to find the source.** Open `routes/reports.js:24`. Walk up the function until you find where the tainted variable first got its value. Is it `req.query`, `req.body`, `req.params`, a header, a file name from an upload — or is it a hardcoded constant, a config value, or something only an authenticated admin with a specific role can set?
4. **Trace forward from the source to the sink, hop by hop.** At every assignment or function call in between, ask: *does attacker-controlled content survive this hop unchanged (or attacker-influenced), and is there a sanitizer here?* A sanitizer for SQLi is parameter binding (`?` placeholders / prepared statements), not string escaping you wrote yourself. A sanitizer for path traversal is `path.resolve()` **plus** a check that the result still starts with the intended base directory — `path.join` alone does not sanitize `../../etc/passwd`.
5. **Classify the finding:**
   - **Confirmed** — the path from source to sink is real, reachable from an untrusted entry point, and no effective sanitizer sits between them.
   - **False positive** — the tool matched the pattern, but either the "source" isn't actually attacker-controlled (hardcoded, admin-only, build-time constant), the "sink" isn't actually dangerous in this specific call (e.g., a query built entirely from an internal enum), or a sanitizer exists that the tool's rule doesn't model (a custom validator function, a framework auto-escape it isn't aware of).
   - **Accepted risk** — the finding is real (there is a genuine, unsanitized taint path), but it is intentionally not being fixed right now because a compensating control reduces the practical risk (network segmentation, auth-gated/internal-only endpoint, WAF rule) or the fix cost currently outweighs the exposure. This classification is only valid with a named owner and a re-review date — an accepted risk with no owner and no expiry is just a finding nobody wants to deal with.

   Quick-reference for the three verdicts:

   | Question | Confirmed | False positive | Accepted risk |
   |---|---|---|---|
   | Is the taint path real (source → sink, unbroken)? | Yes | No — source isn't attacker-controlled, or a sanitizer blocks it | Yes |
   | Is an effective sanitizer present? | No | Yes (even if the tool doesn't recognize it) | No, but a compensating control exists outside the code path |
   | Does it get a ticket + SLA? | Yes | No — gets a scoped suppression instead | Logged with owner + expiry, not a fix-now ticket |
   | Re-reviewed later? | Closed once fixed | Re-checked only if the sanitizer changes | Yes — mandatory, on the expiry date |
6. **Write a one-sentence taint-flow justification for every row**, in the form *`<source>` (line N) flows [unmodified | through <sanitizer>] into `<sink>` (line M) → `<verdict>`*. This sentence is the artifact — it's what lets a reviewer six months from now (including future you) re-verify your call without re-deriving the whole trace.
7. **File it.** Confirmed findings become tickets with a severity-driven SLA (see L09). False positives get a scoped suppression (inline comment with the rule ID and reason, or a suppression file entry) tied to the specific line, never a blanket rule disable. Accepted risks get logged with owner + expiry so they resurface for re-review instead of rotting silently.

### Prioritizing the confirmed pile

Not every confirmed finding gets fixed today. Once you have your confirmed list, rank it by exposure, not just by the tool's severity label:

| Exposure | Confirmed + High/Critical severity | Confirmed + Medium/Low severity |
|---|---|---|
| Public, unauthenticated endpoint | Fix now, treat as an incident if already deployed | Fix this sprint |
| Authenticated, any logged-in user | Fix this sprint | Backlog, next sprint |
| Admin-only / internal-network-only | Backlog, next sprint | Backlog, low priority |
| Not reachable from any entry point yet (feature-flagged off, unused route) | Fix before the flag flips on | Track, no urgency |

This is the same reachability question from step 4 of the workflow, applied at the portfolio level instead of the single-finding level — it's the bridge into L09's SLA model.

### Worked trace, end to end

```js
// routes/search.js
app.get('/search', (req, res) => {
  const q = req.query.q;                       // (1) source: unauthenticated query param
  const results = db.searchProducts(q);
  res.send(`<h1>Results for ${q}</h1>` + renderList(results));   // (2) sink: raw HTML string
});
```
`req.query.q` (1) is attacker-controlled — no auth required on this route, no length or character restriction. It reaches `res.send()` (2) inside a template literal with no escaping function applied anywhere in between — no `escapeHtml()`, no framework auto-escape (`res.send` does not escape). One hop, no sanitizer, reachable from the internet. **Confirmed CWE-79 reflected XSS.**

Compare with:
```js
// services/pdfExport.js
const REPORT_ID_RE = /^[a-zA-Z0-9-]+$/;
function exportReport(reportId) {
  if (!REPORT_ID_RE.test(reportId)) throw new Error('invalid report id');
  exec(`wkhtmltopdf --url ${reportId} out.pdf`);   // sink the tool flags
}
```
The tool flags `exec()` with a non-literal argument as CWE-78 command injection — correctly, as a pattern. But the value is validated one line above against an allowlist regex that rejects spaces, semicolons, backticks, and shell metacharacters entirely; nothing that reaches `exec` can break out of the command. The taint path is real, but a sanitizer the tool doesn't model sits directly in front of the sink. **False positive** — with a one-line comment (`// nosemgrep: exec-command — reportId validated by REPORT_ID_RE above`) so the next person doesn't have to re-derive this.

## Produce the artifact

Below is a triaged findings table from a `semgrep scan --config p/security-audit` run against a small internal Node/Express service (`internal-tools/expense-approver`). Each row is the required artifact: verdict plus a one-sentence taint-flow justification.

**Finding 1 — `routes/reports.js:24`, CWE-89 SQL Injection**
```js
const dept = req.query.dept;
const rows = db.query(`SELECT * FROM expenses WHERE dept = '${dept}'`);
```
| Verdict | Justification |
|---|---|
| **Confirmed** | `req.query.dept` (source, unauthenticated query param) flows unmodified into a string-interpolated SQL query (sink) with no parameter binding — reachable from any request to `/reports`. |

**Finding 2 — `db/migrations/seed.js:10`, CWE-89 SQL Injection**
```js
const DEPTS = ['sales', 'eng', 'finance'];
DEPTS.forEach(d => db.query(`INSERT INTO depts (name) VALUES ('${d}')`));
```
| Verdict | Justification |
|---|---|
| **False positive** | The interpolated value `d` originates from a hardcoded array literal in this file, not from any request or external input, so there is no attacker-reachable source despite the string-concatenated-SQL pattern matching. |

**Finding 3 — `routes/search.js:12`, CWE-79 Reflected XSS**
```js
res.send(`<h1>Results for ${req.query.q}</h1>` + renderList(results));
```
| Verdict | Justification |
|---|---|
| **Confirmed** | `req.query.q` (source, unauthenticated) flows unmodified into a raw `res.send()` HTML string (sink) with no escaping function or framework auto-escape applied between them. |

**Finding 4 — `views/profile.ejs:8`, CWE-79 Stored XSS**
```ejs
<div class="bio"><%- user.bio %></div>
```
```js
// scripts/bulkImportUsers.js — bypasses the normal write path
db.users.update(id, { bio: row.bio });   // no sanitize-html call
```
| Verdict | Justification |
|---|---|
| **Accepted risk** | `user.bio` reaches an unescaped EJS output (`<%-`), and while the primary profile-edit endpoint sanitizes bio via `sanitize-html` before write, the ops-only `bulkImportUsers.js` script writes directly to the same field bypassing that sanitizer, so a real taint path exists; owner: platform-eng, restricted to an internal admin-run script with no direct network exposure, re-review by 2026-10-01 when bulk import is migrated to go through the same write path as the UI. |

**Finding 5 — `routes/download.js:17`, CWE-22 Path Traversal**
```js
const filename = req.params.filename;
res.sendFile(path.join(UPLOAD_DIR, filename));
```
| Verdict | Justification |
|---|---|
| **Confirmed** | `req.params.filename` (source) flows into `path.join(UPLOAD_DIR, filename)` (sink) with no canonicalization or prefix check, so a value like `../../.env` resolves outside `UPLOAD_DIR` and is served back to the requester. |

**Finding 6 — `services/pdfExport.js:9`, CWE-78 OS Command Injection**
```js
if (!REPORT_ID_RE.test(reportId)) throw new Error('invalid report id');
exec(`wkhtmltopdf --url ${reportId} out.pdf`);
```
| Verdict | Justification |
|---|---|
| **False positive** | `reportId` reaches `exec()` (sink) only after passing `REPORT_ID_RE.test()`, an allowlist regex rejecting anything but `[a-zA-Z0-9-]`, which the tool's rule doesn't recognize as a sanitizer — no shell metacharacter can survive to reach the sink. |

**Finding 7 — `services/webhookNotifier.js:15`, CWE-918 SSRF**
```js
const { webhookUrl } = req.body;
await axios.get(webhookUrl);
```
| Verdict | Justification |
|---|---|
| **Confirmed** | `webhookUrl` (source, from the request body of an authenticated-but-any-user endpoint) flows unmodified into `axios.get()` (sink) with no scheme, host, or IP-range allowlist, letting a caller point the server at internal-only addresses (e.g. `http://169.254.169.254/`). |

**Finding 8 — `utils/cache.js:41`, CWE-502 Insecure Deserialization**
```js
const raw = await redis.get(`session:${sessionId}`);
const session = nodeSerialize.unserialize(raw);
```
| Verdict | Justification |
|---|---|
| **Accepted risk** | `raw` (source, a Redis value) flows into `node-serialize.unserialize()` (sink), a known gadget-chain-exploitable deserializer, and the taint path is real; owner: platform-eng, current risk is reduced because the Redis instance is on a segmented internal network with no queue-processor write access to the `session:*` key namespace, tracked for migration to `JSON.parse` with a schema check by 2026-09-15. |

**Summary**

| # | File:Line | CWE | Verdict |
|---|---|---|---|
| 1 | routes/reports.js:24 | CWE-89 SQLi | Confirmed |
| 2 | db/migrations/seed.js:10 | CWE-89 SQLi | False positive |
| 3 | routes/search.js:12 | CWE-79 XSS | Confirmed |
| 4 | views/profile.ejs:8 | CWE-79 XSS | Accepted risk |
| 5 | routes/download.js:17 | CWE-22 Path traversal | Confirmed |
| 6 | services/pdfExport.js:9 | CWE-78 Command injection | False positive |
| 7 | services/webhookNotifier.js:15 | CWE-918 SSRF | Confirmed |
| 8 | utils/cache.js:41 | CWE-502 Insecure deserialization | Accepted risk |

Four confirmed findings become tickets today. Two false positives get inline suppressions scoped to their exact rule + line. Two accepted risks get logged with an owner and a hard re-review date — not closed, not forgotten.

## Pitfalls

- **Rubber-stamping "false positive" to turn CI green.** The single most common failure mode. Under deadline pressure, engineers dismiss findings without tracing the flow, because the tool is noisy and the pipeline is blocking. This is how confirmed SQL injection ships to production with a `// FP` comment next to it that nobody re-derived.
- **Trusting the tool's severity label over actual exploitability.** A "High" finding in a script only an internal admin can trigger, against a hardcoded value, is not actually high priority. A "Medium" finding reachable from an unauthenticated public endpoint often is. Severity is a property of the CWE class; priority is a property of your system.
- **Sanitizer blindness causing mass false positives.** If your codebase has a custom `escapeForShell()` or `validatePath()` helper the tool doesn't recognize, every call site downstream gets flagged. The fix is not to individually dismiss each one — write a custom rule extension or a taint-sink allowlist that teaches the tool about your sanitizer once, or you'll re-litigate the same trace every scan.
- **Scope blindness: stopping the trace at the function boundary.** Lightweight tools (and lazy humans) often only look one function deep. A value can be "sanitized-looking" locally but the actual dangerous use is three calls away in a different file. Always trace to the literal sink, not to the nearest function call that looks safe.
- **Treating "no path found in this scan" as "not exploitable."** Dynamic dispatch, reflection, `eval`, plugin systems, and config-driven routing are common blind spots for every SAST tool. Absence of a finding is not proof of absence of the bug — it's proof the tool's model didn't reach it.
- **Chaining blindness — dismissing low-severity findings that combine into something serious.** A path-traversal "arbitrary file read" rated Low next to an "insecure deserialization" rated Medium can chain into remote code execution if the traversal lets an attacker read a file that the deserializer then loads. Triage findings in the context of what's near them, not purely in isolation.
- **Accepted risk with no owner and no expiry.** This is a false positive with better paperwork. If nobody is on the hook to re-look at it and there's no date forcing a re-review, it will still be "accepted" five years and three security incidents later.
- **Suppression rot after refactors.** An inline suppression comment tied to a specific sanitizer call goes stale the moment someone deletes or moves that sanitizer without noticing the suppression referencing it. Suppressions need periodic re-validation, not permanence — this is exactly what L09's triage-at-scale process exists to catch.
- **Assuming compiled languages have fewer false positives than dynamic ones.** Duck-typed, dynamically-dispatched languages (Python, JS, Ruby) give static analyzers far less to reason about than typed, compiled ones — expect a meaningfully higher false-positive rate in JS/Python codebases and budget triage time accordingly.

## Terms used

- **Taint tracking** — the analysis technique of following a value from an untrusted origin through the program to see where it's used.
- **Source** — the point where attacker-influenced data enters the program (request params, headers, uploaded files, sometimes stored/second-order data).
- **Sink** — a dangerous operation that should never receive unsanitized attacker-influenced data (query builder, shell exec, HTML render, deserializer, outbound HTTP call).
- **Sanitizer / propagator** — code that neutralizes taint (parameterized queries, output encoding, allowlist validation, canonicalization + prefix check) as opposed to code that merely passes taint through unchanged.
- **CWE (Common Weakness Enumeration)** — the standard taxonomy for the *class* of bug (e.g., CWE-89 SQL Injection, CWE-79 XSS, CWE-22 Path Traversal, CWE-78 Command Injection, CWE-918 SSRF, CWE-502 Insecure Deserialization).
- **CVSS (Common Vulnerability Scoring System)** — a numeric severity score used mainly for known, disclosed vulnerabilities (CVEs) in dependencies; not typically assigned to a fresh first-party SAST finding, which instead gets a tool-defined severity/confidence pair.
- **False positive** — a finding where the flagged pattern matches but no real exploitable path exists (unreachable source, unmodeled sanitizer, or a sink that isn't actually dangerous in that call).
- **False negative** — a real vulnerability the scanner didn't flag at all, typically due to dynamic dispatch, reflection, or an unmodeled framework/sink.
- **Confidence vs. severity** — confidence is how sure the tool is that the match is a genuine taint path (based on how much of the flow it could resolve); severity is how bad the bug class is if the match is real. A finding can be high-severity, low-confidence.
- **Interprocedural analysis** — dataflow analysis that follows values across function and file boundaries, as opposed to single-function/local analysis.
- **AST pattern matching** — syntactic matching against the parsed structure of the code, without necessarily modeling runtime values or cross-function flow.
- **Suppression** — a scoped, documented decision to silence a specific finding at a specific location, with a stated reason (as opposed to disabling a whole rule globally).
- **Reachability** — whether a given code path can actually be triggered from an entry point an attacker controls (an unauthenticated route, a public API, a file an untrusted user can upload).

## Going deeper

- Sibling lessons: [[L01 Your First Vulnerability|./L01-your-first-vulnerability.md]] gives you the vocabulary this lesson assumes; [[L03 Your Dependencies Are Your Attack Surface|./L03-dependencies-are-attack-surface.md]] covers the sibling discipline — SCA — for bugs that live in dependencies rather than your own source; [[L09 Triage at Scale|./L09-triage-at-scale-signal-noise-slas.md]] scales this exact per-finding workflow to thousands of findings across dozens of repos; [[L10 The Architect|./L10-architect-org-wide-security-program.md]] covers how an org decides which SAST tool to standardize on and where it sits in the SDLC.
- Corpus guides: [[owasp-top-10|../owasp-top-10/_index.md]] for the vulnerability classes SAST rules are built around; [[threat-modeling|../threat-modeling/_index.md]] for reasoning about reachability and blast radius before you even run a scan; [[code-review|../code-review/_index.md]] for how SAST findings fit into a human review process; [[cicd-pipelines|../cicd-pipelines/_index.md]] for where in the pipeline these scans typically run.
- Hands-on: run `semgrep scan --config p/security-audit` against any real open-source repo you use and manually triage the first 15 findings using this lesson's workflow — you'll hit real sanitizer-blindness false positives within the first five. Then look up the **OWASP Benchmark** project, a deliberately-vulnerable Java test suite built specifically to measure a SAST tool's true/false positive and negative rates — running it (or reading published results) is the fastest way to build calibrated trust in any given tool's signal quality.
