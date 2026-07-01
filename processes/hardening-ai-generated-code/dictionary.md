# Hardening AI-Generated Code — Shipping the 20% That Makes It Safe — Dictionary

Every term used in this guide, defined in plain English for someone who owns integrations and data safety, not server infrastructure.

### At-least-once delivery
A messaging guarantee where the system retries delivery until it gets an acknowledgment, meaning a webhook or event can arrive more than once. This is why every handler that writes data must be idempotent — processing the same event twice must not corrupt or double-count anything.

### Audit log
An immutable, append-only record of who (or what service) performed which action on which record and when. For Interpret's GEG panel, an audit log means any change to participant data — incentive sent, profile updated, video accessed — can be traced after the fact, satisfying both internal accountability and any regulatory inquiry.

### Authentication
The process of establishing who the caller is — verifying an identity via a token, key, or credential. Authentication answers "who are you?" and must come before any access decision. AI-generated code frequently implements it but then fails to enforce it on every route.

### Authorization
Deciding what an authenticated caller is permitted to touch — distinct from, and frequently skipped after, authentication. Knowing who someone is does not automatically constrain what they can read or write; authorization enforces those boundaries explicitly, per resource and per action.

### Blast radius
How much damage a single failure, leak, or compromised credential can cause. Risk-weighting hardening effort by blast radius means spending the most time on the code paths that touch PII, payments, minors, or biometric data — because those failures are the costliest.

### Boundary / seam
Any point where untrusted data enters your system: a webhook payload, an API response, a form submission, a URL parameter, a callback body. Validation belongs at every boundary; AI-generated code often validates only the happy-path shape and ignores everything else.

### Confident bug
A defect in AI-generated code that looks correct, passes a demo, and raises no warnings — but mishandles edges, failure paths, or security conditions. The word "confident" is the danger: the code signals no uncertainty, so reviewers assume correctness and skip scrutiny.

### Correlation id
A shared identifier stamped on every log line that belongs to a single request or operation and threaded across all services that touch it. When a webhook from an incentive platform triggers a profile update in the CRM and both fail silently, a correlation id is what lets you trace the full sequence in one query.

### Dangerous-case test
A test that encodes a costly failure scenario — a duplicate event, a partial write, a malformed payload, an unauthorized caller — rather than the expected happy path. These tests are what AI almost never writes and a senior must add; they are the executable proof that hardening actually holds.

### Decline-before-execute
The Shellphone / PanelOps philosophy that a human can review an agent's proposed action and decline it before anything takes effect. It is the operational inverse of fire-and-forget automation: the agent proposes, the human approves or blocks, and the action only runs after explicit sign-off.

### Force-multiplier
What AI becomes when it is wrapped in proper guardrails — it amplifies a senior engineer's output without amplifying the risk. Without the hardening pipeline, AI is a liability multiplier instead: it ships confident bugs faster than a human could write them.

### Hallucinated dependency
A package that an AI imports by name that does not actually exist in the package registry, or that the AI has misremembered the name of. The import looks plausible in a code review but fails on install — or, worse, resolves to a squatted malicious package.

### Happy-path-only
Code that handles the expected, successful case and ignores errors, edge inputs, partial failures, and retries. AI-generated glue is structurally biased toward happy-path-only because its training data is full of working demos and tutorials, not production failure handlers.

### Hardening pipeline
The ordered sequence of review gates every AI-generated draft must pass before it ships: dependency audit, auth check, boundary validation, secret hygiene, error handling, test coverage, and idempotency. Failing any gate sends the draft back through the reject/iterate loop rather than patching around the gap.

### Human-approval gate
PanelOps' required human sign-off before any participant-facing or destructive action executes. It is the operational implementation of decline-before-execute: no incentive is sent, no profile is altered, no participant is contacted without a human reviewing and approving the proposed action first.

### Idempotency
The property that running an operation multiple times produces the same result as running it once. An idempotent write can be safely retried after a network timeout without creating duplicates or corrupting state — essential in any system that uses at-least-once delivery.

### Idempotency key
A caller-supplied identifier (a UUID or hash of the request) that the server stores so it can recognize and deduplicate a retried request. If the same key arrives twice, the server returns the original result without reprocessing — preventing double payments, duplicate survey sends, and duplicate participant records.

### Least privilege
Granting a credential, token, or service account only the access it strictly needs for its specific job and nothing beyond that. A webhook processor that reads survey responses needs read access to survey data — not write access to participant PII, not admin rights to the CRM.

### Lockfile
A file (`package-lock.json`, `poetry.lock`, etc.) that records the exact resolved versions and cryptographic hashes of every dependency so that installs are reproducible. Without a committed lockfile, a fresh install can silently pull a newer — or swapped — version of any package.

### Over-privileged token
A credential scoped broader than necessary — an admin key used where a read-only key would do, or a service account with full database access when it only needs one table. Any leak of an over-privileged token causes more damage than the same leak of a least-privilege token would.

