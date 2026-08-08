# Grouping and Fingerprinting: One Issue or a Thousand
> **Signal quality starts here**: Grouping is the single biggest lever you have over the noise level in your Sentry project — and it is entirely controllable.

**Tier:** Novice  ·  **Lesson handle:** Find a noisy issue that should be many (or many that should be one), fix it two ways: an SDK-side fingerprint in code for one case, and a server-side fingerprint rule in the UI for another. Explain why the existing issue did not retroactively regroup.

---

## Intuition

Imagine you run a customer-support desk. Every complaint that comes in gets sorted into a ticket. Now imagine two workers sorting those tickets.

Worker A has no rules. Every complaint becomes its own ticket. By end of week you have 4,000 tickets, most of which are "the website was slow on Tuesday" worded slightly differently. You can't triage. You don't know if Tuesday's slowness was one bug or forty.

Worker B has one rule: "anything that mentions the checkout page and a timeout goes in the Checkout Timeout pile." Now 3,800 of those 4,000 tickets collapse into a single pile with a clear label. You can prioritize it, assign an owner, and watch the count tick down as the fix ships.

Sentry is Worker A by default. Your job in this lesson is to teach it Worker B's rules.

The specific mechanism Sentry uses is called a **fingerprint** — a list of strings assigned to every event. Events that produce identical fingerprint lists land in the same issue. Events that differ on any string land in different issues. Everything about grouping boils down to: *what strings end up in this event's fingerprint?*

---

## What's actually happening

### The default grouping algorithm

When an event arrives at Sentry's ingest pipeline, the server computes a fingerprint by inspecting the event in a strict priority order. The current default algorithm (as of early 2026) is called **`newstyle:2026-01-20`**. New projects are created with this version automatically; older projects may still run `newstyle:2023-01-11` and can upgrade in **Project Settings → Issue Grouping**.

The algorithm inspects the event in this order, stopping at the first signal it finds:

1. **SDK-supplied fingerprint** — if your code set `event.fingerprint` explicitly, that wins immediately. The algorithm stops here.
2. **Server-side fingerprint rules** — rules you write in the UI are applied after ingest. If a rule matches, it overrides everything else. (More on the interaction between SDK and server-side rules below.)
3. **Chained exceptions** — if the event has a chain of exceptions (a `cause` chain), each is processed with the single-exception strategy below, then the results are combined.
4. **Crashing thread's stack trace** — the significant frames (non-library, non-framework frames) are hashed together with the exception type.
5. **Template errors** — grouped by template file path and line number.
6. **CSP / security reports** — grouped by report type and blocked URI.
7. **Normalized message** — when no stack trace exists at all, Sentry hashes a normalized version of the error message, collapsing variable-looking tokens (numbers, UUIDs, hex strings) so `"User 42 not found"` and `"User 99 not found"` become the same fingerprint.

The key insight is step 4. Two errors that have the *same exception type and the same in-app stack frames* become the same issue, regardless of the exception message. Two errors that have the same message but *different frames* become different issues. This is why your code can throw `ValueError("invalid input")` from five different call sites and produce five separate issues — the stack traces differ.

```mermaid
flowchart TD
    A["Event arrives at ingest"] --> B{"SDK set event.fingerprint?"}
    B -- Yes --> Z["Use SDK fingerprint - stop"]
    B -- No --> C{"Server-side fingerprint rule matches?"}
    C -- Yes --> Y["Use rule's fingerprint - stop"]
    C -- No --> D{"Chained exceptions present?"}
    D -- Yes --> X["Hash each exception in the chain - stop"]
    D -- No --> E{"Has a stack trace?"}
    E -- Yes --> W["Hash significant frames + exception type - stop"]
    E -- No --> F{"Template error or CSP report?"}
    F -- Yes --> V["Group by template path/line, or report type + blocked URI - stop"]
    F -- No --> G["Normalize message, hash variable-looking tokens"]
```
*First matching signal wins — SDK fingerprint beats server rule beats stack trace beats bare message.*

### Why grouping goes wrong

**Under-grouping (too many issues):** A generic network timeout thrown from a dozen different places in your codebase creates a dozen issues that should all be one. The stack traces differ, so Sentry splits them. You end up with twelve low-event-count issues that are harder to prioritize than one high-count issue.

**Over-grouping (issues that should be separate):** A single catch-all exception handler that wraps everything and re-raises from the same line creates one giant issue that conflates a database connection failure, a rate-limit response, and a missing configuration key. The stack trace always points at the same catch block, so Sentry merges everything.

Both failure modes degrade signal quality, just in opposite directions.

### Fingerprints are lists, not hashes

When you set a fingerprint in the SDK, you provide a **list of strings**. Sentry concatenates and hashes them internally, but you control the inputs. This means:

```python
# These two fingerprints are different issues:
fingerprint=["database-timeout"]
fingerprint=["database-timeout", "payments-service"]

# This one keeps the default grouping AND adds a dimension:
fingerprint=["{{ default }}", "payments-service"]
```

The special token `{{ default }}` expands to whatever fingerprint the default algorithm would have produced. Using it lets you *refine* grouping rather than replace it entirely.

### Server-side fingerprint rules

Rules written in **Project Settings → Issue Grouping → Fingerprint Rules** are evaluated after the event arrives, before it is stored. You do not need to redeploy your application to change them. The rule language looks like this:

```
# syntax: matcher:expression -> fingerprint-values
error.type:TimeoutError -> timeout-error
error.type:DatabaseError message:*connection refused* -> db-connection-refused
logger:payments.* error.type:* -> payments-error, {{ default }}
```

Each rule has two parts separated by `->`:
- **Left side:** one or more matchers. All must match for the rule to apply.
- **Right side:** the fingerprint to assign, as a space-separated list of values.

Available matchers include `error.type`, `message`, `logger`, `path` (stack frame file path), `function` (frame function name), `module`, `url`, and `tag`. You can use `*` as a wildcard.

**First matching rule wins.** Order matters. Put the most specific rules at the top.

### The retroactivity trap

This is the single most common misconception about Sentry grouping. **Neither SDK fingerprints nor server-side rules regroup existing issues.** They only affect *new incoming events*.

Here is exactly what happens when you add a rule today:

- Events arriving *after* the rule was saved → evaluated against the rule → may land in a new or different issue.
- Events that already exist in Sentry → untouched. Their fingerprints were computed at ingest time and are frozen.

The practical consequence: if you have a noisy issue with 5,000 events accumulated over three months, adding a rule will not split that issue. Incoming events will start landing in the new, correctly-fingerpinted issue(s), and the old giant issue will stop growing, but it will sit there with its 5,000 events until it ages out of your retention window.

You *can* manually merge or unmerge issues in the Sentry UI after the fact, but that is a one-time surgical fix, not a retroactive rule application. If you unmerge, future events still follow the new rule, but the already-stored events are re-bucketed at the cost of some manual work.

### AI-assisted grouping

As of early 2025, Sentry made AI-powered issue grouping generally available for error issues. The system generates an embedding of the error message and in-app stack frames and compares it against existing embeddings for the project. If a sufficiently similar issue exists, the new event is merged into it even if the raw fingerprints differ.

This is a layer *on top of* the fingerprinting mechanism, not a replacement. Explicit SDK fingerprints and server-side rules still take priority over AI suggestions. Think of AI grouping as a catch-net for cases where your rules haven't been written yet. It is configurable per project (you can opt out) and its threshold can be tuned. Check current project settings for the exact controls available.

---

## The workflow (copy this)

### Scenario

You have a Node.js/Python API. Two problems exist simultaneously:

1. **Over-grouping:** Every unhandled exception from your catch-all middleware lands in one issue called `Error: Unhandled exception`. Database errors, validation errors, and third-party API failures all merge because the middleware's stack frame is always the same.

2. **Under-grouping:** Your payments service throws `NetworkError: upstream timeout` from six different endpoint handlers. Each handler has a different call stack, so Sentry creates six separate issues that are all really the same infrastructure problem.

You will fix problem 1 with an **SDK-side fingerprint** (because it requires code-level context to distinguish error types) and problem 2 with a **server-side rule** (because it is pattern-matchable without code changes).

### Step 1 — Reproduce and observe

1. Open your Sentry project and find the bloated issue (problem 1) and the scattered issues (problem 2).
2. Click into one event of the catch-all issue. Note the fingerprint hash shown in the event details sidebar under **Event ID**. There is no explicit fingerprint listed — the SDK did not set one, so the default algorithm ran.
3. Click into one of the scattered timeout issues. Note that the exception type is the same (`NetworkError`) but the stack frames differ between the six issues.

### Step 2 — Fix over-grouping with an SDK fingerprint

In your catch-all middleware, you have code like this:

```python
# Before — every error lands in the same issue
@app.errorhandler(Exception)
def handle_exception(e):
    sentry_sdk.capture_exception(e)
    return {"error": "internal server error"}, 500
```

Add a `with_scope` block that sets the fingerprint based on the exception type:

```python
import sentry_sdk

@app.errorhandler(Exception)
def handle_exception(e):
    with sentry_sdk.new_scope() as scope:
        # Use the exception type as the fingerprint key.
        # This ensures DatabaseError and ValidationError
        # land in separate issues even when caught here.
        scope.set_tag("error.origin", "middleware")
        scope.fingerprint = [type(e).__name__, "unhandled-middleware"]
        sentry_sdk.capture_exception(e)
    return {"error": "internal server error"}, 500
```

