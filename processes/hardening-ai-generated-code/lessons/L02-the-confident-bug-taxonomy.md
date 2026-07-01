# The Confident-Bug Taxonomy

> You can't hunt what you can't name — the nine recurring failure classes of AI-generated code and the one-line tell for each.

**Tier:** Beginner · **Lesson handle:** A personal review card listing all nine bug classes, their one-line tells, and a risk column keyed to Interpret's estate (payments, biometric video, profile/PII, minors).

---

## Intuition

Think of AI-generated code the way you'd think of a confident but unseasoned contractor who has read every building manual ever written, but has never once had to call a homeowner to explain why the kitchen flooded. They produce impressive-looking work, fast. The framing is right, the structure looks solid, and the code compiles. But they have never personally felt the consequences of a decision, so they optimize for "builds without error" rather than "safe to live in."

The nine bug classes in this lesson are the nine ways that contractor cuts corners — not out of malice, but because cutting those corners is invisible to them. They have no skin in the game. You do. Interpret's GEG panel holds real people's payment information, verified identities, behavioral profiles, and in the video rescreening flow, biometric data. Some of those people are minors. "Looks good" is not a standard. "Safe to run against real participants' data" is the standard. The taxonomy is the vocabulary you need to hold that bar.

---

## What's actually happening

AI code generators are trained to produce output that looks correct to the next human reader and passes static parsing. They are not trained to minimize blast radius when something goes wrong. The result is a specific, recognizable set of omissions. Once you name them, you can spot them in under five minutes on a fresh file. Before you have a name for them, they hide in plain sight.

### The Nine Classes

**1. Hallucinated dependency**
The AI imports a package that does not exist — or exists under a different name — because a similar name appeared in training data. The tell: `import X from 'some-lib'` where `some-lib` is not in `package.json` or `requirements.txt`, or where `npm info some-lib` returns 404. Risk on its own: low. Risk when the team panic-installs the closest-sounding real package without reading it: medium-to-high (supply chain vector).

**2. Missing error handling**
The AI writes the happy path and assumes every `await` resolves, every HTTP call returns 200, every database query finds a row. The tell: a `try` block that catches nothing, or an `await` with no `.catch()` and no surrounding try/catch, or a function that returns `undefined` without explanation when a downstream call fails. In Interpret's webhook receivers and sync jobs, a missing catch means a failed incentive payment silently disappears from the queue and no one knows the participant was never paid.

**3. No input validation**
Data arriving from an external source — a webhook body, a form submission, a URL parameter — is used directly without shape-checking. The tell: `req.body.participantId` passed straight into a query without asserting it is a non-empty string, or a numeric ID that could arrive as an injection payload. In the rescreening video upload flow, an unvalidated `fileType` field that the AI passes to an S3 presigned URL generator is the difference between a participant uploading an MP4 and an attacker uploading an executable.

**4. Leaked or hardcoded secret**
The AI embeds an API key, database URL, or OAuth client secret directly in source code — often copied from context it was given or inferred from common patterns. The tell: any string literal that looks like `sk_live_`, `Bearer `, `postgres://user:password@`, or a 40-character hex string not inside an environment variable lookup. In Interpret's payment integration (incentives/disbursement layer), a hardcoded live API key committed to a repo is a credential exposure that affects every participant payout.

**5. Naive or absent auth**
The AI wires up a route or webhook endpoint with no authentication check, or with a check that trusts a caller-supplied header like `X-User-Role: admin`. The tell: an endpoint handler that reads from the request without first calling anything that validates a token, session, or HMAC signature. On Interpret's profile API — the one that stores behavior and demographic data — an unprotected `PUT /participant/:id` is a direct data integrity risk.

**6. Silent data mutation**
The AI writes an `UPDATE` or `DELETE` without thinking about what rows it touches, and without logging what changed. The tell: a SQL `UPDATE table SET field = value WHERE condition` where the `condition` is weaker than it should be, or an ORM `.update()` call with no `returning` clause and no audit log. This is the most under-detected class because it passes all tests, leaves no exception, and only becomes visible when someone later asks "why does this participant's record say X?" and nobody can answer.

**7. No tests**
The AI produces the implementation and stops. The tell: a new module with no adjacent test file, or a test file that only asserts the function does not throw — no edge cases, no error branches, no boundary values. On any path that touches PII or payments, untested code means the next engineer to refactor it has no safety net.

**8. Happy-path-only**
Related to but distinct from missing error handling — the AI writes every branch for the success case and none for the failure cases that are entirely expected: the participant who is already enrolled, the duplicate webhook event, the payment that times out and should retry. The tell: `if (success) { ... }` with no `else`, or a webhook handler that processes an event without first checking for idempotency. On Interpret's incentive disbursement flow, a payment webhook that doesn't check for duplicates can double-pay participants.

