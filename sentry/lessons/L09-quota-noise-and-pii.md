# Quotas, Noise Control, and PII Scrubbing
> **Defend your budget and your users' privacy**: Learn the exact order of the ingestion pipeline so you drop noise at the cheapest stage, protect quota with filters and limits, and scrub PII at the right layer before data leaves your network or reaches Sentry's servers.

**Tier:** Expert  ·  **Lesson handle:** Audit a project for noise and leakage: add an inbound filter and a rate limit to kill a known junk source, confirm spike protection is on, and add a `beforeSend` scrubber plus a server-side scrubbing rule so a known PII field never persists. State which drops cost quota and which are free.

---

## Intuition

Imagine Sentry as a postal service you pay by the letter. Every event is a letter. Your app, left unattended, will gleefully mail every error from every bot scan, every browser extension crash, every health-check ping, and the occasional stack trace that includes a user's home address — all at full postage, billed to you.

The postal service offers a few defenses. First, there is a free triage clerk at the door who can throw away known junk before it even enters the sorting facility — that is the inbound filter. Then there is a hard-cap meter on your DSN key — your per-project rate limit — that cuts delivery off once you exceed a threshold, regardless of what the letters contain. On top of that, there is an automatic spike guard that activates when the mail volume suddenly triples: it starts dropping overflow letters dynamically to protect your monthly budget. Finally, deep in the pipeline, a privacy team inspects letters before archiving and redacts any sensitive content it recognizes.

The lesson here is not just "use all the defenses." It is: **understand where in the pipeline each defense lives**, because only the very first one — the inbound filter — is entirely free. Everything else sits after events have already touched Sentry's infrastructure, which means they may already have counted against your quota or already left your network with raw PII attached.

A second axis matters just as much: **where in the pipeline does PII get removed?** Scrubbing in your SDK's `beforeSend` callback means sensitive data never leaves your process. Scrubbing in Relay means it never reaches sentry.io. Scrubbing at ingest on Sentry's servers means it arrived over the wire, touched their infrastructure, and was cleaned before storage — legally a very different situation from "data never left our network."

These two axes — cost and data-residency — are the expert-level framing for everything in this lesson.

---

## What's actually happening

### The ingestion pipeline in order

When an event leaves your SDK it travels through a deterministic sequence of gates. Understanding the sequence tells you exactly which tool to reach for when you want to drop something cheaply, and which tool to reach for when the damage is already done.

```
SDK (your code)
  │
  ├── beforeSend / beforeSendTransaction  ← drop or mutate before leaving your process
  │                                          PII removed here never leaves your infrastructure
  │
  ▼
[Network — data crosses the wire here]
  │
  ▼
Relay (optional self-hosted layer)
  │   ← applies Advanced Data Scrubbing rules before forwarding to sentry.io
  │   ← if self-hosted: PII that Relay removes never reaches sentry.io
  │
  ▼
Sentry ingest endpoint
  │
  ├── 1. Inbound filters             ← FREE; events dropped here cost zero quota
  │       (browser ext, localhost, legacy browsers, health checks, denied releases…)
  │
  ├── 2. Per-key / per-project rate limits  ← hard cap you set on the DSN key
  │
  ├── 3. Spike protection            ← automatic dynamic throttle (reactive)
  │
  ├── 4. Quota check                 ← if monthly budget exhausted, 429 returned
  │
  ├── 5. Metrics extraction          ← Sentry extracts aggregate metrics from the event
  │
  ├── 6. Dynamic sampling            ← Relay sample rules applied; remainder stored
  │
  └── 7. Data scrubbing at ingest    ← server-side scrubbing + advanced scrubbing rules
         (PII fields replaced/hashed/removed before the event is persisted)
```

The critical insight: **inbound filters are the only gate that is explicitly quota-free**. Events rejected by an inbound filter are not counted against your monthly budget. Every event that passes through inbound filters starts potentially burning quota, even if it is later dropped by rate limiting or spike protection. The exact accounting for rate-limit and spike-protection drops relative to your quota depends on your plan — check current Sentry pricing docs for specifics, as this has changed across plan generations.

This means your noise-reduction strategy should follow a priority order:

1. Kill known junk sources at inbound filters (free, permanent, no SDK changes needed).
2. Cap unpredictable spikes with per-key rate limits and spike protection (protects budget).
3. Use `beforeSend` to prevent PII from ever leaving your network (highest privacy guarantee).
4. Use server-side scrubbing as a backstop for PII that slips past the SDK.

---

