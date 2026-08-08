# Rung 7 — Reviewing for Security, Edge Cases, and Failure Modes

> **Correctness asks "does it work?"; this asks "how does it break and who gets hurt?"**: Bring an adversarial lens to trust boundaries — injection, missing authorization, leaked secrets, races, non-idempotent retries, unbounded input — probe the edges authors tested past, and weigh blast radius so your rigor lands where risk actually lives.

**Tier:** Advanced  ·  **Lesson handle:** A focused security/failure-mode pass on a trust-boundary change: named risks checked, edges probed beyond the author's tests, and an explicit blast-radius assessment of the worst issue raised.

---

## Intuition

Picture two different people standing in front of the same pull request.

The first is the author. They have been living inside this code for days. They know what it is supposed to do. When they trace through it mentally, they trace the happy path — the path they designed, the path they tested, the path that ends with the feature working. They are not incapable of spotting problems; they are just wearing the wrong hat. Their mental model of the system fills in gaps that aren't actually filled in the code.

The second person is someone trying to break in. Maybe that is a bored external attacker probing your API. Maybe it is an automated scanner that knows nothing about intent and only follows data. Maybe it is the unlucky on-call engineer at 3am who gets paged because a retry storm started double-charging customers. None of these people care what the code was supposed to do. They only care what it actually does when the world stops cooperating.

When you do a rung-7 review, you are the second person. Not because you distrust the author — the author is almost certainly competent and careful — but because no one can wear both hats at once. The reviewer's job is to be the person the author could not be: the one who was not inside the design, the one who does not share the optimistic assumptions, the one who asks "yes, but what if someone sends this field as a hundred-megabyte string, or calls this endpoint twice in rapid succession, or never calls the cleanup step at all?"

Think of it like a building inspector showing up after a skilled crew has framed a house. The crew did excellent work. The inspector is not there to admire it. They are there to open every wall cavity and ask "what happens when the pipe behind this drywall freezes?" They are not paranoid. They are targeted — they know which joints to probe, which materials to check, which load-bearing walls to examine twice. They do not tap every square inch of flooring; they go directly to the places where failure would be structural.

That is the discipline this lesson teaches: not uniform suspicion, but targeted adversarial attention, applied to the places in a diff where the real risks live.

---

## What's actually happening

### The trust boundary is where most vulnerabilities are born

A trust boundary is the line where data crosses from a domain you control to one you don't — or vice versa. The outside world sends a request body: that data is untrusted. A user-supplied filename is untrusted. A value read from a third-party webhook is untrusted. A job queued hours ago by a user who has since been deprovisioned is untrusted in a different way: the user was trusted when they queued it, but circumstances have changed.

Most vulnerabilities happen not because engineers wrote obviously wrong code, but because they forgot to treat a crossing as a crossing. They handled the data correctly once it was inside the system, but they never put up the checkpoint at the door.

When you review a diff, the first thing to ask is: does this change touch a trust boundary? Common examples:

- A new API endpoint or webhook handler that accepts user input
- A new query, command, or file-system operation that incorporates user-supplied values
- A new place where the system reads from a configuration source, environment variable, or external dependency
- A change to authorization logic — what users are allowed to do, not just how they authenticate
- A new background job, queue consumer, or scheduled task that processes input assembled earlier

If the diff touches none of these, the adversarial pass can be brief. If it touches one or more, it earns close attention.

### The security risk families

There are a handful of risk families that show up across languages and stacks. You do not need to memorize a thousand CVEs. You need to recognize these families and ask whether this specific diff is protected against them.

**Injection.** Untrusted input is placed into a query, command, template, or file path without validation, escaping, or parameterization. The classic example is a SQL query built by string concatenation; the same problem exists in shell commands, HTML templates, LDAP queries, XML documents, and file paths. The tell in a diff is any string that gets assembled from parts, where at least one part came from outside the system. The question to ask: is this ever escaped or parameterized, or is the author relying on the caller to have validated it first?

```javascript
// Vulnerable: untrusted input concatenated straight into the query
db.query(`SELECT * FROM users WHERE email = '${input}'`);
// Safe: parameterized, input is data, never interpreted as code
db.query('SELECT * FROM users WHERE email = ?', [input]);
```

