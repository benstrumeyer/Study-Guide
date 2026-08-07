# L04 — Keep PII Out of Your Logs

**One-line:** Build the redaction discipline and tooling that stops PII from leaking into logs, traces, and error reports.

Logs are the leakiest system you own. Every other place PII lives — the database, the cache, the message queue — has an owner, a schema, and (if L01-L03 did their job) a classification. Logs have none of that by default. They're free text, written by whoever touched the code last, shipped to a third-party vendor, retained "for a while," and searchable by anyone with a support-tools role. This lesson is about closing that gap: making PII-in-logs a solved, boring, automated problem instead of a standing incident waiting to happen.

## Intuition

Think about how a `console.log` or `logger.info` call gets written. An engineer is debugging a payment failure at 11pm. They add `logger.info("charge failed", { user })` — dumping the whole user object because it's fast and it works. It ships. Nobody reviews it as a privacy decision because it doesn't look like one; it looks like a debugging statement. Six months later that log line has shipped a customer's email, phone number, and billing address to a log aggregator with a 2-year retention window and a support team that can grep it.

This is the core insight of this lesson: **logging is an uncontrolled write path to a PII store you didn't design.** Your database has migrations, access control, and a schema someone reviewed. Your logs have `printf` and vibes. Every `logger.info`, every `console.error`, every unhandled exception with a stack trace, every APM trace attribute, every webhook payload dumped for debugging — these are all PII copies you didn't inventory in L02's data map, protected with L08's access controls, or subject to L06's retention policy.

The fix isn't "tell engineers not to log PII." That's a policy, and policies don't survive 11pm debugging sessions. The fix is tooling that makes the safe thing the default thing: structured logging with typed fields, an allowlist (or regex-based denylist as a backstop) that scrubs known-sensitive shapes before anything leaves the process, and CI checks that catch raw PII-object logging before it merges.

## What's actually happening

There are four distinct places PII sneaks into telemetry, and each needs a different defense:

**1. Application logs.** The direct case — a developer logs a request body, a user object, an error context object that includes `req.user`. This is the most common and most fixable, because it's your code.

**2. Stack traces and error reports.** Exceptions carry local variables, function arguments, and sometimes entire request/response objects into your error tracking tool (Sentry, Rollbar, Bugsnag). A `TypeError: Cannot read property 'email' of undefined` might come with a full serialized object in the breadcrumb trail. This is dangerous because it's *implicit* — nobody wrote a log line, the crash reporter did it for them, and it's easy to forget error tracking is a logging pipeline too.

**3. Distributed traces and APM.** OpenTelemetry spans and metrics tags routinely get `user.email`, `customer.name`, or full URLs with query-string tokens attached as span attributes, because they're useful for debugging and nobody enforces attribute allowlists. Traces also tend to have the longest retention and the widest audience (every engineer with APM access, which is usually "everyone").