### Inbound filters — gate 1, the free gate

Inbound filters live in **Project Settings → Inbound Filters**. They are evaluated at ingest time, before quota accounting, and events dropped here do not appear in your usage reports. This is the cheapest possible place to eliminate noise.

Built-in filters Sentry ships today (confirm availability in your project settings, as Sentry adds new ones periodically):

| Filter | What it blocks |
|---|---|
| Browser extension errors | Events whose stack trace originates inside a browser extension (`chrome-extension://`, `moz-extension://`) rather than your code |
| Localhost | Events from `127.0.0.1` or `::1` — test traffic leaking into production DSNs |
| Legacy browsers | Outdated browser versions you've decided not to support; exact definitions have been updated over time, so check your project's filter description for the current version list |
| Known web crawlers | Bot and scraper user agents that trigger your JS |
| Health checks / ping requests | Transactions from URLs that look like synthetic uptime monitoring (e.g., `/health`, `/ping`, `/ready`) |
| React hydration errors | High-volume, low-signal React SSR mismatch noise |
| ChunkLoadErrors | Module chunk load failures, often caused by clients loading stale JS after a deployment rollover |

Beyond these toggles, you can also filter by:

- **Release version**: add a release identifier to the "Discarded Releases" list to block all events from a deprecated or known-bad version.
- **IP address**: block events from known internal IPs (e.g., your own monitoring infrastructure) or known bad actors.
- **Error message substring**: block events whose error message matches a literal string — useful for silencing a noisy third-party library error you cannot fix.

**Plan note:** Some filter controls (custom error message filters, custom IP filters) require Business plan or above on sentry.io. Verify which filters your plan supports before designing a strategy that depends on them.

---

### Per-key rate limits — gate 2

Each DSN key has an independently configurable rate limit. Navigate to **Project Settings → Client Keys (DSN)**, find the key, and click **Configure**. The limit is expressed as a count of events per time window (for example, 500 errors per hour). When the threshold is reached, Sentry returns HTTP `429 Too Many Requests` with a `Retry-After` header. The Sentry SDK reads this header and stops sending events until the cooldown expires. Events generated during the cooldown are permanently lost — they are not queued or buffered.

Rate limits can be set per **event category** — errors, transactions/spans, replays, etc. — independently. This matters if your trace volume is exploding while your error volume is fine.

**When to use this:** You have a noisy microservice that occasionally enters a tight exception loop. A per-key rate limit on that service's DSN key prevents it from consuming the quota budget that your user-facing front end needs. Each service gets its own DSN key with its own limit tuned to that service's expected volume.

**Sizing guidance:** Set limits to 3–5× the service's typical peak volume. This gives you a meaningful observation window during anomalies while preventing truly runaway storms. Document the limit and the rationale in your runbook — future engineers will wonder why the limit is there.

---

### Spike protection — gate 3

Spike protection is an automatic, reactive throttle that Sentry applies when it detects that a project's incoming event rate has jumped far above its recent baseline. The detection algorithm computes a rolling baseline using hourly ingestion rates over the past several days (Sentry updated the algorithm in 2023 to use multi-day baselines rather than single-day, making it less prone to false activation after normal weekly traffic patterns). When incoming volume exceeds the baseline by a significant multiple, Sentry flags a spike and begins dynamically rate-limiting that project.

Key properties:

- **Auto-enabled** on Team and Business plans. Check **Organization Settings → Spike Protection** to confirm it is active for each of your projects.
- **Reactive, not predictive**: it activates after the spike has already started. A burst of events will have already counted against your quota before protection kicks in. This is why it does not replace proactive per-key rate limits — it backs them up.
- **Per-project**: a spike in one project does not affect other projects in your organization.
- **Temporary**: once volume returns near the baseline, the dynamic rate limit releases automatically.
- **Applies to multiple event categories**: not just errors — transactions and attachments are also covered.

Spike protection is your 2 AM runaway-deployment backstop. It is not a substitute for the deliberate rate limits you set during normal engineering.

---

### Quota — gate 4, the budget

Sentry bills across multiple event categories. As of recent plan structures these include errors, spans (performance traces), replays, log items, and attachments, each drawing from their own monthly budget. When a category's budget is exhausted, Sentry returns `429` for new events in that category; the SDK backs off; events generated while over-quota are permanently dropped.

**Do not treat quota exhaustion as a noise-control mechanism.** By the time quota is hit, you have already paid for all the noise that preceded it. Worse, during quota exhaustion, real user-impacting errors are being silently dropped alongside the noise — you lose signal exactly when you most need it.