**Missing authorization.** The endpoint authenticates (proves who the user is) but does not check whether that user is allowed to perform this action on this specific resource. An authenticated user who changes the ID parameter in a request body and retrieves another user's data is exploiting a missing authorization check. In a diff, this shows up as a new handler that verifies the request's JWT but never verifies that the resource being fetched belongs to the caller. Authentication and authorization are different checks, and codebases frequently do the first while forgetting the second.

```javascript
// Authenticates the caller but never checks resource ownership
app.get('/items/:id', requireAuth, (req, res) => {
  const item = db.getItem(req.params.id); // any user, any id
  res.json(item);
});
```

**Leaked secrets.** A credential, API key, token, or private key is committed to git history, written into a log line, or returned in an API response where it should not be. In a diff, this shows up as a string literal that looks like a key, a log statement that logs an entire object including its auth fields, or a serialized response object that includes a field marked as internal. Secrets in git are particularly insidious because deleting the file in a follow-up commit does not remove the secret from history — it stays accessible indefinitely.

**Sensitive data logged or returned.** PII (email addresses, phone numbers, health data), session tokens, and internal system details are written to logs or returned to a caller who should not receive them. The log case is dangerous because logs are often aggregated into systems with broader access than the original endpoint. A debug log line that captures the full request body may capture passwords from login requests.

```javascript
// Logs the entire request body, password field included
logger.info('login attempt', req.body);
```

**Missing input validation.** The system accepts input without bounds checking, type checking, or content validation. A text field that accepts a string of arbitrary length can be used to exhaust memory or trigger pathological behavior in downstream parsers. A numeric field that accepts negative values may produce nonsensical results in business logic that assumes positivity.

### Follow the data flow

The practical technique for finding these issues is data-flow tracing. Pick up the untrusted data at its entry point — the line where it crosses from outside the system to inside — and follow it forward through the diff.

Where does it go? Does it get validated at the entry point, or does validation happen inconsistently at a later step? Does it get parameterized before being passed to a query, or concatenated? Does it get stored somewhere? If stored, does it get re-validated when it comes back out, or is it trusted because "we put it in the database, so it must be safe"? Does it end up in a log, a response, or a queue?

The goal is to trace every path the data can take and ask, at each step, whether the assumptions that step relies on are actually guaranteed. Often you will find that validation happens in the route handler, but the underlying service function accepts the data without checking, which means any caller of that service function — including new callers added months later — skips the validation.

### The failure-mode eye

Security is not the only adversarial lens. Failure modes are just as important, and they cover scenarios that are not attacks at all — just the system encountering the world as it actually is.

**Half-completed writes leaving inconsistent state.** A function writes to two places — updates a record and sends a notification, or inserts a row and updates a counter. If it fails after the first write and before the second, what state is the system in? Is the inconsistency recoverable? Is there a compensating transaction or a cleanup path? Or does the system silently drift into a state it was never designed to handle?

**Non-idempotent operations on retry paths.** If a network call times out, the client will typically retry. If the server processed the request and then the network failed before returning the response, the retry causes the operation to execute twice. For read operations this is harmless. For write operations — especially operations that charge a customer, send an email, create a record, or consume a credit — it is a serious bug. The question for any write-and-retry path is: is this operation idempotent? Does the server deduplicate on a request ID? Or does it execute blindly on every receipt?

```javascript
// Not idempotent: a retried request charges the card twice
await stripe.charges.create({ amount: order.total, source: order.token });

// Idempotent: dedupes on a client-supplied request id
await stripe.charges.create(
  { amount: order.total, source: order.token },
  { idempotencyKey: order.requestId }
);
```

**Unbounded input exhausting memory or time.** A function that processes a list, reads a file, or accepts a pagination parameter needs a ceiling. If a user can request ten thousand items in a single call, or upload a file with no size limit, or pass a deeply nested JSON object that causes quadratic parsing, they can exhaust the server's resources — accidentally or deliberately. The tell is any place where the code iterates or allocates based on a value the caller controls, without checking that value against a maximum.

