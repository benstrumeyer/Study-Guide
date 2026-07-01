# Hardening AI-Generated Code — Shipping the 20% That Makes It Safe

AI tools like Lovable, Base44, Cursor, Copilot, and Codex can produce in minutes what once took days — but they ship the 80% that looks right, never the 20% that makes it safe. **AI is a fast, fearless junior who never says "I'm not sure" — so the senior who reviews its output owns every line, and hardening is the disciplined 20% of work that turns a confident draft into something safe to run against real people's data.** This guide is a ten-rung ladder that moves you from understanding why AI code breaks in predictable ways to running a repeatable review pipeline and owning the outcome when something breaks anyway.

```mermaid
flowchart LR
    A["AI Draft\n(80% done)"] --> B["Deps\nVerification"]
    B --> C["Input\nValidation"]
    C --> D["Auth &\nLeast Privilege"]
    D --> E["Secrets\nScan"]
    E --> F["Error Handling\n& Logging"]
    F --> G["Tests &\nIdempotency"]
    G --> H["Pipeline\nGate"]
    H --> I["Safe to\nShip"]
```

*The hardening pipeline: each gate the AI draft must pass before it touches real data.*

---

## Rung 1 — Beginner: The 80/20 of Confident Bugs

**Cluster: Why AI code is fast-and-confident-wrong — the mental model.**

Think of the AI as the most confident junior engineer you have ever worked with — one who reads every Stack Overflow answer ever written, never admits uncertainty, and fills every knowledge gap with the most plausible-sounding guess. It produces code that compiles, demos beautifully in a happy-path walkthrough, and passes the ten-second visual scan. The problem is precisely that it looks done. The gap between "compiles and demos" and "safe to run against real data" is the edge: what happens when the payload is malformed, the caller is unauthenticated, the webhook fires twice, the secret rotates, or the query returns the wrong tenant's records. Those are exactly the cases the model is worst at handling and most confident it handled.

At Interpret, the connective tissue between the CRM hub and the five satellites — incentives/payments, behavior/profile, survey tools, customer service, biometric video rescreening — is increasingly AI-generated glue. That glue moves real incentive money to real, verified panelists and touches real PII, including data about minors. A confident bug in that layer does not crash loudly with a stack trace; it silently misroutes a payment, quietly overwrites a profile field, or logs a participant's response where it should not. The scariest outage at Interpret is not a server down — it is a sync job that half-failed three weeks ago and nobody noticed until a panelist calls to ask why they were never paid.

**Handle:** Write one page you could read aloud to the operations leader explaining the difference between "working" and "safe to run," why AI drafts cross that line only 80% of the way, and what you personally commit to doing in the remaining 20%.

---

## Rung 2 — Beginner: The Confident-Bug Taxonomy

**Cluster: Naming the nine failure modes so you can hunt them.**

You cannot systematically review what you cannot name. The nine classes of confident bugs are: (1) **hallucinated dependencies** — the AI imports a package that does not exist or one an attacker registered to match; (2) **missing error handling** — every fallible call is treated as if it always succeeds; (3) **no input validation** — the payload is assumed to match the happy shape; (4) **hardcoded or leaked secrets** — API keys and connection strings inlined into code or committed to history; (5) **naive or absent auth** — the code never checks who is calling or what they may touch; (6) **silent data mutations** — writes that propagate without confirmation, rollback, or logging; (7) **no tests** — the behavior is unverified outside the one demo scenario; (8) **happy-path-only logic** — retries, partial failures, and edge inputs are simply not modeled; (9) **scope errors in queries** — the missing WHERE clause, the absent tenant filter, the off-by-one that returns another user's records. Each has a tell: a try-catch that does nothing, an import that 404s in the registry, a query with no `WHERE participant_id = ?`.

Not every bug is equal, and the same missing validation carries a different blast radius depending on where it sits. A missing type check on a config screen is a nuisance; a missing type check on the biometric rescreening callback is a potential COPPA incident. Map the taxonomy onto Interpret's estate: hallucinated deps in the incentives/payments satellite can introduce a hostile package with access to every secret in that process; a scope error in the behavior/profile query surfaces one participant's data to another researcher's export; silent data mutations in the survey-tool sync accumulate invisible drift between the CRM hub and the satellite without anyone noticing until a data pull for a major entertainment client is visibly wrong.