Treat quota exhaustion as a lagging indicator that inbound filters and rate limits are misconfigured. The goal is to never hit the quota cap in a healthy system.

Exact pricing numbers, overage rates, and per-event costs change with plan revisions. Always verify in the current Sentry pricing documentation rather than relying on any value written in a guide.

---

### PII and where it hides in a Sentry event

Before you can scrub PII, you need to know the specific locations within a Sentry event where it can appear. Sentry events are structured JSON objects, and sensitive data can end up in several places at once:

**User object** (`event.user`): Fields `id`, `email`, `username`, `ip_address`. Populated automatically when `sendDefaultPii: true` (or its modern replacement, the `dataCollection` option in recent JS SDK versions) is enabled, or when you explicitly call `Sentry.setUser()`.

**Request object** (`event.request`): URL including query string parameters, POST body, cookies, and HTTP headers. The SDK applies a built-in denylist for header values (keys matching `Authorization`, `Cookie`, `X-Auth-Token`, `X-Forwarded-For`, and similar are redacted by default), but custom authentication header names that do not match the denylist will be sent in full.

**Extra and context data** (`event.extra`, `event.contexts`): Anything attached via `Sentry.setContext()`, `Sentry.setExtra()`, or passed in the `extra` key of a manual capture call. Engineers often attach request body payloads here for debugging context, inadvertently capturing form submissions.

**Breadcrumbs** (`event.breadcrumbs.values`): If you log API calls, form submissions, or DOM events as breadcrumbs, the associated `data` objects can contain response bodies or user input.

**Exception values and stack frame locals**: On server-side SDKs (Python, Ruby, Node in some configurations), the SDK can capture local variable values from stack frames at the moment of the exception. This is powerful for debugging but can capture in-memory objects that contain PII — user session data, database query results, etc.

**Tags** (`event.tags`): Indexed, searchable key-value pairs. Do **not** put PII in tags. Tags appear in Sentry's search autocomplete and are visible across your organization. This was covered as a best practice in L02; here it has direct legal consequences.

#### The `sendDefaultPii` / `dataCollection` distinction

By default, Sentry SDKs do not send PII-heavy fields. The JS SDK option `sendDefaultPii: true` (being phased out in favor of the finer-grained `dataCollection` API in recent versions) opts the SDK into sending:

- User IP address
- User email, username
- Cookies (where not already scrubbed by the built-in denylist)
- All HTTP request/response headers (without the sensitive-key filtering applied by default)

Many teams enable this option because a tutorial mentioned it for better user context, then forget it is on. Before enabling it, understand exactly which additional fields it sends on your platform. The SDK's "Data Collected" reference page (available per-platform in Sentry's docs) lists exactly what each flag enables — read it before toggling.

---

### SDK-layer scrubbing: `beforeSend` and `beforeSendTransaction`

`beforeSend` fires inside your process, before any network call. Data you remove here **never leaves your infrastructure**. This is the highest-value PII control because it provides a complete guarantee — there is no race condition, no Relay misconfiguration, no server-side rule that might pattern-match incorrectly, no data-residency ambiguity. The data simply does not exist outside your process.

`beforeSend` returns either the (optionally mutated) event object or `null`. Returning `null` drops the event entirely.

```javascript
Sentry.init({
  dsn: "https://...",

  beforeSend(event, hint) {
    // 1. Drop entire event classes that are pure noise
    //    (also achievable via inbound filter, but this handles SDK-side drops)
    if (event.exception?.values?.[0]?.type === "ChunkLoadError") {
      return null; // dropped — never sent
    }

    // 2. Scrub a known PII field from the request body
    if (event.request?.data && typeof event.request.data === "object") {
      const body = event.request.data;
      if ("ssn" in body) body.ssn = "[Filtered]";
      if ("credit_card" in body) body.credit_card = "[Filtered]";
      if ("password" in body) body.password = "[Filtered]";
    }

    // 3. Scrub URL query strings that might contain PII tokens
    if (event.request?.url) {
      const url = new URL(event.request.url);
      // Strip known sensitive params
      url.searchParams.delete("token");
      url.searchParams.delete("reset_key");
      event.request.url = url.toString();
    }

    // 4. Normalize user identity to a non-identifying token
    if (event.user) {
      delete event.user.email;
      delete event.user.ip_address;
      // Retain event.user.id only if it is an internal, non-PII identifier
    }

    // 5. Scrub breadcrumbs that log API response bodies
    if (event.breadcrumbs?.values) {
      event.breadcrumbs.values = event.breadcrumbs.values.map((crumb) => {
        if (crumb.category === "api.response" && crumb.data?.body) {
          crumb.data.body = "[Scrubbed]";
        }
        return crumb;
      });
    }

    return event;
  },

  beforeSendTransaction(event) {
    // Same pattern applies to transaction/trace events
    // Strip query strings from transaction URLs
    if (event.request?.url) {
      event.request.url = event.request.url.split("?")[0];
    }
    return event;
  },
});
```

