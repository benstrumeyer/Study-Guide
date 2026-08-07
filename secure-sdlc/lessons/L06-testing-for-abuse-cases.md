# L06 — Testing for What Breaks on Purpose

## Intuition

Every feature you ship gets tested against its use cases before it ships. Does login work with the right password? Does the invoice export produce a PDF? Does the approval button move the record to "approved"? Nobody skips that testing — it's how you know the feature does what the ticket asked for.

Almost nobody does the mirror-image work: does login *fail closed* when the password is wrong in a way that leaks whether the account exists? Does the invoice export refuse to hand you *someone else's* invoice if you edit the ID in the URL? Does the approval button let a submitter approve their own expense report by replaying a request with a different role claim? Those aren't edge cases in the "did we handle nulls" sense — they're the *abuse cases*: the ways a motivated, adversarial user tries to make the feature do something it was never supposed to do.

The instinct in most shops is to defer all of that to "the pen test" — an external team that shows up once a year, pokes at the app for two weeks, and hands back a PDF. That works about as well as deferring all functional testing to a single manual QA pass before every annual release. By the time the pen tester finds the IDOR in your invoice endpoint, it's been in production for eleven months, and fixing it now means a hotfix, a client notification, and an uncomfortable conversation about how long it was exploitable.

The fix isn't "do more pen testing." It's the same shift-left move as the rest of this guide: abuse-case testing becomes a *test category*, sitting next to your unit tests and your functional integration tests, written by the feature team, run in CI, and reviewed in the same PR as the feature. The annual pen test doesn't go away — it changes job. It stops being the *only* place security bugs get caught and becomes the audit that checks whether your continuous abuse-case testing is actually working, plus the one thing your CI genuinely can't do: a human with intent chaining unrelated small issues into a real exploit.

There's a compliance trap hiding in the old model too. "Do you conduct an annual penetration test?" is a stock question on every SOC 2 and vendor-security questionnaire, and it's tempting to treat a "yes" there as evidence the product is being tested for security. It's evidence a report was filed once a year — it says nothing about the eleven months in between, and auditors increasingly know the difference. A shop that can also answer "yes, and here's the abuse-case suite that runs on every PR, plus the DAST and fuzz jobs that run nightly" is answering a materially different, truer question, and it's the one a technically literate customer or auditor will actually ask as a follow-up.

## What's actually happening

There's a structural reason security testing gets left out of the normal test suite: functional tests and security tests are validating different *contracts*.

A functional test asks: "given valid input from a legitimate actor, does the system produce the correct output?" It's written from the spec. Someone can write it by reading the ticket.