**Handle:** Produce a personal review card listing all nine classes, each with a one-line tell and a one-line note on its worst-case blast radius in Interpret's estate.

---

## Rung 3 — Novice: Validating Dependencies and the Supply Chain

**Cluster: The package the AI invented, and the one that's quietly malicious.**

AI models generate import statements with the same confidence they generate business logic — which means they hallucinate package names that have never existed, or they reference a package whose real name is subtly different from what they typed. The danger is not just a build failure: attackers actively register packages whose names match common AI hallucinations (called "slopsquatting," a variant of typosquatting) and fill them with credential-harvesting code. The discipline is simple but must be ritualized: every import the AI produced gets verified against the actual registry before the code runs — check it exists, check it is not a lookalike, read what it actually does, check its last commit date and download count. Then pin the version in a lockfile. "It installed without error" is not verification; malicious packages install fine.

The wider supply-chain question is at the estate level: lockfiles committed and diffed on every merge, minimal transitive dependencies, and a standing question — "what could this package read or exfiltrate if it were hostile?" In the incentives/payments glue, a hostile transitive dependency runs in the same process as the payments-vendor API key, the Supabase connection string, and whatever participant PII flows through that sync job. It can read all of it. The operations leader does not need to understand npm to understand that risk: a package Ben did not intentionally choose, pulled in automatically by something he did choose, could read every secret in the payments flow. Dependency hygiene is not arcane — it is what prevents that sentence from being true.

**Handle:** Write a dependency-verification routine — a checklist or short script — you would run on any AI-generated module before it merges: registry lookup, lookalike check, read-the-readme step, version pin, lockfile commit.

---

## Rung 4 — Novice: Input Validation and Schemas at the Boundary

**Cluster: Never trust a payload — validate everything that crosses a seam.**

Every webhook callback from a survey vendor, every REST response from a satellite, every form submission, every OAuth callback payload is untrusted until your code explicitly validates it. AI drafts almost universally assume the payload matches the happy shape — the right fields, the right types, the right sizes, nothing extra, nothing missing. The discipline is a schema at every seam: define the exact shape you expect (using something like zod, pydantic, JSON Schema, or even a hand-written type check) and reject anything that does not match it loudly, before it propagates inward. Critically, validate shape and validate meaning separately — a field can be the right type but semantically wrong (a participant ID from the wrong study, a timestamp in the future, a string that is actually SQL).

Walk a concrete scenario through Interpret's integration layer: a survey-tool webhook fires with an unexpected extra field — the AI code passes it straight through to the CRM update, which interprets it as an instruction to overwrite a profile attribute it should not touch. Or the webhook body contains an oversized string in the `response_text` field — the AI code stores it without truncation, and the downstream export blows the column limit and fails silently. Or a participant ID in the payload belongs to a different study — the AI code never checks, and one participant's completion credit is applied to another's record. Every one of these is stopped at near-zero cost by a schema check at the boundary. Letting them through turns a one-line fix into a multi-tool data reconciliation incident.

**Handle:** Write a boundary-validation schema for one real integration seam (for example, the webhook your survey tool sends when a participant completes a screener), including shape validation and at least two meaning-level checks.

---

## Rung 5 — Intermediate: Auth, Permissions, and Least Privilege

**Cluster: Who is calling, what may they touch, and why the AI gave it everything.**

AI-generated glue defaults to broad access because broad access is the fastest path to a working demo. The service account gets `owner` scope. The OAuth token requests every permission the provider offers. The API client is initialized with the service-role key, not the anon key. The query has no tenant filter because the code that wrote it never imagined there would be more than one tenant. This is not malice — it is the model optimizing for "makes the demo work" rather than "minimizes the damage if this is misused or leaked." Authentication (who is calling?) and authorization (what may they do?) are distinct problems, and the AI frequently handles neither: it may check that a token exists without checking that the token's owner is allowed to perform the operation being requested.

Map this directly to Interpret's estate: the connector between the CRM hub and the behavior/profile satellite should hold only the scopes it actually uses — read participant profile, update completion status — nothing more. If that connector's token is over-privileged and it leaks (through a log line, a GitHub commit, a compromised CI environment), the attacker has the same access as the connector — potentially read and write over the entire participant table, including minors' data, including biometric records. This is the principle behind PanelOps least-privilege agent tool access: every integration credential is scoped to exactly the operations it needs to perform, so that a single compromised credential cannot become a whole-panel breach. The least-privilege audit is not bureaucracy — it is the single intervention that converts "breach of one integration" into "breach of one operation."