**Debugging tip**: During local testing, temporarily log the event before returning it to inspect what would be sent:

```javascript
beforeSend(event) {
  console.log("SENTRY EVENT PREVIEW:", JSON.stringify(event, null, 2));
  return event; // change to `return null` to suppress
}
```

Remove the console log before deploying.

`beforeSend` is synchronous (return the event or `null`) in most SDKs. Some server-side SDKs support async variants — check your platform's SDK docs. The `hint` argument contains the original error or message object that triggered the event, useful for inspecting the raw error before deciding whether to drop.

---

### Server-side data scrubbing — gate 7, the backstop

Server-side scrubbing runs at ingest on Sentry's infrastructure, after the event has already transited the network. It is a backstop, not a primary PII defense — the event has already left your network by this point.

Two tiers:

**Default (automatic) scrubbing**: Sentry automatically scrubs values whose field key matches a built-in sensitive-field denylist. Keys like `password`, `passwd`, `secret`, `auth`, `token`, `api_key`, `credit_card`, `ssn`, and similar are matched, and their values are replaced with `[Filtered]`. This runs unconditionally on all events on all projects.

**Additional Sensitive Fields** (Project Settings → Security & Privacy → Data Privacy → Additional Sensitive Fields): Add field name tokens here and Sentry will apply the same `[Filtered]` treatment to any event field whose key matches. This is coarse — it matches on key name across the entire event structure, regardless of nesting level.

---

### Advanced Data Scrubbing — the precision instrument

Advanced Data Scrubbing (Project Settings → Security & Privacy → Advanced Data Scrubbing, exact UI path may vary across Sentry versions) gives you a rules engine combining a **selector** (which fields to target) with a **method** (what to do to matched values). The engine is actually Relay — Relay executes these rules at ingest time using the project configuration it fetches from sentry.io.

**Methods:**

| Method | Effect |
|---|---|
| `remove` | Delete the matched field entirely from the stored event |
| `mask` | Replace every character in the value with `*` |
| `hash` | Replace the value with a one-way HMAC hash — the value is gone but correlated events will produce the same hash, so you can still group by it |
| `replace` | Replace with a placeholder string (default `[Filtered]`) |

Hashing is particularly useful for user identifiers: you cannot recover the original value, but two events from the same user will have the same hash, preserving the ability to count distinct affected users without storing their actual identity.

**Selectors:**

| Selector | Targets |
|---|---|
| `$string` | All string values anywhere in the event |
| `$http.headers.Authorization` | The specific Authorization header in the HTTP object |
| `$http.data.email` | A specific field in the parsed request body |
| `extra.user_input` | A specific key in the `extra` context object |
| `**.email` | Any field named `email` at any nesting depth (recursive wildcard) |
| `breadcrumbs.**.message` | The `message` field within any breadcrumb entry |
| `$frame.vars` | Local variable captures in stack frames |

**Pre-defined rule aliases** (used in place of a regex when the pattern is a known PII type):

| Alias | Matches |
|---|---|
| `@ip` | IPv4 and IPv6 address patterns |
| `@email` | Email addresses |
| `@creditcard` | Credit card number patterns |
| `@userpath` | File paths that look like home directories (e.g., `/Users/alice/...`) |
| `@anything` | Any value at all — use with a very tight selector or you will destroy event content |

**Example rules written in the UI syntax:**

```
# Replace all email addresses found anywhere in string fields
@email:replace → $string

# Hash the Authorization header value (correlated but not recoverable)
@anything:hash → $http.headers.Authorization

# Remove the SSN field from the request body
@anything:remove → $http.data.ssn

# Mask any value matching a 9-digit SSN format across all strings
(?:\d{3}-\d{2}-\d{4}|\d{9}):mask → $string

# Remove local variable captures from stack frames entirely
@anything:remove → $frame.vars
```

**Critical caveats:**