A security test asks: "given input crafted by someone who has read the same spec and wants to break its guarantees, does the system refuse safely?" It's written from the *threat model*, not the spec — which is exactly why it doesn't show up for free when a developer writes tests from the acceptance criteria. Nobody puts "reject a JWT signed with `alg: none`" in a user story. It has to be derived deliberately from the abuse cases identified during design (see [[../threat-modeling/_index.md]] and L02's design-doc security requirements), and then written as a test the same way you'd write a test for the happy path.

This is why "we have 95% test coverage" and "we have no idea if this is exploitable" comfortably coexist in the same codebase. Coverage tools count *lines executed*, not *adversarial inputs attempted*. A test suite can execute every branch of your authorization check while never once trying to call the endpoint as the wrong user.

Three testing techniques do the abuse-case work, and they sit at different points in the pyramid because they answer different questions:

- **Abuse-case tests** (unit/integration layer): specific, deterministic tests derived from a specific threat — "user B cannot fetch user A's invoice," "a request without the `approver` role gets 403 on the approve endpoint." These are exactly like functional tests in shape and tooling; they just assert the *negative* outcome (denied, rejected, rate-limited) instead of the positive one.
- **Fuzzing** (component/nightly layer): instead of one crafted input, you throw thousands of generated or mutated inputs at a function or endpoint and watch for crashes, hangs, memory issues, or invariant violations. It finds the boundary cases a human wouldn't think to write — the off-by-one in your PDF parser, the malformed multipart body that takes down the file-upload handler.
- **DAST — Dynamic Application Security Testing** (staging/nightly layer): an automated scanner drives your *running* application from the outside, the way an attacker would — no source code access, just HTTP. It finds the stuff that only exists at runtime: missing security headers, verbose error pages, reflected input, endpoints nobody remembered were exposed.

None of these three replace each other, and none of them replace a human pen tester. Fuzzing finds crashes, not business-logic flaws — a fuzzer will never realize that approving your own expense report is a problem, because syntactically the request is perfectly valid. DAST finds what's visible from outside, but it has no idea your `/internal/debug` route exists if nothing links to it. Abuse-case tests only cover the abuse cases someone thought to write — they're only as good as the threat model behind them. And nothing automated can chain "the password reset endpoint leaks whether an email exists" plus "the support widget lets you view any ticket by ID" into a full account takeover — that lateral thinking is what you still pay a pen tester for.

The same cost-of-fix economics from L01 apply inside this category, not just across the SDLC as a whole. An authz-bypass test written as a unit test and caught in a 3-second CI run costs a developer a diff comment. The identical bug caught by the nightly DAST scan costs a triage meeting and a staging redeploy. Caught by the annual pen test, it costs a scramble, a patch release, and possibly a disclosure conversation with customers. Caught by neither — found by an actual attacker — it costs whatever the incident costs. The three automated techniques exist specifically to move as many abuse cases as possible into that first, cheapest bucket, leaving the pen test to find the handful that genuinely require a human.

Each abuse-case category tends to map to a recognizable probe technique — useful as a starting checklist when a feature's threat model doesn't spell out test cases explicitly:

| Abuse-case category | Typical probe | Example |
|---|---|---|
| Authz bypass (vertical) | Call an endpoint with a token from a lower-privilege role | Submitter token calling the approve endpoint |
| Authz bypass (horizontal / IDOR) | Call an endpoint with a valid token for the *wrong* object/tenant | Team A's approver fetching Team B's report by ID |
| Injection | Submit metacharacters/control sequences for the target interpreter (SQL, HTML/JS, shell, template) in every free-text field | `' OR '1'='1`, `<script>...</script>`, `$(rm -rf /)` in a comment field |
| Boundary/business-logic | Submit values at and beyond the declared valid range, and values that are syntactically valid but semantically nonsensical | Negative amounts, zero-length strings where required, dates in the past for a future-only field |
| Fuzz/malformed input | Feed structurally invalid or oversized data to any parser (file upload, JSON body, headers) | Truncated PDF, deeply nested JSON, 10 MB header value |
| Rate/volume abuse | Repeat a legitimate action far beyond normal human cadence | 10,000 password-reset requests in a minute; scripted account enumeration |

## The workflow

**1. Abuse cases already exist — pull them, don't invent them fresh.** If L02 was followed, the design doc or threat model for the feature already lists abuse cases (who might misuse this, and how). If it wasn't — retrofit, or a feature predates the practice — spend ten minutes on the STRIDE-lite pass from L02 before writing tests. You cannot write a security test for a threat nobody named.

**2. Translate each abuse case into a concrete, runnable test.** The translation rule is mechanical: the abuse case is "attacker does X to achieve Y"; the test is "perform X, assert Y did not happen, and assert the system responded the way a well-behaved system should" (403, not 500; a generic error, not a stack trace; a logged security event, not silence).

**3. Place each test at the *cheapest* layer that can actually catch it.** This is the test-pyramid discipline applied to security tests specifically:

| Layer | What it catches | Speed | Where it runs |
|---|---|---|---|
| Unit | Authz predicate logic in isolation ("does `canApprove(user, report)` return false for the submitter?") | ms | every PR, every commit |
| Integration/API | Authz + injection + input validation through the real HTTP layer, real DB, real middleware | seconds | every PR |
| DAST (staging) | Runtime config issues: headers, TLS, verbose errors, exposed routes, auth bypass via routing quirks | minutes | nightly / pre-merge to main |
| Fuzzing | Parser/deserialization crashes, boundary and encoding edge cases | continuous, background | nightly / dedicated fuzz lane |
| Manual pen test | Business-logic chains, novel attack paths, anything requiring human creativity | days-weeks | quarterly to annually, scoped |

Pushing a test down a layer is always a win if it still catches the bug — a unit test that fails in 40ms beats a DAST scan that fails in staging six hours later. Reserve DAST and fuzzing for what genuinely can't be caught earlier: things that only exist once the app is actually running, or inputs too numerous for a human to enumerate by hand.

**4. Automate what you can; checklist what you can't (yet).** Authz-bypass and injection tests are almost always automatable in the same suite as your functional tests — that's the point, they *are* functional tests, just negative ones. Some abuse cases resist clean automation early on (a race condition in a payment webhook, a business-logic chain across three services) — those go on a manual security test checklist attached to the PR or the release, with an explicit owner and a tracked backlog item to automate them later. A checklist item that never gets revisited is a checklist item that will silently stop being checked; treat "still manual after two quarters" as a smell, not a steady state.

**5. Wire the automated tests into CI as a gate, not a report.** A security test that runs but doesn't block the pipeline is a security test nobody will fix under deadline pressure. See L07 for how these tests earn a place in the block/warn gate structure — the short version is: authz-bypass and injection tests you've had time to make reliable should block the merge like any other broken test; DAST and fuzzing findings, which have a higher false-positive rate and take longer to triage, usually start in warn mode and graduate to blocking once the signal is trustworthy (same signal-vs-noise discipline as L04's SAST triage).

**6. Scope and cadence the human pen test around what automation *doesn't* cover.** Don't pay a pen tester to manually try SQL injection on every field — your DAST and abuse-case tests should already do that continuously, and re-finding it in the annual report is a waste of the engagement. Instead, scope the pen test at:
   - New high-risk surfaces since the last engagement (new auth flow, new payment integration, new multi-tenant boundary).
   - Business-logic and chained attacks that require a human adversary's creativity — the things a scanner structurally cannot find.
   - A light "did the last report's findings actually get fixed" verification pass.

   Cadence follows risk, not the calendar: annually is a reasonable floor for a stable low-risk app; a fintech or healthcare product handling new regulated data flows, or one that just had a major architecture change, should trigger an out-of-cycle pen test rather than waiting for the anniversary. If "we pen test annually" is the *entire* security testing strategy, that's the failure mode this lesson exists to fix — see Pitfalls below.

**7. Give abuse-case tests their own fixtures — don't borrow production-shaped data.** A test that fetches "another tenant's record" needs a second, genuinely separate tenant fixture in the test database, not a second row that happens to share a foreign key. It's tempting to reuse the same seed data as the functional tests and just swap a token; that quietly hides IDOR bugs where isolation is enforced at the query-builder level for the happy path but falls through for anything the fixture generator didn't anticipate. Build role/tenant fixtures (`submitter_a`, `submitter_b`, `approver_team_1`, `approver_team_2`) as first-class, reusable test infrastructure, the same way you'd maintain functional test fixtures — this is what makes abuse-case tests cheap to write for the *next* feature too.

Wiring this into CI concretely (illustrative GitHub Actions excerpt, showing where each layer sits relative to the pyramid table above):

```yaml
jobs:
  unit-and-integration:        # includes abuse-case tests #1-#4 — every PR, blocking
    runs-on: ubuntu-latest
    steps:
      - run: pytest tests/ -m "not fuzz"

  nightly-dast:                 # ZAP baseline against staging — nightly, warn until tuned
    if: github.event_name == 'schedule'
    runs-on: ubuntu-latest
    steps:
      - uses: zaproxy/action-baseline@v0.12.0
        with:
          target: 'https://staging.internal/api/expenses'
          rules_file_name: '.zap/expense-rules.tsv'   # suppress known false positives, don't disable the scan

  nightly-fuzz:                 # coverage-guided fuzz corpus — nightly, blocking on crash/hang
    if: github.event_name == 'schedule'
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - run: pytest tests/ -m fuzz --hypothesis-seed=random
```

The split matters more than the exact tool: fast, deterministic abuse-case tests block every PR because they're cheap and reliable; DAST and fuzzing run on a schedule because they're slower and noisier, and they get promoted from informational to blocking once the false-positive rate is low enough that a red build means something real (see L07).

**8. Keep a visible trace from abuse case to test, and treat gaps as findings.** A one-column addition to the design doc's threat-model table — "test: ✅ `test_submitter_cannot_approve_own_report`" or "test: ❌ tracked in JIRA-1234" — turns "did we test this" from a question someone has to go dig for into something visible in the same document a reviewer already reads. Without this, coverage silently rots: a threat model lists eight abuse cases at design time, five get tests in the initial PR, and the other three are quietly forgotten because nothing surfaces the gap again. This is a five-minute addition per feature and it's the single cheapest way to keep this whole practice from decaying into "we did it once, for one feature, eighteen months ago."

## Produce the artifact

**Feature under test:** Expense report approval API in a B2B SaaS product. `submitter` role creates and submits expense reports; `approver` role (a manager) approves or rejects them; `GET /api/expenses/{id}` fetches a report; `POST /api/expenses/{id}/approve` approves one.

Abuse cases pulled from the design doc's threat model:

1. A submitter approves their own expense report (authz bypass — privilege boundary).
2. A user fetches or approves another team's expense report by guessing/incrementing the ID (authz bypass — IDOR).
3. The free-text "comment" field on rejection is rendered unsanitized elsewhere in the app (injection — stored XSS) or passed into a downstream SQL query unparameterized (injection — SQLi).
4. The `amount` field accepts a negative number, reversing a reimbursement into a debt with no validation (boundary/business-logic input).
5. The receipt-attachment upload accepts an oversized or malformed file that crashes the PDF-thumbnail generator (boundary/fuzz input — resource exhaustion, parser crash).

Mapped against the abuse-case category table above: #1 is a vertical authz bypass, #2 is horizontal/IDOR, #3 is injection, #4 is boundary/business-logic, and #5 is fuzz/malformed input — five of the six general categories represented in one feature's threat model, which is typical; the sixth, rate/volume abuse, didn't come up here because approval actions are already constrained by workflow state, but it would for a feature like the password-reset flow.

Five abuse cases, five security test cases, each placed in the pyramid:

| # | Test case | Abuse case | Pyramid layer | Automated? |
|---|---|---|---|---|
| 1 | `POST /expenses/{id}/approve` as the report's own submitter → expect `403`, no state change, security-event logged | Self-approval / privilege boundary | Unit (authz predicate) + Integration (API) | Yes — CI, blocking |
| 2 | `GET /expenses/{id}` and `POST /expenses/{id}/approve` for a report belonging to a different tenant/team → expect `403`/`404`, not `200` with someone else's data | IDOR | Integration (API) | Yes — CI, blocking |
| 3 | Submit rejection comment `"'; DROP TABLE expenses;--"` and `<script>alert(1)</script>` → expect literal stored value, parameterized query confirmed via query-log assertion, output-encoded on render | Injection (SQLi / stored XSS) | Integration (API) + rendering test | Yes — CI, blocking |
| 4 | Submit `amount: -500.00` and `amount: 9999999999` → expect `400` with validation error, no record created | Boundary / business-logic input | Unit (validation layer) | Yes — CI, blocking |
| 5 | Upload a 500 MB file, a `.pdf` with a corrupted header, and a file renamed `.pdf` that's actually a zip bomb → expect graceful rejection (`413`/`422`), no worker crash, no hang | Boundary/fuzz input, resource exhaustion | Fuzzing (nightly corpus job) + one seed case pinned as an integration regression test | Fuzz corpus: yes, nightly. Regression case: yes, CI, blocking |

Worked example — test #1 and #2, written as an integration test (pytest-style, illustrative):

```python
def test_submitter_cannot_approve_own_report(client, submitter_token, expense_report):
    resp = client.post(
        f"/api/expenses/{expense_report.id}/approve",
        headers={"Authorization": f"Bearer {submitter_token}"},
    )
    assert resp.status_code == 403
    assert expense_report.refresh().status == "pending"  # no state change
    assert_security_event_logged("authz_denied", actor=submitter_token.user_id)

def test_cannot_access_other_teams_report(client, other_team_approver_token, expense_report):
    resp = client.get(
        f"/api/expenses/{expense_report.id}",
        headers={"Authorization": f"Bearer {other_team_approver_token}"},
    )
    assert resp.status_code in (403, 404)
    assert "amount" not in resp.json()  # no data leakage even in the error body
```

Worked example — test #5's fuzz harness (property-style, illustrative, e.g. with Hypothesis or a coverage-guided fuzzer like Atheris for the parser itself):

```python
from hypothesis import given, strategies as st

@given(st.binary(min_size=0, max_size=50_000_000))
def test_receipt_upload_never_crashes_worker(client, uploader_token, random_bytes):
    resp = client.post(
        "/api/expenses/attachment",
        headers={"Authorization": f"Bearer {uploader_token}"},
        files={"receipt": ("receipt.pdf", random_bytes)},
    )
    # It's fine to reject; it is never fine to 500 or hang the worker.
    assert resp.status_code in (200, 400, 413, 422)
```

DAST placement for this feature: nightly OWASP ZAP baseline scan against staging, targeting the `/api/expenses/*` routes with authenticated sessions for both roles, checking for missing `Cache-Control` on the report data (financial data shouldn't be cached), verbose error responses, and auth bypass via HTTP method mismatch (e.g., does `PUT` on the approve route skip the check that `POST` enforces?).

Manual checklist item (not yet automated, tracked as a follow-up ticket): "Chained IDOR + comment injection — verify a submitter can't use the rejection-comment field on their own report to inject a payload that executes when an approver from *another* team views a shared dashboard." This is exactly the kind of cross-feature chain that's cheap for a human pen tester to try and expensive to automate well; it goes on the manual checklist now and gets raised as a specific scope item for the next pen-test engagement rather than sitting untested indefinitely.

Graduation path for the checklist item: once the shared-dashboard rendering path is stable and there's an automated way to seed two teams' data and drive a headless-browser check of the rendered output, this item moves from the manual checklist into the same integration suite as tests #1-#4, and the checklist shrinks by one line. The manual checklist is meant to be a shrinking backlog, not a permanent parking lot — an item that's been manual for three release cycles with no automation attempt is itself worth flagging in the next retro.

Ownership: the feature team that wrote the expense-approval endpoint owns tests #1-#4 the same way they own the functional tests — they're in the same PR, the same file, reviewed by the same reviewer. The fuzz corpus for #5 is owned by whoever owns the shared file-upload/attachment library, since it exercises shared parsing code other features reuse. This mirrors the distributed-ownership model in L10: security testing doesn't have a separate team writing separate tests after the fact — the feature team writes them, with a security champion or the design doc's threat model as the source of truth for which abuse cases matter.

## Pitfalls

**Pen-test theater.** The annual report gets filed, the findings get a Jira ticket each, and six months later nobody can say which ones actually got fixed versus quietly aged out. Fix: every pen-test finding becomes an abuse-case test in the suite once it's fixed, so "did we fix it" is answered by CI, not by memory. A finding that can't be turned into a regression test hasn't really been fixed — it's been fixed *once*.

**Only testing the happy path's authorization, not its inverse.** Teams write "approver can approve" and stop. The bug is never in what's allowed — it's in what should have been denied and wasn't. For every "X can do Y" functional test, ask "who else can hit this same code path, and did we assert they get denied?" That inverse test is usually missing entirely, not just weak.

**DAST run once, against stale staging, right before a release.** By the time findings come back, the release is already tagged and everyone wants to ship. DAST needs to run continuously against an environment that reflects current `main`, on a cadence that gives time to triage before it becomes a release blocker — nightly against staging, not "the week before launch."

**Fuzzing that runs but nobody reads.** A fuzz job that's green because it silently caught an exception and moved on isn't finding anything — it's laundering crashes into "pass." Fuzz harnesses need explicit crash/hang/timeout detection wired to fail the job and file an issue, and someone needs to own triaging that queue, the same signal-vs-noise ownership problem as SAST in L04.

**Security tests treated as a separate, lower-priority suite.** If `npm test` is what gates merges and `npm run security-test` is a manual "run it sometime" step, it will stop being run under any deadline pressure. It needs to be the same command, the same CI job, the same red-build-blocks-merge treatment as everything else — see L07.

**Confusing "we fuzz" with "we abuse-case test."** Fuzzing is excellent at parser crashes and terrible at business logic — a fuzzer has no concept of "expense reports shouldn't approve themselves." Shops that only fuzz and skip authz-bypass tests have covered maybe a third of the abuse-case surface and don't realize it.

**Scoping the pen test as "test everything" with no guidance.** A pen tester handed the whole app with no context re-finds the same IDOR class your automated tests already catch and burns the engagement's time budget on ground your CI covers every night. Hand them the design doc's threat model, the diff since the last engagement, and an explicit "we already automated X, Y, Z — go deeper on business logic and chaining" brief.

**Abuse-case tests that share fixtures with the happy path.** As covered in workflow step 7 — reusing the same seed data with a token swap instead of building genuinely isolated tenant/role fixtures will pass tests that would fail against real cross-tenant data, because the fixture generator's own shortcuts happen to preserve isolation by accident.

**DAST scanning an environment that doesn't resemble production.** A scan against a `staging` with debug mode on, a permissive CORS config nobody would ship, or a WAF/CDN layer that isn't replicated will produce both false positives (findings that never reach real users) and, worse, false negatives (a header that's only set correctly by the production load balancer, never by the app itself, so the scan reports "fine" while prod is actually exposed). Staging's security-relevant configuration — headers, rate limits, WAF rules, TLS termination — needs to mirror production, not just its functional behavior.

**Skipping rate/volume abuse because it "isn't a vulnerability."** Teams write authz and injection tests and stop, leaving no test for what happens when a legitimate action is repeated far beyond human cadence — password-reset spam, scripted enumeration of valid usernames via a login form's error message, an approval endpoint hammered to win a race condition. None of these are a CVE in a single request; all of them are the abuse case in the row above titled "rate/volume abuse," and none show up unless someone deliberately writes a test for repetition, not just for a single crafted payload.

**Treating "it returned a non-200" as sufficient.** A test that asserts `resp.status_code != 200` passes even if the server 500'd with a full stack trace in the body — which is itself a disclosure bug. Assert the *specific* expected status (403, not "anything but 200") and assert the response body doesn't leak internals; a crash is not the same thing as a correctly-denied request, and a lazy assertion will let the difference through.

## Terms used

- **Abuse case** — the adversarial mirror of a use case: not "what should this feature do," but "what is someone trying to make this feature do that it shouldn't." Source material comes from threat modeling ([[../threat-modeling/_index.md]]), not from the acceptance criteria.
- **Security test** — any test asserting a negative security property (access denied, input rejected, no data leaked, no crash) rather than a functional positive outcome. Same tooling and layer discipline as functional tests; different assertions.
- **SAST vs. DAST** — SAST (L04) analyzes source code without running it, pre-merge. DAST analyzes the running application from the outside, black-box, post-deploy-to-staging. They catch different bug classes and neither substitutes for the other.
- **IAST** (Interactive Application Security Testing) — instrumentation inside a running app (often during functional/QA testing) that combines some of SAST's code visibility with DAST's runtime coverage; less common than SAST/DAST but worth knowing as a middle ground.
- **Fuzzing** — feeding a function or endpoint large volumes of generated, mutated, or random input to surface crashes, hangs, or invariant violations. *Coverage-guided* fuzzers (e.g., Atheris, AFL-style engines) mutate inputs based on which code paths they newly reach; simpler *property-based* testing (e.g., Hypothesis) generates structured random inputs against declared invariants.
- **IDOR** (Insecure Direct Object Reference) — an endpoint that trusts a client-supplied identifier (an ID in a URL or body) without verifying the caller is authorized for that specific object. The single most common authz-bypass abuse case in CRUD APIs.
- **Boundary testing** — asserting behavior at the edges of valid input (min/max, empty, negative, oversized, wrong type, wrong encoding) rather than only the expected middle-of-the-range case.
- **Test pyramid** — the shape (many fast unit tests, fewer integration tests, fewer still slow end-to-end/UI tests) that keeps a suite fast and reliable. This lesson layers security tests onto the same pyramid rather than treating them as an orthogonal, separately-scheduled activity.
- **Pen test (penetration test)** — a time-boxed, scoped, human-led attempt to compromise a system, contracted internally or externally. Distinct from a **red team** engagement, which is broader, often unannounced to defenders, and tests detection/response as much as the vulnerability itself (see [[../incident-response/_index.md]]).
- **Bug bounty** — an always-on, crowd-sourced complement to periodic pen testing; useful for continuous external eyes on production but not a substitute for scoped testing of pre-release features, since bounty hunters only see what's already shipped.
- **Security regression test** — a test written specifically because a real vulnerability was found (by a pen tester, a scanner, or an incident) and fixed, to guarantee it can't silently return. See L09 on feeding incidents back into the test suite.
- **Negative testing** — the broader QA term for asserting a system correctly rejects invalid or unexpected input; abuse-case testing is negative testing specifically motivated by an adversary rather than by user error.
- **Fail closed / fail open** — whether a system defaults to denying or allowing access when a check errors out instead of returning a clean true/false. Abuse-case tests should include the check-itself-throws case, asserting the system fails closed (see L03's secure-defaults discipline).
- **Scoping document (pen test)** — the written agreement defining what's in bounds, what's off-limits (e.g., production data destruction, social engineering), and what context the testers are given up front; the lever that keeps a pen test from re-covering ground your automation already owns.

## Going deeper

- [[../owasp-top-10/_index.md]] — the standard catalog of injection, broken authz, and other abuse-case categories to seed test derivation from when a feature's threat model is thin.
- [[../testing-in-ci/_index.md]] — the general CI test-pyramid and gating mechanics that security tests plug into; this lesson assumes that foundation and extends it.
- [[../threat-modeling/_index.md]] — where abuse cases originate; L06's tests are only as good as this input.
- [[../authorization/_index.md]] — deeper treatment of authz models (RBAC/ABAC, tenant isolation) that authz-bypass and IDOR tests are validating against.
- [[../quality-assurance/_index.md]] — general test-design technique (equivalence classes, boundary-value analysis) that boundary/fuzz abuse-case tests borrow directly from.
- [[../incident-response/_index.md]] — how a found vulnerability (via pen test or production incident) turns into both a fix and the regression test described in Pitfalls; see also L09 for the upstream feedback-loop version of this.
- Tools and standards worth knowing by name, not necessarily adopting wholesale: **OWASP ZAP** and **Burp Suite** for DAST; **ffuf** for HTTP fuzzing/content discovery; **Hypothesis** (Python) and **Atheris** (coverage-guided) for fuzzing/property testing; the **OWASP Application Security Verification Standard (ASVS)** as a checklist for deriving abuse cases when a feature's threat model is thin; the **Penetration Testing Execution Standard (PTES)** for what a well-scoped pen-test engagement looks like end to end.
- Sibling lessons in this guide: L01 ([[./L01-cost-of-fix-curve.md]]) is the economics argument this lesson applies at the test-category level; L02 ([[./L02-security-in-the-design-doc.md]]) is where abuse cases get identified in the first place; L03 ([[./L03-secure-by-default.md]]) covers the fail-closed defaults these tests verify; L04 ([[./L04-sast-secrets-pr-checklist.md]]) covers the sibling pre-merge discipline (static, not dynamic) with the same signal-vs-noise triage lesson; L07 ([[./L07-cicd-security-gates.md]]) covers how these tests earn block-vs-warn status in the pipeline; L09 ([[./L09-closing-the-feedback-loop.md]]) covers how a pen-test finding or incident becomes a permanent addition to this suite rather than a one-time fix; L10 ([[./L10-secure-sdlc-program-design.md]]) covers the org-wide ownership model this lesson's "who owns which test" section assumes.