**Race conditions on shared state.** Two concurrent requests both read a value, both compute a new value based on the old one, and both write it back — the second write silently overwrites the first. Or a check-then-act pattern: a function checks whether a resource exists, then creates it, but between the check and the create another caller also checked and is now also about to create. In reviews, this shows up as multi-step operations on shared state without locking or atomic operations, especially in high-concurrency paths.

**Dependency timeout taking the whole request down.** A function calls an external service or database with no timeout configured, or with a timeout so generous it is effectively absent. When the dependency is slow or unavailable, the caller hangs, accumulates open connections, and eventually takes down the whole request pool. The fix is explicit, short timeouts with a graceful fallback or a clear failure.

### Targeting, not paranoia

The reason this lesson comes at rung seven rather than rung three is that applying this scrutiny uniformly across every diff would make you a review bottleneck without proportionate benefit. The adversarial lens is expensive to apply well. It should be deployed where the risk justifies it.

Most changes do not touch trust boundaries or critical failure paths. A copy tweak, a component rename, a test addition, a documentation fix, an internal refactor of a non-networked utility function — these deserve a correctness review (rung three) and a design glance (rung five), not a full adversarial pass. Applying the same scrutiny to a button label change as to a payment processing route is not rigor; it is noise.

The skill is calibration. You are scanning the diff quickly and asking: does this change touch a surface where the consequences of failure are large? Trust boundaries, payment flows, authentication and authorization, user data storage, infrastructure configuration, external integrations, and job queues all earn the full adversarial pass. Everything else gets a proportionate amount of attention.

### Blast radius

Once you have identified a potential issue, the next question is: if this is actually a bug, how bad is it?

Blast radius has several dimensions:

**Scope.** Does this affect all users or only users who take a specific path? A bug in the default landing page affects everyone. A bug in an admin-only configuration panel affects a handful of internal users.

**Exploitability.** Can this be triggered accidentally by normal usage, or does someone need to deliberately probe the system to hit it? An off-by-one in a list that only surfaces on exactly one item is likely to be stumbled into. A missing authorization check on a public endpoint is likely to be found and exploited.

**Reversibility.** If this happens, can you fix it after the fact? A bug that corrupts data in place is worse than a bug that causes an incorrect read. A bug that charges a customer twice is recoverable (issue a refund); a bug that silently drops a payment record may not be. A leaked credential requires rotation and an audit of what was accessed — that is a costly, time-consuming remediation.

**Surface type.** An internal admin tool bug and a public signup flow bug are not the same severity, even if the code defect is identical. The internal tool is behind authentication, accessed by a small number of trusted users, and likely monitored. The public flow is exposed to the world.

Blast radius drives how you comment. A high-blast-radius issue should be a blocker — you are not approving this until it is addressed. A low-blast-radius issue in a non-critical path might be a suggestion or a follow-up ticket. Weighting your comments by blast radius is what separates rigorous review from paranoid review.

### Edges the author tested past

Authors test the case they were thinking about. They write the test that matches the happy path they designed. They may write a couple of error cases — the obvious ones, the ones the product manager mentioned in the ticket. What they almost never write is the test for the case they were not thinking about.

These are the edges to probe:

**Empty and single-element collections.** A function that processes a list has almost certainly been tested with two or three items. Has it been tested with zero? With one? The first item and last item in a list are different from middle items in the majority of algorithms, and zero-length inputs often take a completely different code path than any non-zero input.

**Off-by-one and max.** A field that accepts a maximum of one hundred characters — what happens at one hundred and one? What happens at zero? What happens at exactly one hundred? Boundary conditions are statistically overrepresented in bugs.

**Unicode, special characters, and encoding.** A name field that accepts free text may receive an emoji, a bidirectional control character, a null byte, a string that is valid UTF-8 but causes issues in a downstream system that assumes ASCII, or a string that is valid in a database column but causes issues when rendered in a template. The author almost certainly tested with "Jane Doe."