- Rules are applied at ingest time to **new events only**. Events already stored retain their original data — there is no retroactive bulk scrub. If you discover a PII leak that has been active for days, you need to file a data deletion request with Sentry for the historical window, and separately add the rule to stop new leakage.
- Advanced rules take precedence over the basic "Additional Sensitive Fields" list.
- Fields listed in "Safe Fields" (the default scrubbing exemption list) are **not** exempt from Advanced scrubbing rules — an advanced rule overrides them.
- Rules are project-scoped. If you have 12 services in 12 projects, you need to configure the same rules 12 times — unless you use the Sentry API or a Terraform/IaC provider to provision them programmatically.

---

### Relay as a scrubbing proxy — the architecture-level control

If you operate under strict data residency requirements — HIPAA, GDPR Article 25 (data protection by design), or a private policy that PII may not leave your own data center — the standard flow (SDK → sentry.io) creates a problem even with `beforeSend`, because:

- Third-party SDKs or integrations may not honor your `beforeSend`.
- You want a centralized, auditable scrubbing point that all services route through, rather than trusting each team to maintain their own hook.
- Your compliance requirement is specifically that data never transits the public internet unredacted.

Self-hosted Relay solves this. You run Relay on your own infrastructure (Docker image `getsentry/relay`). Every service's DSN is configured to point at your Relay instance rather than directly to sentry.io. Relay fetches project configurations (including Advanced Data Scrubbing rules) from sentry.io, applies the rules locally, and forwards only the cleaned events upstream.

```
Your Services (all DSNs point to your Relay)
  │
  ▼
[Your Relay instance — on-prem server or VPC]
  │  ← applies Advanced Data Scrubbing rules fetched from project config
  │  ← PII matched by those rules is removed here, never reaches sentry.io
  ▼
sentry.io (receives only already-scrubbed events)
```

Relay operates in one of three modes. For the scrubbing-proxy use case, **static mode** is most relevant — in static mode, Relay operates with a manually provided project config rather than fetching it dynamically, which works when you want maximum control and are willing to redeploy Relay when rules change.

The Relay deployment involves:
1. Running the Docker container with your `config.yml` pointed at `https://sentry.io` as upstream.
2. Providing your organization's auth token so Relay can fetch project configs.
3. Updating your SDKs' DSN host to your Relay's URL (e.g., `https://relay.internal.yourcompany.com`).
4. Configuring firewall rules so services cannot bypass Relay and reach sentry.io directly.