In JavaScript (React/Node, using `@sentry/node`):

```javascript
app.use((err, req, res, next) => {
  Sentry.withScope((scope) => {
    scope.setFingerprint([err.constructor.name, "unhandled-middleware"]);
    Sentry.captureException(err);
  });
  res.status(500).json({ error: "internal server error" });
});
```

**What this does:** Instead of letting the default algorithm hash the middleware's stack frame (always the same), you explicitly say "this error's identity is its type + the string 'unhandled-middleware'." A `DatabaseError` and a `ValidationError` caught here now produce different fingerprints and land in different issues.

**Why not use `{{ default }}`?** In this case you *want* to override the default. The default hash is dominated by the middleware frame, which is exactly the problem. Omitting `{{ default }}` means you're fully replacing the fingerprint.

If you wanted to add a dimension without losing the natural grouping — for example, tagging errors by service name while still separating them by stack trace — you would do:

```python
scope.fingerprint = ["{{ default }}", "payments-service"]
```

### Step 3 — Fix under-grouping with a server-side rule

The six scattered timeout issues don't need a code change. You can fix them entirely in the Sentry UI, and the fix takes effect for all future events the moment you save.

1. Go to **Project Settings → Issue Grouping → Fingerprint Rules**.
2. Add the following rule:

```
# Collapse all upstream timeout errors into one issue,
# but preserve the distinction by service name via a tag.
error.type:NetworkError message:*upstream timeout* -> payments-upstream-timeout
```

Or, if you want to keep some differentiation by endpoint:

```
# Merges all upstream timeouts but keeps the error type in the fingerprint.
error.type:NetworkError message:*upstream timeout* -> payments-timeout, {{ default }}
```

