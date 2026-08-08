# L01 — One String, Many Destinations

## Intuition

Picture a single piece of freight — one string, submitted once by a user — that then gets loaded onto six different trucks headed to six different countries. Customs at each border has its own definition of contraband. The SQL border confiscates unescaped quotes. The HTML border confiscates unescaped angle brackets. The shell border confiscates unescaped spaces and semicolons. The filesystem border confiscates `../`. Clearing customs at the first border proves nothing about the other five. And critically: the freight itself never changes. What changes is what "safe" means at each destination.

Most developers reach for a single mental model — "sanitize the input" — and stop there. That model quietly assumes there's one gate and one guard. In real systems there's one *source* (where the value entered) and an unpredictable, often-growing number of *sinks* (every place that value later gets interpreted as something other than inert text). The subject line a user types into a support-ticket form can end up inside a SQL `INSERT`, inside an HTML `<h2>` on a dashboard, inside a shell command that generates a thumbnail, inside a filename on disk, inside a Handlebars email template, and inside an audit-log line — six trucks, one payload, six different sets of rules.

Here's the part that trips up even experienced engineers: the string doesn't get *more* or *less* dangerous depending on where it came from. `Robert'); DROP TABLE tickets;--` is a perfectly ordinary, printable, reasonably-short string. It is dangerous only in relation to a specific sink that will parse the quote and semicolon as syntax. Ask "is this input dangerous?" and you're asking an unanswerable question — dangerous *to what*? Ask "is this input safe to hand to the SQL sink? To the shell sink? To the HTML-attribute sink?" and you get six separate, answerable questions with six separate, correct techniques.

This lesson is about seeing that shape clearly before you touch any code: draw the map first, patch the gaps second. Everything else in this guide — allowlists, canonicalization, parameterization, context-aware encoding — is a specific technique for closing one specific gap on that map. If you don't have the map, you don't know which techniques you even need, and you'll default to the one technique everyone reaches for first ("sanitize on the way in"), which is exactly the one that scales worst across many sinks.

## What's actually happening

**Source.** A source is any point where a value crosses from a context you don't fully control into a context you do. Sources hide in more places than the obvious HTTP body:

- Request bodies, query strings, and route params — the obvious one.
- HTTP headers you read for logic, not just logging: `User-Agent`, `Referer`, `X-Forwarded-For`, custom auth headers.
- Cookies, including ones your own frontend set but a browser extension or a proxy could have altered in transit.
- Uploaded file *names*, not just file contents — `../../etc/passwd.jpg` is a source before the bytes inside the file matter at all.
- Webhook payloads from third parties (Stripe, GitHub, a partner API) — trusted-looking envelope, untrusted body.
- Responses from other internal microservices — "internal" does not mean "already validated for your sink's purposes."
- Message-queue payloads, CSV/Excel imports, environment variables set by CI/CD.
- **Data read back out of your own database.** This is the one people forget entirely. If a value was written at time T1 by a user, it is still untrusted input at time T2 when a different code path reads it and hands it to a new sink. Validation that ran once on write does not retroactively make every future read safe — the later sink might care about things the original validation never checked. This is *second-order* (stored) injection, and it's why "it's already in our database" is not a security argument.

```mermaid
sequenceDiagram
    participant U as User
    participant Write as App (write path, T1)
    participant DB as Database
    participant Read as App (read path, T2)
    participant Sink as New sink, e.g. thumbnail job

    U->>Write: Submit value
    Write->>Write: Validate for "reasonable subject line"
    Write->>DB: Store raw canonical value
    Note over DB: Months later, a new feature is added
    Read->>DB: Read the same stored value
    Read->>Sink: Hand value to a sink T1's validation never anticipated
    Note over Sink: No shell-metacharacter check ever ran
```

*The value is validated once, at T1, for a sink that didn't exist yet — by T2 it is untrusted again.*

