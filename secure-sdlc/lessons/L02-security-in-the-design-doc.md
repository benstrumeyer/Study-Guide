# L02 — Security Requirements Live in the Design Doc

## Intuition

Every team already has a place where decisions get made before code exists: the design doc, the RFC, the ADR. That document decides the data model, the API shape, the failure modes, the rollout plan. If security isn't in that document, it isn't a decision — it's an accident waiting to be discovered in review, or worse, in production.

The fix in this lesson is small and almost boring: add a "Security Considerations" section to the design doc template, right next to "Rollout Plan" and "Alternatives Considered." Answer four questions in it, every time, at whatever depth the feature warrants. Then add a short checklist that tells the author when "answer four questions" isn't enough and a real threat-modeling session is required.

That's it. No new ceremony, no separate security design process running in parallel with engineering. Security becomes a field you fill in, not a review you schedule. The four questions are cheap for a CRUD feature (two sentences each) and load-bearing for a payments feature (they trigger the checklist, which triggers a real STRIDE session). The mechanism scales with risk automatically because the checklist does the routing.

If you've internalized L01's cost-of-fix curve, this lesson is where that economic argument turns into a concrete habit. The curve says a design-time fix is orders of magnitude cheaper than a production fix. This lesson is the specific artifact and specific trigger condition that makes "catch it at design time" something a team actually does on every feature, rather than something everyone agrees with in the abstract and nobody operationalizes.

## What's actually happening

There are two failure modes this lesson is designed to kill, and they look different but have the same root cause.

**Failure mode 1: security-by-review.** The design doc gets written, reviewed, approved, and built. Three weeks before ship, someone loops in a security engineer for a "security review." That engineer is now reviewing a system whose data model, trust boundaries, and API contracts are frozen — changing them means reopening a doc that's already shipped in everyone's head. So the security engineer either rubber-stamps it, or flags something that gets logged as a "known risk, ship anyway" because the alternative is blowing the deadline. Either way, security was never a design input. It was a post-hoc audit of a fait accompli. This is the second half of the cost-of-fix curve from L01 in slow motion: the same finding costs a design conversation on day 1 and a production incident (or an accepted-risk footnote) on day 40.

**Failure mode 2: security-by-vibes.** There's no security review at all, formal or informal, because there's no trigger that says one is needed. The team that ships the internal admin tool and the team that ships the customer PII export feature go through the exact same design-doc process, and neither one has a place to write down "this touches PII" or "this is reachable from the public internet." Nobody decided to skip security — there was just never a decision point where it would have come up.

Both failure modes share a root cause: security has no *seat* in the design conversation. It's not that engineers don't care about security, it's that the document format doesn't ask, so the question never gets asked out loud, and unasked questions don't get answered.

There's a third, quieter failure mode worth naming because it's the one experienced teams fall into after they *think* they've solved the first two:

**Failure mode 3: security-by-checkbox.** The template has the section. Every doc has it filled in. But the answers are boilerplate — "no security concerns" pasted from the last doc, or four sentences that are technically true but don't reflect anyone actually having looked at the design. This is worse than failure mode 2 in one specific way: it produces false confidence. A missing section is visibly missing; a hollow section looks exactly like a thoughtful one until someone reads it closely. This lesson's mechanism doesn't fully prevent failure mode 3 on its own — that requires reviewers who actually read the section (see Pitfalls) — but a *checklist* with objective, checkable conditions is much harder to boilerplate than four open prose questions alone, which is why both pieces exist together.

Named side by side, the three failure modes this lesson targets:

| Failure mode | What it looks like | Root cause | This lesson's countermeasure |
|---|---|---|---|
| Security-by-review | Security engineer loops in weeks before ship, reviews a frozen design | No security input at design time | Section lives inside the design doc, not a separate downstream review |
| Security-by-vibes | No review happens at all, for any feature, regardless of risk | No trigger condition tells anyone a review is needed | Explicit, checkable trigger checklist |
| Security-by-checkbox | Section exists and is filled in, but with boilerplate nobody thought about | Form-completion incentive without accountability for content | Objective checklist conditions are harder to boilerplate than open prose; reviewers spot-check (see Pitfalls) |