**9. Query-scope / tenant-filter error**
The AI writes a data query without the tenant or study scoping that real multi-tenant systems require. The tell: `SELECT * FROM participants WHERE status = 'active'` with no `AND study_id = ?` or `AND org_id = ?`. In Interpret's estate — where the GEG panel spans multiple client studies — a missing `study_id` filter on a results query exposes one client's panel data to another client's analyst. This is a confidentiality incident. With COPPA-age participants in the mix, it may also be a regulatory one.

### The Taxonomy as a Map

```mermaid
flowchart TD
    Root["AI Draft"] --> A["Hallucinated\ndependency"]
    Root --> B["Missing error\nhandling"]
    Root --> C["No input\nvalidation"]
    Root --> D["Leaked /\nhardcoded secret"]
    Root --> E["Naive /\nabsent auth"]
    Root --> F["Silent data\nmutation"]
    Root --> G["No tests"]
    Root --> H["Happy-path\nonly"]
    Root --> I["Query-scope\nerror"]

    A --> A1["Tell: import not in lockfile\nRisk: LOW"]
    B --> B1["Tell: await with no catch\nRisk: HIGH — silent queue loss"]
    C --> C1["Tell: req.body used raw\nRisk: HIGH — PII / injection"]
    D --> D1["Tell: string literal looks like key\nRisk: HIGH — payments / credentials"]
    E --> E1["Tell: route with no token check\nRisk: HIGH — profile / PII"]
    F --> F1["Tell: UPDATE with no audit log\nRisk: HIGH — data integrity / COPPA"]
    G --> G1["Tell: module has no test file\nRisk: MED — no safety net"]
    H --> H1["Tell: if success but no else\nRisk: HIGH — double-payment risk"]
    I --> I1["Tell: query has no tenant filter\nRisk: HIGH — cross-study PII leak"]

    style D1 fill:#fca5a5
    style E1 fill:#fca5a5
    style F1 fill:#fca5a5
    style I1 fill:#fca5a5
    style B1 fill:#fca5a5
    style C1 fill:#fca5a5
    style H1 fill:#fca5a5
    style A1 fill:#bbf7d0
    style G1 fill:#fde68a
```

*Taxonomy tree of the nine confident-bug classes. Red leaves touch PII, payments, or minors and carry high blast radius. Yellow is medium. Green is low on its own but can become a supply-chain vector.*

### Risk-Weighting Is Context-Dependent

The same missing validation is a different problem in different places. A missing `typeof` check on a config-screen field that only internal staff sees is annoying. The identical missing check on the age-gate in a rescreening form — where a participant claiming to be 18 but actually 14 bypasses the COPPA consent flow — is a regulatory incident. The code looks identical. The context is everything.

This is why the taxonomy alone is not enough. You have to know which surface you are on. In Interpret's estate, the high-sensitivity surfaces are:

- **Payments and incentives:** any code that triggers a disbursement, marks a payment as sent, or updates a payment status
- **Biometric video:** upload endpoints, storage path logic, access-control on video assets
- **Participant profile and PII:** read or write paths on name, contact, demographics, verified identity
- **Age/COPPA gates:** any logic that determines whether a participant is a minor and what consent flow applies
- **Cross-study data access:** any query that spans studies or orgs without explicit scoping

On these surfaces, classes F (silent data mutation) and I (query-scope error) are the most dangerous because they are the hardest to detect after the fact. An unhandled exception leaves a stack trace. A missing `WHERE study_id = ?` leaves correct-looking data in the wrong place, with no error, no log entry, and no alarm.

---

## The workflow (copy this)

When you open a new AI-generated file for review, run this pass in order. It takes three to five minutes on a file under 300 lines.

**Pass 1 — Scan imports (30 seconds)**
List every `import` or `require`. Cross-check against the lockfile. Flag any package you do not recognize. Note: you are not evaluating logic yet, just surface.

**Pass 2 — Find every external input (60 seconds)**
Search for `req.body`, `req.query`, `req.params`, `event.body`, webhook payload destructuring, form data reads. Circle each. Ask: is there a schema check or type assertion before this value is used?

**Pass 3 — Find every string literal that looks sensitive (30 seconds)**
Search for string literals longer than 20 characters, anything containing `://`, any hex or base64 blob. Ask: should this be an environment variable?

**Pass 4 — Find every route or endpoint handler (60 seconds)**
For each handler, ask: what is the first thing this function does? If it is not a token/session/HMAC check, flag it.

**Pass 5 — Find every write operation (60 seconds)**
Search for `INSERT`, `UPDATE`, `DELETE`, ORM `.save()`, `.update()`, `.delete()`, any write to a queue or external API. For each: is there a tenant/study filter? Is there a log entry? Is there a returning clause?

**Pass 6 — Find error handling (30 seconds)**
Search for `try` blocks and `catch` clauses. Count them. If the ratio of `await` calls to `try/catch` blocks is more than 3:1, something is unhandled.