3. Click **Save**.
4. Trigger a test request that causes the timeout. Confirm in Sentry that the new event lands in a single consolidated issue (a new one, since the old six won't merge retroactively).

### Step 4 — Verify retroactivity does not apply

After saving the rule:

1. Open the six old timeout issues. They still exist, unchanged.
2. Open the newly created consolidated issue (the one created by the first event that matched the rule after you saved it).
3. Observe the fingerprint in the event details sidebar — it now shows `payments-upstream-timeout` (or whatever you set), rather than the default hash.

The old six issues will stop growing. New events all flow to the consolidated one. After your retention period elapses, the old issues will disappear naturally.

If you want to clean up immediately, you can **merge** the six old issues manually: select them all in the issue list and choose **Merge**. This is a one-time manual action, not a rule.

---

## Produce the artifact

Below is a fingerprinting reference card. Fill in the `YOUR_*` placeholders for your actual project, then keep it somewhere your team can reference before opening the Sentry UI every time grouping misbehaves.

```markdown
## Fingerprinting Reference — [Project Name]

### SDK fingerprints (in code)

| Location | Fingerprint set | Rationale |
|---|---|---|
| Catch-all middleware | `[error_type, "unhandled-middleware"]` | Prevent middleware frame from over-merging |
| Payment processor | `["payment-{{ status_code }}", "{{ default }}"]` | Split by HTTP status but keep stack separation |
| YOUR_LOCATION | YOUR_FINGERPRINT | YOUR_RATIONALE |

### Server-side rules (Project Settings → Issue Grouping → Fingerprint Rules)

```
# --- MOST SPECIFIC FIRST ---

# Upstream timeouts in payments
error.type:NetworkError message:*upstream timeout* -> payments-upstream-timeout

# Database connection failures (any service)
error.type:DatabaseError message:*connection refused* -> db-connection-refused

# YOUR RULES BELOW
```

### Known retroactivity gaps

| Date rule added | Old issue(s) NOT regrouped | Action taken |
|---|---|---|
| 2026-06-13 | #1234, #1235, #1236 (timeout scatter) | Manually merged |
| YOUR_DATE | YOUR_ISSUES | YOUR_ACTION |
```

---

## Pitfalls

**Pitfall 1: Setting the fingerprint to a static string with no variation.**

```python
# This collapses ALL errors in your app into one issue.
scope.fingerprint = ["my-app-error"]
```

Fix: Always include at least the exception type or `{{ default }}` unless you explicitly want everything merged.

---

**Pitfall 2: Putting broad rules before specific ones.**

```
# Wrong order — the broad rule catches everything first
error.type:* -> all-errors
error.type:TimeoutError -> timeout-error   # never reached
```

Fix: Most specific matchers go at the top. First match wins.

---

**Pitfall 3: Expecting rules to regroup existing issues.**

You add a fingerprint rule, open the issue list, and see the old noisy issue is unchanged. You assume the rule isn't working. It is working — for new events. The old issue is frozen.

Fix: After adding a rule, trigger a fresh test event to confirm it routes correctly. Do not judge rule effectiveness by looking at the old issue count.

---

**Pitfall 4: Conflating server-side rules with SDK fingerprints and being surprised when server rules win.**

Sentry's documentation notes that server-side fingerprint rules override client-side SDK fingerprinting when both are set. If you set `scope.fingerprint` in the SDK and also have a matching server-side rule, the server-side rule wins.

Fix: Decide which layer owns each fingerprint. As a general rule of thumb: use SDK fingerprints for logic that requires runtime context (the actual exception object, request data). Use server-side rules for pattern matching on static fields (type name, message text, logger name). Don't write rules for the same case in both layers.

---

**Pitfall 5: Using `{{ default }}` when you mean to fully override, or omitting it when you mean to refine.**

`["payment-error"]` — fully replaces the default hash. All payment errors become one issue, regardless of stack trace.

`["payment-error", "{{ default }}"]` — refines the default. Payment errors are still separated by stack trace, but they're additionally separated from non-payment errors.

Fix: Ask yourself: "Do I want these to still split by stack trace?" If yes, include `{{ default }}`. If no, omit it.

---

**Pitfall 6: Forgetting that the grouping algorithm version matters.**

A project created last year may run `newstyle:2023-01-11`. The same event may be fingerprinted slightly differently than in a new project running `newstyle:2026-01-20`. If you're debugging why two projects group the same error differently, check **Project Settings → Issue Grouping → Grouping Config**.

Fix: Upgrade older projects to the latest algorithm version when the grouping quality is poor. The upgrade only affects new events.

---

## Terms used

**Fingerprint** — A list of strings assigned to every Sentry event at ingest time. Events with identical fingerprints are grouped into the same issue. You can think of it as the event's "identity label" for grouping purposes.

**Issue** — A group of events that share the same fingerprint. An issue accumulates events over time; its first-seen date, event count, and status are properties of the group, not any individual event.

**`{{ default }}`** — A special token you can include in a fingerprint list (either in the SDK or in server-side rules) that expands to the hash the default algorithm would have produced. Using it lets you add a grouping dimension without discarding natural stack-trace-based separation.

**Grouping algorithm / Grouping config** — The versioned algorithm Sentry uses to compute the default fingerprint when no override is set. The current version for new projects is `newstyle:2026-01-20`. Configurable in Project Settings → Issue Grouping.

**SDK-side fingerprint** — A fingerprint you set directly in application code using `scope.fingerprint = [...]` (or the platform equivalent). It is embedded in the event payload before the event is sent to Sentry. It takes effect immediately for the event being captured.

**Server-side fingerprint rules (Fingerprint Rules)** — Rules written in the Sentry UI under Project Settings → Issue Grouping → Fingerprint Rules. Applied by the Sentry server after the event arrives. No redeploy required. Only affect new incoming events.

**Retroactivity** — Whether a grouping change affects events that have already been stored. Sentry fingerprint changes are never retroactive: they only apply to events that arrive after the change is saved.

**First-matching-rule-wins** — The evaluation order for server-side fingerprint rules. Sentry evaluates rules from top to bottom and applies the first one that matches all its matchers. Rules below the matching rule are not evaluated.

**Over-grouping** — When Sentry places events from genuinely different problems into the same issue, reducing your ability to distinguish and prioritize them.

**Under-grouping** — When Sentry places events from the same problem into many different issues, fragmenting the signal and making it hard to see the true impact of one problem.

**AI-assisted grouping** — A layer on top of fingerprinting (available since early 2025) that uses embeddings to merge semantically similar events that have different fingerprints. It does not replace explicit fingerprint rules; explicit rules take priority.

**Merge / Unmerge** — Manual UI actions to combine separate issues into one (merge) or split events back out of an issue (unmerge). These are one-time surgical fixes for past events; they do not alter fingerprinting rules for future events.

---

## Going deeper

**Stack trace rules** — Fingerprint rules control *what* the fingerprint is. Stack trace rules control *which frames* the default algorithm considers significant. If the default algorithm keeps using a noisy framework frame to differentiate issues, stack trace rules let you mark that frame as "in-app = false" or "contributes to grouping = false" without changing the fingerprint directly. Study these once your fingerprint rules feel solid.

**What comes next (L04 — Releases, Source Maps, and Debug IDs):** Now that you can control *which* events group together, you need to be able to actually read the stack traces those events produce. Right now a production stack trace says `a.min.js:1:24850`. The next lesson wires releases and Debug-ID source maps into your build so every frame resolves to real, readable code.