The fix is a forcing function baked into the artifact everyone already writes. Two moving parts:

1. **A Security Considerations section every design doc has**, answered at whatever depth the feature deserves. For a feature with no unusual risk, four sentences is a complete and correct answer — "no new auth surface, no new data classification, no new external trust boundary, no changes to the failure/recovery path" is a real, checkable claim, not a placeholder. The point isn't to force everyone to write a threat model. The point is to force everyone to *state, in writing, that they thought about it*, so the absence of a stated answer becomes visible in review instead of invisible.

2. **A change-trigger checklist that decides when four sentences isn't enough.** Some features genuinely need a deeper pass — a dedicated threat-modeling session with STRIDE or attack trees, security-team sign-off, or a pen test before ship. The checklist is what routes a design doc onto that heavier path *before* the doc is approved, not after code review flags something odd. This is the mechanism this lesson teaches: not the STRIDE technique itself (that's a separate skill, covered by the existing `threat-modeling` guide), but *when a feature is required to invoke it*.

This is the essence of secure-by-design vs. secure-by-review: design constrains the solution space before code exists, so the cheap-to-fix version of a flaw ("we chose the wrong trust boundary") is caught while it's still a sentence in a doc, not a line in a diff that three other features already depend on.

### Where this sits relative to the rest of the SDLC

This lesson is deliberately upstream of every other lesson in this guide. The four-question section doesn't replace SAST (L04), dependency scanning (L05), abuse-case testing (L06), or CI/CD gates (L07) — it *feeds* them. A design doc that states "this endpoint must be scoped server-side to the authenticated user's ID" under question 1 is what later becomes a specific authorization test case in L06, and a specific thing a code reviewer checks for in L04's PR checklist. Without the design-doc statement, the downstream checks have nothing concrete to verify against beyond generic best practice — they're checking for absence of known bad patterns, not presence of a stated requirement. With it, "did we build what we said we'd build" becomes a traceable question instead of an act of faith.

This is also why the trigger checklist matters more than it might first appear: it's the mechanism that decides which features get a *documented* security requirement at all. Untriggered features rely on generic secure-by-default coding habits (L03) to stay safe. Triggered features get an explicit, written requirement that later gates can be held accountable to.

### The four anchor questions

These are the fixed set. They're deliberately not STRIDE, not a comprehensive checklist — they're the smallest set of questions that, if asked at design time, catch the overwhelming majority of "how did nobody think about this" incidents.

| # | Question | What it's actually asking |
|---|----------|---------------------------|
| 1 | **Who/what can reach this, and who should be able to?** | New attack surface. New endpoint, new queue consumer, new webhook receiver, new admin action — what's the actual reachable audience versus the intended one? |
| 2 | **What data does this touch, and what's its classification?** | New or expanded data exposure. Does this feature read, write, log, or transmit PII, credentials, payment data, or anything else with a compliance or blast-radius implication? |
| 3 | **What happens when this fails, gets abused, or gets fed bad input?** | Failure-mode and abuse-case thinking. Does it fail open or fail closed? What's the abuse case a motivated attacker tries first — replay, injection, resource exhaustion, privilege confusion? |
| 4 | **What's the blast radius if this component is fully compromised?** | Least privilege and defense in depth. If this service's credentials leak, what else falls with it? Does it hold more privilege than its job requires? |

Four questions, four answers, every doc. A one-paragraph answer per question is a completely acceptable outcome for a low-risk feature — the value is in the fact that the author had to look at the question and write something true, not in the word count.

### How much depth is enough?

The most common objection to this lesson is "won't this slow every design doc down?" It shouldn't, if depth is calibrated to risk instead of applied uniformly. A useful rule of thumb:

| Feature risk profile | Expected answer depth | Example |
|---|---|---|
| No new surface, no new data, internal-only | 1 sentence per question, or "unchanged from existing behavior" | Renaming a config flag, changing a button's copy, adjusting a cron schedule |
| New surface or data, but low sensitivity | 2-4 sentences per question | New internal dashboard, new read-only report, new non-sensitive field on an existing form |
| Any trigger-checklist condition met | Four-question section plus a linked threat-model artifact | New public API, new auth flow, new PII export, anything touching payments |

