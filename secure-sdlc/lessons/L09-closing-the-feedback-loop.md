# L09 — Closing the Loop — Incidents Rewrite the Model

## Intuition

A postmortem that doesn't touch anything upstream of the code that broke is an apology with a timeline attached. It feels like due diligence — there's a doc, there are action items, someone presented in the all-hands — but if nothing about *how the next engineer builds the next feature* changed, the org just paid the full cost of an incident and bought nothing with it.

The question that matters after any incident or near-miss isn't "how do we fix this instance." That's the cheap part — rotate the secret, patch the dependency, add the missing `if`. The question that actually pays for the postmortem is: **which artifact, if it had existed or fired correctly, would have made this instance impossible — and did we go edit that artifact?**

Think of it like a factory recall. You don't just replace the one part that failed; you fix the die that stamps the part, or the incident repeats on the next batch. The die, in software, is the design doc template, the PR checklist, the SAST ruleset, the dependency gate, the CI policy, the deploy default, the alert threshold — every artifact built in Lessons 1 through 8. This lesson is the mechanism that takes a real-world failure and pushes it back into whichever of those artifacts should have caught it earliest. Every other lesson in this guide built a *gate*. This lesson is what makes the gates learn.

The same mechanism runs whether the trigger is a confirmed breach or a secret that almost leaked but got caught by a scanner an hour before merge. Both are the SDLC telling you, in the most credible way it can, that a model you wrote down in L02–L08 was wrong somewhere. Ignore that signal and you keep re-deriving the same threat model by trial and error, one incident at a time, forever. Close the loop and the model gets strictly better with every cycle — which is the entire difference between a security *program* and a security *incident log*.

## What's actually happening

**The SDLC is a loop, not a pipeline.** Lessons 1–8 each installed a control at a specific phase — design, code, dependency, test, CI, deploy, runtime — under the threat model you had *at the time you wrote that control*. Every one of those controls is a snapshot of what you knew. Reality is the only thing that reliably tells you what you didn't know: a real incident, or a near-miss that almost became one, is evidence that a gate didn't exist, didn't fire, or fired and got overridden. Closing the loop means treating that evidence as a required input back into the artifacts, not just into the affected system.

**Incident vs. near-miss — both are signal, and near-misses are the cheaper kind.**

- A **security incident** is a confirmed unauthorized access, action, or exposure with real or potential impact: an attacker executed code, a secret was live and reachable, a customer's data was actually read by someone who shouldn't have read it.
- A **near-miss** is the same causal chain — the same missing check, the same broken default — but it did *not* result in confirmed impact. It was caught by luck, by a secondary control, or reported before anyone exploited it.

Teams that only run postmortems on confirmed incidents are learning at a fraction of the rate of teams that also postmortem near-misses, because near-misses are the exact same root cause delivered without the breach-notification cost, the customer trust cost, or the legal exposure. A near-miss is a free lesson. Treat it with the same rigor as an incident or you're deliberately discarding your cheapest signal.

Classification isn't cosmetic — it determines who gets notified, what SLA the postmortem runs on, and whether legal/privacy has to be looped in, so get it right rather than defaulting everything to the least alarming label:

| | Confirmed impact? | Who's notified | Typical postmortem SLA |
|---|---|---|---|
| Near-miss | No — caught before exploitation | Team + AppSec | Within 1–2 sprints |
| Sev3 incident | Limited, internal-only or single low-sensitivity record | Team + AppSec + eng lead | Within 1 week |
| Sev2 incident | Confirmed exposure of real customer/user data, contained | + Security lead, privacy/legal | Within 3–5 business days |
| Sev1 incident | Active exploitation, ongoing exposure, or regulated data | + Leadership, privacy/legal, possibly customers/regulators | Immediate, running in parallel with containment |

The severity label changes urgency and who's in the room; it should never change whether a backward trace to the upstream artifact happens. A Sev3 with a lazy postmortem is a Sev1 waiting for a slightly worse day.