**Handle:** Perform a least-privilege audit of one existing integration's credentials and scopes. Write a before/after: what scopes it currently holds, what it actually needs, and what you would change.

---

## Rung 6 — Intermediate: Secrets — Scanning, Storage, and Rotation

**Cluster: The hardcoded key the AI helpfully pasted into your repo.**

AI assistants have no concept of a secret boundary. They generate working code, and working code often needs credentials — so the model inlines the API key from the context window, the connection string from the example it was shown, or a plausible-looking placeholder that a developer replaces with the real value and forgets to move out of the file before committing. Git remembers everything: a secret committed and then deleted is still in history, recoverable by anyone with repo access and thirty seconds with `git log -p`. The discipline has four parts: scan before commit (pre-commit hook running a tool like truffleHog or gitleaks), enforce in CI (fail the build if a secret pattern is detected), store secrets in an environment variable or a secret manager (not in code, not in `.env` files committed to the repo), and never log a secret even at debug level.

For the operations leader, the blast radius is concrete. One leaked payments-vendor key can initiate real incentive disbursements or read the transaction history for every panelist who has ever been paid. One leaked Supabase service-role key bypasses row-level security and reads the entire participant table — names, emails, ages, addresses, any biometric consent records — including data for minors, which carries COPPA exposure. Detection is half the story; the un-break-able response is the other half: rotate the secret immediately, audit what called it and when in the provider's access logs, confirm no data was exfiltrated, document the timeline. That rotation-and-audit runbook should exist before the incident, not be improvised during it.

**Handle:** Run a secrets scan on one AI-generated module or integration codebase. Write a rotation runbook for one credential class (for example, the survey-tool webhook signing secret): when to rotate, how, who confirms, and what gets updated where.

---

## Rung 7 — Advanced: Error Handling, Structured Logging, and Observability

**Cluster: Making the silent failure loud — so the scariest outage gets detected.**

The most dangerous failure is the one nobody detects. AI code is optimistic by construction: every API call is assumed to succeed, every database write is assumed to commit, every sync job is assumed to run to completion. When it does not, the code typically either swallows the error silently (logs nothing, returns null, moves on) or throws an unhandled exception that surfaces nowhere useful. Hardened code does the opposite: every fallible call has an explicit error branch, failures are surfaced rather than absorbed, and log lines carry enough structured context — a correlation ID, the integration name, the participant ID if relevant, the operation that failed, the error code — that a human can look at a single log entry and understand what happened without needing to reconstruct the call chain from memory.

The operational-visibility story is what the interviewer cares about, and it is built here. When the CRM-to-satellite sync job silently drops twenty participant records at 2 a.m. because the satellite's API returned a 429 and the AI code treated it as success, the gap accumulates invisibly for days. Structured logs with a consistent schema, shipped to a queryable log system, with an alert on "sync job completed with non-zero error count," turn that week-long invisible data gap into a same-hour page. One critical rule: do not log PII or biometric data into the log stream. A logging pipeline is its own data destination, often with weaker access controls than the primary database, and a log that contains participant emails or survey responses is a PII leak dressed as observability. Log the ID and the error; never the content.

**Handle:** Instrument one write path in an AI-generated integration with structured logging (correlation ID, operation name, success/failure, error code) and write the alert condition that fires when that path fails.

---

## Rung 8 — Advanced: Tests and Idempotency on the Money and Data Paths

**Cluster: Test where failure is expensive; make writes safe to retry.**

AI ships no tests, or it ships one test that mirrors the happy path so closely it proves nothing. Risk-weighting tells you where to spend your limited testing effort: not on display logic, not on config screens, but on the paths that move money or mutate participant data — because a bug there is not a visual glitch, it is a financial discrepancy or a data-integrity incident. The tests that matter most are the dangerous cases: what happens when the same webhook fires twice? What happens when the upstream API returns a partial success? What happens when the participant ID in the payload does not match any record? Writing those tests before you harden the code forces you to specify correct behavior explicitly, and the tests then become the executable specification you can run against every future change.