The point of the table isn't to be exhaustive — it's to make explicit that "short answer" is a valid, expected outcome for most docs, so authors don't over-invest in low-risk sections out of anxiety, and don't under-invest in high-risk ones out of habit.

### The trigger checklist

The checklist is a set of yes/no conditions. **Any single "yes" mandates a full threat-model review before the doc is approved for build** — not before ship, before *approval*, so the review shapes the design instead of auditing it.

- [ ] New externally-reachable endpoint, API, or webhook (anything crossing the perimeter, including third-party callbacks)
- [ ] New or changed authentication or authorization logic (login, session handling, role checks, token issuance/validation)
- [ ] Handles regulated or sensitive data for the first time in this system (PII, PHI, PCI, credentials, secrets)
- [ ] New trust boundary crossing (new service-to-service call, new third-party integration, new tenant-isolation boundary in a multi-tenant system)
- [ ] Introduces or changes a privileged operation (admin action, bulk data export, impersonation/"login as," data deletion at scale)
- [ ] Changes how secrets or credentials are stored, transmitted, or scoped
- [ ] Touches money movement, entitlements, or anything where a logic bug becomes a fraud vector

If none of these are true, the four-question answer stands on its own and the doc moves to normal review. If one or more is true, the doc gets a line: **"Trigger condition met: [which one]. Threat-model review scheduled with [security-champion/security-eng] before build approval."** The design doc doesn't get approved with an open trigger — that's the whole enforcement mechanism, and it costs nothing beyond a checkbox and a calendar invite.

```mermaid
flowchart TD
    A["Author drafts Security<br/>Considerations section"] --> B["Walk the 7-item<br/>trigger checklist"]
    B --> C{"Any box checked?"}
    C -->|No| D["Four answers stand as<br/>the security review"]
    C -->|Yes| E["Threat-model review required<br/>before design-doc approval"]
    E --> F{"How many boxes,<br/>and how severe?"}
    F -->|"One box, moderate risk"| G["20-30 min conversation<br/>with security champion"]
    F -->|"Two+ boxes, or money/<br/>regulated data at new scale"| H["Formal STRIDE or<br/>attack-tree session"]
    F -->|"Auth, cross-tenant,<br/>or payment logic"| I["Formal session plus<br/>follow-up design review"]
```
*Any single checked box routes the design doc into a heavier review before approval — the session format scales with severity, not just a yes/no.*

## The workflow

1. **Author reaches the Security Considerations section while drafting** (not after the doc is "done"). It sits in the same document, same review pass, same approval gate as every other section — no separate process, no separate sign-off queue for low-risk features.
2. **Author answers the four anchor questions** at whatever depth the feature warrants. For most internal, low-blast-radius features, this is four short paragraphs and takes under ten minutes.
3. **Author walks the trigger checklist.** This is a mechanical check, not a judgment call — if any box is true, the trigger fires. When it's ambiguous (e.g., "is this data sensitive enough to count?"), default to triggering; a wasted 30-minute threat-model conversation is far cheaper than a missed one.
4. **If triggered:** author books time with a security champion or the security team — distributed ownership means this doesn't have to be a centralized security team; see the `security champions` concept and L10 for how that network gets built — *before* asking for design-doc approval. The threat-model output (even an informal one — see `threat-modeling`) gets linked from the Security Considerations section as an artifact, not narrated inline. The session itself scales with how many boxes are checked and how severe they are — not every trigger warrants a full formal STRIDE workshop:

   | Trigger severity | Typical session format | Output |
   |---|---|---|
   | One box checked, moderate risk (e.g., new internal admin action) | 20-30 minute conversation with a security champion | A few bullet points added back into the design doc's Security Considerations section |
   | Two or more boxes, or any box involving money/regulated data at new scale | Formal threat-model session (STRIDE or attack-tree pass) with the feature's engineer(s) and a security specialist | A separate linked threat-model doc, referenced from the design doc |
   | Anything touching authentication, cross-tenant isolation, or payment logic | Formal session plus a follow-up design review before code is written | Linked threat-model doc plus explicit design changes reflected in a revised design-doc draft |

   The point of scaling the session format is the same point as scaling the four-question depth: matching effort to risk keeps the mechanism cheap enough that people don't route around it.