This only works if the org runs **blameless postmortems** — not covered in depth here (see the incident-response guide), but the load-bearing fact for this lesson is: if reporting a near-miss gets someone individually blamed, people stop reporting near-misses, and the loop-closing mechanism starves itself of its best inputs.

**Postmortem-to-upstream-artifact tracing.** For every incident or near-miss, you build a backward chain through the phases this guide has already built controls for:

design doc (L02) → secure defaults (L03) → PR checklist / SAST / secrets (L04) → dependency hygiene (L05) → security testing / abuse cases (L06) → CI/CD gates (L07) → deploy & runtime hardening (L08) → runtime monitoring/detection

At each phase you ask three questions: was a control present, did it fire, and if it fired was the signal actually actioned or was it ignored/overridden? The **earliest phase where the answer is "no"** is your primary target — the earliest point a fix is both possible and cheap. That's the "leftmost feasible fix." It is not always the design doc; sometimes the cheapest generalizing fix is a new CI gate or a new lint rule, and going all the way back to the design doc template is the *secondary* fix that prevents the next unrelated feature from having the same class of gap baked in at conception.

**Patch vs. closed loop — these are not the same deliverable, and a postmortem owes you both:**

| | Patch | Closed loop |
|---|---|---|
| Fixes this specific instance | Yes | Yes |
| Prevents the next 10 instances of the same class | No | Yes |
| Names a specific doc/gate/rule/default that changed | No | Yes |
| Survives the original engineer leaving the team | No | Yes |
| Verifiable independent of memory or tribal knowledge | No | Yes |

A postmortem that stops at "we rotated the key and revoked the token" produced a patch. It's necessary — do it first, do it fast — but it is not the deliverable of this lesson. The deliverable is the second row: an artifact somewhere in the repo or the design-doc template that is measurably different after the incident than before it.

**How you'd know the loop is actually closing, org-wide, without reading every postmortem.** A handful of leading indicators separate a program that's genuinely learning from one that's just generating incident reports: the percentage of postmortems whose systemic action items merged within the committed due date (not just "were filed"); the recurrence rate of a given root-cause tag over rolling quarters, which should trend down, not flat or up, if fixes are generalizing; and the ratio of near-miss to incident postmortems, which should be meaningfully above zero — a program with zero near-miss postmortems either has an unusually well-defended system or, far more likely, a reporting culture that's punishing disclosure. None of these require sophisticated tooling; they require the action items to be structured and tagged consistently enough to query, which is the whole reason the template later in this lesson exists.

## The workflow

Who runs this isn't a detail to skip. A postmortem that closes loops needs someone who can actually authorize a design-doc-template edit or a CI-gate change, not just the engineer closest to the bug — otherwise step 6 below produces a list of "should"s with no path to becoming real diffs. A workable minimum: an incident owner (usually the engineering lead of the affected system, accountable for the timeline and the patch items), and a loop-closure facilitator (usually AppSec or a security champion — see the security-champions material folded into **L10 — Designing a Secure SDLC for an Organization** (`./L10-secure-sdlc-program-design.md`) — accountable for the backward trace and for making sure systemic action items get real owners outside the incident team if the artifact belongs to a different group). Neither role needs to *be* the postmortem's author; both need to be named before the postmortem is considered complete.

1. **Trigger.** An incident or near-miss is detected — alert, external report, bug bounty, a reviewer catching something in code review, an audit finding. Near-misses count as triggers on equal footing with incidents; don't gate postmortems on "did it actually get exploited."