**4. Third-party sinks.** Once a log line exists, it fans out: shipped to Datadog/Splunk/CloudWatch, forwarded to a SIEM, sometimes mirrored into a data warehouse for "log analytics." Each hop is a new sub-processor (see L11's third-party governance) that now holds a copy of whatever leaked. Blast radius compounds with every hop — this is why redaction has to happen **before** the log leaves the process, not "somewhere downstream."

The mental model: **treat log output as an untrusted external API response, and PII as something that must be explicitly allowed to cross it — never implicitly.** Default-deny, not default-allow.

### Two competing designs: denylist regex vs. allowlist schema

| | Denylist (regex/pattern scrubbing) | Allowlist (structured schema) |
|---|---|---|
| How it works | Scan every log line for patterns that *look like* PII (email regex, SSN regex, credit card Luhn check) and mask matches | Define exactly which fields a log event is permitted to carry; anything not on the list is dropped or the whole log call is rejected |
| Catches unknown PII | Yes — catches PII nobody thought to declare | No — a new field with PII in it silently gets dropped (safe) or silently passes (unsafe, if the allowlist is too loose) |
| False positives | High — a regex that matches "email-shaped strings" will also mask a support ticket ID, a UUID, part of a stack trace | Low — you know exactly what's allowed |
| False negatives | High — PII that doesn't match a known pattern (a full name, a street address, a free-text "notes" field) sails through untouched | Low, but only as good as your schema — if `notes: string` is on the allowlist, it can carry anything |
| Engineering cost | Low upfront (drop in a regex library), but the regex list grows forever and needs constant tuning | Higher upfront (every log call site needs to be reasoned about), pays off over time as the org's log volume grows |
| Best fit | Backstop / defense-in-depth, catching what slips past the allowlist. Also the *only* option for logs you don't control (framework logs, third-party library output). | Primary control for your own application's structured log events |

**The real answer is both, layered.** Allowlist at the point of emission (structured logging with a typed schema), regex-based scrubbing as a last-resort backstop in the transport/middleware layer for anything that escapes the schema (framework logs, stack traces, raw stdout).

## The workflow

Here's the concrete sequence for retrofitting redaction into an existing service, or building it in from day one.

**Step 1 — Inventory your log call sites and PII fields.** Reuse the data map from L02. For every field classified as direct-identifier or sensitive-category, grep your codebase for places it could reach a logger: `logger.*`, `console.*`, exception handlers, HTTP client interceptors that log request/response, and any middleware that logs the raw request.

```bash
# Cheap first pass: find log calls near known PII field names
rg -n "logger\.(info|warn|error|debug)\(.*\b(email|ssn|phone|address|dob|password)\b" src/
```

This will never be complete — that's what step 4's CI check is for — but it tells you where the bodies are buried today.

**Step 2 — Move to structured logging.** Stop interpolating strings. Every log call should take a message plus a flat object of typed fields, not a free-text sentence with data baked in.

```javascript
// Before — free text, PII baked into an unstructured string, unscannable
logger.info(`Charge failed for ${user.email} (${user.phone}), card ending ${card.last4}`);

// After — structured, every field named and typeable
logger.info('charge_failed', {
  userId: user.id,
  cardLast4: card.last4,
  failureCode: charge.failureCode,
});
```

Structure is the prerequisite for automated redaction — you can't safely scrub a sentence, but you can safely scrub a field named `email`.

**Step 3 — Wire a redaction filter into the logging pipeline.** This is the artifact for this lesson: middleware that sits between "code calls logger.info(event, fields)" and "bytes leave the process," and strips or masks anything that matches a sensitive-field allowlist or a PII-shaped regex.

**Step 4 — Backstop with pattern-based scrubbing** for the stuff structured logging can't reach: stack traces, third-party library logs, raw error objects from crash reporters.

**Step 5 — Enforce it in CI**, not just at runtime. A pre-commit or CI lint rule that flags `logger.*(...)` calls passing a raw `user`, `req.body`, `req.user`, or other known-PII-bearing object literal directly (rather than a hand-picked field list) catches the mistake before it merges, which is far cheaper than catching it after the log line has already shipped PII for three weeks.

**Step 6 — Configure your crash reporter and APM to redact by default.** Sentry, Datadog, and most APM vendors ship a `beforeSend` / scrubbing hook — use it, and set an org-wide default deny list (cookies, auth headers, password fields, common PII field names) rather than relying on every team to configure it per-project.

**Step 7 — Verify with before/after samples**, not just code review. Run representative traffic (or a fixture) through the pipeline with logging turned on, capture the raw output before the filter and the filtered output after, and diff them. This is the proof artifact — see below.

## Produce the artifact

Build a redaction filter wired into a sample logging pipeline (Node/Pino shown; the same shape applies to Python/structlog, Go/zap, Java/Logback). The artifact has three pieces: (1) an allowlist-driven redactor, (2) a regex backstop for anything unstructured, (3) before/after log samples proving the leak is closed.

**1. The redaction config — an explicit denylist of field paths, plus regex patterns as backstop:**

```javascript
// redaction-config.js
const SENSITIVE_FIELD_PATHS = [
  'email', 'user.email', 'customer.email',
  'phone', 'phoneNumber', 'user.phone',
  'ssn', 'socialSecurityNumber',
  'address', 'billingAddress', 'shippingAddress',
  'dob', 'dateOfBirth',
  'password', 'token', 'apiKey', 'authorization',
  'card.number', 'card.cvv', 'cardNumber',
  '*.password', '*.email', // wildcard: match at any depth
];

const PII_PATTERNS = [
  { name: 'email', re: /[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}/g },
  { name: 'ssn', re: /\b\d{3}-\d{2}-\d{4}\b/g },
  { name: 'credit_card', re: /\b(?:\d[ -]*?){13,16}\b/g },
  { name: 'phone', re: /\b(\+?1[-.\s]?)?\(?\d{3}\)?[-.\s]?\d{3}[-.\s]?\d{4}\b/g },
];

module.exports = { SENSITIVE_FIELD_PATHS, PII_PATTERNS };
```

**2. The redactor — allowlist-style field stripping via Pino's built-in `redact`, plus a regex pass on the serialized message as backstop:**

```javascript
// logger.js
const pino = require('pino');
const { SENSITIVE_FIELD_PATHS, PII_PATTERNS } = require('./redaction-config');

function scrubPatterns(str) {
  let out = str;
  for (const { name, re } of PII_PATTERNS) {
    out = out.replace(re, `[REDACTED:${name}]`);
  }
  return out;
}

const logger = pino({
  redact: {
    paths: SENSITIVE_FIELD_PATHS,
    censor: '[REDACTED]',
  },
  hooks: {
    // backstop: after structured redaction, scrub the serialized
    // output for anything that still looks PII-shaped (e.g. a
    // free-text 'notes' or 'message' field, or a raw stack trace)
    logMethod(inputArgs, method) {
      const scrubbed = inputArgs.map((arg) =>
        typeof arg === 'string' ? scrubPatterns(arg) : arg
      );
      return method.apply(this, scrubbed);
    },
  },
});

module.exports = logger;
```

**3. Wiring it into request middleware (Express example) so every request log goes through the same filter:**

```javascript
// middleware/requestLogger.js
const logger = require('../logger');

function requestLogger(req, res, next) {
  logger.info('request_received', {
    method: req.method,
    path: req.path,
    userId: req.user?.id,          // ok: internal id, not PII
    email: req.user?.email,        // will be redacted by path rule
    ip: req.ip,                    // consider: quasi-identifier, see L01
  });
  next();
}

module.exports = requestLogger;
```

**4. Before/after samples — the proof artifact.** Run a fixture request through the pipeline with the filter disabled, then enabled, and save both outputs side by side.

```jsonc
// before-redaction.log.jsonl (raw, no filter — DO NOT ship this)
{"level":30,"msg":"request_received","method":"POST","path":"/checkout","userId":482,"email":"jane.doe@example.com","ip":"203.0.113.77"}
{"level":30,"msg":"charge_failed","userId":482,"email":"jane.doe@example.com","phone":"212-555-0148","cardNumber":"4242424242424242","failureCode":"insufficient_funds"}
{"level":50,"msg":"Unhandled exception: Cannot read property 'last4' of undefined","stack":"TypeError...\n  at chargeCard (billing.js:42)\n  context: {\"user\":{\"email\":\"jane.doe@example.com\",\"ssn\":\"123-45-6789\"}}"}
```

```jsonc
// after-redaction.log.jsonl (through the filter — safe to ship)
{"level":30,"msg":"request_received","method":"POST","path":"/checkout","userId":482,"email":"[REDACTED]","ip":"203.0.113.77"}
{"level":30,"msg":"charge_failed","userId":482,"email":"[REDACTED]","phone":"[REDACTED]","cardNumber":"[REDACTED]","failureCode":"insufficient_funds"}
{"level":50,"msg":"Unhandled exception: Cannot read property 'last4' of undefined","stack":"TypeError...\n  at chargeCard (billing.js:42)\n  context: {\"user\":{\"email\":\"[REDACTED:email]\",\"ssn\":\"[REDACTED:ssn]\"}}"}
```

Note what's preserved and what's stripped: `userId`, `failureCode`, `ip`, `path`, and the stack trace's file/line stay — those are what you actually need to debug the incident. Email, phone, card number, and SSN are gone. That's the whole point: redaction should be surgical, not "turn off logging."

**5. A CI check that would have caught the original leak**, so this isn't a one-time fix:

```javascript
// scripts/lint-log-calls.js (run in CI, fails the build on match)
// Flags logger calls passing a raw object that likely carries PII
// (req.user, req.body, or bare `user`/`customer` variables) instead
// of an explicit field list.
const BANNED_PATTERNS = [
  /logger\.\w+\([^)]*\breq\.user\b[^)]*\)/,
  /logger\.\w+\([^)]*\breq\.body\b[^)]*\)/,
  /console\.\w+\([^)]*\{\s*user\s*\}/,
];
// walk src/, match against BANNED_PATTERNS, exit 1 with file:line on hit
```

## Pitfalls

- **Logging the whole object "just for this one debug session."** This is how every leak starts. `logger.debug('debug', { req })` ships to prod because someone forgot to revert it, or because "debug" level logs aren't actually filtered out in prod config. Ban raw-object logging structurally (CI check), not by convention.
- **Stack traces and crash reporters are a blind spot.** Teams redact `logger.info` calls diligently and completely forget that Sentry/Datadog APM captures full request context, local variables, and breadcrumbs by default. Configure `beforeSend` scrubbing on every crash reporter and APM tool, not just your own logger.
- **Query strings and URLs carry PII too.** `GET /reset-password?token=abc123&email=jane@example.com` gets logged wholesale by access logs, load balancers, and CDN logs you don't control the format of. Redact URLs, or better, stop putting PII/secrets in query strings — use POST bodies or path segments with opaque IDs.
- **Regex-only redaction gives false confidence.** A denylist regex catches "looks like an email" but misses "Jane Doe, 42 Elm Street" in a free-text support-ticket field. Regex is a backstop, not a strategy — pair it with structured/allowlist logging for anything you control.
- **Over-redaction breaks debuggability.** If you redact `userId` along with `email`, engineers can't correlate logs to reproduce bugs, so they start bypassing the logger with raw `console.log` to get their data back — reintroducing the exact leak you built the filter to prevent. Redact identifying fields, keep opaque internal IDs.
- **Redaction happens too late in the pipeline.** Scrubbing at the log-aggregator (Datadog, Splunk) after ingestion means the raw PII already transited the network and sat in the vendor's ingest buffer/queue, and possibly in *their* undelete/backup windows. Redact before the bytes leave your process — "redact at the edge," not "redact at the destination."
- **Log sampling and retry logic re-leak already-redacted data.** A retry wrapper that logs `JSON.stringify(originalRequest)` on every retry attempt bypasses the structured-field redactor entirely because it's serializing the object directly instead of going through the logger's field-aware path.
- **Third-party libraries log on your behalf.** An HTTP client library configured with verbose/debug mode logs full request/response bodies including auth headers and PII, completely outside your application's logging code. Audit library-level logging config, not just your own call sites.
- **Test fixtures with real production data.** Someone copies a real user record into a test fixture "just to reproduce the bug," and now PII lives in your git history and CI logs, which have their own (often longer, often less access-controlled) retention.
- **No test proving the filter actually works.** A redaction config with a typo (`'usr.email'` instead of `'user.email'`) silently does nothing. Ship the before/after diff as an automated test, not just a one-time manual check, so a future refactor that changes field names doesn't quietly disable the filter.

## Terms used

- **Structured logging** — emitting log events as typed key-value data (JSON objects) rather than free-text strings, which makes fields addressable for redaction, filtering, and querying.
- **Allowlist redaction** — a schema that names exactly which fields may appear in a log event; anything not listed is dropped or the field is masked.
- **Denylist/regex scrubbing** — pattern matching (email regex, SSN regex, Luhn-check for card numbers) applied to serialized log text to catch PII that wasn't declared structurally.
- **Redaction filter/middleware** — code sitting between the application's log call and the transport layer (stdout, log shipper, network) that strips or masks sensitive fields before bytes leave the process.
- **Blast radius** — the scope of exposure if a given data leak occurs: how many systems, vendors, and humans gain access to the leaked PII, and for how long (governed by each downstream system's own retention).
- **Breadcrumb** — in crash reporting (Sentry et al.), a trail of preceding events/state attached to an error report to aid debugging; often includes request context and can carry PII implicitly.
- **Span attribute** — a key-value tag attached to a unit of work in a distributed trace (OpenTelemetry); a common uncontrolled PII leak point because attributes are added ad hoc for debugging.
- **Sub-processor** — a third-party vendor (log aggregator, APM tool, SIEM) that receives and processes data on your behalf; each is a new party in the blast radius and a new line in your vendor governance (see L11).
- **Quasi-identifier** — a field that isn't directly identifying alone (IP address, zip code, timestamp) but can identify someone in combination with other quasi-identifiers; often overlooked in log redaction because it "isn't PII."

## Going deeper

- [[../opentelemetry/_index.md]] — how span attributes, semantic conventions, and processor/exporter hooks work; the right layer to enforce trace-level redaction for distributed systems.
- [[../sentry/_index.md]] — `beforeSend`/`beforeBreadcrumb` scrubbing hooks, data-scrubber defaults, and PII-safe error grouping.
- [[../secrets-management/_index.md]] — the sibling problem of keeping credentials/tokens out of logs; most redaction pipelines handle both PII and secrets with the same filter.
- [[../owasp-top-10/_index.md]] — sensitive data exposure as a top-tier vulnerability class; logs are one of the most common real-world exposure vectors.
- [[../incident-response/_index.md]] — what happens when a redaction filter fails and PII does leak into logs: detection, scope assessment, and required breach-notification triggers.
- [[../data-engineering-warehousing/_index.md]] — what happens when logs get piped into a warehouse for analytics; redaction has to happen before that pipeline too, or you've just built a second, less-governed copy of your database.
- **Sibling lessons:** [[./L01-spot-the-pii-in-a-schema.md]] (classification feeds the allowlist) · [[./L02-draw-the-data-map.md]] (logs are a data-flow edge that belongs on the map) · [[./L05-tokenize-pseudonymize-hash.md]] (an alternative to redaction: replace PII with a reversible/irreversible token before it ever reaches a log-shaped sink) · [[./L08-gate-access-to-pii.md]] (who can read logs, once they've been correctly redacted, still matters).