**What counts as "untrusted."** Untrusted doesn't mean "typed by a malicious user." It means: *this value crossed a boundary where you cannot prove, by construction, that it already satisfies the assumptions the next piece of code is about to make about it.* A value from your own company's other microservice is untrusted at your service's boundary, even though a colleague wrote the code that produced it, because you don't control its release cycle, its input validation, or whether someone adds a new field to it next sprint. A value you validated yourself, six months ago, on write, is untrusted again the moment a new code path reads it for a purpose the original validation didn't anticipate. Trust is a property of a specific boundary crossing at a specific moment, not a property that a value earns once and keeps forever.

**Sink.** A sink is any interpreter that will parse part of the string as *syntax* rather than just *data*. SQL engines, HTML/DOM renderers, JavaScript engines, shells, filesystem path resolvers, template engines, XML/LDAP/NoSQL query parsers, and log formatters (which downstream tools like SIEMs or log viewers may themselves render as HTML) are all sinks. The defining property of a sink is that some substring of your "harmless" data — a quote, an angle bracket, a semicolon, a `../`, a `{{` — has a *second meaning* to that interpreter. Your application's raw internal representation of the value should have exactly one meaning: it's data. Each sink is where that guarantee gets tested, and it gets tested independently at every sink, every time.

**The pipeline.** Draw it as a fan-out, not a straight line:

```
                                          ┌─→ SQL sink          (needs: parameterized query)
                                          ├─→ HTML body sink    (needs: HTML-entity encode)
  source ──────→ validate ──────→ canonical
 (HTTP body,     (shape, length,   storage  ├─→ HTML attr sink   (needs: attribute-entity encode)
  header,         type, allowlist) (raw,    ├─→ shell argv sink  (needs: argv array, no shell)
  webhook,                          not     ├─→ filesystem sink  (needs: canonical-path containment)
  DB re-read)                       pre-    ├─→ template sink    (needs: engine auto-escape intact)
                                    encoded) └─→ log sink         (needs: log-safe / newline strip)
```

```mermaid
flowchart LR
    S["Source<br/>(HTTP body, header, webhook, DB re-read)"] --> V["Validate<br/>(shape, length, type, allowlist)"]
    V --> C[("Canonical storage<br/>raw, not pre-encoded")]
    C --> SQL["SQL sink<br/>needs: parameterized query"]
    C --> HB["HTML body sink<br/>needs: HTML-entity encode"]
    C --> HA["HTML attr sink<br/>needs: attribute-entity encode"]
    C --> SH["Shell argv sink<br/>needs: argv array, no shell"]
    C --> FS["Filesystem sink<br/>needs: canonical-path containment"]
    C --> TPL["Template sink<br/>needs: engine auto-escape intact"]
    C --> LOG["Log sink<br/>needs: log-safe, newline strip"]
```

*One canonical value, fanning out to seven sinks, each demanding its own sink-specific treatment right before it's used.*

The critical, easy-to-miss detail is that storage sits *between* validation and encoding, and storage should hold the raw canonical value — never a pre-encoded one. If you HTML-encode a value before storing it, and later that stored value needs to go into a SQL query or a shell argument, you've encoded it for the wrong destination — and you've also corrupted the data (`&amp;` is not what the user typed, and now every non-HTML sink sees the wrong string). Encoding is not a property of the *value*; it's a property of the *value-sink pair*. That's why it has to happen right before the sink, every time, independently for each branch of the fan-out — not once, near the source, for all of them at once.

**Two separate jobs, not one continuum.** It's tempting to think of "input validation" and "output encoding" as two strengths of the same dial — validate a little, encode a little, add up to "sanitized." They are not the same axis, they don't run at the same place, and they don't answer the same question:

| | Validation | Encoding |
|---|---|---|
| Question it answers | "Is this well-formed and permitted?" | "How do I write this so THIS interpreter can't parse it as syntax?" |
| Runs | Once, at/near the source | Every time, at/near each sink, per sink |
| Decision | Accept or reject the whole value | Transform the value (never rejects) |
| Knows about | The business rule (email shape, length, enum) | The destination grammar (SQL, HTML, shell, path) |
| Failure mode if skipped | Garbage/oversized/malformed data enters the system | Well-formed data still breaks out of its destination's syntax |

`Robert'); DROP TABLE tickets;--` is perfectly valid as *validation* sees it — it's a string, under 200 characters, printable Unicode, exactly what "free-text subject line" permits. Validation has no opinion on quotes; that's not its job. It's *encoding* (or, better, parameterization — L04) at the SQL sink that has to neutralize it. Conversely, a value can pass every encoding step flawlessly and still be wrong for the business: an attacker submitting a 50,000-character subject line, or a `priority` field of `"super-urgent"` instead of one of the three allowed enum values, sails through any encoder untouched — that's a validation failure, not an encoding one. You need both, running at different points, and you need to know which one is missing at each sink rather than reaching for whichever one you remembered first.

## The workflow

Do this for one real feature in your codebase before writing or reviewing any validation/encoding code:

1. **Pick one value.** Something a less-trusted party controls — a form field, a header, an uploaded filename. Don't start with "the whole request object"; start with one string you can name.
2. **Name the source.** Where does it enter, and through what boundary (public API, internal service call, admin tool, batch import, webhook)? Note whether it's re-read from storage anywhere downstream — that re-read is a second source, at a second trust boundary, even though the value "already went through validation once."
3. **Trace every sink.** Follow the value through the codebase — grep for the variable/column name across services, background jobs, templates, log statements, exporters, notification senders. A useful starting search is the database column name itself, not just the request-body key, since that's what catches the second-order reads:
   ```
   grep -rn "subject" --include="*.js" --include="*.ts" --include="*.hbs" src/ jobs/ scripts/
   ```
   Then, for every hit, ask "does this line hand the value to an interpreter, or just move it around?" Don't stop at the first sink you find. This step is where teams usually discover sinks they'd forgotten existed: the nightly export job, the Slack notifier, the PDF generator, the log aggregator's HTML dashboard.
4. **Classify each sink's destination language.** SQL, HTML body, HTML attribute, JS string, URL, shell argv, filesystem path, template syntax, log line, XML/LDAP query, NoSQL operator — each is a distinct grammar with distinct dangerous characters and distinct escaping rules. "It's all going into a web page" is not specific enough; body and attribute context inside the same page need different treatment.
5. **For each sink, ask the two questions separately.** (a) Was this value validated at the source for the constraints that matter — length, charset, format, allowed values? (b) Is it correctly transformed for *this* sink's grammar right before it's handed to the interpreter? Answer both, independently, per sink. A "yes" on one is not evidence for the other.

```mermaid
flowchart TD
    Q1{"Validated at the source?"}
    Q1 -->|No| Q2a{"Encoded correctly at this sink?"}
    Q1 -->|Yes| Q2b{"Encoded correctly at this sink?"}
    Q2a -->|No| Both["Missing job: Both"]
    Q2a -->|Yes| ValOnly["Missing job: Validation"]
    Q2b -->|No| EncOnly["Missing job: Encoding"]
    Q2b -->|Yes| NoneMissing["Missing job: None"]
```

*The two questions are independent — a "yes" on validation tells you nothing about the encoding answer, and vice versa.*

6. **Mark the gap and prioritize fixes nearest the sink first.** Fix the sink-side control — parameterized query, context-aware encoder, argv-array exec, path containment check — because that's what actually closes the vulnerability class for that sink, regardless of what slips past validation. Then tighten source-side validation as defense-in-depth on top. Validation alone never covers every sink's syntax; encoding alone without validation still lets malformed/oversized/wrong-type garbage into the system. When triaging limited time: encoding-at-the-sink stops the exploit; validation-at-the-source stops the noise and reduces the attack surface reaching every sink downstream.