2. **Assemble the timeline.** What happened, when, who or what detected it, how it was contained. (This is incident-response territory — borrow that guide's process; this lesson picks up once containment is done.)

3. **Root-cause past the human-error stop sign.** Run 5-whys or a fishbone, but don't stop at "the engineer forgot" or "the reviewer missed it." That's not a root cause, it's a description of the outcome. Keep asking until you land on a system fact: "the PR checklist had no question that would have surfaced this," or "the default was fail-open, not fail-closed." If your root cause is a person, ask one more "why."

   Concretely: "Why was the invoice exposed?" → "The handler didn't check ownership." → "Why didn't it check ownership?" → "The author left a TODO and ran out of time." → "Why did that TODO reach production?" → "The reviewer approved it." → "Why did the reviewer approve it?" → "The checklist had nothing prompting an authorization check." Stop there — you've reached an artifact, not a person.

4. **Backward-trace across the phase gates.** Build a table — Phase | Control present? | Fired? | Actioned? | Verdict — walking every phase from design doc through runtime monitoring. This is mechanical and that's the point: it forces you to check phases you'd otherwise skip because "obviously that's not where the bug was." Watch for a specific trap here: "control present, fired, but overridden through a legitimate exception process" (see the block-vs-warn exception path in **L07 — The Pipeline Won't Ship What It Can't Verify** (`./L07-cicd-security-gates.md`)) is a different verdict than "control absent entirely" — the former means the exception process itself needs a postmortem-driven review (was the exception justified? does it need an expiry?), while the latter means you're building the control for the first time. Conflating the two produces the wrong action item.

5. **Identify the earliest "no."** That phase gets the primary systemic action item. Don't stop there — note every other "no" too, because a single incident commonly reveals gaps at three or four phases simultaneously, and each is worth closing even if only one was strictly load-bearing for this instance.

6. **Write artifact-level action items, not intentions.** "Improve dependency review" is not an action item. "Add `npm audit --audit-level=high` to the `required-checks` list in `pipeline.yml`" is. Name the file. Name the diff. If you can't name the file, you haven't found the artifact yet — keep tracing.

   ```yaml
   # pipeline.yml — added after INC-2026-014 root-cause review
   required-checks:
     - lint
     - unit-tests
     - cross-tenant-negative-tests   # new: fails if a changed route touching a
                                      # tenant-scoped model has no @cross-tenant-negative test
   ```

7. **Split patch items from systemic items and give both real owners and dates.** Patch items are usually same-day. Systemic items get a sprint or two, but "someday" is not a due date — an action item with no date is a wish, and wishes don't survive the next reorg.

8. **Verify the fix actually closes the loop before closing the postmortem.** Tabletop the original causal chain against the new control. If you added a PR-checklist question, replay the actual PR that shipped the bug and confirm a reviewer following the new checklist would have caught it. If you can't demonstrate that, the loop isn't closed yet — it's still a patch with paperwork.

9. **Publish and link both directions.** The postmortem becomes a corpus artifact in its own right, and the artifact you changed should reference *why* — a comment in the PR checklist, a footnote in the design-doc template, a `# see INC-2026-014` next to the new CI gate. Future engineers need to know a rule exists for a reason, not just that it exists.

10. **Track recurrence.** Tag the root-cause category. If the same category shows up again after you marked the loop "closed," that's a direct signal the fix didn't actually generalize — it patched the instance and missed the class.

A postmortem is not a form you fill out once and file. Steps 6–8 in particular are where most postmortems quietly die: writing the finding is easy, editing someone else's checklist or someone else's CI config is a real PR that competes with roadmap work, gets deprioritized, and slips. Treat systemic action items as tickets with the same severity-weighted priority as the incident itself, not as a wishlist attached to a Google Doc nobody re-opens.

## Produce the artifact

Below is a mini postmortem for a realistic incident, traced back to the artifacts that should have caught it, with action items scoped as patch vs. systemic.

---

### Mini Postmortem — INC-2026-014: Cross-Tenant Invoice Access via Sequential Resource ID (IDOR)

**Summary:** `GET /api/invoices/{id}` returned invoice records (line items, amounts, billing contact email) without verifying that the invoice's `account_id` matched the requesting user's session tenant. A customer noticed IDs were sequential, incremented the ID in the URL out of curiosity, and viewed three invoices belonging to two other tenants before self-reporting via support.

**Classification:** Security incident (confirmed unauthorized cross-tenant access to production customer data), not a near-miss — three records were actually viewed by an unauthorized party.

**Impact:** Two tenants' invoice data (amounts, line items, one billing contact email each) exposed to a third party. No evidence of automated enumeration beyond the reporter's manual testing (rate-limited access logs reviewed for the 24h window).

**Root cause (past the human-error stop sign):** The handler queried the invoice by primary key only. An ownership check existed as a code comment — `// TODO: verify account ownership` — left by the original author, who ran out of sprint time before implementing it. The PR was approved because the review checklist had no question that would have surfaced a missing authorization check on a by-ID lookup. No test in the suite exercised cross-tenant access; the billing service's tests covered only the same-account happy path.

**Backward trace:**

| Phase | Control that should exist | Present? | Fired? | Actioned? | Verdict |
|---|---|---|---|---|---|
| Design doc (L02) | Trigger question: "does this feature expose a resource lookup by ID, and if so what's the authz boundary?" | No | — | — | **Gap — earliest feasible catch point for future features** |
| Secure defaults (L03) | Mandatory shared `requireOwnership()` helper for any tenant-scoped fetch-by-ID | Existed for some services, not enforced | N/A | No — handler bypassed it via direct ORM call | Gap |
| PR checklist (L04) | Explicit "does this handler verify resource ownership for user-supplied IDs?" item | No | — | — | **Gap — earliest feasible catch point for this specific bug** |
| Dependency/SCA (L05) | N/A | — | — | — | N/A |
| Security testing (L06) | `@cross-tenant-negative` test class for tenant-scoped resources | No | — | — | Gap |
| CI/CD gate (L07) | Required check enforcing authz-test coverage on new/changed tenant-scoped routes | No | — | — | Gap |
| Deploy/runtime hardening (L08) | Per-tenant rate limiting on sequential-ID access patterns | No | — | — | Gap |
| Runtime monitoring | Alert on high-cardinality sequential-ID enumeration from a single session | No | — | — | Gap — this is the detection layer that should have caught it before self-report |

**Earliest feasible catch point:** the PR checklist (Phase 3) — cheapest, immediate, generalizes to every by-ID endpoint written from tomorrow onward. The design-doc trigger question (Phase 1) is the fix that stops the *next new feature* from being built with the same gap baked into its architecture. Both get action items; the CI gate (Phase 6) is what upgrades the checklist item from "a reviewer might catch it" to "the pipeline will not merge without it."

**Action items:**

1. **[Patch, immediate, owner: Backend-Billing, due: same day]** Add the ownership check to the live endpoint, deploy hotfix, audit access logs to confirm no access beyond the three known records, notify the two affected tenants per breach-disclosure obligations (see the privacy-compliance-law guide).
2. **[Systemic — PR checklist, owner: AppSec, due: this week]** Add to the PR template: *"If this handler accepts a user-supplied resource ID, does it call `requireOwnership()`/`assertTenantScope()`, or is the query already scoped by session `tenant_id`? Link: INC-2026-014."*
3. **[Systemic — secure default, owner: Platform, due: next sprint]** Make `requireOwnership()` the only sanctioned path to fetch a tenant-scoped resource by ID; add a static-analysis rule flagging direct ORM `findById` calls on tenant-scoped models outside the helper. (Ties to L03.)
4. **[Systemic — CI gate, owner: Platform/CI, due: 2 sprints]** Add the `cross-tenant-negative-tests` required check shown above; any changed route touching a tenant-scoped model must ship with a matching test or the pipeline blocks merge. (Ties to L06/L07.)
5. **[Systemic — design doc, owner: design-doc template owner, due: this week]** Add the trigger question under "Security Requirements": *"Does this feature expose any resource lookup by ID? If yes, describe the authorization boundary and add a cross-tenant test case to the test plan."* (Ties to L02.)
6. **[Systemic — detection, owner: SRE/Security, due: next sprint]** Alert when a session requests more than N distinct IDs of a tenant-scoped resource type within a rolling window without a matching `tenant_id` filter hit — route to on-call. (Ties to L08 and the sre-reliability-engineering guide.)
7. **[Verification, owner: AppSec, due: before closing this postmortem]** Replay the original PR that introduced the bug against the updated checklist and the new CI gate. Confirm the gate would have blocked the merge. The postmortem does not close until this step passes.

**Loop-closure status:** Open until item 7 confirms the replayed PR is blocked by the new gate. Track recurrence under root-cause tag `authz-missing-ownership-check`.

---

### Contrast: a near-miss, closed the same way

Not every trigger is a breach. Two weeks earlier, a different mini postmortem ran on a near-miss — worth including here because it shows the same backward-trace discipline applied when nothing was actually exposed:

**NM-2026-009: Live cloud-storage key committed, caught pre-push.** An engineer hardcoded a staging-bucket service-account key in a local `.env.local` while debugging, then accidentally `git add -A`'d it into a feature commit. The repo's pre-commit secret scanner (see **L04 — Catching It Before It's Committed** (`./L04-sast-secrets-pr-checklist.md`)) flagged the pattern and blocked the commit locally; the key never reached the remote, never reached a log, and was rotated as a precaution anyway. No confirmed exposure — classified as a near-miss, not an incident.

Backward trace found the control that was *supposed* to catch this fired correctly — the near-miss "worked as designed." But the trace also surfaced two gaps one layer over: (1) the staging service-account key had permissions broad enough to read production-adjacent buckets, which the pre-commit scanner catching it made moot but shouldn't have needed to; and (2) this was the third near-miss of this exact shape on this team in two months, and nobody had noticed the pattern because near-misses caught locally were never aggregated anywhere.

Action items: tighten the staging key's scope to least-privilege regardless of the scanner catching it (systemic, ties to **L03 — Secure by Default** (`./L03-secure-by-default.md`) — a control working as designed is not a reason to leave a second layer overprivileged); and add local secret-scanner catches (not just remote/CI catches) to a lightweight weekly near-miss tally so a repeating pattern gets noticed on the third occurrence, not never. Neither of these required a design-doc change or a CI gate — the earliest feasible fix here was one layer *below* the checklist, in the credential's own scope, which is exactly what the backward trace is for: it doesn't assume the fix is always upstream, it finds wherever the real gap is.

### Reusable action-item template

Whatever ticketing system holds these, give every systemic action item the same shape so a monthly audit (see Pitfalls, below) can query for orphaned or stale ones without reading every postmortem by hand:

```yaml
postmortem: INC-2026-014
type: systemic            # patch | systemic
phase: pr-checklist        # design-doc | secure-default | pr-checklist |
                            # dependency | testing | ci-gate | deploy-runtime | monitoring
artifact: .github/pull_request_template.md
change: >
  Add authorization-check question for handlers accepting a
  user-supplied resource ID.
owner: appsec
due: 2026-07-08
verification: replay-original-pr
status: open               # open | merged | verified-closed
tag: authz-missing-ownership-check
```

The `phase` and `tag` fields are what make recurrence tracking (workflow step 10) queryable instead of anecdotal — six months in, "how many `authz-missing-ownership-check` postmortems have we had" should be a one-line query, not a research project.

```mermaid
stateDiagram-v2
    [*] --> open: action item written<br/>with owner and due date
    open --> merged: fix PR merged
    merged --> verified_closed: replay confirms<br/>the new control catches it
    verified_closed --> open: recurrence detected,<br/>same root-cause tag fires again
    verified_closed --> [*]
```
*An action item isn't done at merge — it only reaches verified-closed after a replay proves the control works, and recurrence reopens it.*

Put side by side, the two examples are the same mechanism run against opposite outcomes: INC-2026-014 is a control that was *missing*, traced back to the earliest phase where adding one would generalize; NM-2026-009 is a control that *worked*, but the trace still found two real gaps the working control was masking. A loop-closing postmortem asks the backward-trace questions every time, regardless of whether the incident is embarrassing or the near-miss is a quiet non-event — the questions don't change; only the severity and notification path do.

---

## Pitfalls

- **Postmortem theater.** The doc gets written, action items get listed, everyone nods in the retro — and 90 days later the checklist, the gate, and the template are byte-for-byte unchanged. Run a periodic audit (monthly is enough) that checks whether the *artifact* actually changed, not whether the *doc* exists.
- **Patch-only closure.** The incident gets marked resolved because the instance is fixed — key rotated, dependency bumped, endpoint patched — but the artifact that would have prevented the class never gets touched. The same root cause resurfaces weeks later under a different CVE number or a different endpoint.
- **Blame kills the near-miss signal.** The moment a postmortem assigns individual blame, near-miss reporting drops to zero, because nobody self-reports something that gets them written up. You lose the cheapest, earliest-warning signal you have and start learning exclusively from expensive confirmed incidents.
- **Vague action items.** "Improve security awareness," "be more careful with authorization," "increase code review rigor" — none of these name an artifact, none are verifiable, all evaporate by the next sprint planning.
- **No owner, no date.** An action item without both is a wish. Track postmortem action items in the same system, with the same accountability, as customer-facing bugs — not in a separate doc nobody revisits.
- **Fixing the leaf and skipping the root, or the reverse.** Only adding the CI gate (leaf) leaves every *future* feature to independently rediscover the authz requirement at design time. Only updating the design-doc template (root) does nothing for the ten similar endpoints already in production. Do both; grade the postmortem on whether it did both.
- **Stopping the 5-whys at the first human-shaped answer.** "The engineer forgot" is where root-causing goes to die. Ask why the system allowed a forgettable manual step to be load-bearing for tenant isolation in the first place.
- **No recurrence tracking.** Twenty well-written postmortems with no shared root-cause taxonomy means you can't tell if you're actually reducing the rate of a given failure class or just generating paperwork per incident.
- **Grading by blast radius instead of by systemic gap size.** A zero-impact near-miss can reveal a far bigger process hole than a low-impact confirmed incident. Size the action items to the size of the gap in the artifact, not to how bad this particular instance happened to be.
- **Assuming the fix is always upstream.** The instinct after reading this lesson is to always chase the design doc. Sometimes the real gap is one layer *below* the code — an overprivileged credential, an infra default — and the backward trace should find the actual gap, not perform a ritual escalation to the earliest possible phase regardless of fit.
- **Treating "the control fired" as "we're done."** A near-miss where the scanner caught the secret is a success story for that control, but it's not evidence the surrounding system is fine — see the NM-2026-009 example, where the key's own scope was still wrong even though nothing leaked.
- **One-and-done postmortems with no loop-closure re-check.** Verifying the fix at close time (step 8) is necessary but not sufficient — a gate can regress (someone marks a required check optional under deadline pressure) months later with nobody noticing until the same class of incident recurs. Recurrence tracking exists specifically to catch this.
- **Orphaned systemic action items with no queryable status.** If action items live as free text scattered across a dozen Google Docs, nobody can answer "how many of last quarter's systemic fixes actually merged" without re-reading every postmortem. Give every systemic item a consistent shape (phase, artifact, owner, due, status — see the template above) and audit it on a schedule, the same way you'd audit any other backlog with a security label.

## Terms used

- **Postmortem** — the structured writeup produced after an incident or near-miss: timeline, root cause, backward trace, and action items with owners and dates. Not a blame report.
- **Feedback loop** — the mechanism by which evidence from production (incidents, near-misses) is routed back into the upstream artifacts (design docs, checklists, gates, defaults) that are supposed to prevent that class of defect.
- **Security incident** — confirmed unauthorized access, action, or exposure with real or potential impact.
- **Near-miss** — the same causal chain as an incident, caught before confirmed impact; equally valuable as a learning signal, cheaper to have happened.
- **Blameless postmortem** — a postmortem process that examines systems and decisions, not individuals, specifically to keep near-miss and incident reporting honest and frequent.
- **Root cause analysis / 5-whys** — repeatedly asking "why" past the first plausible explanation until you reach a system-level fact rather than a description of human error.
- **Backward trace / upstream artifact** — walking the incident's causal chain back through each SDLC phase to find which artifact (design doc, checklist, gate, default) should have caught it.
- **Leftmost feasible fix** — the earliest phase in the SDLC where a control could realistically and cheaply have caught the defect; the primary target for a systemic action item.
- **Patch vs. systemic action item** — a patch fixes this instance; a systemic item changes an artifact so the whole class of defect is caught going forward.
- **Loop closure / loop-closure verification** — the step of proving, by replay or tabletop, that the new control would actually have caught the original causal chain, before the postmortem is considered done.
- **Recurrence tracking** — tagging postmortems by root-cause category to detect whether a "closed" loop is actually preventing the class of defect from returning.
- **Severity (Sev1–Sev3)** — the urgency/notification tier of an incident, driven by confirmed impact and data sensitivity; changes who's in the room and the postmortem SLA, not whether a backward trace happens.
- **Gate regression** — a previously-closed control that later gets weakened or bypassed (e.g., a required check downgraded to optional) without a corresponding new incident to flag it; the reason loop closure needs periodic re-verification, not just a one-time check.

## Going deeper

- **L01 — The Cost Curve** (`./L01-cost-of-fix-curve.md`) — the economic argument for why catching things upstream (which is what this lesson forces) is cheaper than catching them downstream; this lesson is that argument applied retroactively, using a real incident as the cost data point instead of a hypothetical.
- **L02 — Security Requirements Live in the Design Doc** (`./L02-security-in-the-design-doc.md`) — the design-doc trigger questions this lesson's backward traces most often land on; every postmortem that reaches Phase 1 should produce a diff to that lesson's template, not just a note.
- **L03 — Secure by Default** (`./L03-secure-by-default.md`) and **L04 — Catching It Before It's Committed** (`./L04-sast-secrets-pr-checklist.md`) — the two most common "leftmost feasible fix" landing spots in practice, and the two artifacts a loop-closure facilitator should expect to touch most often.
- **L05 — Your Dependencies Are Part of Your Codebase** (`./L05-dependency-supply-chain-hygiene.md`) — a common source of near-misses (a vulnerable transitive dependency caught by a scanner before exploitation) worth running through the same backward trace even when the artifact appears N/A at first glance, as it did in the worked example.
- **L06 — Testing for What Breaks on Purpose** (`./L06-testing-for-abuse-cases.md`) and **L07 — The Pipeline Won't Ship What It Can't Verify** (`./L07-cicd-security-gates.md`) — where a postmortem action item usually needs to graduate from a reviewer reminder into an enforceable, non-optional check; see the `cross-tenant-negative-tests` gate in the worked example.
- **L08 — Secure by Default, Part Two** (`./L08-secure-deploy-and-runtime.md`) — the detection-layer gap the worked incident's trace exposed; runtime monitoring is frequently the cheapest near-term catch even when the "real" fix lives further upstream in a design doc.
- **L10 — Designing a Secure SDLC for an Organization** (`./L10-secure-sdlc-program-design.md`) — how an organization tracks loop-closure at scale across dozens of concurrent postmortems, aggregates the recurrence tags from this lesson into a maturity signal, and tells the difference between real progress and a postmortem template nobody's artifacts actually reflect.
- `../incident-response/_index.md` — the containment, timeline, and stakeholder-communication process this lesson picks up after; that guide owns "how do we stop the bleeding," this lesson owns "how do we make sure the wound can't reopen the same way."
- `../authorization/_index.md` — the specific control class (ownership/tenant-scoping checks) at the center of the worked incident, for the deeper implementation patterns behind `requireOwnership()`.
- `../risk-management/_index.md` — how to weigh and prioritize a growing backlog of systemic action items across many postmortems against ordinary roadmap work without either starving security debt or letting it block all feature delivery.
- `../privacy-compliance-law/_index.md` — breach-notification obligations that intersect with the patch side of an incident like the worked example, including timelines that may be legally mandated rather than merely best practice.
- `../code-review/_index.md` — the general review discipline the PR-checklist action item extends, not replaces; loop-closure items should read like natural additions to an existing checklist, not a bolt-on security-only process.
- `../sre-reliability-engineering/_index.md` — security SLOs and alerting patterns that make detection-layer action items concrete and measurable rather than aspirational "we should probably alert on that someday" line items.
- Continue to **L10 — Designing a Secure SDLC for an Organization** (`./L10-secure-sdlc-program-design.md`) to see how loop-closure discipline scales from a single postmortem to a program metric across an entire org.