Idempotency is the second half of this rung, and it is where AI glue fails most expensively. Webhooks retry. Sync jobs re-run after transient failures. Message queues deliver at least once, not exactly once. AI-generated write handlers almost always assume they will be called exactly once — so a retried incentive-disbursement webhook pays the same participant twice, or a re-run profile-sync job writes a duplicate record that corrupts the deduplication logic downstream. The fix is an idempotency key: the caller sends a unique identifier for the operation, the handler checks whether it has already processed that key, and if so it returns the prior result without re-executing the side effect. On anything that writes money or mutates participant state, confirming idempotency is not optional — it is the difference between a reliable integration and one that pays people twice when the network hiccups.

**Handle:** Write a test suite for one dangerous path (for example, the incentive-disbursement webhook handler) covering the duplicate-delivery case, the partial-failure case, and the malformed-payload case. Add an idempotency key to the handler.

---

## Rung 9 — Expert: The Hardening Review as a Repeatable Pipeline

**Cluster: From ad-hoc vigilance to a gate every AI draft must pass.**

Individual vigilance is not a system. A repeatable hardening pipeline takes the seven content rungs — dependency verification, input validation, auth and least privilege, secrets, error handling and logging, tests, idempotency — and runs them as ordered gates with an explicit reject/iterate loop: the draft does not advance to the next gate until it passes the current one. Reviewing code you did not write requires a specific discipline: read for intent first (what was this supposed to do?), then read for implementation (what does it actually do?), then hunt the gap between them. That gap is where the AI's confident wrong assumptions live — the subtle scope creep, the extra mutation, the query that returns slightly more than it should.

The system version of this is not heroics; it is a checklist backed by automation. The mechanical gates — secret scan, dependency audit, schema lint, static analysis — run in CI on every pull request and block merge on failure. The judgment gates — does the auth model actually cover every call path? is the error-handling strategy correct for this operation's blast radius? does this write path need an idempotency key? — run as a human review step, documented on the PR. This is the engineering embodiment of the PanelOps human-approval gate before any participant-facing or destructive action: the automated gates catch the mechanical failures at zero marginal cost, and the human gate applies judgment where judgment is irreplaceable. A pipeline is what distinguishes a team that ships safe AI-generated integrations from one that ships fast AI-generated integrations and spends half its time in incident response.

**Handle:** Write the hardening checklist as a reusable PR gate, marking each step as automated (runs in CI, blocks merge) or human (reviewer judgment, documented in PR comment). Include all seven content areas.

---

## Rung 10 — Master: AI as a Guardrailed Force-Multiplier — and Owning the Break

**Cluster: Build fast WITH AI without making the integrations and the data someone else's mess.**

The master-level synthesis is a leadership posture, not a technique. AI is a genuine force-multiplier when it operates inside guardrails — least-privilege credentials, human-approval gates before participant-facing or destructive actions, a full audit log, and the hardening pipeline as a required merge gate. It is a liability without them. The calibration judgment that distinguishes a Director from a fast coder is velocity proportional to blast radius: ship AI glue freely on flows where failure is cheap and fully reversible, gate it hard on flows that touch PII, move incentive money, involve minors' data, or write to the biometric rescreening system. That calibration is not a checklist item — it is a standing judgment you apply on every new integration, every new AI-generated module, every time the answer to "how bad could this go?" changes the answer to "how carefully do we need to review this?"

Ownership and the un-break-able loop close the guide. When something breaks — and something will break, because no review pipeline is perfect and the estate is large — the senior who shipped it owns it. Not defensively, not by deflecting to the AI that wrote the first draft, but by running the incident honestly: here is what broke, here is why the pipeline did not catch it, here is the root cause, here is the gate or test that makes this class of failure impossible to repeat. That last step is what makes the loop un-break-able. An incident without a new gate is a story. An incident with a new gate is a system that got better. This is the one sentence the operations leader must believe after this interview: I will not make your integrations and your data my mess — I build for reliability, I change things safely, and when something breaks I own it and make it un-break-able.

**Handle:** Write a one-page operating doctrine you could hand the operations leader: how you ship AI-built integrations safely (the pipeline, the calibration, the guardrails), and exactly what you do when one breaks (the incident response, the root-cause step, the new gate). Make it something she could read in three minutes and trust.