See the [Relay PII and Data Scrubbing in Static Mode](https://docs.sentry.io/product/relay/modes/pii-and-data-scrubbing) documentation for the current deployment walkthrough.

---

## The workflow (copy this)

This is a structured project audit. Run through it when onboarding a new project, after a production incident that burned quota, or as part of a quarterly privacy review.

**Step 1: Identify noise sources**

1. Open the project in Sentry.
2. Go to **Issues** and sort by **Events** (highest volume first). Look for issues with very high event counts but low user-impact scores — these are noise candidates.
3. Specifically look for:
   - Issues with no stack frames in your code (all frames external, unknown, or from browser extensions).
   - Issues from `localhost` or `127.0.0.1`.
   - Issues from browser extension paths (`chrome-extension://`, `moz-extension://`).
   - Repeated `ChunkLoadError`, `ResizeObserver loop limit exceeded`, or React hydration warnings.
   - Transaction names that look like health-check endpoints (`/health`, `/ping`, `/_ah/health`).
4. Note each noise source and categorize it: can it be killed with an inbound filter (free), or does it require a `beforeSend` drop?

**Step 2: Enable inbound filters**

5. Go to **Project Settings → Inbound Filters**.
6. Enable: Browser Extension Errors, Localhost, Web Crawlers, Health Checks/Pings, React Hydration Errors, ChunkLoadErrors (based on your noise list).
7. If deprecated releases are still generating events, add their identifiers to the Discarded Releases list.
8. Save. Verify in the project stats page (the "Filtered" section) that events matching these filters begin showing up as filtered rather than accepted.

**Step 3: Set a per-key rate limit**

9. Go to **Project Settings → Client Keys (DSN)**.
10. For each DSN key corresponding to a known high-volume or untrusted source (a batch job, a backend service with a history of error storms), click **Configure**.
11. Set an error rate limit appropriate to the service's expected volume. If the service normally produces ~100 errors/hour at peak, 500/hour gives you observation headroom while preventing runaway consumption.
12. Save. Document the limit, the DSN key name, and the rationale in your runbook.

**Step 4: Verify spike protection**

13. Go to **Organization Settings → Spike Protection** (exact navigation varies by plan; check current docs).
14. Confirm spike protection is enabled for the project. If not, enable it.
15. Understand that spike protection is reactive — it does not replace proactive rate limits.

**Step 5: Audit for PII**

16. Open a recent issue in Sentry that originates from an authenticated user action (a form submission, an API call from a logged-in user).
17. Review each section of the event:
    - **Exception** tab: check exception values and message text for embedded user data.
    - **Breadcrumbs** tab: check `data` objects for API response bodies, form values, or logged payloads.
    - **Context/Extra** tab: check everything attached via `setContext` or `setExtra`.
    - **User** tab: is `email` or `ip_address` populated? Was that intentional?
    - **Request** tab: check headers (look for `Authorization`, `Cookie`, custom auth headers), query string, and body fields.
18. List every field that should not be stored. For each, decide: scrub in `beforeSend` (data never leaves network) or add a server-side rule (backstop).

**Step 6: Add a `beforeSend` scrubber**

19. In your SDK initialization, add or update `beforeSend` and `beforeSendTransaction` to remove or replace every PII field identified in Step 5.
20. Return `null` for entire event classes that are pure noise with no diagnostic value.
21. Test locally: trigger the relevant error path and inspect the event before it is sent using the console-log pattern above. Confirm the PII field is absent from the logged event object.
22. Remove the console log. Deploy.

**Step 7: Add a server-side scrubbing rule**

23. Go to **Project Settings → Security & Privacy → Advanced Data Scrubbing**.
24. Add a rule for the highest-priority PII field (the one you would be most embarrassed about if stored). Example for user email in the request body:
    - Method: `remove`
    - Selector: `$http.data.email`
25. Add a second rule for a pattern expressible as a regex — for example, SSN format across all strings:
    - Regex: `\d{3}-\d{2}-\d{4}`
    - Method: `mask`
    - Selector: `$string`
26. Save. Trigger a test event containing the PII field and verify the stored event shows `[Filtered]`, `[Removed]`, or the masked/hashed equivalent.

**Step 8: Verify and document**

27. Confirm in the project stats that inbound filter drops are registering.
28. Confirm the server-side scrubbing rules are applying (trigger a test event and check the stored result).
29. Fill in the audit artifact below and add it to your team's runbook.

---

## Produce the artifact

Fill this in for every project. Keep it in your runbook.

```markdown
## Sentry Quota & Privacy Audit — [Project Name] — [Date]

### Noise Audit

Top noise sources identified:
- Issue: ___________ | Type: ___________ | Resolution: ___________
- Issue: ___________ | Type: ___________ | Resolution: ___________

Inbound filters enabled:
- [ ] Browser extension errors
- [ ] Localhost
- [ ] Web crawlers
- [ ] Health checks / ping
- [ ] Legacy browsers (if applicable to your user base)
- [ ] ChunkLoadErrors
- [ ] React hydration errors
- [ ] Discarded releases: ___________

Per-key rate limits configured:
- DSN key: ___________ | Category: errors | Limit: ___________ / hr
- DSN key: ___________ | Category: transactions | Limit: ___________ / hr

Spike protection: [ ] Confirmed ON for this project

### PII Audit

PII fields found in recent events:
- Field: ___________ | Location in event: ___________ | Scrub layer: ___________
- Field: ___________ | Location in event: ___________ | Scrub layer: ___________

SDK scrubbing (`beforeSend`):
- [ ] Scrubs fields: ___________
- [ ] Returns `null` for event types: ___________

`beforeSendTransaction`:
- [ ] Strips query params: ___________

Server-side Advanced Scrubbing rules added:
- Rule 1: method=___ selector=___ pattern=___ (rationale: ___________)
- Rule 2: method=___ selector=___ pattern=___ (rationale: ___________)

### Cost Classification

| Defense | Pipeline stage | Costs quota? |
|---|---|---|
| Inbound filter | Pre-quota (free) | No — never counted |
| `beforeSend` drop | SDK layer (never sent) | No — never reaches Sentry |
| Per-key rate limit | Post-inbound-filter | Partial — events passing inbound filter before hitting the cap may count |
| Spike protection | Post-inbound-filter | Partial — events arriving before the spike threshold is detected count |
| Quota exhaustion | End of pipeline | N/A — you've already spent the budget by this point |
| Server-side scrubbing | Post-ingest, pre-storage | Yes — event was received, counted, and cleaned before storage |

### Open Questions
- sendDefaultPii / dataCollection setting: ___________
- Relay scrubbing proxy needed? (data residency requirements): ___________
- Retroactive deletion needed for historical PII? ___________
```

---

## Pitfalls

**Pitfall 1: Relying on server-side scrubbing as your only PII defense.**

Server-side scrubbing runs after the event has already transited the public internet and arrived at Sentry's servers. If your compliance posture requires that PII never leave your infrastructure, server-side scrubbing does not satisfy that requirement — the data left your network before it was cleaned. `beforeSend` in the SDK is the only control that guarantees data never leaves your process. Server-side scrubbing is a backstop for fields that slip through the SDK hook, not a primary privacy control. Treat the layers as defense-in-depth, not as alternatives.

**Pitfall 2: Treating quota exhaustion as a safety net.**

Some teams disable rate limits intentionally, thinking "we'll just let the quota cap stop us." This is backwards. Quota exhaustion means you already paid for all the noise that preceded it. Worse, during exhaustion, real user-impacting errors are silently dropped alongside the noise — you lose signal exactly when you need it most. The quota cap is the failure mode, not the design.

**Pitfall 3: Putting PII in tags.**

Tags are indexed and searchable, and they appear in Sentry's search autocomplete across your organization. `Sentry.setTag("user_email", email)` is not equivalent to attaching the email to the user object — it is worse, because it is searchable and indexed. Use the `user` object for identity (and scrub what you don't need), or `context` for non-indexed structured data. This distinction was introduced in L02 as a performance tradeoff; here it is a legal exposure.