**Timezone and DST boundaries.** Any code that does date arithmetic, scheduling, or timestamp comparison is vulnerable to timezone bugs, especially around DST transitions. An event scheduled for "1:30am" in a timezone that springs forward skips that time entirely; an event scheduled for "1:30am" in a timezone that falls back hits that time twice. Date comparisons that work in UTC may produce unexpected results when localized.

**Concurrent access.** If the function is called once in a test, it may work correctly. If it is called by fifty concurrent requests in production, the hidden state assumptions may break immediately. Unit tests almost never simulate concurrent access; this edge is almost always the reviewer's responsibility to flag.

The goal is not to list every conceivable edge. The goal is to ask yourself: what is the case the author was not thinking about when they wrote this? What assumption does this code make that the world will not always respect?

---

## The workflow (copy this)

1. **Scan the diff for trust boundaries.** Before reading any code in detail, skim the changed files and ask: does this diff touch an API endpoint, a database query, a file operation, an auth check, a third-party call, a queue consumer, or a scheduled job? Mark the files where the answer is yes. These get the full pass. Everything else gets a proportionate pass.

2. **Trace untrusted data flow on marked files.** For each trust boundary you identified, find where the data enters the system and follow it forward. Ask at each step: is this validated? Is this parameterized before use in a query or command? Is this logged? Is this returned in a response? Does it end up in a second write that might not be covered by the same validation?

3. **Run the failure-mode checklist.** For each write operation or state mutation in the diff: Is this idempotent, or does retrying cause a double-effect? If this function fails halfway through, what state does the system end up in? Is that state recoverable? Is there any unbounded input (list length, string length, nesting depth, pagination size) without a ceiling? Is there shared state being read-then-written without coordination?

4. **Probe untested edges.** For each function that processes a collection or a user-supplied value: What happens with zero items? What happens at the documented maximum, and one beyond it? What happens with a Unicode string in a text field? What happens if two callers execute this simultaneously?

5. **Assess blast radius for each issue.** For each issue you are considering flagging: What is the scope (all users, some users, edge case)? Is it exploitable deliberately or only stumbled into accidentally? If it fires, is the damage reversible? Is this an internal surface or a public surface? This assessment drives severity — blocker, suggestion, or follow-up ticket.

6. **Comment with explicit severity and the specific risk.** When you raise a security or failure-mode concern, name the risk family ("this looks like a missing authorization check — a user who changes the resource ID in the body can access any user's data"), explain the scenario ("specifically, POST /items with another user's item ID"), and give the blast radius ("this is on a public authenticated endpoint; anyone with an account can exploit it"). Do not hint vaguely that something "might be an issue." Be specific. The author cannot fix an unspecified concern.

---

## Produce the artifact

The output of this review pass is a written checklist, either in your review comments or in a personal review scratch pad, documenting what you checked, what you found, and what the blast radius of the worst issue is.

```
SECURITY / FAILURE-MODE REVIEW PASS
=====================================
Diff: [PR title or number]
Date: [today]
Reviewer: [you]

TRUST BOUNDARIES IDENTIFIED
----------------------------
[ ] New endpoint / handler: [name/path]
[ ] Database query incorporating user input: [location]
[ ] File system operation incorporating user input: [location]
[ ] Authorization check change: [location]
[ ] Queue consumer / background job: [location]
[ ] Other: ___________

DATA FLOW CHECKS
----------------
For each trust boundary marked above:

[ ] Untrusted input is validated at the entry point (not assumed-valid inside)
[ ] Input used in queries/commands is parameterized, not concatenated
[ ] Sensitive fields are not logged in full
[ ] Sensitive fields are not returned to callers who should not receive them
[ ] No string literals resembling credentials are introduced
[ ] Authorization check: does the caller own/have permission for the specific resource?

FAILURE-MODE CHECKS
-------------------
[ ] Write operations that fail halfway: is state recoverable or documented as inconsistent?
[ ] Operations on retry paths: are they idempotent, or is double-execution a problem?
[ ] Input sizes: is there a maximum enforced for list length, string length, file size, nesting?
[ ] Shared state mutations: is there coordination for concurrent callers, or a race possible?
[ ] External dependency calls: is there a timeout? What happens when the dependency is slow?

EDGE CASES PROBED
-----------------
[ ] Empty collection (zero items)
[ ] Single-element collection
[ ] Boundary value and off-by-one-beyond (max and max+1)
[ ] Unicode / special characters in text fields
[ ] Timezone boundary / DST transition (if any date arithmetic is present)
[ ] Concurrent access (if shared state or external resource is touched)

BLAST RADIUS ASSESSMENT
-----------------------
Worst issue found: [describe in one sentence, or "none"]
Scope: [ ] All users  [ ] Subset of users  [ ] Edge case
Exploitability: [ ] Deliberate (probable)  [ ] Accidental (stumbled-into)
Reversible: [ ] Yes  [ ] No  [ ] Partially
Surface: [ ] Public / unauthenticated  [ ] Public / authenticated  [ ] Internal
Verdict: [ ] BLOCKER  [ ] SUGGESTION  [ ] FOLLOW-UP TICKET  [ ] CLEAN
```