### Query-scope error
A database query missing a required WHERE clause, tenant filter, or ownership join, causing it to touch more rows — or the wrong owner's rows — than intended. AI-generated queries are especially prone to this because they model the happy path (one tenant, one user) without considering that the same table stores data for many participants.

### Reject/iterate loop
The practice of returning an AI-generated draft to the model for rework when it fails a review gate, rather than patching around the failure in place. Patching around a confident bug embeds the flaw more deeply; the loop forces a correct regeneration from the failing gate forward.

### Review gate
A single, explicit pass/fail checkpoint in the hardening pipeline — "does this code handle auth on every route?", "are all secrets in env vars?", "is there a test for the duplicate-event case?" Each gate is binary: the draft passes and moves on, or it fails and goes back.

### Risk-weighting
Allocating hardening effort in proportion to the cost of a failure in that code path. Integrate payment disbursement to panel participants? High weight. Update a display-name field? Lower weight. For Interpret, PII, COPPA-covered minors, biometric video, and financial data are the highest-weight paths.

### Rotation
The act of replacing a compromised or suspected credential with a new one and immediately invalidating the old one, then auditing what the old credential accessed during the window of potential exposure. Rotation is the response to a secret leak; its effectiveness depends on having an audit log to review.

### Schema validation
Checking every incoming payload against an explicitly declared shape — field names, types, required vs. optional, value ranges — and rejecting anything that does not conform before it touches business logic or the database. Libraries like zod (TypeScript) or pydantic (Python) make this declarative and composable.

### Secret
An API key, OAuth token, connection string, or any credential that grants access to a system. Secrets must never appear in source code, git history, application logs, or error messages — only in environment variables or a secrets manager that the runtime reads at startup.

### Secret scanning
Automated tooling that inspects code, diffs, and git history for patterns matching secrets (key prefixes, high-entropy strings) and blocks or alerts when one is found. Run pre-commit and in CI so a secret committed by accident is caught before it reaches a shared branch or a log aggregator.

### Service account
A non-human identity — a bot user, an API client, a background job — used by glue code and integrations to authenticate to other systems. AI-generated code routinely provisions service accounts with all-access credentials because that is the path of least resistance in a tutorial; real hardening scopes them to least privilege.

### Silent data mutation
An unintended write or update to stored data that produces no error, no log, and no visible signal — just quietly wrong data propagating forward. A query-scope error that updates the wrong participant's record is a silent data mutation; it may not surface until a researcher notices inconsistencies weeks later.

### Silent failure
An error that is caught and swallowed — logged nowhere, surfaced to no one — so the system appears healthy while a job has not run, a webhook has not been processed, or a record has not been written. Silent failure is the most dangerous outage class for Interpret because the research team may not detect it until data is already stale or missing.

### Slopsquatting
An attack where a threat actor registers a package under a name that AI models commonly hallucinate or misremember, so that when generated code imports the invented name it resolves to the attacker's malicious package. It is the supply-chain exploitation of AI hallucination specifically.

### Structured logging
Emitting log records as key/value pairs (JSON lines, logfmt) rather than free-text strings, so logs are machine-queryable and filterable by field. "event=webhook_received participant_id=abc correlation_id=xyz status=error" is structured; "received webhook for abc" is not — the first is findable, the second is not.

### Supply-chain risk
The danger that a dependency — direct or transitive — has been compromised, swapped, or was malicious from the start, and can read environment variables (secrets), exfiltrate data, or execute arbitrary code inside your process. Every `npm install` or `pip install` is an implicit trust decision about every package and its full dependency tree.

### The 20%
The hard last fraction of a feature that AI is structurally worst at: edge cases, error paths, input validation, auth enforcement, idempotency, and secret hygiene. The 80% — the happy-path scaffold — arrives fast and looks complete. The 20% is what a senior must own by hand; shipping without it is what makes AI a liability instead of a force-multiplier.

### Transitive dependency
A package you did not import directly but that was pulled in because something you did import depends on it. Transitive dependencies are part of your real attack surface — a vulnerability or a supply-chain compromise in a transitive package affects your application just as much as one in a direct dependency.

### Typosquatting
A malicious package published under a name that is one character off from a popular legitimate package — `reqeusts` instead of `requests`, `lodahs` instead of `lodash` — to catch typos in import statements. Distinct from slopsquatting (which targets AI hallucinations) but the same class of supply-chain attack.

### Un-break-able loop
The practice of, after any production break, tracing to root cause and then adding the review gate or automated test that makes that entire failure class structurally impossible to recur — not just fixing the instance. It is what turns a break into a permanent improvement rather than a recurring incident.

### Upsert
A database write that inserts the record if it does not exist and updates it if it does, keyed on a unique identifier. Upserts are a common, practical way to make a write path idempotent: running the same upsert twice produces the same final state as running it once.

### Validate shape vs. meaning
Two distinct validation layers that must both pass. Shape validation confirms the data is well-formed — "is this a valid UUID?", "is this field present and a string?" Meaning validation confirms the data is semantically correct and authorized — "does this participant ID belong to the caller making this request?" AI-generated code often implements shape validation and stops there, leaving meaning unchecked.