5. **If not triggered:** the four answers are the security review. Reviewers of the design doc read them like any other section — if a reviewer disagrees with an answer or spots an untriggered condition, that's a normal review comment, not an escalation.
6. **Doc gets approved with the section filled in.** An empty or missing Security Considerations section is treated the same as a missing Rollout Plan — it's an incomplete doc, not an optional one.
7. **The section travels with the doc.** When the design doc is later used as the reference for "why did we build it this way," the security reasoning is sitting right there, not in a Slack thread or a security team's private tracker.

The workflow adds one drafting step and one checklist walk. It does not add a meeting, a queue, a separate reviewer, or a gate outside the existing design-review process — unless the checklist says it should, in which case that's the point.

**Teams without a formal design-doc process.** Not every team writes RFCs or ADRs — some plan features in a ticket, a Notion page, or a pre-build Slack thread. The mechanism still applies: whatever the pre-build planning artifact is, that's where the four questions and the trigger checklist go. A two-line ticket for a trivial change gets a two-line security note; a ticket for a new public endpoint gets the full template pasted in. The requirement is "answer this before code is approved to start," not "have a formal RFC process."

## Produce the artifact

The artifact is a template addition: drop this section into your existing design-doc/ADR template, right after "Alternatives Considered" and before "Rollout Plan" (or wherever your template puts cross-cutting concerns like performance or observability — security belongs in the same tier).

```markdown
## Security Considerations

### 1. Reachability — who/what can reach this, and who should be able to?
<!-- New attack surface: endpoints, queue consumers, webhooks, admin actions.
     State the intended audience and how access is restricted to it. -->

### 2. Data — what does this touch, and what's its classification?
<!-- PII / PHI / PCI / credentials / secrets / internal-only.
     Note anything read, written, logged, or transmitted that wasn't before. -->

### 3. Failure & abuse — what happens when this fails or gets abused?
<!-- Fail open or fail closed? What's the first abuse case a motivated
     attacker or a malformed/adversarial input would try? -->

### 4. Blast radius — what falls if this is fully compromised?
<!-- Credentials/tokens this component holds, what they unlock, and
     whether the privilege granted exceeds what the job needs. -->

### Threat-model trigger check
Check any that apply. **Any checked box requires a threat-model review
before this doc is approved for build.**

- [ ] New externally-reachable endpoint, API, or webhook
- [ ] New or changed authn/authz logic
- [ ] Handles regulated/sensitive data for the first time in this system
- [ ] New trust-boundary crossing (service-to-service, third-party, tenant isolation)
- [ ] Introduces/changes a privileged operation (admin action, bulk export, impersonation, mass delete)
- [ ] Changes secret/credential storage, transmission, or scope
- [ ] Touches money movement, entitlements, or fraud-relevant logic

**If any box is checked:**
Trigger condition(s): _______________
Threat-model review owner: _______________
Review scheduled/completed: _______________  Link to output: _______________

**If no boxes are checked:** the four answers above constitute the
security review for this design. No further action required to approve.
```

**Rolling this template out.** Dropping a mandatory new section into every design doc overnight tends to produce failure mode 3 (security-by-checkbox) as the default response, because nobody's had a chance to see it add value yet. A better rollout: pilot it on one team for a month, specifically looking for a case where the trigger checklist catches something that would otherwise have shipped unnoticed — then bring that concrete example to the doc that proposes org-wide adoption. A template justified by "here's the bug this would have caught" gets taken seriously in a way that "here's a new required section" does not.

Once triggered, the trigger condition also tells you which existing corpus guide has the depth you need for the resulting conversation — the checklist doubles as a router:

| Trigger condition | Relevant deep-dive guide |
|---|---|
| New externally-reachable endpoint/API/webhook | `../owasp-top-10/_index.md`, `../security-headers/_index.md` |
| New or changed authn/authz logic | `../web-auth/_index.md`, `../authorization/_index.md` |
| Regulated/sensitive data for the first time | `../privacy-compliance-law/_index.md` |
| New trust-boundary crossing | `../threat-modeling/_index.md` |
| Privileged operation introduced/changed | `../authorization/_index.md` |
| Secret/credential handling changes | `../secrets-management/_index.md` |
| Money/entitlements/fraud-relevant logic | `../risk-management/_index.md` |

Fill this in for a real example — even a small one — to prove the template earns its keep. Take a plausible feature: *"Add a 'export my data as CSV' button to account settings."*

- **Reachability:** Reachable by any authenticated user, for their own account only, via an existing authenticated route. No new unauthenticated surface.
- **Data:** Exports the user's own PII (name, email, order history) as a downloadable file. First time this data leaves the app as a file artifact rather than rendered HTML — new exposure surface (file could be forwarded, cached, indexed if URL is guessable).
- **Failure & abuse:** If generation fails, the request fails closed (no partial file, no silent empty export). Abuse case: a user scripting repeated export requests to scrape data faster than the UI allows, or requesting another user's export by guessing/tampering with an ID.
- **Blast radius:** The export job runs with the same per-request user auth as the rest of the account settings page — no elevated service credential. Compromise of this endpoint alone doesn't expose more than the user's own account already does.

Trigger check: "handles regulated/sensitive data" — this feature was already handling that data, but *exporting it as a portable file* is arguably a new exposure pattern. Default-to-trigger says: check the box, get a 20-minute threat-model conversation, mainly to nail down (a) the export must be scoped server-side to `request.user.id`, never a client-supplied ID, and (b) the download link must expire and not be predictable. That conversation, had at design time, is the whole ballgame — it's the difference between "secure by design" and finding an IDOR in this endpoint during a pen test eight months later.

Now compare that to a feature that actually trips several boxes: *"Add a bulk-export API so enterprise customers can pull all of their team's data via a partner integration."*

- **Reachability:** New externally-reachable API endpoint, authenticated via a long-lived API key issued per enterprise account. Reachable by any holder of that key, including third-party integration partners the customer has authorized — not just the customer's own logged-in users.
- **Data:** Exports the *entire* team's data, not a single user's — every team member's PII, activity history, and any custom fields, across the whole account. Materially larger blast footprint than any existing export path in the product.
- **Failure & abuse:** Fails closed on auth failure. Abuse case: a leaked or over-scoped API key lets an attacker exfiltrate an entire customer's dataset in one call, versus today's UI-driven exports which are rate-limited by human interaction speed. Also: no existing per-key rate limiting on this endpoint class.
- **Blast radius:** The API key is currently scoped to "full account read," reused from an older internal integration pattern — not scoped to "export only." A leaked key grants far more than bulk export.

Trigger check on this one lights up four boxes at once: new externally-reachable API, new trust-boundary crossing (third-party integration partners), handles regulated data at a new scale, and arguably a privileged operation (full-account bulk read). That's not a "check the box, have a quick chat" situation — it's exactly the case the checklist exists to catch *before* an engineer builds against the reused "full account read" key as a design assumption. The threat-model session that gets triggered here is where someone actually proposes a narrower, export-scoped key type and a rate limit, as design requirements the implementation is built against from day one — not retrofitted after a customer's key leaks and the audit shows how much it could see.

## Pitfalls