You do not need to file this checklist in every review comment. Its value is the habit — forcing yourself to go through each section rather than stopping once you've admired the happy path. The explicit blast-radius assessment at the bottom is the part that should always surface in your review comment when you find something, because it gives the author and the rest of the team the information they need to prioritize the fix.

---

## Pitfalls

**Pitfall 1: Paranoid uniform scrutiny that slows everything.**
The tell: you apply the full adversarial pass to every diff, including trivial changes that have no trust boundaries, no state mutations, and no external interactions. Every review takes thirty minutes. Authors stop requesting your reviews.
Fix: Train yourself to scan for trust-boundary surface area in the first thirty seconds. If the diff changes a CSS class, a copy string, a test fixture, or an internal pure function with no I/O, note that and do a proportionate correctness pass. Reserve the full adversarial checklist for diffs that earn it.

**Pitfall 2: Missing the authorization check because the happy path is authorized.**
The tell: you look at the endpoint handler, see that it requires a valid JWT, and mark the auth check as passing. But the check only verifies authentication (is this a real user?) not authorization (is this user allowed to access this specific resource?). The bug is that any authenticated user can substitute any other user's resource ID.
Fix: When you see an auth check, explicitly ask two separate questions: "Does this verify identity?" and "Does this verify that the caller owns or has permission for the specific resource being acted upon?" The second question is the one that gets missed.

**Pitfall 3: Ignoring retries and idempotence.**
The tell: you see a function that writes to a database and calls an external service, and you review it for correctness (does it write the right thing?) without asking what happens when the network call times out and the caller retries.
Fix: For every write-and-call pattern, explicitly ask: "Is this operation idempotent? If this executes twice, what happens?" If the answer is "it would create two charges" or "it would send the email twice," that is a blocker on any path that is exposed to retries — which is almost every networked path.

**Pitfall 4: Trusting that the author's tests cover the edges.**
The tell: you see a test file in the diff, note that it has good coverage of the main cases, and assume the edge cases are handled. You do not look at what the tests do not test.
Fix: When reviewing tests, ask what is conspicuously absent. Is there a test for the zero-item case? For the maximum-and-one-beyond? For concurrent execution? Tests that pass are evidence the happy path works. They are not evidence that the edges work. The edges are your job.

**Pitfall 5: No blast-radius weighting in comments.**
The tell: you flag a dozen issues in a review, some of them potentially blocking, others cosmetic, and you write them all in the same matter-of-fact tone with no indication of relative severity. The author must guess which ones to fix now and which ones to defer.
Fix: Every security or failure-mode comment should include an explicit severity signal and a brief blast-radius note. "This is a blocker — a missing authz check on a public endpoint that any authenticated user can exploit, and the data it exposes is PII" is actionable. "Might want to check if the auth is right here" is not.

**Pitfall 6: Treating internal and public surfaces identically.**
The tell: you flag a missing input validation on an internal admin endpoint with the same urgency as a missing input validation on the public signup flow, and you block both reviews until fixed.
Fix: Apply blast-radius weighting. An internal admin tool behind VPN used by five engineers is not the same attack surface as a public API called by millions of users. Both deserve to be correct, but the internal tool's issue might be a follow-up ticket while the public endpoint's issue is a blocker. Severity should track actual risk.