**Pitfall 4: Assuming server-side scrubbing rules apply retroactively.**

They do not. Rules are applied at ingest time to new incoming events. Events stored before you added the rule retain the original data. If you discover a PII leak that has been active for weeks, you need to: (a) add the rule immediately to stop new leakage, and (b) file a data deletion request with Sentry's support team for the historical window. These are separate actions — adding the rule does not clean up existing stored events.

**Pitfall 5: Enabling `sendDefaultPii: true` without auditing what it sends.**

This flag (or its `dataCollection` successor) enables user IP address, user email/username, and potentially cookies and full request headers. Many teams enable it because a tutorial mentioned it for better user context and then forget it is on. Audit every project for this setting. If it is on, either have a deliberate `beforeSend` that removes the fields you do not actually need stored, or switch to the `dataCollection` API to opt in only to the specific fields your debugging workflow requires.

**Pitfall 6: Using an inbound filter when you need `beforeSend`.**

Inbound filters drop entire events. They cannot remove a single field from an otherwise-valid event. If a known PII field (like a form field value) appears in events that are still diagnostically useful, you cannot solve it with an inbound filter. You need `beforeSend` to scrub the field while keeping the event. A common mistake is to discover that a request body is being captured and to look for an inbound filter rule for it — there is no such filter. The fix is always `beforeSend` or server-side scrubbing.

**Pitfall 7: Rate limits are per-key, not per-project by default.**

If you have multiple DSN keys for the same project (one per environment, or one per service deployment), each key has its own independent rate limit. Setting a limit on the `production` key does not apply to the `staging` key on the same project. Review and configure all keys, not just the primary one.

**Pitfall 8: Ignoring `Retry-After` in custom transports.**

When a rate limit or quota exhaustion triggers a `429`, the Sentry SDK automatically backs off based on the `Retry-After` response header. If you have built a custom event pipeline, wrapper transport, or proxy that forwards events to Sentry, it must also respect this header. Ignoring it and retrying immediately does not recover dropped events — the events are gone — and hammering a rate-limited endpoint may trigger additional penalization.

**Pitfall 9: One Relay for all projects with mismatched scrubbing rules.**

If you run a self-hosted Relay that routes events from multiple projects, be aware that Relay applies the scrubbing rules fetched from each project's configuration independently. A rule you added to Project A does not apply to events from Project B. If your data residency policy covers all projects, you need scrubbing rules configured on each project — or write a centralized Relay config that applies organization-wide PII rules at the Relay layer independent of per-project settings. See the Relay static mode docs for how to configure rules outside of the Sentry UI.

---

## Terms used

**Inbound filter** — A server-side rule evaluated at ingest time, before quota accounting, that drops matching events at zero quota cost. Configured in Project Settings → Inbound Filters.

**Per-key rate limit** — A hard cap (event count per time window) set on a specific DSN key. Events exceeding the cap receive a `429 Too Many Requests` response; the Sentry SDK backs off based on the `Retry-After` header. Events generated during the backoff window are permanently lost. Configured per DSN key in Project Settings → Client Keys.