- **Turning it into a rubber stamp.** If reviewers stop reading the section and authors know it, "N/A" becomes the default answer for everything, including features that should have triggered. Fix: design-doc reviewers spot-check the trigger checklist the same way they'd spot-check a claimed test plan — "you said no new data exposure, but this endpoint returns a full user object, not a projection. Look again."
- **Making the section too heavy for small features.** If the template demands STRIDE-level detail for a feature flag rename, people will route around the whole doc, not just the section. Keep the four questions genuinely answerable in a few sentences for low-risk work — the *weight* is supposed to come from the trigger checklist, not from question 1-4 depth.
- **Trigger checklist with vague conditions.** "Security-sensitive feature" as a trigger condition is useless — nobody can self-assess against it consistently, so it never fires. Every condition on the list needs to be checkable by someone who isn't a security specialist ("does this create a new externally-reachable endpoint?" is answerable by any engineer; "is this a risk?" is not).
- **Threat-model review becomes a bottleneck with no owner.** If triggering the checklist means waiting two weeks for the one security engineer in the company, teams will learn to avoid triggering it — under-report trigger conditions to keep velocity. This is why distributed ownership (security champions embedded per team, covered in the `security champions` corpus concept) matters: the review needs a same-week SLA or the incentive to game the checklist grows.
- **Confusing "answered the four questions" with "did a threat model."** The four-question section is a *screening* tool, not a substitute for STRIDE/attack-tree analysis on genuinely risky features. If a doc's author answers all four thoughtfully but the feature clearly should have triggered a real session, thoughtful prose doesn't excuse skipping the trigger.
- **Retrofitting the checklist only onto new docs.** Existing systems with live, unreviewed trust boundaries don't get grandfathered risk-free just because their design doc predates the template. When those systems get their next substantial design doc (a redesign, a v2, a major feature addition), that's the natural point to also ask the four questions about the *existing* system, not just the delta.
- **Security section written by someone other than the feature's engineer.** If a security specialist ghost-writes the section after the fact so the box is checked, you've reconstructed security-by-review with extra steps. The value is the *author* — the person making the design tradeoffs — being forced to reason about reachability, data, failure, and blast radius themselves. A specialist's job is to review that reasoning and run the deeper session when triggered, not to supply the reasoning wholesale.
- **Trigger fires, but the design doc gets approved anyway "to not block the sprint."** The one failure mode that defeats the entire mechanism: a checked box with an empty "review scheduled" field, approved under deadline pressure with a verbal "we'll follow up." Once this happens once and nothing bad follows, it becomes the norm, and the checklist quietly reverts to failure mode 2. The enforcement has to be structural (the approval step literally checks for a filled owner/date field) not just cultural.
- **Treating the four questions as a form to complete, not a design conversation to have.** If the doc is drafted solo and the security section is filled in at the end as a formality, it misses the actual value: the questions are supposed to feed back into the design *while* it's still being decided, e.g., realizing while answering question 4 that a service holds more privilege than it needs, and changing the design in response — not just recording the answer as a known limitation.
- **Letting the trigger checklist go stale as the product changes.** A checklist written for a B2C app that later adds an enterprise/partner-integration tier (as in the bulk-export example) needs a new condition for "reachable by third-party integration partners" — the original list may not have anticipated that trust boundary existing at all. Revisit the checklist itself whenever the product crosses into a materially new deployment or customer model, the same way you'd revisit any other stale process artifact.

## Terms used