---

## Terms used

- **Trust boundary** — the line between a domain you control and one you don't; where data crosses from outside the system to inside, or between components with different trust levels. Most vulnerabilities originate at trust boundaries.

- **Injection** — a class of vulnerability where untrusted input is placed into a query, command, template, or file path without proper validation, escaping, or parameterization, allowing the input to be interpreted as code or instructions rather than data.

- **Authorization vs authentication** — authentication proves who the caller is (valid user, valid token); authorization checks whether that caller is allowed to perform this specific action on this specific resource. They are separate checks; having one does not imply the other.

- **Secret / credential** — a value that grants access: API keys, tokens, passwords, private keys. Secrets committed to version control history remain accessible indefinitely even if later deleted from the working tree.

- **Idempotence** — a property of an operation such that executing it multiple times produces the same result as executing it once. Reads are naturally idempotent; writes that charge, create, or decrement are not idempotent unless explicitly designed to deduplicate.

- **Race condition** — a bug that occurs when two concurrent callers interact with shared state and the result depends on the order of execution. Typical form: read-compute-write by two callers whose writes silently overwrite each other.

- **Blast radius** — the scope and severity of the damage if a bug is triggered: how many users are affected, whether the bug is exploitable or only stumbled into, whether the damage is reversible, and whether the surface is public or internal.

- **Unbounded input** — input with no enforced ceiling on size, length, depth, or count, which can exhaust memory, saturate CPU, or trigger pathological behavior in downstream systems.

- **Data flow** — the path data takes through a system from its entry point to its ultimate destination; tracing data flow from outside-the-system to inside is the primary technique for finding security vulnerabilities.

- **Fail-safe vs fail-open** — a fail-safe system denies access or refuses to operate when it encounters an error; a fail-open system allows access or continues operating. For security-relevant decisions, fail-safe is almost always the correct default.

- **DST / timezone boundary** — a point in time where clocks change due to daylight saving transitions; a frequent source of date arithmetic bugs because a local time may not exist (spring forward) or may occur twice (fall back).

- **Edge case** — an input or condition at the boundary of what the code handles, typically not represented in the author's tests: zero items, maximum value, concurrent access, unexpected encoding.

- **Happy path** — the execution path that results in the intended outcome under normal conditions; what the author designed and tested for. Security and failure-mode review exists to find the paths the happy path analysis missed.

---

## Going deeper

**Read:**
- The OWASP Top Ten is the most useful structured reference for the security risk families described in this lesson. You do not need to read all the supporting material — the top-level category descriptions for injection, broken access control, and sensitive data exposure map directly onto the checks in this lesson. Find the version relevant to your stack (web, API, mobile) and read the categories that match your most common trust-boundary types.
- For failure modes specifically, the literature on distributed systems reliability — particularly writing on retries, idempotency, and partial failure — covers the theoretical basis for why non-idempotent retries and half-completed writes are pervasive. The concepts generalize far beyond distributed systems.

**Practice:**
- On your next three reviews that touch a trust boundary, explicitly write out the data flow in a comment to yourself before reading the code in detail. "Data enters here, flows to this query, is returned here." The act of writing it out forces you to trace it rather than skim it.
- Pick one recent bug from your team's history — a production incident or a bug report — and ask: was this a trust-boundary issue, a failure-mode issue, or an edge-case issue? What would the adversarial review pass have caught?
- Practice naming the blast radius of hypothetical bugs on your current codebase: pick three endpoints and ask, "If there were a missing authz check here, how bad would it be?" The habit of estimating blast radius before you find bugs makes you faster at prioritizing when you do find them.

**Bridge to Rung 8:**
Rung 7 teaches you what to look for. Rung 8 teaches you how to keep looking for it without grinding the team's velocity to a halt. A thorough adversarial pass is only valuable if it completes in time to matter — before the author has moved on to the next feature, before the merge window has passed, before the reviewer has accumulated so much in-flight review debt that every response is delayed. Async review etiquette, explicit verdicts, predictable response times, and the skill of keeping the review loop fast are what transform a good adversarial reviewer into one the team actually wants to request.