**Spike protection** — An automatic, reactive throttle Sentry applies when a project's incoming event rate significantly exceeds its rolling baseline. Auto-enabled on paid plans. Protects against runaway error storms depleting the monthly quota in minutes.

**Quota** — The monthly budget of events (errors, spans, replays, logs, attachments) included in your Sentry plan. When exhausted in a category, new events in that category are dropped until the next billing cycle. Exact counts and pricing are plan-specific — verify in current Sentry docs.

**`beforeSend`** — An SDK callback that fires synchronously inside your process before an event is transmitted. Return the (optionally mutated) event to send it, or `null` to drop it. Data removed here never crosses the network.

**`beforeSendTransaction`** — The equivalent of `beforeSend` for transaction and trace events.

**`sendDefaultPii`** — An SDK init option controlling whether the SDK automatically includes user identity fields (IP address, email) and other PII-adjacent fields. Defaults to `false`. Being phased out in favor of the `dataCollection` API in recent Sentry JS SDK versions.

**`dataCollection`** — A finer-grained API introduced in recent Sentry JS SDK versions that replaces `sendDefaultPii`, allowing per-category opt-in to PII collection rather than a single boolean flag.

**Server-side data scrubbing** — Sentry's ingest-time automatic redaction of values matching a built-in sensitive-field key denylist. Runs on all events unconditionally. Augmented by the "Additional Sensitive Fields" list in project settings.

**Advanced Data Scrubbing** — A rules engine (executed by Relay at ingest) allowing custom selectors, regex patterns, and scrubbing methods (remove, mask, hash, replace) for fine-grained control over what fields are stored. Configured in Project Settings → Security & Privacy → Advanced Data Scrubbing.

**Selector** — In Advanced Data Scrubbing, a path expression targeting specific fields in the event structure (e.g., `$http.data.email`, `**.ssn`, `$string`, `$frame.vars`).

**Method** — In Advanced Data Scrubbing, the action applied to a matched field: `remove` (delete the field), `mask` (replace characters with `*`), `hash` (replace with HMAC hash), or `replace` (replace with `[Filtered]`).

**Rule alias** — A predefined pattern in Advanced Data Scrubbing representing a known PII type: `@ip`, `@email`, `@creditcard`, `@userpath`, `@anything`.

**Relay** — Sentry's open-source event proxy (`getsentry/relay` Docker image). Can be self-hosted to apply PII scrubbing rules before data is forwarded to sentry.io, enabling data-residency compliance by ensuring PII never leaves your infrastructure.

**Static mode** — A Relay operating mode where project configuration is provided manually via config file rather than fetched dynamically from sentry.io. Used for maximum isolation in strict compliance environments.

**DSN (Data Source Name)** — The unique endpoint URL identifying where an SDK sends events. Each project can have multiple DSN keys with independent rate limits and configurations.

**Dynamic sampling** — Relay-applied sampling rules that reduce the volume of stored transactions/traces based on configurable conditions. Runs after quota is potentially charged. Covered in depth in L07.

---

## Going deeper

**Study next:**

- [Sentry docs: Manage Your Error Quota](https://docs.sentry.io/pricing/quotas/manage-event-stream-guide/) — walkthrough of the quota management UI and all the controls available.
- [Sentry docs: Inbound Filters](https://docs.sentry.io/concepts/data-management/filtering/) — current filter types, configuration options, and plan availability.
- [Sentry docs: Spike Protection](https://docs.sentry.io/pricing/quotas/spike-protection/) — how the baseline is computed, what the algorithm looks at, and what happens during a spike.
- [Sentry docs: Scrubbing Sensitive Data (JavaScript)](https://docs.sentry.io/platforms/javascript/data-management/sensitive-data/) — SDK-layer scrubbing reference for JS, including the `dataCollection` API.
- [Sentry docs: Advanced Data Scrubbing](https://docs.sentry.io/security-legal-pii/scrubbing/advanced-datascrubbing/) — the full selector syntax and method reference.
- [Sentry docs: Relay PII and Data Scrubbing in Static Mode](https://docs.sentry.io/product/relay/modes/pii-and-data-scrubbing) — for self-hosted Relay PII configuration and the static mode deployment pattern.

**Bridge to L10:** You now know how to control cost and privacy for a single project. The final rung scales these decisions across a fleet — where the hard problems become consistent policy enforcement, shared Relay infrastructure for centralized scrubbing, org-level quota budgeting, and triage routing so that signal from every service turns into prioritized action rather than alert fatigue across a distributed system.