- **Design doc / ADR (Architecture Decision Record):** The artifact written before implementation that documents a proposed design and the reasoning behind it — the natural home for security requirements because it's read and approved before code exists.
- **Trust boundary:** A line across which data or control crosses between components with different levels of trust (e.g., public internet → your API, one tenant's data → another tenant's, unprivileged user → admin action). Most real vulnerabilities live at a trust boundary that nobody explicitly drew.
- **Attack surface:** Everything an attacker could potentially interact with — every reachable endpoint, input, and integration point. Design decisions either shrink or grow it; the "reachability" anchor question is asking the author to notice which.
- **Data classification:** Labeling data by sensitivity (public, internal, confidential, regulated/PII/PHI/PCI) so that handling requirements scale with actual risk instead of being uniform or absent.
- **Fail open / fail closed:** What a system does when a check it depends on breaks. Fail open means access is granted by default on failure (dangerous for auth checks); fail closed means access is denied by default (usually the safer default — see L03 on secure defaults).
- **Blast radius:** The scope of damage possible if a specific component, credential, or service is fully compromised. A core anchor question because it's the one most often skipped — people assess "can this be broken into" but not "what else breaks if it is."
- **Threat-model trigger:** A predefined condition that, when met, mandates a deeper security review (typically a STRIDE session or equivalent) rather than leaving the depth of review to individual judgment. The mechanism that makes secure-by-design scale without requiring every doc to get the same treatment.
- **STRIDE:** A threat-modeling mnemonic (Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege) used to systematically enumerate threats once a full threat-model review is triggered. Not taught in depth here — see `threat-modeling`.
- **Attack tree:** An alternative threat-modeling technique that starts from a specific attacker goal (e.g., "exfiltrate another tenant's data") and works backward through the concrete steps that would achieve it. Like STRIDE, it's a technique invoked *after* this lesson's trigger fires, not something every design doc needs to run.
- **Secure-by-design vs. secure-by-review:** Secure-by-design means security requirements shape the architecture before it's built; secure-by-review means security is checked against an already-built (or already-approved) architecture, where findings are expensive to act on. This lesson's whole purpose is moving the organization from the second posture to the first.
- **Security champion:** An engineer embedded on a product team (not a central security team) who owns triggering and running lightweight threat-model reviews for that team's docs — the distributed-ownership model that keeps triggers from bottlenecking on a single central reviewer.
- **Least privilege:** The principle that any user, service, or credential should hold only the access it needs to do its job, no more. Anchor question 4 exists specifically to surface violations of this principle before they're built (e.g., the reused "full account read" API key in the bulk-export example above).
- **Defense in depth:** Layering independent security controls so that the failure of any single one doesn't fully compromise the system. Relevant to anchor question 4 — a design that relies on exactly one control (e.g., "the API is only reachable because nobody knows the URL") has no depth and should be flagged.
- **IDOR (Insecure Direct Object Reference):** A vulnerability where an application exposes a reference to an internal object (a record ID, a file path) and fails to verify the requester is authorized to access that specific object — the exact class of bug the CSV-export example above is designed to prevent by scoping server-side to the authenticated user.

## Going deeper

- `./L01-cost-of-fix-curve.md` — the economic argument for why this lesson's mechanism (catching design flaws in the doc, not the diff) matters: the same finding is orders of magnitude cheaper here than downstream.
- `./L03-secure-by-default.md` — once a design doc states "fails closed" or "least privilege" as a requirement, this lesson covers how that requirement gets encoded as the actual default behavior in code, not just a design-doc claim.
- `./L06-testing-for-abuse-cases.md` — anchor question 3 ("what happens when this fails or gets abused") is the seed; this lesson turns that seed into actual test cases.
- `../threat-modeling/_index.md` — the full STRIDE/attack-tree technique this lesson's trigger checklist routes into. This lesson teaches *when* to invoke it, not *how*.
- `../design-docs-adrs/_index.md` — the broader design-doc/ADR discipline this lesson's template addition slots into; read this if the "Security Considerations" section is the first structured section your team's docs have ever had.
- `../risk-management/_index.md` — for teams that want to formalize the trigger checklist further, risk-management framing (likelihood × impact) is the next layer up from a fixed condition list.
- `../authorization/_index.md` — anchor question 1 (reachability) and question 4 (blast radius) both cash out in authorization design; this is where "who should be able to reach this" becomes enforceable code.
- `../privacy-compliance-law/_index.md` — anchor question 2 (data classification) intersects directly with regulatory obligations (GDPR, HIPAA, PCI-DSS) once a design doc identifies regulated data in scope.
- `./L10-secure-sdlc-program-design.md` — the org-scale view of this lesson: how a security-champions network keeps the trigger checklist from bottlenecking, and how to know if the four-question section has quietly become theater.
- `../owasp-top-10/_index.md` — a useful cross-check when answering the four questions on a web-facing feature: several trigger conditions (auth changes, injection-prone inputs, sensitive data exposure) map directly onto categories in the OWASP list.
- `../web-auth/_index.md` — the deep-dive for anchor question 1 whenever the trigger checklist fires on "new or changed authn/authz logic"; this lesson tells you *that* it needs scrutiny, that guide tells you what correct looks like.
- `../code-review/_index.md` — where the design doc's stated security requirements get checked for real, once code exists; a PR that contradicts what the Security Considerations section promised is a code-review finding, not a surprise.