## Produce the artifact

The artifact is a **boundary map**: one value, every source, every sink, and an explicit call on which job — validation, encoding, both, or neither — is missing today. Pick a real feature in your own codebase and build this table. Below is a worked example for a support-ticket system's `subject` field, at the level of concreteness to aim for.

**Feature:** Create Support Ticket. **Value traced:** `subject` (free-text field, intended max 200 chars).

**Source:** `POST /api/tickets` body, `subject` field. Also re-entered as a source at read-time whenever it's pulled from `tickets.subject` in the database for any of the sinks below (second-order).

| # | Sink | Where in the code | Destination syntax | Validation present? | Encoding present? | Missing job | Fix |
|---|---|---|---|---|---|---|---|
| 1 | Ticket insert | `db.query("INSERT INTO tickets (subject) VALUES ('" + subject + "')")` | SQL string literal | No length/charset check | No — raw string concatenation | **Both** | Parameterized query + length/charset validation at intake (L04) |
| 2 | Agent dashboard list | `<h2>${ticket.subject}</h2>` in React/EJS, autoescaping enabled | HTML body | N/A (encoding covers this class) | Yes — framework auto-escapes | None | None — but confirm no `dangerouslySetInnerHTML` / `{{{ }}}` escape hatch nearby |
| 3 | Admin search tooltip | `` `<div title="${ticket.subject}">` `` built via manual template string | HTML attribute | N/A | **No** — body-context escaping doesn't cover attribute breakout via `"` | Encoding | Attribute-context encoder, not HTML-body encoder (L05) |
| 4 | Thumbnail-gen job | `exec("thumbgen --title=" + subject)` | Shell argv | No charset check | No — shell metacharacters (`;`, `` ` ``, `$()`) unneutralized | **Both** | `execFile`/argv-array, never invoke a shell + reject control chars at intake (L06) |
| 5 | PDF export filename | `` fs.writeFile(`/exports/${slugify(subject)}.pdf`) `` | Filesystem path | Slugify strips most chars, not verified against `../` after edge-case bugs | Partial | Validation | Canonical-path containment check after slugify, not trust in the slugifier alone (L06) |
| 6 | Confirmation email | Handlebars template `` Your ticket "{{subject}}" was created `` | Template interpolation | N/A | Yes — Handlebars `{{ }}` auto-escapes by default | None | Confirm no one switched to `{{{ }}}` for "rich text" later |
| 7 | Audit log | `` logger.info(`ticket created: subject=${subject}`) `` | Log line, later rendered as HTML in a log-viewer dashboard | No | No — newlines/log-viewer HTML unescaped | **Both** | Strip/escape newlines (log forging) + HTML-encode if the viewer renders logs as HTML (L07) |

Notice the pattern: rows 2 and 6 are fine *because* the framework's default auto-escaper matches the sink's context exactly. Row 3 looks similar — also "HTML" — but is broken, because attribute context needs a different encoder than body context, and the framework's autoescaping doesn't automatically follow you into a manually built template string outside its own templating system. Rows 1, 4, 5, and 7 are the classic non-HTML sinks people forget to map at all when they think "this is a display field."

The two riskiest rows, fixed:

```js
// Row 1 — SQL sink. Before: concatenation, no validation.
db.query("INSERT INTO tickets (subject) VALUES ('" + subject + "')");

// After: validate the shape at the source...
if (typeof subject !== "string" || subject.length === 0 || subject.length > 200) {
  throw new ValidationError("subject must be 1-200 characters");
}
// ...and parameterize at the sink, every time, regardless of what validation allowed through.
db.query("INSERT INTO tickets (subject) VALUES ($1)", [subject]);
```

```js
// Row 4 — shell sink. Before: subject flows straight into a shell string.
exec(`thumbgen --title=${subject}`);
// subject = "a; rm -rf /" is executed as two shell commands.

// After: no shell is invoked at all. subject is one argv element,
// passed directly to the OS process table — never parsed as command syntax.
execFile("thumbgen", ["--title", subject]);
```

```js
// Row 5 — filesystem sink. Before: trusting the slugifier to be a complete defense.
fs.writeFile(`/exports/${slugify(subject)}.pdf`, pdfBuffer);
// A slugify bug or an edge case that lets "." or "/" through turns this into
// a write anywhere on disk the process user can reach.

// After: validate the *result* against the destination directory,
// don't just trust the transform that produced it (L06 covers this in depth).
const target = path.resolve(EXPORT_DIR, `${slugify(subject)}.pdf`);
if (!target.startsWith(EXPORT_DIR + path.sep)) {
  throw new Error("resolved export path escaped the export directory");
}
fs.writeFile(target, pdfBuffer);
```

**The same shape, a different feature.** This isn't a ticketing-system quirk — pick almost any user-editable field in almost any product and the fan-out reappears. A chat app's `displayName`:

| Sink | Destination syntax | Missing job (typical) |
|---|---|---|
| Message bubble render | HTML body | Usually fine — framework auto-escapes |
| `@mention` autocomplete matcher | Regex/string comparison | Validation — needs canonicalization first (L03), or `Ａdmin` (fullwidth A) matches nobody and `Admin` impersonation slips through a naive filter |
| Public profile URL (`/u/${slug(displayName)}`) | Filesystem/URL path segment | Validation — same containment risk as the PDF export above |
| Moderation audit log | Log line | Both — same log-forging risk as row 7 above |

Same four questions, same two jobs, completely different feature. Once you've built one boundary map, you'll recognize the pattern in every text field your product has.

A quick way to triage a whole map at once — for each row, ask which symptom you'd see in production if that row's gap were exploited:

| Symptom you'd see | Sink most likely at fault | Missing job |
|---|---|---|
| Rows vanish, wrong data returned, schema errors in DB logs | SQL sink | Encoding (parameterization) |
| Script runs in another user's browser, session cookies stolen | HTML/JS sink, wrong context | Encoding (context-aware) |
| Background job spawns unexpected processes, disk/CPU spikes | Shell sink | Encoding (argv array) + validation |
| Files appear/overwritten outside the expected export directory | Filesystem sink | Validation (path containment) |
| Emails/Slack messages contain broken formatting or executed markup | Template sink | Encoding (auto-escape bypassed) |
| Log lines with fake timestamps, injected fields, or "\<script\>" that renders in the log viewer | Log sink | Both |

Build this table for your own feature with these columns: **Sink | Where in code (file:line or call site) | Destination syntax | Validation present? | Encoding present? | Missing job | Fix**. Six to ten rows is normal for one moderately-featured form field. If you can't find at least three sinks for a value that's stored and later read, you probably haven't traced far enough — check background jobs, exports, notifications, and logs before concluding a value only has one destination.

## Pitfalls

- **Sanitizing at the source and calling it done.** "We strip `<script>` tags on input" protects nothing at the SQL sink, the shell sink, or the attribute-context sink, and it also *destroys legitimate data* (a support ticket that's literally about HTML markup) for no security benefit at the sinks that actually mattered.
- **Treating validation as the injection fix.** Rejecting apostrophes to "prevent SQL injection" breaks `O'Brien` and `it's broken` while doing nothing for the shell/template/log sinks the same value reaches. Injection is closed by parameterization/encoding at the sink; validation's job is shape and business rules, not syntax-safety.
- **One encoding for all HTML-ish sinks.** HTML-body encoding (`&lt;`, `&gt;`) does not neutralize an attribute-context breakout via `"`, nor a `javascript:` URL sink, nor a JS-string context inside a `<script>` block. Each needs its own encoder — this is the entire subject of L05.
- **Trusting a value because "it already passed validation."** Second-order injection: the value was validated when a user submitted it, then read back out of the database months later and handed to a new sink with requirements the original validation never checked (validated for "reasonable subject line," never checked for shell metacharacters because no one anticipated the thumbnail job would exist yet).
- **Forgetting the sinks that aren't "the app."** Nightly exports, admin CLIs, internal-only endpoints, batch jobs, and third-party webhook forwarders often reuse the same stored value without passing through the same validation/encoding layer the public-facing controller uses. If encoding lives in HTTP-response middleware, background jobs bypass it silently and nobody notices until an incident.
- **CSV/spreadsheet formula injection.** A `subject` value of `=cmd|' /C calc'!A1` exported to CSV and opened in Excel executes as a formula — a sink most teams never put on the map at all because "it's just an export."
- **Encoding too early, breaking correctness.** Pre-encoding for HTML and storing the encoded value corrupts every non-HTML sink downstream and often double-encodes when it does reach an HTML sink later (`&amp;amp;quot;`), which is both a security smell and a visible bug users report.

## Terms used

- **Source** — any point where a value crosses from a less-trusted context into your system: request params, headers, uploads, webhooks, queue messages, and reads from your own datastore.
- **Sink** — any interpreter that treats part of a string as syntax, not just data: SQL engines, HTML/DOM renderers, shells, filesystem resolvers, template engines, structured-query parsers, log formatters/viewers.
- **Trust boundary** — the crossing point between a context you don't control and one you do; every source sits at a trust boundary, and re-reading stored data for a new purpose crosses it again.
- **Validation** — accept/reject logic at (or near) the source that checks a value is well-formed and permitted (type, length, range, format), independent of any particular sink.
- **Encoding** — a sink-specific, non-rejecting transformation applied immediately before a value reaches an interpreter, so the interpreter cannot parse any part of it as syntax.
- **Second-order (stored) injection** — a payload that passes validation on write and only becomes dangerous when read back out and routed to a sink the original validation didn't account for.
- **Context** — the specific sub-grammar of a sink a value lands in (HTML body vs. HTML attribute vs. JS string vs. URL are four different contexts within "HTML/JS," each needing its own encoder — see L05).
- **Canonical storage** — holding the raw, un-encoded, normalized form of a value in the database, so each sink can apply its own correct encoding at read time instead of inheriting whatever encoding was applied for a different sink at write time.

## Going deeper

- Next: [[./L02-designing-allowlists.md]] — turning "what's permitted" into a concrete validation design instead of chasing a blocklist.
- [[./L03-canonicalize-before-validate.md]] — why the boundary map's validation column is worthless if the value isn't in one canonical form first.
- [[./L04-parameterization-beyond-sql.md]] — the structural fix for row 1 and row 4 above, generalized past SQL to every interpreter.
- [[./L05-context-aware-encoder.md]] — the structural fix for row 3 above: building an encoder that knows which HTML/JS/URL context it's in.
- [[./L06-shell-and-filesystem-hardening.md]] — closing rows 4 and 5: argv-array execution and canonical-path containment.
- [[./L07-long-tail-of-interpreters.md]] — closing row 7 and the sinks people never think to list: templates, log viewers, NoSQL/LDAP queries.
- [[./L08-compensating-controls-without-theater.md]], [[./L09-fuzzing-and-exploit-then-fix.md]], [[./L10-safe-path-by-default.md]] — defense in depth, verification, and org-wide default-safety once the per-feature map is second nature.
- Corpus context: [[../owasp-top-10/_index.md]] (injection and XSS as named vulnerability classes this lesson generalizes beneath), [[../threat-modeling/_index.md]] (source/sink tracing is a form of data-flow threat modeling), [[../regex/_index.md]] (allowlist validators are usually regex-shaped — see L02), [[../relational-databases/_index.md]] and [[../express/_index.md]] / [[../nodejs/_index.md]] (where sinks 1 and 4 above actually live in a real stack).