**Pass 7 — Check for tests (15 seconds)**
Does a test file exist alongside this module? Open it. Does it cover any error branch or edge case, or only the happy path?

---

## Produce the artifact

Create a **personal review card** — a single page (physical index card, Notion table, or markdown file) you can keep open during any code review. It must contain:

| # | Class | One-line tell | Interpret surface | Risk |
|---|-------|--------------|-------------------|------|
| 1 | Hallucinated dependency | Import not in lockfile | Any new integration | Low |
| 2 | Missing error handling | `await` with no catch | Webhook receivers, sync jobs | High |
| 3 | No input validation | `req.body` used raw | Rescreening upload, age gate | High |
| 4 | Leaked secret | String literal looks like a key | Payment API, Supabase URL | High |
| 5 | Naive / absent auth | Route has no token check | Profile API, video access | High |
| 6 | Silent data mutation | `UPDATE` with no audit log | Participant records, payment status | High |
| 7 | No tests | Module has no test file | Any | Med |
| 8 | Happy-path only | `if success` with no `else` | Incentive disbursement | High |
| 9 | Query-scope error | Query has no tenant filter | Cross-study results, PII reads | High |

Add a second column to the risk field: for each High-risk class, write one sentence about what a real incident looks like at Interpret (e.g., "Silent mutation: participant's consent status flipped without audit trail during a study refresh"). This column forces you to make the risk concrete rather than abstract, which is exactly the mindset shift that separates a reviewer who catches things from one who rubber-stamps.

---

## Pitfalls

**Treating the taxonomy as a checklist to finish, not a lens to apply.** The goal is not to tick nine boxes. The goal is to look at a piece of code and ask "where does the AI's confidence outrun its safety?" The nine classes are the most common answers, not the only answers.

**Skipping the risk-weight step.** Calling everything "high risk" is the same as calling nothing high risk. Force yourself to ask: who is the user of this surface, what data does it touch, and what is the worst realistic outcome of this bug? A missing catch on a health-check endpoint is not the same as a missing catch on the incentive payment queue.

**Reviewing in isolation.** A single file rarely tells you the full story. A missing tenant filter in a helper function is invisible until you trace what calls that function and what data it returns. The taxonomy gives you the vocabulary; tracing the data flow gives you the blast radius.

**Letting "it was AI-generated" be an excuse post-incident.** The human who reviewed and merged the code owns the outcome. "The AI wrote it" is not a mitigation — it is the exact reason the review exists.

---

## Terms used

**Blast radius** — The scope of harm a bug can cause: how many records, participants, or systems are affected if the bug fires.

**COPPA** — Children's Online Privacy Protection Act. In Interpret's context: any system that processes data from participants under 13 requires heightened consent controls. A bug that bypasses an age gate is a COPPA exposure.

**Happy path** — The flow through code where all inputs are valid, all services respond, and nothing goes wrong. AI-generated code is almost always correct on the happy path.

**Hardcoded secret** — A credential, API key, or connection string written as a literal value in source code rather than loaded from an environment variable or secret store at runtime.

**Idempotency** — The property of an operation that can be applied multiple times without producing a different result after the first application. Critical on webhook handlers and payment operations.

**HMAC signature** — A cryptographic signature used to verify that a webhook payload was sent by the expected source and was not tampered with in transit.

**Query-scope / tenant filter** — A `WHERE` clause that limits a query to data belonging to a specific tenant, study, org, or user — preventing cross-contamination in multi-tenant systems.

**Silent data mutation** — A write operation (UPDATE, DELETE, queue publish) that modifies data without logging what changed, making it impossible to reconstruct the state before the change.

**Supply chain vector** — A risk path where a compromised or malicious third-party package is introduced into a codebase, allowing an attacker to run arbitrary code in your environment.

**Tenant filter** — See query-scope filter. In Interpret's context: the `study_id`, `org_id`, or `client_id` column that scopes a query to a single client's data.

---

## Going deeper

Once the taxonomy is internalized, the next step is to understand *why* each class is so common in AI output — which is the subject of L01 (the mental model of why AI is fast-and-confident-wrong) and L04 (input validation in depth). The classes are not random; they cluster around a single root cause: AI optimizes for syntactic correctness and plausibility, not for operational safety.

For silent data mutations and query-scope errors specifically — the two highest-stakes, hardest-to-detect classes — the mitigation is not just review but architecture: audit tables, row-level security enforced at the database layer, and integration tests that run queries with a deliberately wrong tenant ID and assert they return empty. That architecture is covered in L08.

For the personal review card to remain useful over time, add a fourth column: "Last time I caught this." Each time you find an instance of one of the nine classes in a real review, log it. The pattern will tell you which classes appear most often in your specific codebase and toolchain — which is where your review attention should concentrate.

The one-sentence version to carry into any code review: **If the AI could not have been embarrassed by writing this line, it probably did not protect it — and your job is to feel the embarrassment before it reaches a real participant.**
