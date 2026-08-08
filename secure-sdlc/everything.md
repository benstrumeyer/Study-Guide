Secure Sdlc. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/secure-sdlc/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/secure-sdlc/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/secure-sdlc/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/secure-sdlc/high-level-lesson.md)
5. [Cost Of Fix Curve](https://github.com/benstrumeyer/Study-Guide/blob/main/secure-sdlc/lessons/L01-cost-of-fix-curve.md)
6. [Security In The Design Doc](https://github.com/benstrumeyer/Study-Guide/blob/main/secure-sdlc/lessons/L02-security-in-the-design-doc.md)
7. [Secure By Default](https://github.com/benstrumeyer/Study-Guide/blob/main/secure-sdlc/lessons/L03-secure-by-default.md)
8. [Sast Secrets Pr Checklist](https://github.com/benstrumeyer/Study-Guide/blob/main/secure-sdlc/lessons/L04-sast-secrets-pr-checklist.md)
9. [Dependency Supply Chain Hygiene](https://github.com/benstrumeyer/Study-Guide/blob/main/secure-sdlc/lessons/L05-dependency-supply-chain-hygiene.md)
10. [Testing For Abuse Cases](https://github.com/benstrumeyer/Study-Guide/blob/main/secure-sdlc/lessons/L06-testing-for-abuse-cases.md)
11. [Cicd Security Gates](https://github.com/benstrumeyer/Study-Guide/blob/main/secure-sdlc/lessons/L07-cicd-security-gates.md)
12. [Secure Deploy And Runtime](https://github.com/benstrumeyer/Study-Guide/blob/main/secure-sdlc/lessons/L08-secure-deploy-and-runtime.md)
13. [Closing The Feedback Loop](https://github.com/benstrumeyer/Study-Guide/blob/main/secure-sdlc/lessons/L09-closing-the-feedback-loop.md)
14. [Secure Sdlc Program Design](https://github.com/benstrumeyer/Study-Guide/blob/main/secure-sdlc/lessons/L10-secure-sdlc-program-design.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/secure-sdlc/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/secure-sdlc/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/secure-sdlc/dictionary.md)
18. [Design](https://github.com/benstrumeyer/Study-Guide/blob/main/secure-sdlc/_design.md)


Part 1. Index.

Secure SDLC, Shifting Security Left.

Security woven through the whole lifecycle, design, code, test, deploy, run, instead of bolted on as a pre launch audit. This guide builds the habits and artifacts that make security continuous: threat model triggers in design docs, secure defaults in code, SAST/secret scanning at merge time, dependency hygiene on every PR, CI/CD gates with real block/warn thresholds, hardened deploys, and a feedback loop where incidents rewrite the upstream model rather than just get patched once.

Map.
Rubric
Concepts
Dictionary

Lessons.
The Cost Curve, Why "We'll Pen Test Before We Ship" Fails
Security Requirements Live in the Design Doc
Secure by Default, Making the Safe Choice the Only Choice
Catching It Before It's Committed, SAST, Secrets, and the Security PR Checklist
Your Dependencies Are Part of Your Codebase
Testing for What Breaks on Purpose
The Pipeline Won't Ship What It Can't Verify, Security Gates in CI/CD
Secure by Default, Part Two, Deploy and Runtime
Closing the Loop, Incidents Rewrite the Model
Designing a Secure SDLC for an Organization


Part 2. Rubric.

Secure SDLC, Shifting Security Left: Self Assessment Rubric.

Rate yourself 1, 10 on each dimension independently, most engineers are uneven across rows. The columns are level anchors, not exact scores; pick the score inside the band that best matches your evidence.


Part 3. Concepts.

Secure SDLC, Shifting Security Left: Concepts Ladder.

A route up from "why continuous beats a final audit" to "designing the whole program." Each rung assumes the ones below it.
Shift left economics. The cost of fixing a vulnerability rises by an order of magnitude at each later phase, design, code, test, deploy, prod incident. Security as continuous discipline exists because that cost curve is real, not because "shift left" is a slogan.
Security requirements as design doc/ADR content. Every design doc should answer a short set of security questions and carry a trigger check for when a full threat model is warranted, the goal is knowing when to escalate, not mastering STRIDE itself.
Secure defaults & least privilege by default coding habits. Code should fail closed and start from the most restrictive permission by default, so security doesn't depend on every engineer remembering a checklist, this is defense in depth expressed as a code level design tenet.
Static analysis & secret scanning as a pre merge habit. SAST and secret scanners belong in the merge path, not a periodic sweep, and the real skill is triaging their output into true signal versus noise, not just running the tool.
Dependency/supply chain hygiene enforced at PR time. A dependency bump is a code change and deserves the same review time scrutiny as one, checked on every PR instead of surfaced only in a quarterly audit.
Security testing as a first class test category. Abuse case derived tests, authz bypass, injection, boundary/fuzz input, sit in the test pyramid alongside functional tests, with DAST/fuzzing and periodic pen testing filling in what unit level tests can't reach.
CI/CD security gates & policy as code. Scattered tools consolidate into a pipeline stage with explicit block vs warn thresholds and a named, accountable process for overriding a blocked gate.
Secure deployment defaults & infrastructure hardening. The same posture, least privilege, fail secure, extends past the code boundary into IAM roles, hardened base images, and secrets injected at runtime rather than baked into artifacts.
Runtime security monitoring & detection signals. Production needs security relevant logging, alerting, and SLOs of its own, because some classes of attack are only visible once the system is live and under real traffic.
The feedback loop. Incidents and near misses are the mechanism that rewrites upstream threat models, gates, and defaults, a postmortem that doesn't change an upstream artifact only fixed one instance of the problem.
Security champions & distributed ownership. The practice has to survive without one gatekeeper reviewing every PR, ownership spreads to champions embedded in teams, backed by the defaults and gates built in the earlier rungs.
Secure SDLC maturity & program design at organizational scale. Zooming all the way out: honestly scoring maturity phase by phase, picking the next investment with a cost curve justification, and knowing how to tell a real control from security theater.


Part 4. High Level Lesson.

Secure SDLC, Shifting Security Left: The Complete Ladder.

Security programs fail in a specific, predictable way: security gets treated as a checkpoint near the end of the pipeline, a pen test, an audit, a review right before ship, instead of a continuous discipline woven through design, code, test, deploy, and runtime. This lesson teaches the whole arc of the alternative: an economic argument for why "catch it early" is not a slogan, and then nine concrete practices that operationalize it, phase by phase, ending in the skill of designing and running the whole program at organizational scale.

By the end you will be able to: build a cost of fix case study that wins prioritization arguments; put security requirements into a design doc with a trigger that knows when a deeper threat model review is warranted; write code and APIs that fail toward safety by default; wire static analysis and secret scanning into the merge path and actually triage the output; treat a dependency bump as a code change; write abuse case tests that sit next to functional tests; assemble scattered tools into one accountable CI/CD gate; harden a deployment's identity, secrets, and base image and give it a runtime tripwire; close the loop so an incident rewrites the artifact that should have caught it; and, at the top, honestly score a program's maturity, decide where the next dollar of security investment buys the most, and tell a real control from theater.

How to use this lesson. Read it top to bottom once for the whole arc, then treat each Level section as a standalone reference you can return to. Each level assumes the ones below it, Level 7's gate design assumes Level 4 and 5's individual checks already exist to assemble. Ask questions aloud as you go; the worked examples (a real breach, a real IAM policy, a real postmortem) are meant to be interrogated, not just read.

The 10 Level Map.

Level 1, Shift Left Economics.

Capability: trace a real vulnerability through every SDLC phase with an actual cost delta at each point, and use it to win a funding or prioritization argument.

Concept covered: shift left economics, the cost of fix curve as a real mechanism, not a slogan.

Teaching. Every org eventually settles into a comfortable lie: "we'll catch it in the pen test." That's a single sample taken at the most expensive possible moment, the system is already built, integrated, and scheduled to ship. The same bug caught by the engineer who wrote the query, because a linter or a reviewer flagged it, costs almost nothing. The gap between those two costs, not the bug's mere existence, is the whole argument for shifting security left.

The classic numbers you'll see in training decks, a defect costs roughly 1x to fix in design, 6x in code review, 15x in system testing, 60 100x+ in production, trace back to Barry Boehm's 1970s 80s software economics work, popularized by IBM Systems Sciences Institute data and a 2002 NIST report. Treat them as illustrative of a shape, not as measured facts about your system, the methodology is decades old and thinly sourced, and a VP who fact checks a borrowed number will stop trusting your argument. What's real and durable is the underlying mechanism, which has four independent, compounding drivers:
Knowledge distance, the author has full context in working memory; the person who finds the same flaw months later has to reverse engineer intent before they can even scope the fix.
Blast radius, a design doc flaw affects a diagram; a production flaw affects live traffic, real data, and every downstream consumer that already consumed the bad output.
Coordination cost, a design fix is a conversation between two people; a production incident is a bridge call with legal, comms, and sometimes regulators, running on a clock you don't control.
Irreversibility, a code bug is fully reversible (delete it, ship a fix). A bug that already leaked a customer's data is not, the cost stops being an engineering cost and becomes a liability, a notification obligation, and a trust cost that doesn't shrink no matter how fast you patch.

This is also where security debt differs from ordinary tech debt. Tech debt is a known shortcut with a linear cost that compounds roughly proportional to how long you carry it. Security debt, an accepted risk finding, a punted threat model action item, a dependency you know is stale, behaves like an insurance liability, not a loan: it usually costs nothing extra to carry, then with some probability you can't estimate, it costs everything at once. That asymmetry is why "we'll get to it next quarter" is a far more dangerous sentence for a security finding than for a refactor.

The method (repeatable against any real vulnerability, ideally from your own incident history): pick one specific instance, not a category. Establish where it was actually caught. Walk the causal chain backward through each phase (design/threat model, secure coding/defaults, pre merge SAST/secrets/review, CI/CD gate, pre release test, runtime/production monitoring), asking at each: could this specific flaw have been visible here, and what would visible have looked like? Price the fix at each phase, hours to fix, hours to re verify, coordination overhead, and for anything at or past pre release, the irreversible costs. Draw the table; write one paragraph aimed at a specific ask (fund this gate, add this default, change this checklist line).

The worked case in the source material is the 2019 Capital One breach: an over permissioned IAM role attached to a WAF instance, combined with IMDSv1 (which hands out live credentials to anything on the box that asks), let an SSRF flaw in the WAF config leak credentials that were used to exfiltrate 106 million people's data. Caught not by Capital One but by an outside tip, four months after exploitation began. Publicly reported direct costs exceeded $270M (incident response, an $80M OCC penalty, a $190M class action settlement), against a fix that at the design phase would have cost about one engineer day to scope IAM correctly, or an IMDSv2 by default infra template protecting every future service for free. That gap, 1x at design versus 1,000x+ and largely irreversible in production, is the entire argument in one case.

Pitfalls: treating the classic multipliers as measured fact instead of illustration; cherry picking a flashy nation state style breach instead of anchoring in your own near miss history, which people actually believe applies to them; mistaking "shift left" for "shift only left", later phase backstops (pen tests, monitoring) still matter, defense in depth means every layer still runs; blaming the individual engineer instead of the missing gate; ending a case study with no concrete ask; and funding only the visible line item (pen tests are an easy, auditable invoice; IaC scanning and secure by default infra are diffuse and easy to underfund precisely because no single invoice represents them).

Prove it: build a six row cost table for one real vulnerability from your own tracker (or, for training, a well documented public breach), phase, what "caught here" would look like, estimated cost, multiplier vs. design, and end it with one paragraph naming a specific gate, default, or checklist line it justifies.

Level 2, Security in the Design Doc.

Capability: every design doc carries a security considerations section and a trigger checklist that routes genuinely risky features into a real threat model review, before approval, not after.

Concept covered: security requirements as design doc/ADR content, knowing when to escalate to a full threat model, not mastering STRIDE itself.

Teaching. Three failure modes recur here. Security by review: a security engineer gets looped in weeks before ship, reviewing a design whose data model and trust boundaries are already frozen, any finding either gets rubber stamped or logged as "known risk, ship anyway." Security by vibes: there's no review at all because nothing ever triggers one, an internal admin tool and a customer PII export feature go through the identical process. Security by checkbox: a section exists, gets filled in, but with boilerplate nobody actually thought about, worse than a missing section because it produces false confidence.

The fix is two small, permanent additions to whatever pre build artifact your team already writes (a design doc, an RFC, or even a ticket for teams without formal docs):
Four anchor questions, answered at whatever depth the feature deserves, a sentence each for a low risk change, a paragraph each for anything that touches new surface or data:
Reachability, who/what can reach this, and who should be able to?
Data, what does this touch, and what's its classification (PII/PHI/PCI/credentials/internal)?
Failure & abuse, what happens when this fails, gets abused, or gets fed bad input? Fail open or fail closed?
Blast radius, if this component is fully compromised, what else falls with it?
A trigger checklist, a fixed set of yes/no conditions (new externally reachable endpoint; new/changed authn/authz; regulated data for the first time; new trust boundary crossing; a new/changed privileged operation; changed secret/credential handling; anything touching money or fraud relevant logic). Any single "yes" mandates a threat model review before the doc is approved for build, not before ship, before approval, so the review shapes the design instead of auditing a fait accompli. Session weight scales with how many boxes fire: one moderate box might get a 20 minute chat with a security champion; two or more, or anything touching auth/tenant isolation/payments, gets a formal STRIDE or attack tree session.

This is deliberately upstream of every later lesson: a design doc that states "this endpoint must be scoped server side to the authenticated user's ID" becomes a specific authz test case in Level 6 and a specific reviewer question in Level 4's PR checklist. Without the stated requirement, downstream checks can only check for absence of known bad patterns, not presence of a stated commitment.

Worked contrast: a "download my own data as CSV" feature answers all four questions in a few sentences and trips no trigger box (reachable only by the account's own authenticated user, no new unauthenticated surface), the design time conversation still catches that the download link must be scoped server side to request.user.id and must expire. A "bulk export API for enterprise partners" lights up four trigger boxes at once (new external API, new trust boundary, regulated data at new scale, a privileged full account read), that's not a quick chat, that's the session that proposes a narrower, export scoped API key type before anyone builds against the wrong assumption.

Pitfalls: letting the section become a rubber stamp once reviewers stop reading it closely; making it heavy enough that people route around the whole doc; a trigger condition too vague to self assess ("security sensitive feature" is useless, "does this create a new externally reachable endpoint" is answerable by anyone); a threat model review with no owner and no SLA, so teams under report triggers to preserve velocity; treating "answered the four questions" as equivalent to actually doing STRIDE; grandfathering existing untriggered systems forever instead of applying the checklist at the next substantial redesign; letting a specialist ghost write the section instead of the feature's own engineer reasoning through it; approving a doc with a checked box and an empty "review scheduled" field under deadline pressure, the single failure that defeats the whole mechanism; and letting the checklist itself go stale as the product crosses into new deployment models (e.g., adding a partner integration tier nobody anticipated).

Prove it: add a "Security Considerations" section plus the trigger checklist to your team's design doc template, and fill it in for one real feature, ideally one that actually trips a trigger box, so you can show the routing mechanism working, not just the form.

Level 3, Secure by Default.

Capability: an entry point audit of a real service with at least two rewrites into secure by default form, each with a one line rationale naming which principle it restores.

Concept covered: secure defaults and least privilege by default coding habits, defense in depth expressed as a code level design tenet.

Teaching. Two equally rushed engineers can write the same feature; only one ships a hole, because the default did the remembering for them. You cannot rely on every engineer, every PR, every Friday deploy, to consciously ask "is this secure?", people are inconsistent, defaults are not. Three principles, often conflated, do the work:
Secure defaults, whatever happens when nobody configures a behavior explicitly should be the safe option (deny by default CORS, TLS on by default, a new role that starts with no privileges).
Least privilege, every actor (user, service account, API key, job) starts with the minimum access needed, granted incrementally on demonstrated need, never a broad grant "for now" that gets subtracted later, because it never gets subtracted.
Fail securely / fail closed, when a check errors, times out, or can't complete, the system denies rather than proceeds. The most common accidental violation: with no re throw and no explicit deny, the check ran, but its result was never enforced, so any exception silently grants access.

Underneath all three is defense in depth: don't let one control be the only thing standing between an attacker and the system. Trace one request through four independent layers, authentication (is there a session at all), authorization (does this user own this specific resource, not just the resource class), input validation (metacharacters, mass assignment attempts), output encoding (HTML escaping so a stored payload can't execute later). If layer 2 has a bug, layers 1, 3, and 4 don't fix it, but layer 4 might still stop a stored XSS payload from executing, that's what "different checks, not four copies of the same check" means in practice.

It matters whether a default is decided once (framework selection) or re decided every PR: "batteries included" frameworks (Django, Rails, Spring Security) ship CSRF protection and auto escaping on by default; minimal frameworks (bare Express, bare Go ) give you none of it, so a shared middleware layer has to be built once so individual routes inherit safety instead of re implementing it.

The audit workflow: inventory every entry point (HTTP routes, RPC methods, queue consumers, webhooks, cron jobs reading external data). For each, ask: if the auth/permission code were deleted, would this still respond? (Open by default is risky for anything non public.) Does it check "any authenticated user" or "this specific resource instance", the single most common real bug, broken object level authorization (BOLA/IDOR). Trace the failure path of every check: does an unhandled exception fall through to the handler, does a feature flag SDK default "unreachable" to on or off for something like enforce mfa? Rewrite the worst offenders first (largest blast radius), and push the fix into the framework or base handler, not just the one instance, a copy pasted fail open route handler propagates the same bug N times.

A worked rewrite: a handler that swallows a checkTeamMembership exception in a bare catch and falls through to returning the case anyway becomes one that resolves any check failure to false and returns on, the authorization result is now enforced, not merely computed. A service to service RPC that lets any internal caller fetch a full case record gets split into a narrow GetCaseBillingSummary (scoped fields, scoped token) and a GetCaseFull restricted to the case management service's own token, narrowing means a compromised billing service can leak amounts, not client notes. And not every fix is code: a CORS config with (reflects any origin back as allowed) becomes an explicit allowlist, a one line config change that closes a cross origin credentialed request hole a code only review would miss.

Pitfalls: "we'll tighten it later" (broad access granted at creation almost never gets narrowed without a forcing function); confusing "authenticated" with "authorized"; fail open by accident via exception swallowing; feature flags defaulting the wrong way on unreachability; one control doing all the work with no depth behind it; secure defaults silently overridden three config layers down ( "temporarily"); treating least privilege as a one time provisioning step instead of an ongoing one that needs periodic re review; over restricting until engineers build a shadow insecure system to route around the friction; trusting a client side check ("hide the delete button") as if it were a server side control; and cloning a new hire's IAM template from a senior engineer's years accumulated access instead of a minimal starting footprint.

Prove it: produce an entry point posture table for one owned service (open/closed by default, permissive/least privilege, failure behavior, verdict) with at least two entries rewritten and a rationale naming which of the three principles each rewrite restores.

Level 4, Pre Merge Detection: SAST, Secrets, and the PR Checklist.

Capability: a working pre commit and PR time secret scanner plus SAST tool on a real repo, a triage table with disposed findings, and a five item security PR checklist addendum.

Concept covered: static analysis and secret scanning as a pre merge habit, the real skill is triaging output into signal versus noise.

Teaching. Same mistake, two outcomes: a hardcoded AWS key that merges to main and gets found by a bot scanning public GitHub three weeks later versus the identical slip caught by a pre commit hook before it ever leaves the laptop. Nothing about the developer changed, only where the mistake was caught. Three distinct mechanisms do the work, and blurring them creates tooling gaps:
SAST reads source code (not running code) and pattern matches against known dangerous constructs, string concatenated SQL, eval on user input, disabled TLS validation, MD5 for password hashing. It flags patterns, not proven exploits, it doesn't know if the code is actually reachable, which is the source of noise.
Secret scanning looks for the shape of a credential (a 40 char AWS key, a private key block, a sk live prefix). It's higher precision than SAST, and it belongs at commit time specifically because a leaked secret is exploitable the moment it's pushed, reverting the commit doesn't un leak a key that already sat in.
Security focused code review is the human layer neither tool replaces, it catches business logic and trust boundary flaws, like "this authorization check compares the wrong two IDs," that are syntactically fine and semantically broken.

The wiring, concretely, in order: secret scanning locally via a pre commit hook (Gitleaks); the same scan again server side as a required PR check (because pre commit hooks are opt in, exists); SAST as a required PR check (Semgrep with a community ruleset like for speed and low false positive rate, or CodeQL for deeper semantic data flow analysis at the cost of runtime); a PR checklist addendum covering the handful of things scanners are structurally blind to (is authorization checked, not just authentication; is user input validated before use in a query/command/path; is a new dependency checked for CVEs; are secrets pulled from env/secret manager, not hardcoded; do failure paths fail closed).

Triage is the step teams skip, to their own detriment. A scanner that fires and gets ignored trains developers to dismiss without reading, worse than no scanner. Every finding gets a disposition: true positive becomes fix now; false positive becomes suppress with a reason, inline, version controlled ( + a comment explaining why), never a silent web UI dismiss that leaves no trail for the next reviewer or auditor.

Pitfalls: turning on every rule at once and drowning in day one noise (start with critical/high, get to zero, widen incrementally, five real fixes beat 500 ignored findings); scanning only on push to main instead of gating the PR, which makes it an incident detection system, not a prevention one; no suppression trail, so six months later nobody can reconstruct why a finding was dismissed; treating a clean scoped scan as proof of no leaked secrets anywhere, run a one time full history scan when first adopting the tool; skipping secret rotation because "we caught it before it merged", if it was ever ed and left the machine in any form, treat it as compromised; using SAST as a substitute for security review instead of a supplement, the most damaging bugs (broken access control, business logic) are contextually wrong, not syntactically wrong, and no pattern matcher catches them; and blocking merges on a tool with a track record of false positives with no fast override path, which teaches developers to disable the check or force merge instead.

Prove it: wire a secret scanner and a SAST tool into a real repo (pre commit and/or required PR check); run them against real code and produce a triage table of actual findings with disposition and action; commit a PR template addendum with the five item checklist; verify the check is marked as a required status check, not just a check that runs and gets merged past anyway.

Level 5, Dependency and Supply Chain Hygiene.

Capability: a working PR time SCA gate on a real repo, proof it blocks a deliberately introduced CVE, and a written, checked in block vs warn policy.

Concept covered: dependency/supply chain hygiene enforced at PR time, not surfaced only in a quarterly audit.

Teaching. A package.json diff is a code diff. A typical mid size service has 30,000 lines of first party code and 300,000+ lines of node modules, nobody on the team wrote or read that code, yet it runs with the same database credentials, filesystem access, and network egress as the code they did write. Gating your own diffs on tests and review while letting the lockfile change sail through is a security process with a hole shaped exactly like.

Three distinct risks get lumped together as "dependency security," and conflating them causes teams to either over block (and get bypassed) or under block (and get owned):
Known CVEs in code you already depend on, the risk landscape shifted under a pin you set two years ago. Caught by, Trivy, Dependabot, Snyk diffing your tree against a vulnerability database.
Newly introduced risk at PR time, someone adds or bumps a dependency today; that's a change event, and change events are exactly what review exists to gate. Most teams have a nightly scan of main but nothing stops a vulnerable package from merging today and being caught next Tuesday.
Supply chain compromise, not a bug in the package, malice injected into it: typosquatting, maintainer account takeover, a malicious postinstall hook, a poisoned upstream build (this is what, 2024, was, and what, 2018, was, a maintainer handoff to a stranger who added Bitcoin key stealing code). CVE scanners are mostly useless here because there's no CVE yet.

Version pinning discipline underlies all three: an unpinned caret range  can pull a compromised patch release with zero PR; a committed lockfile with integrity hashes protects against drift and CDN tampering. The practical rule, lockfiles are not optional, and lockfile diffs get reviewed like code diffs, including six unrelated transitive packages moving in a PR that only touched one direct dependency.

Triaging a real CVE isn't a severity lookup, it's a sequence: is the vulnerable code path actually reachable by how you call the library (a HIGH severity axios cookie leak issue matters only if you follow redirects with cookies attached)? Is a fix available (fix exists + plausible exposure + direct dependency becomes block, bump)? If no fix exists, does the finding degrade to a documented mitigation, not a silent exception? Is it transitive three levels deep with no reachable path, degrade to warn with ticket and SLA rather than blocking on something you can't fix yourself.

A workable policy table: new CRITICAL/HIGH with a fix available becomes block; CRITICAL/HIGH, no fix, directly used becomes block, require mitigation or an alternate package; CRITICAL/HIGH, deeply transitive, no reachable path becomes warn, ticketed; MEDIUM/LOW becomes warn only; any new dependency addition becomes require a one line reviewer sign off on why/license/maintenance signal, not auto block; lockfile only transitive drift becomes flag for review, don't auto block. Exceptions live in a checked in suppression file (/) with a reason, an approver, and an expiry ≤ 90 days, never a dashboard toggle nobody else can see.

Beyond CVE scanning, install time scripts are their own risk category: run CI installs with scripts disabled  and allowlist the few packages that genuinely need a native build step, this closes the gap CVE databases structurally can't see, because there's no CVE for "this package's install script phoned home" until someone's already been hit.

Pitfalls: alert fatigue from blocking on every LOW severity finding, training the team to click through everything including the CRITICALs; scanning main only, catching things after the fact; auto merge configured for bot PRs with the SCA check silently not wired as required for bot authors; confusing "no CVE found" with "safe" (a brand new malicious package won't have one yet); pinning everything forever, running a two year old vulnerable version deliberately because updating feels risky; treating "warn" as a dead end with no destination (dashboard, weekly triage, ticket); waving through dev/build dependencies as lower risk when their postinstall scripts run in CI with deploy secret access; bundling license violation flags in with CVE flags and letting one bury the other; and covering one manifest while a second language's manifest two directories over sits silently uncovered, walk the actual repo tree, don't assume one manifest because there's one primary language.

Prove it: wire an SCA tool as a required CI check; deliberately introduce a known CVE dependency on a throwaway branch and capture the red status check as proof the gate blocks; write and check in a block vs warn policy doc naming scope, block conditions, warn conditions, exception mechanism, and owner.

Level 6, Testing for Abuse Cases.

Capability: abuse cases translated into concrete, automated tests placed at the cheapest layer that can catch them, with fuzzing/DAST and a scoped human pen test filling the remaining gaps.

Concept covered: security testing as a first class test category, sitting in the test pyramid alongside functional tests.

Teaching. Every feature gets tested against its use cases before shipping. Almost nobody tests the mirror image: does login fail closed without leaking whether the account exists; does the export refuse someone else's ID if you edit the URL; can a submitter approve their own expense report by replaying a request with a different role claim? Those are abuse cases, the adversarial mirror of a use case, and deferring all of that testing to an annual pen test works about as well as deferring all functional testing to one manual QA pass a year.

A functional test asks: given valid input from a legitimate actor, is the output correct? It's written straight from the spec. A security test asks: given input crafted by someone who read the same spec and wants to break its guarantees, does the system refuse safely? It has to be derived from the threat model (Level 2's design doc work), not the acceptance criteria, nobody puts "reject a JWT signed with " in a user story. This is why "95% test coverage" and "no idea if this is exploitable" comfortably coexist: coverage counts lines executed, not adversarial inputs attempted.

Three techniques do this work at different points in the pyramid: abuse case tests (unit/integration, deterministic, asserting a negative outcome like "user B cannot fetch user A's invoice"), fuzzing (throwing thousands of generated/mutated inputs at a parser to find crashes and boundary bugs a human wouldn't think to write), and DAST (an automated scanner probing the running app from the outside, no source access, just HTTP, finding what only exists at runtime: missing headers, verbose errors, exposed routes). None replaces a human pen tester, who's still needed for chaining unrelated small issues into a real exploit, that lateral, creative reasoning is what you still pay for.

A checklist of abuse case categories to seed test derivation: authz bypass, vertical (call an endpoint with a lower privilege token) and horizontal/IDOR (call it with a valid token for the wrong object); injection (SQL, HTML/JS, shell, template metacharacters in every free text field); boundary/business logic (negative amounts, zero length required strings); fuzz/malformed input (truncated files, deeply nested JSON); rate/volume abuse (10,000 password reset requests in a minute).

The workflow: pull abuse cases from the design doc's threat model rather than inventing them fresh; translate each mechanically, "attacker does X to achieve Y" becomes "perform X, assert Y did not happen, assert the correct failure shape (403, not 500 with a stack trace)"; place each test at the cheapest layer that can actually catch it (a unit test failing in 40ms beats a DAST scan failing in staging six hours later); automate what's automatable, checklist what resists automation (a race condition in a payment webhook), with an owner and a tracked backlog item, treating "still manual after two quarters" as a smell; wire automated tests into CI as a gate, not a report, authz/injection tests block like any functional test, DAST/fuzzing start in warn mode and graduate once trustworthy; scope the human pen test around what automation doesn't cover, new high risk surfaces, business logic chains, and a verification pass on last report's fixes, cadence following risk rather than the calendar; and give abuse case tests their own isolated fixtures, not a second row sharing a foreign key with the happy path seed data, which quietly hides IDOR bugs.

Keep a visible trace from abuse case to test in the design doc's threat model table ("test: ✅ test submitter cannot approve own report" or "test: ❌ tracked in JIRA 1234"), without it, coverage silently rots as a threat model lists eight abuse cases at design time and three get quietly forgotten.

Pitfalls: pen test theater, where findings get a ticket each and nobody can say six months later which were actually fixed (fix: every fixed finding becomes a regression test, so "did we fix it" is answered by CI, not memory); testing only what's allowed and never its inverse, for every "X can do Y" test, ask who else hits this code path and assert they're denied; DAST run once against stale staging right before release; fuzzing that silently catches an exception and reports green, laundering crashes into "pass"; security tests treated as a separate, lower priority suite that gets skipped under deadline pressure; confusing "we fuzz" with "we abuse case test" (a fuzzer has no concept that expense reports shouldn't approve themselves); handing a pen tester the whole app with no scoping brief, burning the engagement re finding what CI already covers nightly; sharing fixtures between abuse case and happy path tests; DAST scanning a staging environment whose security config doesn't mirror production, producing both false positives and dangerous false negatives; skipping rate/volume abuse because "it isn't a vulnerability" in any single request; and asserting only instead of the specific expected status plus body leak checks, letting a 500 with stack trace pass as "handled."

Prove it: for one real feature, pull its threat model's abuse cases, write the corresponding tests placed at the right pyramid layer, wire the automatable ones into CI as blocking, and file the rest as a tracked manual checklist with an owner.

Level 7, CI/CD Security Gates and Policy as Code.

Capability: every individual security check assembled into one or two named, required CI/CD gates, with policy as code thresholds and a named, accountable exception process.

Concept covered: CI/CD security gates and policy as code, scattered tools consolidate into a pipeline stage with explicit block vs warn thresholds and an owner.

Teaching. By Level 6, a real team has accumulated Gitleaks, Semgrep, Trivy, and some abuse case tests, each wired in separately, by a different person, at a different time, reporting to a different place (a PR comment, a check that isn't marked required, a nightly email nobody opens). Ask the team: "if I open a PR with a hardcoded key, a SQLi pattern, and a Terraform rule opening port 22 to the world, will it merge?", most can't answer confidently, and that uncertainty is what this level removes.

Three structural problems accumulate without gate design: inconsistent severity bars, Semgrep's "ERROR," Trivy's "CRITICAL," and Checkov's "HIGH" are not the same bar just because they sound similar; a naive "block on anything high" enforces four uncoordinated vendor policies at once. No single decision point, if four tools report to four places, "is this PR secure enough to merge" has no one answer. No accountable override path, a gate that can never be overridden gets bypassed via an admin force merge with no record; a gate anyone can always override isn't a gate.

A security gate is one CI job that depends on every individual check, evaluates their combined output against a versioned policy file, and emits a single required status. Policy as code is that policy living in a reviewable, diffable repo file instead of scattered dashboard settings. Break the build thresholds are the policy's content, and they need three tiers, not two, block, warn, and inform, because "block everything" trains people to route around the gate and "warn everything" enforces nothing. A brand new check (a fresh DAST integration, a freshly tuned IaC ruleset) should launch on probation in warn mode, prove its signal to noise ratio over weeks, then graduate to blocking.

IaC scanning is the one genuinely new check type this level introduces (Checkov, tfsec, Terrascan for Terraform/CloudFormation; kube score for Kubernetes), it applies SAST's exact logic to infrastructure declarations instead of application source, catching a security group open to, an unencrypted S3 bucket, or a wildcard IAM policy before ever runs.

The workflow: inventory every existing check, wherever it lives, and record whether it's actually a required status check or merely informational, this alone often surfaces a check everyone believed was blocking that never was. Assign each check a pipeline stage: source level checks (secrets, SAST, SCA, abuse case tests, static IaC linting) belong at PR time; artifact level checks (image scanning) after build, before deploy; runtime checks (DAST) against staging, after deploy but before promoting to prod. Set thresholds using reachability and fix availability reasoning, not the raw severity label a vendor assigns. Write thresholds as one versioned policy file. Build the aggregation job that reads every check's output and emits pass/warn/block. Name the gate owner and design the exception path before the first real disagreement, not during it. Typically two gates suffice, a merge gate (source level, PR time) and a release gate (artifact/infra level, pre deploy), because every check attaches to the earliest gate that can actually see it. Instrument the gate itself: override rate, mean time to fix a blocked finding, fire rate per check, expired but unresolved exceptions.

The exception mechanism mirrors Level 4/5's suppression pattern, generalized: a checked in entry with a reason, an approver, a ticket, and an expiry, enforced mechanically via CODEOWNERS so the file literally cannot merge without the named owner's approval, even a fast tracked exception during an incident still leaves a record; an admin force merge remains technically possible but is logged distinctly from a normal merge and reviewed monthly.

Pitfalls: bolting the gate onto the end of the pipeline "to be safe" instead of positioning each check by where it can first run, so a PR time catchable typo secret gets caught only after a full image build; one monolithic gate trying to run image scanning (which needs a built image) at PR time; severity thresholds copy pasted from vendor docs instead of traced to an observed false positive rate; no gate owner, so security becomes either an overloaded bottleneck or an ignored advisory; exceptions granted verbally in a comment thread with no record; an expiry field that exists in YAML but nothing actually enforces; turning every check to block on day one, compounding Level 4/5's individual alert fatigue failure across five tools at once; flaky checks (especially DAST) blocking unrelated merges instead of being quarantined to warn until reliable; nobody watching the gate's own health metrics as override rate creeps up; and IaC scanning treated as optional because "Terraform isn't really code", the single most common gap in an otherwise well built gate.

Prove it: inventory your real checks, assign each to a merge or release gate, write the policy as code file with block/warn/probation tiers, wire a CODEOWNERS enforced exception file, and prove it on a real PR that deliberately reintroduces a known CVE and an over permissive Terraform rule, capture the red required status check as evidence.

Level 8, Secure Deployment and Runtime Hardening.

Capability: a hardened deployment (pinned/minimal base image, least privilege identity, runtime injected secrets) for one real service, plus one defined production security signal with alert routing.

Concepts covered: secure deployment defaults and infrastructure hardening; runtime security monitoring and detection signals, the same posture (least privilege, fail secure) extended past the code boundary, plus the recognition that some attacks are only visible once the system is live.

Teaching. A perfectly reviewed, SAST clean, gate passed PR can still ship a vulnerability, because the deployment introduced it: the container ran as root, the IAM role could read every bucket in the account, the database password was a build ARG baked into a public image layer, and nobody was watching the logs so the breach ran for eleven months. Two named failure modes recur across real breach postmortems: over privileged blast radius (the compromise was small but the identity it ran under could reach everything) and silent compromise (detectable, but nothing was watching). Neither is a code defect, both are deploy/runtime defaults that were never set.

Four questions frame the work, each answered the same way as Level 3: explicit, minimal, and enforced by the platform, not by discipline:

Harden the base image. Pin by digest, not tag (, a tag can be repointed, a digest can't). Prefer minimal/distroless images, fewer packages means fewer CVEs and less attack surface if someone does get a shell. Scan the built image in the same CI stage as SAST/SCA, same block/warn logic, pointed at the artifact instead of the source tree. Use multi stage builds so the compiler/package manager toolchain never ships in the production image. Pin OS packages too, or accept the scan (not the pin) is your real control for that layer.

Run as least privilege identity, at both the container and infra layer. Container: a non root USER, all Linux capabilities dropped and only genuinely needed ones added back. Infra: an IAM role scoped to the exact resources and actions the code's actual SDK calls use, not on, derived by reading the code, not by copying a broader sibling policy and hoping to prune it later. No workload should be able to escalate its own privileges ( unless that's the literal job). Every service gets its own identity, sharing one broad role across ten microservices means compromising the least important one grants access equal to the most important.

Inject secrets at runtime; never bake them into the image. Secrets come from a secrets manager (Vault, AWS/GCP Secrets Manager) authenticated to via the workload's own IAM identity, fetched at startup and held only in memory. ARG and ENV in a Dockerfile are both wrong, ARG values persist in image history ( reveals them), ENV values are visible to anything with or process list access on the running container. Rotation becomes free once this is right: rotate in the manager, the workload picks it up on next fetch/restart.

Define what "wrong" looks like at runtime, and route it to a human. Pick a small number of genuinely security relevant signals, not "CPU is high" but "this service account just called an API it's never called before," "five failed auth attempts from one IP in ten seconds." Log the security relevant fields at the source, you cannot alert on data you never captured. Set at least one security SLO (e.g., mean time to detect an anomalous auth pattern under 15 minutes). Calibrate severity to routing deliberately, critical pages on call immediately with possible auto isolation, low goes to a ticket queue with no page, because a signal that always pages regardless of severity trains the rotation to snooze it.

Pitfalls: "we'll harden it after launch", the unhardened version ships, gets traffic, and becomes the thing nobody wants to touch because it's working; scanning the image but not gating on the scan, which is theater; broad IAM "to unblock the sprint" that never gets revisited without a forcing function (time box it explicitly, with a date); secrets in ENV instead of ARG thinking that's meaningfully safer, it isn't, only runtime injection is right; rotating in the manager but never verifying the workload actually picks up the new value, which is worse than no rotation because nobody's watching for silent failure; alert fatigue from over broad signals drowning the one real one; a dashboard panel with no owner and no page, which is decoration, not detection; treating base image CVEs as "not our code," the same supply chain blind spot from Level 5 one layer deeper; root by default because overriding is "only one line" that never gets written; one shared IAM identity across many services "for simplicity"; copy pasting a sibling service's policy instead of deriving this one's from its actual calls; and no test for the negative case, verifying the scoped policy allows what it should while never verifying it denies what it shouldn't, the fail open blind spot from Level 3 relocated to a cloud policy.

Prove it: produce a before/after Dockerfile diff (digest pinned, non root, no baked secret), a before/after IAM policy scoped to actual SDK calls, the secrets wiring config showing plaintext never touches the image or a checked in manifest, and one production security signal spec (detection logic, severity, routing destination, SLO), then verify each piece: grep image layers for the secret, attempt an out of scope action and confirm denial, kill and restart the workload to confirm clean re authentication, and trigger the signal in non prod to confirm it actually routes.

Level 9, Closing the Feedback Loop.

Capability: for a real incident or near miss, a backward trace through every SDLC phase to the earliest artifact that should have caught it, with named, dated action items and a replay that proves the fix actually closes the loop.

Concept covered: the feedback loop, incidents and near misses are the mechanism that rewrites upstream threat models, gates, and defaults.

Teaching. A postmortem that doesn't touch anything upstream of the code that broke is an apology with a timeline attached, there's a doc, there are action items, someone presented at the all hands, but if nothing about how the next engineer builds the next feature changed, the org paid the full cost of the incident and bought nothing with it. The question that pays for the postmortem isn't "how do we fix this instance" (the cheap part, rotate the secret, patch the dependency) but: which artifact, if it had existed or fired correctly, would have made this instance impossible, and did we go edit it? Think of it like a factory recall: you don't just replace the failed part, you fix the die that stamps it, or the next batch fails the same way. The "die" here is every artifact built in Levels 1, 8: the design doc template, the PR checklist, the SAST ruleset, the dependency gate, the CI policy, the deploy default, the alert threshold.

Incidents vs. near misses, both are signal, and near misses are the cheaper kind. A confirmed incident is unauthorized access, action, or exposure with real impact. A near miss is the identical causal chain, caught before impact, by luck, by a secondary control, by self report. Teams that only postmortem confirmed incidents learn at a fraction of the rate of teams that also postmortem near misses, because a near miss is the same root cause delivered without the breach notification cost. This only works under blameless postmortems, the moment reporting a near miss gets someone individually blamed, near miss reporting drops to zero and the loop starves itself of its cheapest input. Severity (Sev1, Sev3, plus near miss) changes who's notified and the postmortem SLA, it should never change whether a backward trace happens.

Root cause past the human error stop sign. Run 5 whys, but don't stop at "the engineer forgot" or "the reviewer missed it", that's a description of the outcome, not a cause. Keep asking until you land on a system fact: "the PR checklist had no question that would have surfaced this." If your root cause is a person, ask one more "why."

Backward trace across the phase gates. Build a table, Phase Control present? Fired? Actioned? Verdict, walking design doc becomes secure defaults becomes PR checklist/SAST/secrets becomes dependency hygiene becomes security testing becomes CI/CD gate becomes deploy/runtime hardening becomes runtime monitoring. This is mechanical on purpose: it forces you to check phases you'd otherwise skip as "obviously not where the bug was." Watch for the trap of conflating "control fired but was overridden through a legitimate exception" with "control never existed", the former means the exception process itself needs review, the latter means you're building the control for the first time; treating them the same produces the wrong action item. The earliest phase where the answer is "no", the "leftmost feasible fix", gets the primary systemic action item, but note every other "no" too; a single incident commonly reveals gaps at three or four phases at once.

A postmortem owes you both a patch and a closed loop, and they are not the same deliverable: a patch fixes this instance; a closed loop names a specific artifact that changed, prevents the next ten instances of the same class, and survives the original engineer leaving. "We rotated the key" is a patch. Write action items that name the file and the diff, "improve dependency review" is not an action item, "add to in pipeline.yml" is. Split patch items (same day) from systemic items (a sprint or two, with a real date, "someday" is a wish). Verify before closing: tabletop or replay the original causal chain against the new control, if you added a PR checklist question, replay the actual PR that shipped the bug and confirm a reviewer following the new checklist would have caught it.

The worked example traces a cross tenant invoice IDOR back through eight phases, finding "no" at the design doc trigger (Phase 1, the fix for future features) and the PR checklist (Phase 3, the cheapest immediate catch for this bug), with a CI gate (Phase 6) upgrading the checklist item from "a reviewer might catch it" to "the pipeline will not merge without it." A contrasting near miss example, a staging key caught pre push by the secret scanner, shows the trace still finding two real gaps even when the control worked as designed: the key's own scope was broader than it needed to be, and this was the third occurrence of this exact shape in two months with nobody noticing because near misses were never aggregated anywhere.

Pitfalls: postmortem theater, the doc gets written, action items get listed, and 90 days later the artifact is byte for byte unchanged; patch only closure, where the same root cause resurfaces under a different CVE number weeks later; blame killing the near miss signal; vague action items ("improve security awareness") that evaporate by next sprint; no owner and no date, which makes an action item a wish; fixing only the leaf (the CI gate) and skipping the root (the design doc template), or the reverse, do both, and grade the postmortem on whether it did; stopping the 5 whys at the first human shaped answer; no recurrence tracking, so twenty well written postmortems can't tell you if the failure class is actually declining; grading urgency by blast radius instead of by the size of the systemic gap revealed; assuming the fix is always upstream when sometimes the real gap is one layer below the code (an overprivileged credential); treating "the control fired" as "we're done," ignoring what else the trace surfaced; one and done postmortems with no re check as gates regress silently months later; and orphaned action items scattered across free text docs with no consistent, queryable shape.

Prove it: for a real incident or near miss, write the timeline, root cause it past the human error stop sign, build the eight phase backward trace table, name artifact level (not intention level) action items with owners and dates split patch vs systemic, and verify closure by replaying the original causal chain against the new control before marking it closed.

Level 10, Program Design at Organizational Scale.

Capability: an honest, phase by phase maturity snapshot, a leverage vs cost argument for the next investment, an ownership model with named champions and protected time, outcome metrics, and a theater detection test that's actually run.

Concepts covered: security champions and distributed ownership, the practice surviving without one gatekeeper; and secure SDLC maturity and program design at organizational scale, honestly scoring maturity, picking the next investment with a cost curve justification, and telling a real control from theater.

Teaching. Levels 1, 9 each hand you a lever, better requirements, a scanner, a gate, a hardened deploy, a closed loop. None of them tells you which lever to pull this quarter with the headcount you actually have. That's a different job: portfolio management for security investment. You get a maturity snapshot that's mediocre everywhere, a backlog of good intentions, and leadership wanting "are we secure" answered in a sentence.

Three moving parts fight each other, and program design is managing the fight. Coverage vs. depth vs. speed, broad and shallow (a policy emailed to everyone) is the path of least resistance and produces exactly the theater this level exists to catch; real programs are a deliberate, visible portfolio allocation. Centralized control vs. distributed ownership, past roughly one security engineer per 20 30 developers, centralized review math stops working, and judgment has to push out to the teams that own the code while a small center keeps enough visibility to catch systemic drift, this is what a security champions program is trying to solve. Maturity is not a single number, "we're at level 3 of 5" is a marketing sentence; real programs are uneven by phase (excellent CI/CD gates, terrible runtime monitoring, because a pen test scared everyone into fixing the pipeline two years ago and nobody's revisited operations since).

A champions program only works with four concrete things, not a title: explicit protected time (10% of sprint capacity, defended by the champion's manager, not squeezed in around feature work); a narrow, named scope ("champion for dependency hygiene in the payments team's services," not a diffuse "security champion"); a two way feedback channel to the center that actually changes gates in response to reported friction; and visible standing (promotion packet credit, a recurring show and tell) that makes it a credential, not a chore. The common failure mode: five champions recruited at one enthusiastic kickoff, three change teams within six months, the two remaining never use the feedback channel because the one time they did it sat unanswered for five weeks, and the program still reports "5 champions" on the dashboard. Alive on paper, dead in practice.

Step 1, score each phase honestly, independently, on a 0 4 scale (0 = doesn't exist; 1 = exists on paper, inconsistent; 2 = tooling runs but output is ignored; 3 = enforced with real consequences and an exception process; 4 = enforced everywhere, self improving via the Level 9 feedback loop, champion operable) against the five phases this guide built toward: design/requirements, implementation/code, testing, CI/CD delivery, deploy/runtime. Score with people from at least two teams, not just security, self grading by the people who built the thing is the most common source of an inflated snapshot. If two teams disagree on a score, write the lower number and record the disagreement, a hidden two tier reality (golden path service scored 3, legacy or contractor built service actually at 1) is worse than an honest split.

Step 2, find where the next dollar buys the most, the same cost curve logic as Level 1 applied to program investment: leverage (does raising this phase prevent whole classes of bugs from reaching later, more expensive phases, design/implementation investment has the highest leverage), cost to raise one level (an engineering hours problem is cheap; an organizational change problem, getting a dozen team leads to agree, costs 5 10x more calendar time), and current pain (is this phase's weakness causing real incidents or is it theoretical). Plot leverage vs. cost; invest in the upper left, not the phase that's most embarrassing on a slide, post incident, the instinct is to over invest in whatever the incident touched even if that phase is already strong and the marginal dollar has more leverage elsewhere.

Step 3, design the ownership model for the phase you're investing in, using the four champions requirements above. Step 4, pick 2 4 metrics that measure outcome, not activity. The single most damaging habit is measuring activity and reporting it as outcome: " of SAST scans run" proves the CI job works, not that anyone reads the output, the real metric is mean time to triage a finding. "100% of services have a threat model" says nothing about currency, the real metric is percent updated within the last two major releases. "0 critical vulns in production" may just mean scanner coverage is the gap, the real metric is escaped defect rate, security bugs found in production divided by total found across all phases, which should trend down as shift left works. Prefer metrics with an external or cross team definition, since a metric the security team both defines and reports on can be gamed by quietly redefining "critical."

Step 5, build one theater detection test and run it before trusting the dashboard. Security theater at the control level is a SAST tool nobody reads; at the program level it's five green checkmarks on a slide everyone in the room privately doubts. Tests that work well in an afternoon: the "kill a real PR" test (push a PR with a known real, moderate issue through the normal flow, does the gate actually catch it, or does deadline pressure wave it through); the "ask five engineers" test (pull five engineers outside security and ask what fires if they commit an AWS key, fewer than 4 of 5 correct means the control exists on paper, not in working knowledge); the "champion silence" test (has any champion raised friction in 60 days, total silence usually means the feedback channel is dead, not that everything's smooth); the "exception pile" test (are exceptions routine, generic, rubber stamped, and non expiring, the gate has become a formality). Run one before finalizing the Step 1 snapshot; if it contradicts your scores, lower the score and say so, a memo that admits a downgrade after looking is more credible than one that doesn't mention having looked.

The deliverable is a 1 2 page secure SDLC program memo a VP will actually read: the honest phase by phase snapshot with evidence (not a single averaged number, averaging hides that testing is at 0 while CI/CD is at 4); the next investment with a leverage/cost/pain argument and a cost curve justification; the ownership model with named champions, protected time, and feedback SLA; 2 4 real metrics with current values and targets; the theater detection test result, including where it disciplined a score downward; and a next review date, because a program design with no re evaluation date quietly calcifies into policy. It's also worth loosely sketching the next two or three moves after this one, so the current ask reads as a step in a sequence rather than an isolated request.

Pitfalls: averaging five phase scores into one comforting number that leadership anchors on, stopping them from asking about the weak phase; naming a champion with no time budget, the single most common cause of champions programs dying quietly; investing wherever the incident just happened rather than where the leverage/cost table actually points, both mattering but answering different questions; treating champions as a substitute for the center rather than a complement, letting every team invent its own bar; picking metrics your own team unaudited defines; running the theater detection test once at launch and never again, which becomes its own theater; confusing "we wrote a policy" with "we changed a phase's maturity level", a policy with no enforcement and no owner is level 1 no matter how thorough the prose; scoring your own phase, a structural conflict of interest even with the best intentions; building a champions program before there's a floor practice everyone can execute on; letting the loudest recent near miss set the whole quarter's budget, overriding the framework; and writing the memo in control names and CVE counts a VP can't restate in their own words.

Prove it: write the program memo, evidenced maturity vector, a leverage/cost justified next investment, a named ownership model with real people and protected time, 2 4 outcome metrics with real current values, and a theater detection test you actually ran, including any score it disciplined downward.

Glossary.

Abuse case, a scenario describing how a feature could be misused or attacked, the security testing counterpart to a use case; source material for authz bypass, injection, and boundary/fuzz test cases.

Break the build threshold, the severity or count level at which a CI/CD security check fails the build outright rather than warning; setting it deliberately is what separates a real gate from noise.

Cost of fix curve, the pattern that a vulnerability costs roughly an order of magnitude more to fix at each later SDLC phase; the economic argument underpinning shift left.

DAST (dynamic application security testing), security testing that probes a running application from the outside with real requests; complements SAST, which reads source without executing it.

Defense in depth, layering multiple independent security controls so that no single failure exposes the whole system.

Exception process (gate override), the defined, accountable path for shipping past a failed security gate: who approves, what's recorded, how long it's valid.

Fail securely / fail closed, defaulting to denying access rather than granting it when something goes wrong; the opposite, failing open, turns bugs into security holes.

Hardened base image, a container/VM base stripped of unnecessary packages, patched, and configured securely before app code is added.

IaC scanning (infrastructure as code scanning), static analysis of infrastructure definitions (Terraform, CloudFormation, Kubernetes manifests) to catch misconfigurations before they're applied.

Least privilege, granting only the access needed to do the job, nothing more; the design tenet behind secure defaults.

Policy as code, expressing security/compliance rules as versioned, testable code rather than a wiki page or someone's memory.

Reachability (finding triage), whether a flagged vulnerability is actually exploitable given how the code is used; the main tool for separating true signal from scanner noise.

SAST (static application security testing), scanning source code without running it for known vulnerable patterns.

SCA (software composition analysis), scanning a dependency tree against known vulnerability databases.

Secret scanning, automated detection of credentials accidentally committed to source, run at commit or PR time.

Secure default, a configuration or behavior chosen so the safe option happens automatically without the engineer opting in.

Secure SDLC maturity model, a framework for honestly scoring how far a secure SDLC practice has progressed across each lifecycle phase, to identify the weakest phase and justify where to invest next.

Security champion, an engineer embedded in a regular product team who carries extra security context and ownership for that team's code, spreading practice without a central gatekeeper reviewing everything.

Security debt, accumulated, unaddressed security risk that compounds and gets more expensive to pay down the longer it sits, behaving like an insurance liability rather than linear interest tech debt.

Security gate (block vs. warn), a CI/CD checkpoint where a check either fails the build (block) or reports without stopping it (warn); which category a check belongs in is a policy decision, not a tooling default.

Security signal / security SLO, a defined, monitored production metric or log pattern indicating a security relevant event, with an explicit target and alert routing, the runtime equivalent of an availability SLO.

Security theater, a control, gate, or review that looks like it's protecting something but isn't reducing risk; detected by checking whether it has ever actually caught or blocked anything real.

Shift left, moving security activities earlier in the SDLC, toward design and code, instead of concentrating them at the end as a pre release audit.

Threat model trigger, a defined condition (new external endpoint, new data classification, new trust boundary) signaling a feature needs a full threat model review, so threat modeling happens selectively and predictably.

IDOR / BOLA (Insecure Direct Object Reference / Broken Object Level Authorization), an authorization bug where a client supplied identifier is trusted without verifying the caller is authorized for that specific object.

Blast radius, the scope of resources, data, and downstream dependents affected by a flaw or a compromised credential.

SBOM (Software Bill of Materials), a machine readable manifest listing every component in a piece of software; increasingly a compliance requirement.

Provenance / attestation, cryptographic proof of where a build artifact came from and what process produced it.

Escaped defect rate, the proportion of security defects found in production versus total found across all phases; a falling rate is the clearest sign a program is genuinely shifting left.

Vanity metric, a measurement that's easy to produce and looks favorable but doesn't correlate with actual outcome.

Maturity vector, reporting a program's status as independent per phase scores rather than one averaged number, so a weak phase can't hide behind a strong one.


Part 5. Cost Of Fix Curve.

L01, The Cost Curve, Why "We'll Pen Test Before We Ship" Fails.

Intuition.

Every org with a security program eventually settles into the same comfortable lie: "we'll catch it in the pen test." Security becomes a checkpoint near the end of the pipeline, a scheduled event, a vendor engagement, a PDF report that lands two weeks before launch. Everyone breathes easier because someone is going to look for holes before this ships.

The problem isn't that pen testing is bad. It's that a pen test is a single sample taken at the most expensive possible moment to find a defect, against a system that's already fully built, already integrated, already scheduled to ship. A pen tester finding a SQL injection three days before launch doesn't just cost the hours to patch the query, it costs the scramble to re test, the delay to the release train, the argument with the product owner about slipping the date, and the quiet acceptance of risk that happens when nobody wants to slip the date twice.

Now compare that to the same bug caught by the engineer who wrote the query, because their editor flagged it, or by a reviewer who asked "is this parameterized?" in a PR comment. Same bug. Wildly different cost. That gap, not the existence of the bug, the gap, is the entire argument for shifting security left.

This lesson isn't about teaching you to find bugs earlier through cleverness. It's about giving you a number. A concrete, defensible, cost based argument you can put in front of a VP of Engineering who thinks security is a line item in Q4's budget. The technique: take one real vulnerability, trace it backward through every phase of the SDLC where it could have been caught, and price out the fix at each point. The curve you draw is the argument. Nobody needs to be persuaded by a slogan when they can see the dollar figure double, then double again, then explode by three orders of magnitude in the final phase.

What's actually happening.

The classic version of this argument goes back to Barry Boehm's software economics research in the 1970s 80s, popularized later by IBM Systems Sciences Institute data and a 2002 NIST report: a defect found in design costs roughly 1x to fix, in code review or unit test roughly 6 ish x, in system/acceptance testing roughly 15x, and in production 60 100x or more. You'll see these exact multipliers, 1/6.5/15/100, cited constantly in security training decks. Treat them as illustrative, not as measured facts about your system (more on this in Pitfalls). What's real and durable is the mechanism that produces the curve, and that mechanism has four independent drivers that all compound in the same direction:

Knowledge distance. The person who writes the flawed line of code has the entire context in working memory: why this endpoint exists, what the auth model assumes, what the caller expects. The person who finds the same flaw six months later in a pen test has none of that. They have to reverse engineer intent before they can even scope the fix. Every phase you move right, the average distance between "wrote it" and "fixes it" grows, and re acquiring context is not free.

Blast radius. A flaw in a design doc affects a diagram. A flaw in a merged PR affects one service. A flaw caught in pre release testing affects a release that other teams are already depending on and integrating against. A flaw caught in production affects live traffic, real user data, and every downstream system that has already consumed the output. The thing you're touching to fix the bug gets larger and more load bearing at every later phase.

Coordination cost. Fixing a design flaw is a conversation between two people. Fixing a code flaw is a PR and a reviewer. Fixing a pre release finding is a fire drill involving the release manager, QA, and whoever owns the go/no go call. Fixing a production security incident is a bridge call with legal, comms, compliance, sometimes regulators and law enforcement, and it runs on a clock you don't control.

Irreversibility. This is the driver that makes the curve go vertical instead of just steep. A bug in code is fully reversible, you delete it, you ship a fix, it's as if it never happened. A bug that has already leaked customer data is not reversible. You cannot un expose a Social Security number. Once the flaw has touched real data in a live system, the "cost of fix" stops being an engineering cost and becomes a liability, a notification obligation, a regulatory exposure, and a trust cost, categories of cost that don't shrink no matter how fast you patch.

This is also where security debt enters the picture, and it's worth being precise about how it differs from ordinary tech debt. Tech debt is a known shortcut with a linear cost, it makes future work slower, and the "interest" compounds roughly proportionally to how long you carry it. Security debt, an accepted risk finding that never got fixed, a threat model action item that got punted, a dependency you know is behind but haven't upgraded, behaves more like an insurance liability than a loan. Most of the time it costs nothing extra to carry. Then, with some probability you can't precisely estimate, it costs everything at once. That's why "we'll get to it next quarter" is a much more dangerous sentence for a security finding than for a refactor: you're not paying linear interest, you're underwriting a tail risk, and the org rarely prices it as such until the tail event happens.

Put together, this is why "security as a gate" fails structurally, not just in execution. A gate at the end of the pipeline is one roll of the dice, taken at the point on the curve where the dice are loaded against you. Security as a continuous discipline means there are checks at every phase, so a flaw that slips past the design review has another chance at code review, another at the CI gate, another at pre release testing, another at runtime monitoring, and every one of those chances is cheaper than the one after it.

The workflow.

This is the repeatable method. You can run it against any real vulnerability, one from your own incident history (best), a near miss that got caught late (good), or a well documented public breach if your org doesn't have enough history yet (fine for training, weaker for persuasion, see Pitfalls).
Pick one real, specific vulnerability. Not a category ("we have SQLi risk somewhere"), an instance ("this endpoint, this parameter, this commit"). Specificity is what makes the cost numbers defensible instead of hand wavy.
Establish the actual catch point. Where, concretely, was it found? By whom? What tool or process surfaced it? This is your anchor, everything else is measured as a delta from here.
Walk the causal chain backward through the SDLC phases. For each phase the artifact passed through before it was caught, ask: could this specific flaw have been visible here, and what would "visible" have looked like? Not "could security in general have helped", what specific control, applied to this specific flaw, would have surfaced it.
Price the fix at each phase. Don't just estimate engineering hours, estimate the whole cost: hours to fix, hours to re verify, coordination overhead, anything that had to be delayed, and, for anything at or past the pre release phase, the irreversible costs (data exposure, notification, regulatory, reputational). Order of magnitude estimates are fine; the point is the shape of the curve, not decimal precision.
Draw the table and the curve. One row per phase, one cost column, one multiplier vs baseline column. This table is the artifact.
Write the one paragraph argument. Not a summary of the table, a specific ask, grounded in this case, aimed at a named decision (fund this gate, add this default, change this review checklist).

Produce the artifact.

Worked example, using a real, extensively documented breach so you can see the method run end to end: the 2019 Capital One breach.

Background (public record). Capital One ran a web application firewall (an open source WAF product) in front of a public facing service on AWS. The WAF's EC2 instance was attached to an IAM role that was more permissive than the WAF needed, broad read/list access across many S3 buckets, including buckets holding credit card application data for roughly 106 million individuals (about 100 million in the US, 6 million in Canada). The instance metadata service on that EC2 instance was running IMDSv1, the version that will hand out temporary IAM credentials to any process on the box that asks, with no additional proof of identity required. A former AWS employee found a Server Side Request Forgery (SSRF) flaw in the WAF configuration: a crafted request could make the WAF server itself issue a request on the attacker's behalf. Pointed at the metadata endpoint, that SSRF returned the instance's live IAM credentials. Those credentials were then used, starting around March 2019, to list and pull data from the S3 buckets the role could reach.

Where it was actually caught. Not by Capital One. An external party discovered data related to the breach posted publicly and tipped off Capital One through its responsible disclosure channel in July 2019, roughly four months after exploitation began. Capital One then ran incident response, involved the FBI, and the attacker was arrested and later convicted.

Cost at the actual catch point (production / post incident). Capital One's own 2019 disclosures put incremental breach related costs (customer notification, credit monitoring, legal, technology remediation) in the neighborhood of $100 150 million for that year alone. The OCC (its primary federal regulator) issued an $80 million civil penalty in August 2020 for deficient risk management tied to the incident. A class action settlement for $190 million received final approval in December 2022. That's over a quarter of a billion dollars in direct, publicly reported cost, before counting executive time, congressional testimony, years of heightened regulatory scrutiny, and reputational damage that doesn't show up on an invoice.

Walking it back:

The one paragraph shift left argument, specific to this case: the flaw that cost Capital One over a quarter of a billion dollars and four months of active exploitation was, at its root, an over permissioned IAM role and a metadata service running in its least safe mode, both of which are things a shared infrastructure default or a five minute automated policy check would have prevented for the cost of a single engineer day, applied once, protecting every service built afterward for free; the SSRF in the WAF config would still have existed, but it would have returned nothing useful, because the credentials it could reach for would have been scoped to nothing worth stealing. That is the whole case for shift left in one sentence: the earlier the phase, the cheaper the fix and the smaller the blast radius, and the two facts compound together until, by the time you're relying on a pen test, or worse, an outside tip, to be your first line of defense, you are gambling irreversible, nine figure outcomes against a control that only ever gets one look, at the worst possible point on the curve.

Template for your own org. Swap in a real finding from your own tracker: a bug bounty report, a pentest finding that shipped anyway under an "accepted risk," or a near miss caught by an alert. Fill the same six rows. Use your own team's actual hourly cost and your own release cadence to estimate the delay cost at the pre release row. If you don't have a production incident to anchor the bottom row, use your cyber insurance deductible or your last actual incident's IR cost as a stand in, and say so explicitly, don't borrow Capital One's number and imply it's yours.

Pitfalls.
Treating the classic multipliers (1x/6.5x/15x/100x) as measured fact. The IBM/Boehm derived figures are decades old, thinly sourced, and have been directly challenged (the methodology behind them is hard to trace to controlled data). Cite them as "a widely used illustration of the shape of the curve," not as a number your VP can fact check and catch you overstating. Your own org's numbers, from your own incidents, are always more persuasive and more honest.
Cherry picking the flashiest CVE instead of a representative one. Capital One and Log4Shell make great slide material, but if your org ships CRUD APIs and internal tools, a case study built entirely on nation state adjacent breaches reads as irrelevant fear mongering. Whenever possible, anchor the artifact in your own near miss history, it's a smaller number, but it's a number people believe applies to them.
"Shift left" mistaken for "shift only left." The point of the curve is that earlier is cheaper, not that later phases are worthless once earlier ones exist. Defense in depth means the CI gate, the pen test, and the production monitoring all still run, they're backstops for the (inevitable) cases where an earlier phase missed something. A team that guts its DAST suite because "we do threat modeling now" has misread this lesson.
Blaming the individual instead of the missing gate. The instinct after reading a breach post mortem is "which engineer misconfigured the IAM role?" The useful question is "why did the pipeline allow a misconfigured IAM role to ship at all?" A cost curve case study that ends in a name instead of a control is a wasted exercise, worse, it teaches people to hide near misses instead of reporting them.
A case study with no owner and no ask. If the artifact ends with ".and that's why shift left matters" and nothing else, it's a ghost story, not a lever. Every case study should end pointing at a specific gate to fund, a specific default to change, or a specific checklist line to add, ideally one that would have caught this exact flaw, so the ask is concrete and testable.
Funding only the visible line item. Pen tests are easy to justify in a budget, they're a discrete vendor invoice, auditable, and compliance frameworks often name them explicitly. The controls that are actually cheaper (IaC scanning, secure by default infra modules, PR time SAST) are diffuse, unglamorous, and easy to underfund precisely because no single invoice represents them. The cost curve is the argument for correcting that imbalance, use it that way, not just as a training anecdote.

Terms used.
Shift left, moving security activity earlier in the SDLC, so defects are found closer to the phase where they were introduced rather than at the end.
Cost of fix curve, the empirical/illustrative relationship showing that the cost to fix a defect grows (often dramatically) the later in the lifecycle it's found.
Security debt, an accepted or unaddressed security gap (a punted finding, an unpatched dependency, an accepted risk item) that, unlike ordinary tech debt, tends to cost little to carry until a low probability, high severity event makes it cost everything at once.
Blast radius, how much of the system, data, and downstream dependents are affected by a flaw (or by the process of fixing it) at a given point in time.
SSRF (Server Side Request Forgery), a flaw where an attacker tricks a server into making a request on their behalf, often to internal only endpoints the attacker couldn't reach directly.
IMDS / IMDSv2, the cloud instance metadata service (e.g., AWS's ); IMDSv2 requires a session token for each request, which closes off the simplest SSRF to credential theft path that IMDSv1 allowed.
Least privilege, granting an identity (user, service, role) only the permissions it actually needs, nothing broader "just in case."
Policy as code, encoding security/compliance rules (e.g., IAM scoping, IMDS version, allowed image sources) as automated checks that run in the pipeline rather than as a manual review checklist.
Security gate (block vs. warn), a pipeline check that either stops a merge/deploy outright (block) or flags it for visibility without stopping it (warn); which mode a given check uses is itself a policy decision covered in L07.
Threat model, a structured exercise (covered in depth in L02 and the corpus threat modeling guide) for identifying what could go wrong in a design before it's built.

Going deeper.

Within this guide: L02 security in the design doc picks up exactly where the design phase row of this curve leaves off, how to make "would a threat model have caught this?" a routine question instead of a hypothetical one. L04 sast secrets pr checklist and L07 cicd security gates turn the pre merge and CI/CD rows of the table into concrete, ongoing practice. L09 closing the feedback loop covers what happens after the production row, how an incident like Capital One's should rewrite the earlier gates, not just get written up and filed away. L10 secure sdlc program design is where this single vulnerability case study generalizes into a portfolio level argument for how a security program should be funded and measured across an org.

In the wider corpus: for the design phase technique this lesson only gestures at; for the least privilege/IAM mechanics behind the Capital One example; for how policy as code gates are actually built; for what "caught in production" really involves once you're inside it; for turning cost delta tables like this one into a risk register leadership will actually read; and for where the design phase fix in this lesson's table is meant to live on paper.


Part 6. Security In The Design Doc.

L02, Security Requirements Live in the Design Doc.

Intuition.

Every team already has a place where decisions get made before code exists: the design doc, the RFC, the ADR. That document decides the data model, the API shape, the failure modes, the rollout plan. If security isn't in that document, it isn't a decision, it's an accident waiting to be discovered in review, or worse, in production.

The fix in this lesson is small and almost boring: add a "Security Considerations" section to the design doc template, right next to "Rollout Plan" and "Alternatives Considered." Answer four questions in it, every time, at whatever depth the feature warrants. Then add a short checklist that tells the author when "answer four questions" isn't enough and a real threat modeling session is required.

That's it. No new ceremony, no separate security design process running in parallel with engineering. Security becomes a field you fill in, not a review you schedule. The four questions are cheap for a CRUD feature (two sentences each) and load bearing for a payments feature (they trigger the checklist, which triggers a real STRIDE session). The mechanism scales with risk automatically because the checklist does the routing.

If you've internalized L01's cost of fix curve, this lesson is where that economic argument turns into a concrete habit. The curve says a design time fix is orders of magnitude cheaper than a production fix. This lesson is the specific artifact and specific trigger condition that makes "catch it at design time" something a team actually does on every feature, rather than something everyone agrees with in the abstract and nobody operationalizes.

What's actually happening.

There are two failure modes this lesson is designed to kill, and they look different but have the same root cause.

Failure mode 1: security by review. The design doc gets written, reviewed, approved, and built. Three weeks before ship, someone loops in a security engineer for a "security review." That engineer is now reviewing a system whose data model, trust boundaries, and API contracts are frozen, changing them means reopening a doc that's already shipped in everyone's head. So the security engineer either rubber stamps it, or flags something that gets logged as a "known risk, ship anyway" because the alternative is blowing the deadline. Either way, security was never a design input. It was a post hoc audit of a fait accompli. This is the second half of the cost of fix curve from L01 in slow motion: the same finding costs a design conversation on day 1 and a production incident (or an accepted risk footnote) on day 40.

Failure mode 2: security by vibes. There's no security review at all, formal or informal, because there's no trigger that says one is needed. The team that ships the internal admin tool and the team that ships the customer PII export feature go through the exact same design doc process, and neither one has a place to write down "this touches PII" or "this is reachable from the public internet." Nobody decided to skip security, there was just never a decision point where it would have come up.

Both failure modes share a root cause: security has no seat in the design conversation. It's not that engineers don't care about security, it's that the document format doesn't ask, so the question never gets asked out loud, and unasked questions don't get answered.

There's a third, quieter failure mode worth naming because it's the one experienced teams fall into after they think they've solved the first two:

Failure mode 3: security by checkbox. The template has the section. Every doc has it filled in. But the answers are boilerplate, "no security concerns" pasted from the last doc, or four sentences that are technically true but don't reflect anyone actually having looked at the design. This is worse than failure mode 2 in one specific way: it produces false confidence. A missing section is visibly missing; a hollow section looks exactly like a thoughtful one until someone reads it closely. This lesson's mechanism doesn't fully prevent failure mode 3 on its own, that requires reviewers who actually read the section (see Pitfalls), but a checklist with objective, checkable conditions is much harder to boilerplate than four open prose questions alone, which is why both pieces exist together.

Named side by side, the three failure modes this lesson targets:

The fix is a forcing function baked into the artifact everyone already writes. Two moving parts:
A Security Considerations section every design doc has, answered at whatever depth the feature deserves. For a feature with no unusual risk, four sentences is a complete and correct answer, "no new auth surface, no new data classification, no new external trust boundary, no changes to the failure/recovery path" is a real, checkable claim, not a placeholder. The point isn't to force everyone to write a threat model. The point is to force everyone to state, in writing, that they thought about it, so the absence of a stated answer becomes visible in review instead of invisible.
A change trigger checklist that decides when four sentences isn't enough. Some features genuinely need a deeper pass, a dedicated threat modeling session with STRIDE or attack trees, security team sign off, or a pen test before ship. The checklist is what routes a design doc onto that heavier path before the doc is approved, not after code review flags something odd. This is the mechanism this lesson teaches: not the STRIDE technique itself (that's a separate skill, covered by the existing guide), but when a feature is required to invoke it.

This is the essence of secure by design vs. secure by review: design constrains the solution space before code exists, so the cheap to fix version of a flaw ("we chose the wrong trust boundary") is caught while it's still a sentence in a doc, not a line in a diff that three other features already depend on.

Where this sits relative to the rest of the SDLC.

This lesson is deliberately upstream of every other lesson in this guide. The four question section doesn't replace SAST (L04), dependency scanning (L05), abuse case testing (L06), or CI/CD gates (L07), it feeds them. A design doc that states "this endpoint must be scoped server side to the authenticated user's ID" under question 1 is what later becomes a specific authorization test case in L06, and a specific thing a code reviewer checks for in L04's PR checklist. Without the design doc statement, the downstream checks have nothing concrete to verify against beyond generic best practice, they're checking for absence of known bad patterns, not presence of a stated requirement. With it, "did we build what we said we'd build" becomes a traceable question instead of an act of faith.

This is also why the trigger checklist matters more than it might first appear: it's the mechanism that decides which features get a documented security requirement at all. Untriggered features rely on generic secure by default coding habits (L03) to stay safe. Triggered features get an explicit, written requirement that later gates can be held accountable to.

The four anchor questions.

These are the fixed set. They're deliberately not STRIDE, not a comprehensive checklist, they're the smallest set of questions that, if asked at design time, catch the overwhelming majority of "how did nobody think about this" incidents.

Four questions, four answers, every doc. A one paragraph answer per question is a completely acceptable outcome for a low risk feature, the value is in the fact that the author had to look at the question and write something true, not in the word count.

How much depth is enough?.

The most common objection to this lesson is "won't this slow every design doc down?" It shouldn't, if depth is calibrated to risk instead of applied uniformly. A useful rule of thumb:

The point of the table isn't to be exhaustive, it's to make explicit that "short answer" is a valid, expected outcome for most docs, so authors don't over invest in low risk sections out of anxiety, and don't under invest in high risk ones out of habit.

The trigger checklist.

The checklist is a set of yes/no conditions. Any single "yes" mandates a full threat model review before the doc is approved for build, not before ship, before approval, so the review shapes the design instead of auditing it.
New externally reachable endpoint, API, or webhook (anything crossing the perimeter, including third party callbacks)
New or changed authentication or authorization logic (login, session handling, role checks, token issuance/validation)
Handles regulated or sensitive data for the first time in this system (PII, PHI, PCI, credentials, secrets)
New trust boundary crossing (new service to service call, new third party integration, new tenant isolation boundary in a multi tenant system)
Introduces or changes a privileged operation (admin action, bulk data export, impersonation/"login as," data deletion at scale)
Changes how secrets or credentials are stored, transmitted, or scoped
Touches money movement, entitlements, or anything where a logic bug becomes a fraud vector

If none of these are true, the four question answer stands on its own and the doc moves to normal review. If one or more is true, the doc gets a line: "Trigger condition met: which one. Threat model review scheduled with security champion/security eng before build approval." The design doc doesn't get approved with an open trigger, that's the whole enforcement mechanism, and it costs nothing beyond a checkbox and a calendar invite.

Any single checked box routes the design doc into a heavier review before approval, the session format scales with severity, not just a yes/no.

The workflow.
Author reaches the Security Considerations section while drafting (not after the doc is "done"). It sits in the same document, same review pass, same approval gate as every other section, no separate process, no separate sign off queue for low risk features.
Author answers the four anchor questions at whatever depth the feature warrants. For most internal, low blast radius features, this is four short paragraphs and takes under ten minutes.
Author walks the trigger checklist. This is a mechanical check, not a judgment call, if any box is true, the trigger fires. When it's ambiguous (e.g., "is this data sensitive enough to count?"), default to triggering; a wasted 30 minute threat model conversation is far cheaper than a missed one.
If triggered: author books time with a security champion or the security team, distributed ownership means this doesn't have to be a centralized security team; see the concept and L10 for how that network gets built, before asking for design doc approval. The threat model output (even an informal one, see ) gets linked from the Security Considerations section as an artifact, not narrated inline. The session itself scales with how many boxes are checked and how severe they are, not every trigger warrants a full formal STRIDE workshop:

The point of scaling the session format is the same point as scaling the four question depth: matching effort to risk keeps the mechanism cheap enough that people don't route around it.
If not triggered: the four answers are the security review. Reviewers of the design doc read them like any other section, if a reviewer disagrees with an answer or spots an untriggered condition, that's a normal review comment, not an escalation.
Doc gets approved with the section filled in. An empty or missing Security Considerations section is treated the same as a missing Rollout Plan, it's an incomplete doc, not an optional one.
The section travels with the doc. When the design doc is later used as the reference for "why did we build it this way," the security reasoning is sitting right there, not in a Slack thread or a security team's private tracker.

The workflow adds one drafting step and one checklist walk. It does not add a meeting, a queue, a separate reviewer, or a gate outside the existing design review process, unless the checklist says it should, in which case that's the point.

Teams without a formal design doc process. Not every team writes RFCs or ADRs, some plan features in a ticket, a Notion page, or a pre build Slack thread. The mechanism still applies: whatever the pre build planning artifact is, that's where the four questions and the trigger checklist go. A two line ticket for a trivial change gets a two line security note; a ticket for a new public endpoint gets the full template pasted in. The requirement is "answer this before code is approved to start," not "have a formal RFC process."

Produce the artifact.

The artifact is a template addition: drop this section into your existing design doc/ADR template, right after "Alternatives Considered" and before "Rollout Plan" (or wherever your template puts cross cutting concerns like performance or observability, security belongs in the same tier).

Rolling this template out. Dropping a mandatory new section into every design doc overnight tends to produce failure mode 3 (security by checkbox) as the default response, because nobody's had a chance to see it add value yet. A better rollout: pilot it on one team for a month, specifically looking for a case where the trigger checklist catches something that would otherwise have shipped unnoticed, then bring that concrete example to the doc that proposes org wide adoption. A template justified by "here's the bug this would have caught" gets taken seriously in a way that "here's a new required section" does not.

Once triggered, the trigger condition also tells you which existing corpus guide has the depth you need for the resulting conversation, the checklist doubles as a router:

Fill this in for a real example, even a small one, to prove the template earns its keep. Take a plausible feature: "Add a 'export my data as CSV' button to account settings."
Reachability: Reachable by any authenticated user, for their own account only, via an existing authenticated route. No new unauthenticated surface.
Data: Exports the user's own PII (name, email, order history) as a downloadable file. First time this data leaves the app as a file artifact rather than rendered HTML, new exposure surface (file could be forwarded, cached, indexed if URL is guessable).
Failure & abuse: If generation fails, the request fails closed (no partial file, no silent empty export). Abuse case: a user scripting repeated export requests to scrape data faster than the UI allows, or requesting another user's export by guessing/tampering with an ID.
Blast radius: The export job runs with the same per request user auth as the rest of the account settings page, no elevated service credential. Compromise of this endpoint alone doesn't expose more than the user's own account already does.

Trigger check: "handles regulated/sensitive data", this feature was already handling that data, but exporting it as a portable file is arguably a new exposure pattern. Default to trigger says: check the box, get a 20 minute threat model conversation, mainly to nail down (a) the export must be scoped server side to request.user.id, never a client supplied ID, and (b) the download link must expire and not be predictable. That conversation, had at design time, is the whole ballgame, it's the difference between "secure by design" and finding an IDOR in this endpoint during a pen test eight months later.

Now compare that to a feature that actually trips several boxes: "Add a bulk export API so enterprise customers can pull all of their team's data via a partner integration."
Reachability: New externally reachable API endpoint, authenticated via a long lived API key issued per enterprise account. Reachable by any holder of that key, including third party integration partners the customer has authorized, not just the customer's own logged in users.
Data: Exports the entire team's data, not a single user's, every team member's PII, activity history, and any custom fields, across the whole account. Materially larger blast footprint than any existing export path in the product.
Failure & abuse: Fails closed on auth failure. Abuse case: a leaked or over scoped API key lets an attacker exfiltrate an entire customer's dataset in one call, versus today's UI driven exports which are rate limited by human interaction speed. Also: no existing per key rate limiting on this endpoint class.
Blast radius: The API key is currently scoped to "full account read," reused from an older internal integration pattern, not scoped to "export only." A leaked key grants far more than bulk export.

Trigger check on this one lights up four boxes at once: new externally reachable API, new trust boundary crossing (third party integration partners), handles regulated data at a new scale, and arguably a privileged operation (full account bulk read). That's not a "check the box, have a quick chat" situation, it's exactly the case the checklist exists to catch before an engineer builds against the reused "full account read" key as a design assumption. The threat model session that gets triggered here is where someone actually proposes a narrower, export scoped key type and a rate limit, as design requirements the implementation is built against from day one, not retrofitted after a customer's key leaks and the audit shows how much it could see.

Pitfalls.
Turning it into a rubber stamp. If reviewers stop reading the section and authors know it, "N/A" becomes the default answer for everything, including features that should have triggered. Fix: design doc reviewers spot check the trigger checklist the same way they'd spot check a claimed test plan, "you said no new data exposure, but this endpoint returns a full user object, not a projection. Look again."
Making the section too heavy for small features. If the template demands STRIDE level detail for a feature flag rename, people will route around the whole doc, not just the section. Keep the four questions genuinely answerable in a few sentences for low risk work, the weight is supposed to come from the trigger checklist, not from question 1 4 depth.
Trigger checklist with vague conditions. "Security sensitive feature" as a trigger condition is useless, nobody can self assess against it consistently, so it never fires. Every condition on the list needs to be checkable by someone who isn't a security specialist ("does this create a new externally reachable endpoint?" is answerable by any engineer; "is this a risk?" is not).
Threat model review becomes a bottleneck with no owner. If triggering the checklist means waiting two weeks for the one security engineer in the company, teams will learn to avoid triggering it, under report trigger conditions to keep velocity. This is why distributed ownership (security champions embedded per team, covered in the corpus concept) matters: the review needs a same week SLA or the incentive to game the checklist grows.
Confusing "answered the four questions" with "did a threat model." The four question section is a screening tool, not a substitute for STRIDE/attack tree analysis on genuinely risky features. If a doc's author answers all four thoughtfully but the feature clearly should have triggered a real session, thoughtful prose doesn't excuse skipping the trigger.
Retrofitting the checklist only onto new docs. Existing systems with live, unreviewed trust boundaries don't get grandfathered risk free just because their design doc predates the template. When those systems get their next substantial design doc (a redesign, a v2, a major feature addition), that's the natural point to also ask the four questions about the existing system, not just the delta.
Security section written by someone other than the feature's engineer. If a security specialist ghost writes the section after the fact so the box is checked, you've reconstructed security by review with extra steps. The value is the author, the person making the design tradeoffs, being forced to reason about reachability, data, failure, and blast radius themselves. A specialist's job is to review that reasoning and run the deeper session when triggered, not to supply the reasoning wholesale.
Trigger fires, but the design doc gets approved anyway "to not block the sprint." The one failure mode that defeats the entire mechanism: a checked box with an empty "review scheduled" field, approved under deadline pressure with a verbal "we'll follow up." Once this happens once and nothing bad follows, it becomes the norm, and the checklist quietly reverts to failure mode 2. The enforcement has to be structural (the approval step literally checks for a filled owner/date field) not just cultural.
Treating the four questions as a form to complete, not a design conversation to have. If the doc is drafted solo and the security section is filled in at the end as a formality, it misses the actual value: the questions are supposed to feed back into the design while it's still being decided, e.g., realizing while answering question 4 that a service holds more privilege than it needs, and changing the design in response, not just recording the answer as a known limitation.
Letting the trigger checklist go stale as the product changes. A checklist written for a B2C app that later adds an enterprise/partner integration tier (as in the bulk export example) needs a new condition for "reachable by third party integration partners", the original list may not have anticipated that trust boundary existing at all. Revisit the checklist itself whenever the product crosses into a materially new deployment or customer model, the same way you'd revisit any other stale process artifact.

Terms used.
Design doc / ADR (Architecture Decision Record): The artifact written before implementation that documents a proposed design and the reasoning behind it, the natural home for security requirements because it's read and approved before code exists.
Trust boundary: A line across which data or control crosses between components with different levels of trust (e.g., public internet becomes your API, one tenant's data becomes another tenant's, unprivileged user becomes admin action). Most real vulnerabilities live at a trust boundary that nobody explicitly drew.
Attack surface: Everything an attacker could potentially interact with, every reachable endpoint, input, and integration point. Design decisions either shrink or grow it; the "reachability" anchor question is asking the author to notice which.
Data classification: Labeling data by sensitivity (public, internal, confidential, regulated/PII/PHI/PCI) so that handling requirements scale with actual risk instead of being uniform or absent.
Fail open / fail closed: What a system does when a check it depends on breaks. Fail open means access is granted by default on failure (dangerous for auth checks); fail closed means access is denied by default (usually the safer default, see L03 on secure defaults).
Blast radius: The scope of damage possible if a specific component, credential, or service is fully compromised. A core anchor question because it's the one most often skipped, people assess "can this be broken into" but not "what else breaks if it is."
Threat model trigger: A predefined condition that, when met, mandates a deeper security review (typically a STRIDE session or equivalent) rather than leaving the depth of review to individual judgment. The mechanism that makes secure by design scale without requiring every doc to get the same treatment.
STRIDE: A threat modeling mnemonic (Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege) used to systematically enumerate threats once a full threat model review is triggered. Not taught in depth here, see.
Attack tree: An alternative threat modeling technique that starts from a specific attacker goal (e.g., "exfiltrate another tenant's data") and works backward through the concrete steps that would achieve it. Like STRIDE, it's a technique invoked after this lesson's trigger fires, not something every design doc needs to run.
Secure by design vs. secure by review: Secure by design means security requirements shape the architecture before it's built; secure by review means security is checked against an already built (or already approved) architecture, where findings are expensive to act on. This lesson's whole purpose is moving the organization from the second posture to the first.
Security champion: An engineer embedded on a product team (not a central security team) who owns triggering and running lightweight threat model reviews for that team's docs, the distributed ownership model that keeps triggers from bottlenecking on a single central reviewer.
Least privilege: The principle that any user, service, or credential should hold only the access it needs to do its job, no more. Anchor question 4 exists specifically to surface violations of this principle before they're built (e.g., the reused "full account read" API key in the bulk export example above).
Defense in depth: Layering independent security controls so that the failure of any single one doesn't fully compromise the system. Relevant to anchor question 4, a design that relies on exactly one control (e.g., "the API is only reachable because nobody knows the URL") has no depth and should be flagged.
IDOR (Insecure Direct Object Reference): A vulnerability where an application exposes a reference to an internal object (a record ID, a file path) and fails to verify the requester is authorized to access that specific object, the exact class of bug the CSV export example above is designed to prevent by scoping server side to the authenticated user.

Going deeper., the economic argument for why this lesson's mechanism (catching design flaws in the doc, not the diff) matters: the same finding is orders of magnitude cheaper here than downstream., once a design doc states "fails closed" or "least privilege" as a requirement, this lesson covers how that requirement gets encoded as the actual default behavior in code, not just a design doc claim., anchor question 3 ("what happens when this fails or gets abused") is the seed; this lesson turns that seed into actual test cases., the full STRIDE/attack tree technique this lesson's trigger checklist routes into. This lesson teaches when to invoke it, not how., the broader design doc/ADR discipline this lesson's template addition slots into; read this if the "Security Considerations" section is the first structured section your team's docs have ever had., for teams that want to formalize the trigger checklist further, risk management framing (likelihood no impact) is the next layer up from a fixed condition list., anchor question 1 (reachability) and question 4 (blast radius) both cash out in authorization design; this is where "who should be able to reach this" becomes enforceable code., anchor question 2 (data classification) intersects directly with regulatory obligations (GDPR, HIPAA, PCI DSS) once a design doc identifies regulated data in scope., the org scale view of this lesson: how a security champions network keeps the trigger checklist from bottlenecking, and how to know if the four question section has quietly become theater., a useful cross check when answering the four questions on a web facing feature: several trigger conditions (auth changes, injection prone inputs, sensitive data exposure) map directly onto categories in the OWASP list., the deep dive for anchor question 1 whenever the trigger checklist fires on "new or changed authn/authz logic"; this lesson tells you that it needs scrutiny, that guide tells you what correct looks like., where the design doc's stated security requirements get checked for real, once code exists; a PR that contradicts what the Security Considerations section promised is a code review finding, not a surprise.


Part 7. Secure By Default.

L03, Secure by Default, Making the Safe Choice the Only Choice.

Intuition.

Picture two versions of the same new API endpoint. In version A, the engineer writes the handler, wires it into the router, and it works, anyone with a valid session token can call it, it returns full object payloads, and if the authorization check throws an exception the request. still goes through, because the around it swallows errors and falls into a. In version B, the endpoint doesn't respond to anything until an explicit decorator is added, the serializer only returns fields on an allowlist, and if the authorization check throws, the framework's global error boundary turns that into a 500 with no data returned.

Both engineers were equally rushed. Both skipped writing a threat model. Only one of them shipped a hole, because the default did the remembering for them.

That's the whole idea of this lesson. You cannot rely on every engineer, on every PR, on every Friday afternoon deploy, to consciously think "is this secure?" People are inconsistent; defaults are not. Secure by default means: when someone does nothing extra, doesn't add a check, doesn't configure a permission, doesn't handle an edge case, the system fails toward safety, not toward exposure. The insecure path should require deliberate, visible, reviewable extra work. The secure path should be the path of least resistance.

This is different from L02 (deciding when a feature needs a threat model) and different from L04 (catching mistakes in CI before merge). This lesson is about code level and API level design habits that make the mistake structurally hard to make in the first place, the layer beneath both of those.

What's actually happening.

Three related principles do the work here, and it's worth pulling them apart because they get conflated:

1. Secure defaults. Every configurable behavior has a default value when nobody sets it explicitly. The question is: what happens when nobody sets it? A CORS middleware with no config defaulting to is an insecure default. A database client defaulting to is an insecure default. A new user role defaulting to because someone forgot to set it explicitly on account creation is an insecure default. The fix isn't "remember to set it", it's "the default value is the safe one, and enabling anything riskier is an opt in."

2. Least privilege by default. Every actor, a user, a service account, an API key, a background job, should start with the minimum access needed to do its job, and nothing more. This shows up at multiple altitudes: a new database role should not inherit SUPERUSER; a new IAM policy should not be on; a new API endpoint should not be reachable without an explicit authorization check; a new microservice's service account should not have write access to every table because "we'll need it eventually." Access is granted incrementally, on demonstrated need, not subtracted later from an overly broad starting point (because it never gets subtracted, see Pitfalls).

3. Fail securely. When something goes wrong, an exception, a timeout, a malformed input, a downstream service that's unreachable, the system should fail closed (deny, reject, decline) rather than open (allow, default permit, proceed anyway). This is the one engineers violate most often by accident, because "fail open" often looks like "the code that doesn't crash." A around an authorization check is a textbook fail open bug, the exception path silently grants access. The correct shape is: no permission check result means no access, full stop.

Underneath all three is defense in depth: don't rely on a single control. If the network firewall is the only thing stopping an unauthenticated request from reaching an internal admin panel, and someone mis configures the firewall, there's nothing else standing between an attacker and root access. Defense in depth at the code level means stacking independent, non redundant checks, authentication and authorization and input validation and output encoding, so that one broken layer doesn't equal total compromise. It's not "add more security theater," it's "assume any single control will eventually fail or be misconfigured, and don't let that be catastrophic."

The unifying insight: secure by default isn't a checklist item you complete once. It's a set of default postures baked into frameworks, base classes, scaffolding templates, and code review norms, so that the secure behavior happens even when nobody in the room is thinking about security that day.

Defense in depth traced through a single request.

It helps to see all three principles stacked on one request instead of discussed in the abstract. Take, a user editing a case note.
Authentication, is there a valid session at all? (Layer 1: reject anonymous callers.)
Authorization, does this session's user have edit rights on case 482 specifically, not just "notes" as a resource class? (Layer 2: reject callers who are real but not entitled.)
Input validation, is the note body within length limits, the right content type, free of a payload trying to smuggle a role change ( via mass assignment)? (Layer 3: reject well authenticated, well authorized requests carrying malformed or malicious data.)
Output encoding, when this note is later rendered back to another user in the case thread, is it HTML escaped so a note body containing doesn't execute in someone else's browser? (Layer 4: contain what got stored, in case layers 1 3 ever miss something.)

Four independent layers on one request, a gap in one (layer 2's BOLA bug) doesn't remove the others.

Four independent layers, each catching a different failure class. If layer 2 has a bug (the BOLA case from Step 3 below), layers 1, 3, and 4 don't fix it, but layer 4 might mean a stored XSS payload that slipped past validation still can't execute. That's what "defense in depth" cashes out to at code level: not four copies of the same check, four different checks, each covering a gap the others don't.

How much of this is a framework choice vs. a per PR habit.

Worth naming explicitly: some of these defaults are decided once, at framework selection time, and some have to be re decided on every PR. "Batteries included" frameworks (Django, Rails, Spring Security) ship CSRF protection, HTML auto escaping, and parameterized queries on by default, an engineer has to actively opt out to introduce the vulnerable version. Minimal frameworks (Express with no security middleware, a bare Go server) give you none of that by default, every one of those protections is something your team has to add and then keep adding on every new route, because the framework won't do it for you. This isn't an argument for one over the other (minimal frameworks have real tradeoffs in the other direction), but it is the reason the same audit run against two services on different frameworks can turn up wildly different amounts of work: a minimal framework service usually needs a shared middleware layer built once (auth, validation, escaping) so individual routes inherit the safe behavior instead of re implementing it.

The workflow.

This isn't a one time audit, it's a habit loop that recurs every time you touch an entry point, plus a periodic sweep. Here's the practical sequence:

Before walking your own entry points, it helps to have a reference of what "insecure default" vs. "secure default" looks like across the risk areas that show up in almost every service, you'll recognize several of these in your own audit:

None of these require a new tool, they're the difference between a framework/library default nobody overrode and one somebody consciously chose. The pattern in every row is the same: the risky behavior is what happens when a busy engineer does nothing extra.

Step 1, Inventory entry points. An "entry point" is anywhere untrusted input or an external actor crosses into your system: HTTP routes, RPC/gRPC methods, message queue consumers, cron/scheduled jobs that read external data, webhook receivers, GraphQL resolvers, CLI flags, file uploads, even internal service to service calls if the calling service isn't fully trusted. List them. For most services this is a route table plus a resolver map, usually smaller than people expect once written down.

Step 2, Classify each one: open or closed by default? For each entry point, ask: if the authorization/permission code were deleted right now, would this endpoint still respond? If yes, it's open by default, it works unless something actively blocks it. If no, it 404s or 403s until something actively allows it, it's closed by default. You want closed by default everywhere except the genuinely public surface (health checks, login page, public marketing content).

Step 3, Classify each one: permissive or least privilege? For entry points that do require auth, ask what scope of access they grant. Does check that the caller is that user (or has an explicit elevated role), or does it just check "any authenticated user" and rely on the frontend not to link to other people's IDs? The latter is a permissive default, it grants access to a resource class when it should grant access to a specific resource instance. This is the single most common real world default posture bug (broken object level authorization, OWASP API Security's number 1).

Step 4, Check the failure path, not just the happy path. For each check (auth check, permission check, rate limiter, input validator), trace what happens if it throws, times out, or receives a value it doesn't recognize. Concretely:
Does an unhandled exception in middleware fall through to the handler, or does it halt the request?
Does a feature flag service being unreachable default to "flag on" or "flag off"? (For anything security relevant, e.g., "is MFA enforced", unreachable must mean the stricter behavior, not "skip it.")
Does an switch / chain over a role or permission string have a default case that denies, or does it fall through with no else and implicitly permit?

Step 5, Rewrite the worst offenders, don't boil the ocean. You will not fix every entry point in one pass. Pick the ones where the blast radius is largest (auth adjacent, data modifying, or handling PII) and rewrite those first. Each rewrite should be small and reviewable, this is a code review sized change, not a redesign.

Step 6, Push the fix into the default, not just the instance. If you fixed one endpoint's fail open bug, ask: is this pattern repeated elsewhere? Can the framework enforce it instead of the endpoint? This is the highest leverage move in this lesson, see the worked example below.

Produce the artifact.

Artifact: a default posture audit of one owned service's entry points, with at least two rewritten into secure by default versions and a one line rationale each.

Below is a worked example against a small internal "case management" service (the kind of service that shows up across most SaaS backends) to show the shape the artifact should take. Substitute your own service's real routes.

Entry point inventory & posture table.

Rewrite 1.

Before:

The bug: the catch swallows the error and execution falls through to fetching and returning the case regardless of what isMember was. There is no. This isn't hypothetical, it's the single most common shape of a fail open bug: a check is performed but its result is never enforced, or enforcement lives inside a try block whose failure path bypasses it.

After:

Rationale: the authorization result is now enforced with an explicit if, and any failure in checking it, thrown exception or a slow/unreachable dependency, resolves to false (deny) rather than silently proceeding, turning a fail open bug into fail secure by construction.

Rewrite 2, (permissive becomes least privilege).

Before: any internal service holding a valid service token can call for any case, because the only check is "is this a recognized internal service," not "does this specific service need this specific case." The billing service, which only ever needs case status and amount, can pull full case notes including client PII, because nobody scoped the RPC.

After: split into two calls, returning only for services whose token scope includes, and keep restricted to the case management service's own token scope. Token scopes are checked server side against a static allowlist per RPC method, not left to caller discretion.

Rationale: narrowing the RPC surface to the minimum fields and minimum caller set means a compromised or buggy billing service can leak amounts, not client notes, this is least privilege applied at the service to service boundary, not just the human user boundary.

Rewrite 3, a config level default, not a code level one.

Not every fix is a code diff. The example above needed new code, but a large fraction of default posture problems are single line config changes that never got made because nobody flagged them during the audit.

Before (CORS middleware config, copied from a tutorial during initial scaffolding and never revisited):

reflects whatever Origin header the browser sends back as an allowed origin, combined with, this means any website on the internet can make an authenticated, cookie bearing request to this API from a logged in user's browser and read the response.

After:

Rationale: restores a secure default (explicit origin allowlist instead of reflect any origin), this is a config only change, no business logic touched, and it closes a cross origin credentialed request hole that a code level audit alone would miss if the reviewer were only reading route handlers and not middleware setup.

Format for your own audit.

When you produce this for a real service, the table plus two rewrites (each with a before/after snippet and a one line rationale) is the whole artifact, don't pad it. The rationale line should name which of the three principles the rewrite restores (secure default / least privilege / fail secure) so a reviewer can see the reasoning, not just the diff.

Pitfalls.
"We'll tighten it later." Broad access granted at creation time ("just give the new service admin on the DB for now, we'll scope it down before launch") almost never gets scoped down, because there's no forcing function once it works. Grant narrow from the start; widening on demonstrated need is a five minute PR, narrowing later requires an audit nobody schedules.
Confusing "authenticated" with "authorized." The most common real bug in the inventory step above: a check that verifies who the caller is but not what they're allowed to touch. authenticate middleware answers "is there a valid session," not "does this session own this resource." Every entry point that takes a resource ID needs an explicit ownership/scope check, separate from authentication.
Fail open by accident via exception swallowing. with no re throw and no explicit deny is the single most repeated fail open shape. Grep your codebase for security relevant blocks and check whether the catch path denies or silently proceeds.
Feature flags and circuit breakers defaulting the wrong way. If your feature flag service is unreachable, does the SDK default to "flag off" or "flag on"? For a flag like enforce mfa or require email verification, "unreachable = off" is a fail open outage waiting to happen. Check your flag SDK's documented unreachable behavior for every security relevant flag.
One control doing all the work (no defense in depth). If the only thing preventing an internal admin tool from being internet reachable is "it's not in the public load balancer config," one misconfigured ingress rule is a full compromise. Stack authentication on the tool itself even though the network is "supposed" to block it.
Copy pasted route handlers propagating the same bug N times. If entry point A has a fail open auth check and someone copies it as the starting point for entry points B through F, you now have six vulnerable endpoints from one bad pattern. This is why Step 6 (push the fix into the framework/base handler, not just the instance) matters more than fixing one route.
Secure by default configs get silently overridden downstream. A library ships with as the TLS default, but a config file three layers down sets "temporarily" for a local debugging session and it ships to prod in an env var nobody audited. Secure defaults only hold if nothing downstream is allowed to casually override them without review.
Treating "least privilege" as a one time provisioning step instead of an ongoing one. Permissions accrete, someone gets temporary access for an incident and it's never revoked; a service integration gets broadened for one feature and the broadened scope outlives the feature. Least privilege by default needs periodic re review (see L05 for the dependency equivalent problem, L09 for how incidents should trigger this review).
Over restricting until engineers route around it. The inverse failure: if "secure by default" is implemented as friction with no fast, legitimate path to request more access, engineers create shared service accounts, hardcode credentials, or disable the check locally "just for now", and now you have a shadow insecure system running next to the sanctioned one. The safe default has to come with a fast, low friction, auditable way to request more access, or people will build around it.
Trusting the client to enforce a server side rule. A permission check implemented as "hide the delete button unless the user is an admin" instead of "reject the delete request server side unless the user is an admin" isn't a secure default at all, it's UI polish. Any check that determines what a user is allowed to do must be enforced where the client cannot bypass it, full stop; client side checks are a UX nicety layered on top, never the control itself.
New team members inheriting the "senior" onboarding template. A subtle least privilege failure: onboarding scripts or IAM templates cloned from a senior/founding engineer's access profile grant every new hire the same broad footprint that person accumulated over years, rather than the minimal footprint appropriate to their actual role. The default template itself needs periodic re scoping, not just individual grants.

Terms used.
Secure default, the behavior a system exhibits when a setting is left unconfigured; should be the safest available option, with anything riskier requiring explicit opt in.
Least privilege, an actor (user, service, key) should hold only the access required for its current task, no more, granted incrementally rather than subtracted from a broad starting grant.
Fail securely (fail closed), when a check errors, times out, or can't complete, the system denies/rejects by default rather than proceeding as if the check passed (the opposite, dangerous behavior is "fail open").
Defense in depth, layering multiple independent security controls so that the failure or misconfiguration of any single one does not result in full compromise.
Open by default entry point, an endpoint/handler that responds unless something actively blocks it (the risky posture for anything non public).
Closed by default entry point, an endpoint/handler that does nothing (404/403) until something actively grants access (the target posture for private surfaces).
Broken object level authorization (BOLA/IDOR), authenticating a caller correctly but failing to verify they're allowed to access the specific resource instance they requested, not just resources of that type in general.
Permissive default, a configuration or check that grants a broad scope of access unless narrowed (the opposite of least privilege by default).
Fail open exception swallowing, a around a security check where the catch path logs and continues instead of denying, silently turning any exception into an access grant.
Scoped credential / token scope, a credential (API key, service token) restricted to a specific, minimal set of operations or resources rather than a blanket grant.
Blast radius, the scope of damage possible if a given control fails or a given credential is compromised; a key lens for deciding what to rewrite first.

Going deeper.
OWASP API Security Top 10, API1:2023 Broken Object Level Authorization and API5:2023 Broken Function Level Authorization are the formalized versions of the "permissive by default" failure mode in this lesson; worth reading against your own audit table. See the corpus guide.
Authorization patterns, this lesson assumes you have somewhere principled to put the ownership/scope check (middleware, policy engine, resource level guard). See for the deeper patterns (RBAC vs ABAC, policy as code engines like OPA) referenced only briefly here.
The next lesson in this ladder, L04, catches some of these same bugs (unhandled exceptions around security checks, hardcoded credentials) mechanically at PR time via static analysis, treat this lesson as the design habit and L04 as the safety net for when the habit lapses.
L08  extends secure by default from application code into infrastructure, least privilege IAM roles, hardened base images, secrets injected at runtime rather than baked into images. Same three principles (secure default, least privilege, fail securely), one layer down the stack.
Security headers  are a specific, high leverage instance of "secure default at the framework level", e.g., a web framework that sets and by default versus one that requires every app to remember to add them.
Fail secure vs. fail safe in safety engineering, the terms originated in physical/industrial safety engineering (a fail secure door lock stays locked on power loss; a fail safe fire door unlocks on power loss so people aren't trapped). Software borrows "fail securely" from the door lock sense: on failure, default to the state that limits an attacker's access, even at the cost of some availability. Recognizing when availability should win instead (rare, and usually only for life safety adjacent systems) is itself a design decision worth writing down, not defaulting into.
Framework "batteries included" security defaults, reading a mainstream framework's own security documentation (Django's security overview, Rails' Secure Headers/CSRF guides, Spring Security's default filter chain) is one of the fastest ways to calibrate what "off the shelf secure default" looks like, and to spot where your team's minimal framework stack is missing the equivalent., a secure default that recurs constantly and deserves its own guide: credentials and API keys defaulting to "injected at deploy/runtime" rather than "committed or hardcoded," the config level sibling of the code level defaults in this lesson.
Cross link forward to L06, once you've rewritten an entry point to fail securely, the natural next question is "how do I prove it stays that way as the code evolves?" That's a test written against the abuse case (what happens when the permission check throws), not just the happy path, the subject of L06.


Part 8. Sast Secrets Pr Checklist.

L04, Catching It Before It's Committed, SAST, Secrets, and the Security PR Checklist.

Intuition.

Picture two versions of the same mistake. In version one, a developer hardcodes an AWS access key to test something locally, means to remove it, forgets, and it merges to main. Three weeks later a bot scanning public GitHub repos finds it and someone's cloud bill spikes by $40,000 overnight from crypto mining instances. In version two, the same developer makes the same slip, but a pre commit hook on their laptop refuses the commit with, and they delete the key and swap in an environment variable before anyone else ever sees it.

Nothing about the developer changed between those two stories. What changed is where the mistake was caught. That's the entire premise of this lesson: security defects are not something you review for at the end, they're something you catch at the same moment the code is created, same as a linter catching a typo, same as a compiler catching a type error. If your linter runs in your editor and your security scanner runs in a quarterly audit, you've built two very different feedback loops, and only one of them changes behavior in real time.

This lesson is about closing that gap: wiring static analysis (SAST) and secret scanning directly into the path code has to travel to reach main, so that "the scanner would have caught that" becomes "the scanner did catch that, before it was a problem."

What's actually happening.

Three distinct mechanisms are doing work here, and it's worth being precise about what each one actually does, because teams that blur them end up with tooling gaps.

Static Application Security Testing (SAST) reads your source code, not running code, not deployed infrastructure, just the text of the program, and pattern matches it against a catalog of known dangerous constructs: string concatenated SQL queries, eval on user input, disabled certificate validation, use of a broken crypto primitive like MD5 for password hashing, XML parsers configured to resolve external entities. It's essentially a linter with a security specific rule set. Tools like Semgrep, CodeQL, SonarQube, and Bandit (Python specific) all do this. Crucially, SAST doesn't know if the vulnerable looking code is actually reachable by an attacker, it flags patterns, not proven exploits. That's the source of the "noise" problem covered below.

Secret scanning is a narrower, higher precision cousin: instead of looking for dangerous patterns, it looks for strings that match the shape of a credential, a 40 character AWS secret key, a block, a Stripe sk live prefix, a JWT with three base64 segments. Tools like Gitleaks, TruffleHog, and GitHub's native secret scanning specialize in this because the failure mode is different from a code quality bug: a leaked secret is exploitable the second it's pushed to a remote, even if the commit is later reverted, because git history keeps it forever and bots crawl public repos continuously. This is why secret scanning belongs at commit time, ideally before the push even leaves your machine, reverting a bad commit doesn't un leak a key that already sat in for five minutes.

Security focused code review is the human layer that neither tool replaces. SAST catches syntactic patterns; it does not catch "this authorization check compares the wrong two IDs" or "this endpoint allows any authenticated user to fetch any other user's invoice by changing a query parameter", that's a logic flaw, not a pattern flaw, and it requires a human (or an LLM with actual context on the feature) reading the diff and asking "what happens if the caller isn't who we expect."

The mental model: SAST and secret scanning are the automated floor, cheap, fast, catches the mechanical stuff, runs on every single commit with zero human effort. Security review is the ceiling, catches business logic and design level flaws that no pattern matcher will ever find, but costs a human's attention, so it's reserved for the PR, not every keystroke.

The workflow.

Here's how this actually gets wired into a real repo, end to end.

1. Secret scanning at commit time (local, pre commit hook).

This is the cheapest, highest value control in this entire lesson, and it should be the first thing you set up because it prevents an unrecoverable class of mistake (once a secret is pushed, rotating it is now mandatory, you can't just "fix the code").

Installed via, this runs on every, scanning only the staged diff (fast, under a second on most commits). If it finds a match, the commit is blocked locally, before anything touches the network.

2. Secret scanning again at the PR/push level (server side, defense in depth).

Pre commit hooks are opt in per developer, someone can, or simply never run on a fresh clone. So the same scan needs to run again server side, where it can't be skipped:

This is the same tool, same rules, just running as a required PR check instead of a local hook. If a secret slips past the local hook, it still can't merge.

3. SAST as a required PR check.

Semgrep with a community ruleset (, or a language specific pack) is a reasonable default: fast, low false positive rate compared to older tools, easy to write custom rules for org specific footguns (e.g., "flag any use of our internal LegacyAuthBypass helper"). CodeQL is the deeper, slower alternative, it builds a semantic model of the code (a queryable database of data flow), catching things pattern matching alone misses, like "user input from this HTTP handler eventually reaches this SQL call three functions later," at the cost of longer CI runtimes.

Both are configured to block the merge on high/critical severity, warn only on medium/low, this distinction is the crux of making the gate survivable, covered in detail below and expanded further in L07.

4. Security focused code review, guided by a PR checklist addendum.

Automated tools don't replace the reviewer, they focus the reviewer. A generic PR template asks "does this work, is it tested, is it readable." A security addendum asks reviewers to specifically look at the handful of things scanners are structurally blind to:

Five items, five yes/no questions a reviewer can answer in under two minutes on a typical PR. This isn't a full threat model (that's L02's job, and only for features that trip the threat model trigger), it's a fast, repeatable sweep that catches the "wait, this new route has no role check" class of bug that SAST will never flag because syntactically the code is fine.

5. Triage the findings, the step teams skip, to their own detriment.

A scanner that fires on every PR and gets ignored is worse than no scanner, it trains developers to click "dismiss" without reading. Every finding gets a disposition, recorded, not just clicked away:

The rule of thumb: every suppression needs a reason, attached to the code, that survives the next reviewer's "why is this suppressed?" question, not a silent dismiss in a web UI that leaves no trail. Most tools support inline suppression comments for exactly this purpose:

That comment does three jobs at once: it silences the specific finding (not the whole file, not the whole rule org wide), it's version controlled next to the code it applies to, and it's a permanent, auditable answer to "who decided this was fine, and why", which is exactly what an auditor or incident responder needs six months later.

Produce the artifact.

Build this against a real repository you control (a side project, a work repo where you have admin rights, or a scratch repo created for this exercise). The artifact has three parts:

Part 1, the wiring. Add both a secret scanner and a SAST tool as either a pre commit hook, a CI check on pull requests, or both. Minimum bar: one tool from each category (secrets, SAST), producing output on a real PR against real code, not a fresh empty repo where nothing fires. If your repo is genuinely clean, temporarily commit an obviously fake test secret (AKIAIOSFODNN7EXAMPLE, AWS's own published example key, is safe to use for this, it's a real format match with no real credential behind it) to confirm the hook actually blocks it, then remove it.

Part 2, the triage table. Run the scanners against your real codebase's history or current state, and produce a table like the one above with every finding the scan actually returned: finding, true/false positive, and the specific action taken (fixed, or suppressed with a written reason). Five findings is a fine minimum if your repo is small and clean, the goal is to demonstrate the triage discipline, not to prove your codebase is riddled with bugs.

Part 3, the PR template addendum. A (or equivalent) containing the 5 item security checklist, committed to the repo so it auto populates on every new PR.

Verification: open (or simulate) a PR against your repo and confirm the CI check appears as a named, required status check, not just a log line buried in a build step nobody reads. If your CI supports required status checks (GitHub branch protection, GitLab merge request approval rules), turn that on for the SAST and secret scan jobs specifically, otherwise the checks run, fail, and get merged past anyway, which is theater, not a gate.

Pitfalls.

Turning on every rule at once and drowning in noise. A fresh SAST integration against an existing codebase of any real size will produce hundreds of findings on day one, most of them low severity or contextually fine. Teams that try to triage all of it at once burn a week, get discouraged, and quietly disable the tool. The fix: start with a small, high confidence rule set (critical/high severity only, OWASP Top 10 category), get it to zero, then widen scope incrementally. A scanner with 5 real findings that get fixed beats a scanner with 500 findings that get ignored.

Scanning only on push to main, not on the PR. If the check runs after merge, you've built a very fast incident detection system, not a prevention system, the vulnerable code already shipped. The check has to gate the merge, not follow it.

No suppression trail, findings get dismissed in a web UI with no reason attached. Six months later nobody, including the person who dismissed it, can tell you why. Worse, the next scan run (after a rule update) may re flag the same "already handled" finding because the dismissal lived in a tool's database, not in the code. Inline suppression comments with a reason, committed alongside the code, survive tool migrations and personnel changes; UI only dismissals don't.

Treating a clean secret scan as proof there are no leaked secrets. Secret scanners only look at what's in the current scan scope, typically the current diff or, if configured, full git history. A secret committed two years ago and never scanned (because the tool was added last month with default shallow scanning) is still live in history and still exploitable. Run a one time full history scan ( scans every commit, not just staged/recent ones) when you first adopt the tool, separate from the ongoing per PR scan.

Secret rotation gets skipped because "we caught it before it merged." If a secret was ever ed and ed, even if the push was blocked, even if the commit was later amended or the branch deleted, treat it as compromised if it existed in any local history that left the machine (pushed to a fork, shared via a bundle, backed up to a cloud synced folder). When in doubt, rotate; a rotated key costs an afternoon, a leaked key that wasn't rotated costs an incident.

SAST as a substitute for security review, not a supplement to it. The most damaging bugs, broken access control, business logic flaws, trust boundary violations, are almost never things a pattern matcher catches, because they're not syntactically wrong, they're contextually wrong. A team that ships with "SAST is green" as their sole security signal will still get breached by an IDOR (insecure direct object reference) bug that reads perfectly clean to a scanner and is exploitable in thirty seconds by a human. The checklist in step 4 exists precisely because it's the only layer that catches that class of flaw.

Blocking merges on tools with a track record of false positives, without a fast override path. If "fix now" is the only allowed outcome and there's no accountable exception process for genuine false positives, developers will find workarounds, disabling the check, force merging with admin rights, or (worst case) writing code specifically to dodge the pattern matcher rather than to be more secure. A gate needs a legitimate, fast, logged escape hatch, or it gets bypassed entirely. This is expanded fully in L07's block vs warn design.

Terms used.
SAST (Static Application Security Testing): analyzes source code without executing it, matching against known dangerous patterns (injection, weak crypto, disabled TLS validation, etc.).
DAST (Dynamic Application Security Testing): the runtime counterpart, attacks a running application, covered in L06; mentioned here only to distinguish from SAST.
Secret scanning: detects credential shaped strings (API keys, tokens, private keys) in code or commit history, distinct from SAST because it matches shape/entropy, not logic patterns.
Pre commit hook: a script that runs locally before completes, able to block the commit outright; configured via tools like the framework.
True positive / false positive: a true positive is a real, exploitable issue; a false positive is a pattern match that isn't actually a security problem in its actual context.
Suppression: deliberately silencing a specific finding, ideally via an inline, version controlled comment with a stated reason, not a silent dismiss.
Required status check: a CI check configured (via branch protection rules) such that a PR literally cannot merge until it passes, the mechanism that turns a scanner from advisory into enforced.
Signal to noise ratio: the proportion of scanner findings that are true positives worth acting on versus false positives that waste reviewer time; the central tuning problem of any SAST rollout.
IDOR (Insecure Direct Object Reference): an authorization bug where an object identifier (like a URL parameter) is trusted without verifying the caller is allowed to access that specific object, a canonical example of a logic flaw SAST cannot detect.

Going deeper.
Semgrep's own registry of community rules (, language specific packs) is the fastest way to get useful SAST coverage without hand writing rules, start there before reaching for CodeQL's deeper but slower semantic analysis.
Gitleaks and TruffleHog both support full history scanning; run one of them once, org wide, as a one time audit even if your PR time scanning is already solid, it answers "is there anything already leaked that we haven't caught yet."
See./owasp top 10/ index.md for the vulnerability categories SAST rulesets are built around, this lesson is the mechanism for catching them, the OWASP guide is the catalog of what you're catching.
See./secrets management/ index.md for what happens after a secret is caught or leaked, rotation, vaulting, and injection patterns that reduce how much damage a single leaked credential can do.
See./code review/ index.md for the general review discipline this lesson's security checklist plugs into as an addendum, not a replacement.
L05 (./L05 dependency supply chain hygiene.md ) extends this same "catch it before merge" philosophy to a class of vulnerability SAST doesn't touch at all: known CVE bugs living in your dependencies rather than your own code.
L07 (./L07 cicd security gates.md ) goes deep on the block vs warn threshold design and exception process this lesson only sketches, read it before rolling this out to a team larger than a handful of people, since gate design is where most real world SAST rollouts succeed or fail.


Part 9. Dependency Supply Chain Hygiene.

L05, Your Dependencies Are Part of Your Codebase.

Intuition.

You review every line of code your team writes. You do not review every line of code your team imports, and that import graph is almost certainly 10 100x bigger than your own codebase. A typical mid size Node service has maybe 30,000 lines of first party code and 300,000+ lines of node modules. Nobody on your team wrote that code, nobody on your team read that code, and yet it runs with the same privileges as the code you did write: same filesystem access, same network egress, same environment variables, same production database credentials in scope.

The mental model shift this lesson asks for is one sentence: a package.json diff is a code diff. Someone bumping lodash from to, or adding as a new transitive dependency, has changed what code runs in production exactly as much as someone editing checkout.ts. If your PR process gates the checkout.ts change on tests and review, and lets the lockfile change sail through with an approving emoji, you have built a security process with a hole in it shaped exactly like.

The famous failure mode here isn't exotic, it's (2018): a popular npm package's maintainer handed off ownership to a stranger who added a dependency that stole Bitcoin wallet keys from downstream apps, and it sat in production for months before anyone noticed, because nobody treats a diff as something worth reading. Or (2024): a multi year social engineering campaign to become a trusted co maintainer, culminating in a backdoor hidden in build scripts that almost shipped in major Linux distros. Or the plain, boring, constant drumbeat: a CVE gets published against a transitive dependency three levels deep that half your services pull in without anyone choosing to.

The fix isn't "run once a quarter." It's: make dependency changes visible at the same moment and in the same tool as code changes, and make the scanner block the merge the same way a failing test blocks the merge.

What's actually happening.

Three separate risks get lumped under "dependency security," and conflating them is why teams either over block (and get bypassed) or under block (and get owned):

1. Known vulnerabilities (CVEs) in code you already depend on. A library you pinned two years ago gets a CVE disclosed today. Nothing in your code changed; the risk landscape did. This is what tools like, Dependabot, Snyk, and Trivy primarily catch, they diff your dependency tree against a vulnerability database (the OSV database, GitHub Advisory Database, NVD).

2. Newly introduced risk at PR time. Someone adds a new dependency, or bumps an existing one, in this PR. This is a change event, and change events are exactly what code review exists to gate. This is the part most teams skip, they have a nightly Dependabot scan of main, but nothing stops a vulnerable package from merging today and getting caught next Tuesday.

3. Supply chain compromise, not a bug in the package, but malice injected into the package itself. Typosquatting (reqeusts instead of requests), a maintainer account takeover, a malicious install script (postinstall hooks are a favorite vector), or a poisoned build pipeline upstream (this is what was). CVE scanners are mostly useless here because there's no CVE yet, the badness is brand new and nobody's filed a report. This category needs different controls: lockfile integrity, provenance/attestation checks, and, bluntly, not auto updating to whatever the latest tag says the moment it's published.

Version pinning discipline sits underneath all three. "Pinning" isn't one thing:

The practical rule: lockfiles are not optional, and lockfile diffs get reviewed like code diffs. A PR that bumps package.json but the lockfile shows six unrelated packages also changed transitive versions is a PR where the reviewer's job is to ask "why did that move," not rubber stamp it.

Worked example, triaging one real CVE. Say the scanner flags, a HIGH severity issue in axios that leaks the cookie to third party hosts when following redirects. Here's the actual decision sequence a reviewer runs, not just a severity lookup:
Is it reachable? Do we use axios to make cross origin requests with cookies attached, or is it strictly server to server with no cookie jar involved? If the vulnerable code path, redirect following with credentials, is never exercised by how we call the library, the severity score is HIGH but our exposure is near zero. Some SCA tools (Snyk, Semgrep's Supply Chain, GitHub's Dependabot with call graph analysis) do this reachability check automatically; most don't, and a human has to reason about it.
Is a fix available? Yes, patches it. That collapses the decision: fix exists, plausible exposure, directly declared dependency becomes block, bump the version.
What if no fix existed yet? Then it drops to the "no fix available, directly used" row of the policy table, still blocks, but the remediation isn't "upgrade," it's "patch around it" (strip the cookie manually, pin, or swap libraries) with a documented mitigation attached to the PR, not a silent exception.
Is this transitive? If axios isn't in our package.json at all but is three levels deep under some other SDK, the fix might not be a one line bump, it might require waiting on the parent package to update, which is exactly the "block on something you can't fix yourself" trap the policy table calls out. That's when it degrades to warn with ticket and SLA instead of a hard block, so the team isn't stuck unable to ship anything until an upstream maintainer responds.

Severity alone is a starting point, reachability and fix availability decide whether it's a block, a mitigation, or a tracked warning.

This is the muscle the policy table is trying to build into a reflex: severity alone is a starting point, not a verdict. Reachability and fix availability are what actually separate "fix this today" from "track this and move on."

The workflow.

Here's the loop that makes dependency review a PR time habit instead of a quarterly fire drill.

Step 1, SCA runs on every PR, not on a schedule.
Software Composition Analysis (SCA) is the umbrella term for "scan my dependency tree for known vulnerable packages." The tool matters less than the trigger: it has to run as a required CI check on every pull request that touches a manifest or lockfile, exactly like your unit test suite. A nightly cron job on main tells you about a problem after it's already in production for a day; a PR check tells you before it merges.

The filter matters, you don't want this eating CI minutes on every doc typo, but you do want it running on literally every manifest/lockfile touch, not "the ones someone remembered to flag."

Which tool to run is a real decision, not a coin flip, they trade off differently on cost, reachability analysis, and how many ecosystems they cover in one config:

For a first rollout on one repo, Trivy or the already running Dependabot alert (promoted to a required check) gets you 90% of the value with the least new infrastructure. Reachability aware tooling is a step two investment once the block vs warn policy exists and the team is fighting false positives, not a prerequisite for starting.

Step 2, decide, in writing, what blocks and what warns.
This is the policy artifact, and it has to exist before the first false positive fight happens in a PR thread, because that's a terrible time to be improvising security policy under social pressure from someone who wants to ship. A workable starting point:

The exception process has to be as concrete as the block rule: who can approve an override, where the approval is recorded (a labeled PR comment, not a Slack DM that evaporates), and a re review date so "temporary exception" doesn't quietly become permanent. A common pattern:

If your suppression mechanism is a checkbox in a SaaS dashboard that nobody else on the team can see, you don't have an exception process, you have an unaccountable bypass. Put it in the repo.

Exceptions also need a governance rhythm, not just a file format. A lightweight version that scales down to a single team: the security champion (see L11) pulls every / entry across the org's repos once a month, checks expiry dates, and either closes the ones with a fix now available or re approves with a fresh expiry and a note on why it's still open. Skipping this turns "temporary, 90 day exception" into permanent unreviewed risk, the file sits there quietly outliving everyone who remembers why it was added.

Step 3, pin, and review the diff of the pin.
Lockfiles get committed. PR reviewers are expected to actually open the lockfile diff on dependency bump PRs, most review tools collapse large generated diffs by default, so this has to be a stated review expectation, not an assumption. Bot authored bump PRs (Dependabot, Renovate) still go through the same SCA gate and the same human glance before merge; "the bot did it" is not an exemption.

Step 4, separate "update available" noise from "action required" signal.
Dependabot alone, left unconfigured, will open forty PRs a week for patch bumps nobody asked for. Group them (Renovate and Dependabot both support scheduling/grouping config), and reserve the urgent, individual, block worthy treatment for things that actually clear the severity bar above. Otherwise the team learns to ignore the bot, and ignoring the bot is how the one PR that mattered gets merged unread.

Step 5, cover every manifest in the repo, not just the one you thought of first. Monorepos and polyglot services routinely have more than one dependency manifest: a root package.json for tooling, a, a, maybe a Dockerfile pulling OS packages via. A gate wired to watch package.json at the repo root silently ignores a requirements.txt two directories over. Walk the actual repo tree before writing the filter, don't assume there's one manifest because there's one primary language.

Step 6, treat install time scripts as their own risk, separate from CVEs. This is the category 3 control the workflow above hasn't touched yet: SCA scanning tells you about known bad versions, but it says nothing about a package that runs arbitrary code the moment executes, via preinstall/postinstall hooks, the exact mechanism the compromise and multiple typosquat campaigns used. Where feasible, run CI installs with scripts disabled  and maintain an explicit allowlist of the handful of packages (native module builders like based packages, mostly) that legitimately need a build step, re enabling scripts only for those. This doesn't replace SCA, it closes a gap SCA structurally can't see, because there's no CVE for "this package's install script phoned home," at least not until someone's already been hit and reported it.

Produce the artifact.

The artifact for this lesson is two things: a working PR time SCA gate on one real repo, and a written block vs warn policy. Do it in this order.

1. Wire the scanner into CI as a required check.

Using GitHub Actions + Trivy (works for npm, pip, and most ecosystems without extra config) as shown in the workflow above. Commit. Then, in the repo's branch protection settings, mark the sca job as a required status check, not just "runs," but "must pass to merge." This is the step people skip: a scan that runs but doesn't gate the merge button is a suggestion, not a control.

2. Prove it blocks, on a throwaway branch.

Watch the check run and fail. Capture it, a screenshot of the red X on the required check, plus the scanner's own output naming the CVE, severity, and fixed version. That artifact (screenshot + log) is your proof the gate is real, not aspirational. Close the PR without merging; delete the branch.

3. Write the block vs warn policy as a checked in doc.

That's the full artifact: a real, merge blocking CI check on a real repo; a captured failure demonstrating it actually blocks; and a written, checked in policy stating what's a hard stop versus a comment.

Pitfalls.

Alert fatigue from unscoped severity thresholds. Blocking on every LOW severity finding trains the team to click through the gate without reading it, and once that habit forms, they click through the CRITICAL ones too. Tune the threshold to CRITICAL/HIGH with fix available for blocking; everything else is signal, not a wall.

Scanning main only, not PRs. A nightly scan tells you what's already wrong. It's not worthless, it catches CVEs disclosed after a package was already merged clean, but it cannot be your only control, because it always finds out after the fact.

"The bot merged its own PR." Auto merge configured for Dependabot/Renovate bump PRs, with the SCA check bypassed or not actually wired as required. Verify the required check config applies to bot authored PRs the same as human ones, GitHub Actions branch protection sometimes has separate settings for this that people forget to enable.

Confusing "no CVE found" with "safe." A brand new malicious package, or a compromised release published an hour ago, will not have a CVE yet, CVE assignment lags disclosure by days to weeks. SCA tooling is necessary but not sufficient for the supply chain attack category (see L05's category 3 above); pair it with lockfile diff review and, for high risk repos, provenance verification (see Going Deeper).

Pinning everything and never updating. The overcorrection: freeze all versions forever to avoid "unreviewed change," and now you're running a two year old vulnerable version deliberately because updating feels risky. Pinning is about controlling when the change happens and reviewing it when it does, not preventing it from ever happening. Stale pins are their own vulnerability class.

Treating "warn" as "ignored." If MEDIUM severity findings post a PR comment that nobody reads and nothing tracks, "warn" is theater. Warn tier findings still need a destination, a dashboard, a weekly triage, a ticket, or the tier is doing nothing but generating noise nobody's accountable for.

Dev dependencies waved through. "It's just a build tool, it doesn't ship to prod" is true right up until the build tool's postinstall script runs in CI with access to your deploy secrets. (2018) and multiple npm postinstall script attacks specifically targeted dev/build tooling because teams reflexively treat it as lower risk. Scope your SCA policy to include devDependencies, at least for the supply chain compromise category.

License risk gets bundled in and then ignored. Some SCA tools also flag license violations (GPL in a closed source product, etc.). That's a real but different risk from CVEs, don't let a license flag block a security critical CVE fix, and don't let CVE fatigue bury a legal problem. Keep the two categories visibly separate in whatever policy doc and dashboard you use.

One manifest covered, three others silently uncovered. The classic monorepo gap from Step 5 of the workflow: the gate was set up against the manifest someone happened to be looking at, and a second language or a second package.json in a subdirectory never got wired in. Nobody notices until a vulnerable dependency in the uncovered half of the repo ships clean through a gate that looked comprehensive. Audit the actual file tree for manifests before declaring the gate "done," and re audit whenever a new service or package is added to the repo.

Terms used.
SCA (Software Composition Analysis): scanning a dependency tree against a vulnerability database to find known CVE packages, distinct from SAST (which analyzes your own code).
CVE (Common Vulnerabilities and Exposures): a unique ID for a publicly disclosed security flaw in a specific piece of software.
Transitive dependency: a package your dependency depends on, which you didn't choose directly and may not even see in your top level manifest.
Lockfile: a generated file (, poetry.lock, Cargo.lock, Gemfile.lock) that pins the exact resolved version and hash of every package in the tree, so installs are reproducible.
Typosquatting: publishing a malicious package under a name that's a common misspelling of a popular legitimate package.
Supply chain attack: malicious code injected into a dependency itself (via maintainer compromise, build pipeline compromise, or a malicious contribution), as opposed to an accidental vulnerability.
SBOM (Software Bill of Materials): a machine readable manifest listing every component (and often every transitive component) in a piece of software, increasingly a compliance requirement, and a prerequisite for fast "are we affected by this CVE" answers org wide.
Provenance / attestation: cryptographic proof of where a build artifact came from and what process produced it (e.g., SLSA framework, npm's provenance attestations), aimed squarely at the "was this actually built from the source it claims to be" problem that CVE databases can't answer.
Policy as code: encoding the block/warn policy as a config file checked into the repo (like the example above) rather than a setting buried in a dashboard, so the policy is versioned, reviewable, and diffable like everything else.

Going deeper.
The existing supply chain security guide covers the broader landscape this lesson only samples, SBOMs in depth, SLSA provenance levels, build pipeline hardening, and reproducible builds. Start there for the org wide supply chain program; this lesson is the PR time habit that program depends on.
secrets management, a postinstall script from a compromised dependency is one of the most common vectors for exfiltrating secrets from CI; that guide covers the injection side of keeping secrets out of reach even when a dependency goes rogue.
cicd pipelines, for the mechanics of wiring required status checks, branch protection, and how SCA sits alongside SAST and test gates in a single pipeline.
Sibling L04, SAST, Secrets, and the Security PR Checklist, the code you wrote counterpart to this lesson's code you imported focus; together they're the two halves of "what gets scanned before merge."
Sibling L07, Security Gates in CI/CD, generalizes the block vs warn policy pattern built here to every gate type (SAST, DAST, SCA, secrets), including the accountable exception process in full.
For the specific incidents referenced above: research "event stream npm backdoor 2018" and "xz utils backdoor CVE 2024 3094", both are widely written up post mortems and worth reading end to end once, since they're the canonical case studies for why category 3 (supply chain compromise) needs different controls than plain CVE scanning.
OSV.dev (the Open Source Vulnerability database) and the GitHub Advisory Database are the two vulnerability sources most SCA tools draw from, worth knowing directly so you can sanity check a scanner's findings instead of treating the tool as an oracle.


Part 10. Testing For Abuse Cases.

L06, Testing for What Breaks on Purpose.

Intuition.

Every feature you ship gets tested against its use cases before it ships. Does login work with the right password? Does the invoice export produce a PDF? Does the approval button move the record to "approved"? Nobody skips that testing, it's how you know the feature does what the ticket asked for.

Almost nobody does the mirror image work: does login fail closed when the password is wrong in a way that leaks whether the account exists? Does the invoice export refuse to hand you someone else's invoice if you edit the ID in the URL? Does the approval button let a submitter approve their own expense report by replaying a request with a different role claim? Those aren't edge cases in the "did we handle nulls" sense, they're the abuse cases: the ways a motivated, adversarial user tries to make the feature do something it was never supposed to do.

The instinct in most shops is to defer all of that to "the pen test", an external team that shows up once a year, pokes at the app for two weeks, and hands back a PDF. That works about as well as deferring all functional testing to a single manual QA pass before every annual release. By the time the pen tester finds the IDOR in your invoice endpoint, it's been in production for eleven months, and fixing it now means a hotfix, a client notification, and an uncomfortable conversation about how long it was exploitable.

The fix isn't "do more pen testing." It's the same shift left move as the rest of this guide: abuse case testing becomes a test category, sitting next to your unit tests and your functional integration tests, written by the feature team, run in CI, and reviewed in the same PR as the feature. The annual pen test doesn't go away, it changes job. It stops being the only place security bugs get caught and becomes the audit that checks whether your continuous abuse case testing is actually working, plus the one thing your CI genuinely can't do: a human with intent chaining unrelated small issues into a real exploit.

There's a compliance trap hiding in the old model too. "Do you conduct an annual penetration test?" is a stock question on every SOC 2 and vendor security questionnaire, and it's tempting to treat a "yes" there as evidence the product is being tested for security. It's evidence a report was filed once a year, it says nothing about the eleven months in between, and auditors increasingly know the difference. A shop that can also answer "yes, and here's the abuse case suite that runs on every PR, plus the DAST and fuzz jobs that run nightly" is answering a materially different, truer question, and it's the one a technically literate customer or auditor will actually ask as a follow up.

What's actually happening.

There's a structural reason security testing gets left out of the normal test suite: functional tests and security tests are validating different contracts.

A functional test asks: "given valid input from a legitimate actor, does the system produce the correct output?" It's written from the spec. Someone can write it by reading the ticket.

A security test asks: "given input crafted by someone who has read the same spec and wants to break its guarantees, does the system refuse safely?" It's written from the threat model, not the spec, which is exactly why it doesn't show up for free when a developer writes tests from the acceptance criteria. Nobody puts "reject a JWT signed with " in a user story. It has to be derived deliberately from the abuse cases identified during design (see./threat modeling/ index.md and L02's design doc security requirements), and then written as a test the same way you'd write a test for the happy path.

This is why "we have 95% test coverage" and "we have no idea if this is exploitable" comfortably coexist in the same codebase. Coverage tools count lines executed, not adversarial inputs attempted. A test suite can execute every branch of your authorization check while never once trying to call the endpoint as the wrong user.

Three testing techniques do the abuse case work, and they sit at different points in the pyramid because they answer different questions:
Abuse case tests (unit/integration layer): specific, deterministic tests derived from a specific threat, "user B cannot fetch user A's invoice," "a request without the approver role gets 403 on the approve endpoint." These are exactly like functional tests in shape and tooling; they just assert the negative outcome (denied, rejected, rate limited) instead of the positive one.
Fuzzing (component/nightly layer): instead of one crafted input, you throw thousands of generated or mutated inputs at a function or endpoint and watch for crashes, hangs, memory issues, or invariant violations. It finds the boundary cases a human wouldn't think to write, the off by one in your PDF parser, the malformed multipart body that takes down the file upload handler.
DAST, Dynamic Application Security Testing (staging/nightly layer): an automated scanner drives your running application from the outside, the way an attacker would, no source code access, just HTTP. It finds the stuff that only exists at runtime: missing security headers, verbose error pages, reflected input, endpoints nobody remembered were exposed.

None of these three replace each other, and none of them replace a human pen tester. Fuzzing finds crashes, not business logic flaws, a fuzzer will never realize that approving your own expense report is a problem, because syntactically the request is perfectly valid. DAST finds what's visible from outside, but it has no idea your route exists if nothing links to it. Abuse case tests only cover the abuse cases someone thought to write, they're only as good as the threat model behind them. And nothing automated can chain "the password reset endpoint leaks whether an email exists" plus "the support widget lets you view any ticket by ID" into a full account takeover, that lateral thinking is what you still pay a pen tester for.

The same cost of fix economics from L01 apply inside this category, not just across the SDLC as a whole. An authz bypass test written as a unit test and caught in a 3 second CI run costs a developer a diff comment. The identical bug caught by the nightly DAST scan costs a triage meeting and a staging redeploy. Caught by the annual pen test, it costs a scramble, a patch release, and possibly a disclosure conversation with customers. Caught by neither, found by an actual attacker, it costs whatever the incident costs. The three automated techniques exist specifically to move as many abuse cases as possible into that first, cheapest bucket, leaving the pen test to find the handful that genuinely require a human.

Each abuse case category tends to map to a recognizable probe technique, useful as a starting checklist when a feature's threat model doesn't spell out test cases explicitly:

The workflow.

1. Abuse cases already exist, pull them, don't invent them fresh. If L02 was followed, the design doc or threat model for the feature already lists abuse cases (who might misuse this, and how). If it wasn't, retrofit, or a feature predates the practice, spend ten minutes on the STRIDE lite pass from L02 before writing tests. You cannot write a security test for a threat nobody named.

2. Translate each abuse case into a concrete, runnable test. The translation rule is mechanical: the abuse case is "attacker does X to achieve Y"; the test is "perform X, assert Y did not happen, and assert the system responded the way a well behaved system should" (403, not 500; a generic error, not a stack trace; a logged security event, not silence).

3. Place each test at the cheapest layer that can actually catch it. This is the test pyramid discipline applied to security tests specifically:

Pushing a test down a layer is always a win if it still catches the bug, a unit test that fails in 40ms beats a DAST scan that fails in staging six hours later. Reserve DAST and fuzzing for what genuinely can't be caught earlier: things that only exist once the app is actually running, or inputs too numerous for a human to enumerate by hand.

4. Automate what you can; checklist what you can't (yet). Authz bypass and injection tests are almost always automatable in the same suite as your functional tests, that's the point, they are functional tests, just negative ones. Some abuse cases resist clean automation early on (a race condition in a payment webhook, a business logic chain across three services), those go on a manual security test checklist attached to the PR or the release, with an explicit owner and a tracked backlog item to automate them later. A checklist item that never gets revisited is a checklist item that will silently stop being checked; treat "still manual after two quarters" as a smell, not a steady state.

5. Wire the automated tests into CI as a gate, not a report. A security test that runs but doesn't block the pipeline is a security test nobody will fix under deadline pressure. See L07 for how these tests earn a place in the block/warn gate structure, the short version is: authz bypass and injection tests you've had time to make reliable should block the merge like any other broken test; DAST and fuzzing findings, which have a higher false positive rate and take longer to triage, usually start in warn mode and graduate to blocking once the signal is trustworthy (same signal vs noise discipline as L04's SAST triage).

6. Scope and cadence the human pen test around what automation doesn't cover. Don't pay a pen tester to manually try SQL injection on every field, your DAST and abuse case tests should already do that continuously, and re finding it in the annual report is a waste of the engagement. Instead, scope the pen test at:
New high risk surfaces since the last engagement (new auth flow, new payment integration, new multi tenant boundary).
Business logic and chained attacks that require a human adversary's creativity, the things a scanner structurally cannot find.
A light "did the last report's findings actually get fixed" verification pass.

Cadence follows risk, not the calendar: annually is a reasonable floor for a stable low risk app; a fintech or healthcare product handling new regulated data flows, or one that just had a major architecture change, should trigger an out of cycle pen test rather than waiting for the anniversary. If "we pen test annually" is the entire security testing strategy, that's the failure mode this lesson exists to fix, see Pitfalls below.

7. Give abuse case tests their own fixtures, don't borrow production shaped data. A test that fetches "another tenant's record" needs a second, genuinely separate tenant fixture in the test database, not a second row that happens to share a foreign key. It's tempting to reuse the same seed data as the functional tests and just swap a token; that quietly hides IDOR bugs where isolation is enforced at the query builder level for the happy path but falls through for anything the fixture generator didn't anticipate. Build role/tenant fixtures (submitter a, submitter b, approver team 1, approver team 2) as first class, reusable test infrastructure, the same way you'd maintain functional test fixtures, this is what makes abuse case tests cheap to write for the next feature too.

Wiring this into CI concretely (illustrative GitHub Actions excerpt, showing where each layer sits relative to the pyramid table above):

The split matters more than the exact tool: fast, deterministic abuse case tests block every PR because they're cheap and reliable; DAST and fuzzing run on a schedule because they're slower and noisier, and they get promoted from informational to blocking once the false positive rate is low enough that a red build means something real (see L07).

8. Keep a visible trace from abuse case to test, and treat gaps as findings. A one column addition to the design doc's threat model table, "test: ✅ test submitter cannot approve own report" or "test: ❌ tracked in JIRA 1234", turns "did we test this" from a question someone has to go dig for into something visible in the same document a reviewer already reads. Without this, coverage silently rots: a threat model lists eight abuse cases at design time, five get tests in the initial PR, and the other three are quietly forgotten because nothing surfaces the gap again. This is a five minute addition per feature and it's the single cheapest way to keep this whole practice from decaying into "we did it once, for one feature, eighteen months ago."

Produce the artifact.

Feature under test: Expense report approval API in a B2B SaaS product. submitter role creates and submits expense reports; approver role (a manager) approves or rejects them; fetches a report; approves one.

Abuse cases pulled from the design doc's threat model:
A submitter approves their own expense report (authz bypass, privilege boundary).
A user fetches or approves another team's expense report by guessing/incrementing the ID (authz bypass, IDOR).
The free text "comment" field on rejection is rendered unsanitized elsewhere in the app (injection, stored XSS) or passed into a downstream SQL query unparameterized (injection, SQLi).
The amount field accepts a negative number, reversing a reimbursement into a debt with no validation (boundary/business logic input).
The receipt attachment upload accepts an oversized or malformed file that crashes the PDF thumbnail generator (boundary/fuzz input, resource exhaustion, parser crash).

Mapped against the abuse case category table above: number 1 is a vertical authz bypass, number 2 is horizontal/IDOR, number 3 is injection, number 4 is boundary/business logic, and number 5 is fuzz/malformed input, five of the six general categories represented in one feature's threat model, which is typical; the sixth, rate/volume abuse, didn't come up here because approval actions are already constrained by workflow state, but it would for a feature like the password reset flow.

Five abuse cases, five security test cases, each placed in the pyramid:

Worked example, test number 1 and number 2, written as an integration test (pytest style, illustrative):

Worked example, test number 5's fuzz harness (property style, illustrative, e.g. with Hypothesis or a coverage guided fuzzer like Atheris for the parser itself):

DAST placement for this feature: nightly OWASP ZAP baseline scan against staging, targeting the routes with authenticated sessions for both roles, checking for missing on the report data (financial data shouldn't be cached), verbose error responses, and auth bypass via HTTP method mismatch (e.g., does PUT on the approve route skip the check that POST enforces?).

Manual checklist item (not yet automated, tracked as a follow up ticket): "Chained IDOR + comment injection, verify a submitter can't use the rejection comment field on their own report to inject a payload that executes when an approver from another team views a shared dashboard." This is exactly the kind of cross feature chain that's cheap for a human pen tester to try and expensive to automate well; it goes on the manual checklist now and gets raised as a specific scope item for the next pen test engagement rather than sitting untested indefinitely.

Graduation path for the checklist item: once the shared dashboard rendering path is stable and there's an automated way to seed two teams' data and drive a headless browser check of the rendered output, this item moves from the manual checklist into the same integration suite as tests number 1 number 4, and the checklist shrinks by one line. The manual checklist is meant to be a shrinking backlog, not a permanent parking lot, an item that's been manual for three release cycles with no automation attempt is itself worth flagging in the next retro.

Ownership: the feature team that wrote the expense approval endpoint owns tests number 1 number 4 the same way they own the functional tests, they're in the same PR, the same file, reviewed by the same reviewer. The fuzz corpus for number 5 is owned by whoever owns the shared file upload/attachment library, since it exercises shared parsing code other features reuse. This mirrors the distributed ownership model in L10: security testing doesn't have a separate team writing separate tests after the fact, the feature team writes them, with a security champion or the design doc's threat model as the source of truth for which abuse cases matter.

Pitfalls.

Pen test theater. The annual report gets filed, the findings get a Jira ticket each, and six months later nobody can say which ones actually got fixed versus quietly aged out. Fix: every pen test finding becomes an abuse case test in the suite once it's fixed, so "did we fix it" is answered by CI, not by memory. A finding that can't be turned into a regression test hasn't really been fixed, it's been fixed once.

Only testing the happy path's authorization, not its inverse. Teams write "approver can approve" and stop. The bug is never in what's allowed, it's in what should have been denied and wasn't. For every "X can do Y" functional test, ask "who else can hit this same code path, and did we assert they get denied?" That inverse test is usually missing entirely, not just weak.

DAST run once, against stale staging, right before a release. By the time findings come back, the release is already tagged and everyone wants to ship. DAST needs to run continuously against an environment that reflects current main, on a cadence that gives time to triage before it becomes a release blocker, nightly against staging, not "the week before launch."

Fuzzing that runs but nobody reads. A fuzz job that's green because it silently caught an exception and moved on isn't finding anything, it's laundering crashes into "pass." Fuzz harnesses need explicit crash/hang/timeout detection wired to fail the job and file an issue, and someone needs to own triaging that queue, the same signal vs noise ownership problem as SAST in L04.

Security tests treated as a separate, lower priority suite. If is what gates merges and is a manual "run it sometime" step, it will stop being run under any deadline pressure. It needs to be the same command, the same CI job, the same red build blocks merge treatment as everything else, see L07.

Confusing "we fuzz" with "we abuse case test." Fuzzing is excellent at parser crashes and terrible at business logic, a fuzzer has no concept of "expense reports shouldn't approve themselves." Shops that only fuzz and skip authz bypass tests have covered maybe a third of the abuse case surface and don't realize it.

Scoping the pen test as "test everything" with no guidance. A pen tester handed the whole app with no context re finds the same IDOR class your automated tests already catch and burns the engagement's time budget on ground your CI covers every night. Hand them the design doc's threat model, the diff since the last engagement, and an explicit "we already automated X, Y, Z, go deeper on business logic and chaining" brief.

Abuse case tests that share fixtures with the happy path. As covered in workflow step 7, reusing the same seed data with a token swap instead of building genuinely isolated tenant/role fixtures will pass tests that would fail against real cross tenant data, because the fixture generator's own shortcuts happen to preserve isolation by accident.

DAST scanning an environment that doesn't resemble production. A scan against a staging with debug mode on, a permissive CORS config nobody would ship, or a WAF/CDN layer that isn't replicated will produce both false positives (findings that never reach real users) and, worse, false negatives (a header that's only set correctly by the production load balancer, never by the app itself, so the scan reports "fine" while prod is actually exposed). Staging's security relevant configuration, headers, rate limits, WAF rules, TLS termination, needs to mirror production, not just its functional behavior.

Skipping rate/volume abuse because it "isn't a vulnerability." Teams write authz and injection tests and stop, leaving no test for what happens when a legitimate action is repeated far beyond human cadence, password reset spam, scripted enumeration of valid usernames via a login form's error message, an approval endpoint hammered to win a race condition. None of these are a CVE in a single request; all of them are the abuse case in the row above titled "rate/volume abuse," and none show up unless someone deliberately writes a test for repetition, not just for a single crafted payload.

Treating "it returned a non 200" as sufficient. A test that asserts passes even if the server 500'd with a full stack trace in the body, which is itself a disclosure bug. Assert the specific expected status (403, not "anything but 200") and assert the response body doesn't leak internals; a crash is not the same thing as a correctly denied request, and a lazy assertion will let the difference through.

Terms used.
Abuse case, the adversarial mirror of a use case: not "what should this feature do," but "what is someone trying to make this feature do that it shouldn't." Source material comes from threat modeling (./threat modeling/ index.md ), not from the acceptance criteria.
Security test, any test asserting a negative security property (access denied, input rejected, no data leaked, no crash) rather than a functional positive outcome. Same tooling and layer discipline as functional tests; different assertions.
SAST vs. DAST, SAST (L04) analyzes source code without running it, pre merge. DAST analyzes the running application from the outside, black box, post deploy to staging. They catch different bug classes and neither substitutes for the other.
IAST (Interactive Application Security Testing), instrumentation inside a running app (often during functional/QA testing) that combines some of SAST's code visibility with DAST's runtime coverage; less common than SAST/DAST but worth knowing as a middle ground.
Fuzzing, feeding a function or endpoint large volumes of generated, mutated, or random input to surface crashes, hangs, or invariant violations. Coverage guided fuzzers (e.g., Atheris, AFL style engines) mutate inputs based on which code paths they newly reach; simpler property based testing (e.g., Hypothesis) generates structured random inputs against declared invariants.
IDOR (Insecure Direct Object Reference), an endpoint that trusts a client supplied identifier (an ID in a URL or body) without verifying the caller is authorized for that specific object. The single most common authz bypass abuse case in CRUD APIs.
Boundary testing, asserting behavior at the edges of valid input (min/max, empty, negative, oversized, wrong type, wrong encoding) rather than only the expected middle of the range case.
Test pyramid, the shape (many fast unit tests, fewer integration tests, fewer still slow end to end/UI tests) that keeps a suite fast and reliable. This lesson layers security tests onto the same pyramid rather than treating them as an orthogonal, separately scheduled activity.
Pen test (penetration test), a time boxed, scoped, human led attempt to compromise a system, contracted internally or externally. Distinct from a red team engagement, which is broader, often unannounced to defenders, and tests detection/response as much as the vulnerability itself (see./incident response/ index.md ).
Bug bounty, an always on, crowd sourced complement to periodic pen testing; useful for continuous external eyes on production but not a substitute for scoped testing of pre release features, since bounty hunters only see what's already shipped.
Security regression test, a test written specifically because a real vulnerability was found (by a pen tester, a scanner, or an incident) and fixed, to guarantee it can't silently return. See L09 on feeding incidents back into the test suite.
Negative testing, the broader QA term for asserting a system correctly rejects invalid or unexpected input; abuse case testing is negative testing specifically motivated by an adversary rather than by user error.
Fail closed / fail open, whether a system defaults to denying or allowing access when a check errors out instead of returning a clean true/false. Abuse case tests should include the check itself throws case, asserting the system fails closed (see L03's secure defaults discipline).
Scoping document (pen test), the written agreement defining what's in bounds, what's off limits (e.g., production data destruction, social engineering), and what context the testers are given up front; the lever that keeps a pen test from re covering ground your automation already owns.

Going deeper./owasp top 10/ index.md, the standard catalog of injection, broken authz, and other abuse case categories to seed test derivation from when a feature's threat model is thin./testing in ci/ index.md, the general CI test pyramid and gating mechanics that security tests plug into; this lesson assumes that foundation and extends it./threat modeling/ index.md, where abuse cases originate; L06's tests are only as good as this input./authorization/ index.md, deeper treatment of authz models (RBAC/ABAC, tenant isolation) that authz bypass and IDOR tests are validating against./quality assurance/ index.md, general test design technique (equivalence classes, boundary value analysis) that boundary/fuzz abuse case tests borrow directly from./incident response/ index.md, how a found vulnerability (via pen test or production incident) turns into both a fix and the regression test described in Pitfalls; see also L09 for the upstream feedback loop version of this.
Tools and standards worth knowing by name, not necessarily adopting wholesale: OWASP ZAP and Burp Suite for DAST; ffuf for HTTP fuzzing/content discovery; Hypothesis (Python) and Atheris (coverage guided) for fuzzing/property testing; the OWASP Application Security Verification Standard (ASVS) as a checklist for deriving abuse cases when a feature's threat model is thin; the Penetration Testing Execution Standard (PTES) for what a well scoped pen test engagement looks like end to end.
Sibling lessons in this guide: L01 (./L01 cost of fix curve.md ) is the economics argument this lesson applies at the test category level; L02 (./L02 security in the design doc.md ) is where abuse cases get identified in the first place; L03 (./L03 secure by default.md ) covers the fail closed defaults these tests verify; L04 (./L04 sast secrets pr checklist.md ) covers the sibling pre merge discipline (static, not dynamic) with the same signal vs noise triage lesson; L07 (./L07 cicd security gates.md ) covers how these tests earn block vs warn status in the pipeline; L09 (./L09 closing the feedback loop.md ) covers how a pen test finding or incident becomes a permanent addition to this suite rather than a one time fix; L10 (./L10 secure sdlc program design.md ) covers the org wide ownership model this lesson's "who owns which test" section assumes.


Part 11. Cicd Security Gates.

L07, The Pipeline Won't Ship What It Can't Verify, Security Gates in CI/CD.

Intuition.

By the time you reach this lesson, a real team following L04, L06 has accumulated a pile of security tooling: Gitleaks catching secrets, Semgrep flagging dangerous patterns, Trivy diffing the dependency tree against CVE feeds, a handful of abuse case tests asserting authz denials. Each one showed up because someone cared enough to wire it in during a sprint. And that's exactly the problem, each one showed up separately, added by a different person, at a different time, reporting to a different place: one posts a PR comment, one fails a check that isn't marked required, one runs nightly and emails a report nobody opens.

Ask a simple question of a team in this state: "if I open a PR right now with a hardcoded API key, a SQL injection pattern, and a vulnerable Terraform security group rule that opens port 22 to, will it merge?" Most teams cannot answer confidently. Some checks are required, some aren't, some run and get ignored, and the actual answer depends on who's reviewing and how much attention they're paying that day. That uncertainty is the failure mode this lesson exists to remove.

A CI/CD pipeline is already, for most teams, the one place where "should this ship" gets decided mechanically, it's why a failing unit test blocks a merge without anyone having to remember to check. Security deserves exactly the same treatment, not a softer one: one clearly named stage, running a defined set of checks, each with an explicit pass/fail bar, converging into a single decision the pipeline enforces without anyone having to remember anything. That's what a security gate is, not a new scanner, not a new practice, but the assembly of everything L04, L06 built into one accountable stage with a name, an owner, and a documented way to get past it when it's wrong.

What's actually happening.

Three structural problems show up, in order, as tooling accumulates without gate design, and it's worth naming them because each has a different fix.

Problem 1, inconsistent severity bars across tools that were never designed to agree. Semgrep's "ERROR" severity, Trivy's "CRITICAL," and Checkov's "HIGH" are not the same bar just because they sound similar, each tool's authors picked their own scale for their own domain. A gate that naively says "block on anything the tools call high severity" is actually enforcing four different, uncoordinated policies at once, and nobody designed any of them to work together. The fix is a normalization layer: your own policy, written once, that says what you mean by block worthy, independent of each vendor's internal severity vocabulary.

Problem 2, no single decision point, so "did it pass" has no one answer. If SAST reports to a PR comment, SCA reports to a required check, and the abuse case tests are just part of the normal test suite, then "is this PR secure enough to merge" doesn't have one place to look, it has four, with four different failure behaviors (silent, blocking, blocking but mislabeled, invisible). Policy as code fixes this by giving every check's output to one evaluator that applies one versioned policy and emits one status: pass, warn with findings, or block. The policy lives in a file in the repo, reviewable, diffable, and owned the same way the code it's guarding is owned, not in a scanner's dashboard settings that only one person remembers how to find.

Problem 3, no accountable path around a wrong block, so people build an unaccountable one. A gate that can never be overridden gets bypassed the first time it blocks something wrong under deadline pressure, someone with admin rights force merges, and now you have an ungated merge with no record of why. A gate that can always be overridden by anyone isn't a gate, it's a suggestion. The fix is a designed exception process: a named owner, a recorded reason, an expiry, the same discipline L04 and L05 already introduced for individual suppressions ( comments, entries), generalized here to the gate as a whole.

Putting a name to the object being built: a security gate is one CI job that depends on every individual security check, evaluates their combined output against a versioned policy file, and reports a single required status, the same pattern GitHub/GitLab already use for "all required checks passed," just deliberately designed instead of accreted.

Break the build thresholds are the policy's core content: for each check, does a given finding block the merge (hard stop, pipeline goes red, cannot proceed without a fix or a recorded exception), warn (visible, tracked, doesn't block), or simply inform (logged, no action expected)? Three tiers, not two, because "block everything" trains people to route around the gate (see L04's and L05's pitfalls on alert fatigue) and "warn everything" means nothing is actually enforced.

That last row matters: not every check earns "block" on day one. A brand new DAST integration or a freshly tuned IaC ruleset should usually launch in warn mode, prove its signal to noise ratio over a few weeks (same rollout discipline as L04's SAST section), and graduate to blocking once false positives are rare enough that a block doesn't become "the thing everyone routes around." A gate's policy file should have a visible trail of which checks are still on probation.

IaC scanning, specifically, is the one genuinely new check type this lesson introduces (the others are L04, L06's checks, assembled rather than invented). It applies SAST's exact logic, read the declaration of infrastructure without running it, pattern match against known dangerous configurations, to Terraform, CloudFormation, Kubernetes manifests, and Dockerfiles instead of application source. A security group rule that opens to the internet, an S3 bucket with no encryption at rest, an IAM policy with a wildcard resource, a Kubernetes pod spec running as root, all of these are catchable before ever runs, the same shift left economics as L01's cost curve, just applied to infrastructure instead of code. Tools: Checkov, tfsec, and Terrascan for Terraform/CloudFormation; kube score and Polaris for Kubernetes manifests. Under the hood, several of these compile down to Open Policy Agent (OPA) / Rego policies, the same policy as code engine you can use to build the gate's own aggregation logic, which is a useful coincidence: the tool that scans your infrastructure declarations and the tool that enforces your gate's own pass/fail policy can be the same technology.

The workflow.

1. Inventory every security check that exists today, wherever it lives. Walk the actual CI config, not memory, pre commit hooks, required PR checks, optional PR checks, nightly cron jobs, dashboards nobody's opened in a month. For each one, record: what it scans, where its output currently goes, and whether it's actually enforced (required status check) or just informational. This inventory alone routinely surfaces the Problem 2 gap above, a check everyone believed was blocking that turns out never to have been marked required.

2. For each check, assign a pipeline stage. Source level checks (secrets, SAST, SCA, abuse case tests, static IaC linting) belong at PR time, before merge, cheapest place to catch them, per L01's cost curve. Artifact level checks (image scanning) belong after build, before deploy. Runtime checks (DAST) belong against a running staging environment, after deploy to staging but before promote to prod. Don't run a check later than it needs to be, pushing a catchable at PR time issue to a post deploy DAST scan just means it ships to staging (or worse) before anyone sees it.

3. For each check, set the block/warn/inform threshold, using the same reachability and fix availability reasoning L05 modeled for SCA. The question isn't "how severe does the tool say this is", it's "how confident are we this finding is real, and how bad is it if we ship it anyway." A rule with a track record of false positives stays in warn regardless of the severity label the tool assigns it.

4. Write the thresholds down as policy as code, one file, versioned, in the repo. Not scattered across five tools' individual dashboard configs. This is the artifact that turns "the gate" from an idea into something a PR reviewer or an auditor can actually read.

5. Build the aggregation job. One CI job, depending on every individual check job, that reads each one's output (SARIF, JSON, or exit code) and evaluates it against the policy file, then emits exactly one status, or. This is the only check that needs to be marked "required" in branch protection, the individual tool jobs feed it, but the gate is the single decision surface a developer looks at.

6. Name the gate owner and design the exception path before the first real disagreement happens, not during it. Deciding who can override a block, under what conditions, and where that decision is recorded is a policy decision, and policy decisions made in the heat of a blocked release under deadline pressure are bad ones. Do this in step 6, in writing, so the first real override is following a process instead of inventing one.

7. Position the gate(s) in the full pipeline, and mark them on the pipeline diagram. A team with only one gate ("everything before merge") misses infrastructure and artifact level risk that only exists after build. A team with a gate at every single stage drowns in redundant checks re running the same source level scan five times. Two gates is usually the right number for a typical service pipeline, a merge gate (source level, PR time) and a release gate (artifact and infra level, pre deploy), covered concretely below.

8. Instrument the gate itself. Track override frequency, time to fix for blocked findings, and how often each individual check fires (a check that fires on literally every PR is either too noisy or genuinely catching something structural, find out which). A gate with no metrics on its own health is exactly the kind of control that quietly degrades into theater, which L10 covers at the org scale level.

Produce the artifact.

Service: (continuing the example from L08), a Node/TypeScript API deployed as a container to Kubernetes, provisioned via Terraform, built and deployed through GitHub Actions.

A. The pipeline, with both gates positioned:

Two gates, not five, because every check attaches to the earliest gate that can see it, DAST is the exception, since it structurally cannot run before something is deployed.

Two gates, positioned where each check can first run, a merge gate at PR time, a release gate right before deploy.

B. Policy as code file (, checked into the repo, reviewed like any other config change):

C. The exception mechanism, mirroring L04/L05's in repo suppression pattern, generalized to the whole gate:

makes this mechanically enforced rather than a matter of discipline:

Any PR touching either file requires the named owner's review, GitHub simply will not let it merge without that approval, the same required review mechanism that already governs code ownership elsewhere in the repo. That answers "who owns overriding a blocked gate and how" concretely: the gate owner is whoever CODEOWNERS names for (here, the billing team's rotating security champion), and the how is "open a PR adding a scoped, expiring entry, get that named person's approval", not a Slack message, not an admin force merge.

If the finding genuinely can't wait for a full PR review cycle, a release is mid incident and blocked on a finding the gate owner agrees is a false positive, the escape hatch is still the same file, just fast tracked: the gate owner self approves the exception PR (GitHub permits an owner to approve their own PR against a file they're CODEOWNERS for) and posts the link in the team channel. The record still exists; only the review latency changed. There is no path that skips the file entirely, an admin force merge remains technically possible, but branch protection logs it distinctly from a normal merge, and that log is itself reviewed monthly by the gate owner as a check on the check.

D. The aggregator's evaluation logic, illustrative (a small script, run as the / job, reading each upstream job's SARIF/JSON output plus the two YAML files above):

Running this once, on a real PR that deliberately reintroduces the CVE from L05's exercise plus an intentionally public S3 bucket in a Terraform test change, and capturing the / red status with the aggregator's findings list attached, is the verification step, the same "prove it blocks" discipline from L05's artifact, now proving the assembled gate blocks, not just one tool in isolation.

E. Gate health metrics, tracked so the gate's own quality doesn't silently erode (workflow step 8), pulled monthly from the aggregator's run history rather than any individual tool's dashboard:

A gate with zero overrides for months either means the policy is exactly right or means people have found a way around it entirely (a spike in individually labeled admin merges in the same period is the tell); a gate with a rising override rate on one specific check is that check's cue to either get tuned or get demoted back to warn.

Pitfalls.

The gate gets bolted onto the end of the pipeline instead of designed into it. A team that adds security checks as an afterthought tends to stack them all right before deploy, "so nothing slips through", which means a source level typo secret gets caught after a full build and image push instead of at PR time, burning CI minutes and cycle time for a class of finding L04 could've caught in seconds. Position by where the check can first run, not by "the end, to be safe."

One gate to rule them all, instead of gates matched to pipeline stages. Trying to run every check, including image scanning, which needs a built image, as a single monolithic PR time job either fakes the image scan step against something that isn't the real artifact, or blocks merges on infra that hasn't even been built yet. Two gates, positioned correctly (as above), beats one gate positioned wrong.

Severity thresholds copy pasted from a vendor's docs instead of decided. "Block on HIGH and above" sounds like a policy, but if nobody asked whether this team's HIGH severity Semgrep rule has a 2% or a 40% false positive rate, it's a guess wearing a policy's clothes. Every threshold in the policy file should trace to an actual observed signal to noise ratio (L04's triage table is exactly how you get that data before writing the threshold).

No gate owner, so "security" owns it by default and becomes the bottleneck, or nobody owns it and it becomes advisory. Both failure modes are common and they're mirror images of each other. The CODEOWNERS pattern above avoids both: ownership is scoped to the team whose service the gate protects, with a designated named approver, not a central security team fielding every override request for every repo in the company.

Exceptions granted verbally, in a PR comment thread, or via a temporary admin merge, with no record. Six months later nobody can reconstruct why a finding was let through, and the next auditor (or incident responder, per L09) has nothing to read. If it isn't in, it isn't an exception, it's an unaudited bypass.

Exception expiry dates that exist on paper but nothing enforces. An expiry field in a YAML file is decoration unless the aggregator actually checks it and re blocks on the expiry date. Verify this mechanically (the is expired call in the aggregator above is the whole point) rather than trusting someone to notice and re review.

Turning every check to "block" on day one. Exactly the same failure L04 and L05 describe individually, a flood of true and false positives at once teaches developers to route around the gate rather than fix findings, except now it's compounded across five tools simultaneously. Roll checks in on probation/warn, prove signal, graduate to block per check, per the policy file's field above.

Flaky checks (especially DAST) block unrelated merges. A DAST scan that times out or false positives on an unrelated part of the app shouldn't be able to block a documentation PR. Quarantine flaky checks to warn only until they're reliable, and track flake rate the same way you'd track a flaky unit test, as a defect in the test, not a reason to distrust the whole gate.

The gate exists but nobody watches its own health metrics. Override rate creeping up, or one check firing on 90% of PRs, are both signals that the gate itself needs tuning, a gate that nobody is monitoring degrades silently into exactly the security theater this whole lesson set exists to prevent (see L10 for detecting theater at the program level).

IaC scanning treated as optional because "Terraform isn't really code." It's the single most common gap in an otherwise well built gate, teams wire up SAST and SCA meticulously and then leave completely unscanned, right up until a misconfigured security group or a public S3 bucket ships an actual breach. If application source gets a gate, its infrastructure declarations get one too.

Terms used.
Security gate, a single CI job that aggregates the results of multiple individual security checks and evaluates them against a versioned policy, emitting one pass/warn/block decision as a required status check.
Policy as code, encoding the gate's block/warn thresholds and exception rules as versioned, reviewable files in the repo (as opposed to settings buried in individual tools' dashboards), so the policy itself goes through the same review discipline as the code it governs.
Break the build threshold, the specific condition (severity, confidence, fix availability) under which a given check's finding causes the pipeline to fail rather than merely warn.
Block / warn / inform, the three tier action a gate can take on a finding: hard stop the pipeline, surface it without stopping the pipeline, or simply log it. Distinguishing all three (not just block/ignore) is what keeps a gate survivable at scale.
Gate owner, the named person or rotating role (often a team's security champion) with authority to approve an exception, enforced mechanically via a code ownership mechanism like GitHub CODEOWNERS rather than left to informal trust.
Exception / override, a scoped, reasoned, expiring, approved entry that lets a specific known finding pass the gate without being fixed, recorded in repo rather than granted verbally or through an ungated admin merge.
IaC (Infrastructure as Code) scanning, static analysis of infrastructure declarations (Terraform, CloudFormation, Kubernetes manifests) for misconfigurations, public exposure, missing encryption, over broad IAM, before that infrastructure is ever provisioned. Structurally identical to SAST, applied to a different kind of source file.
Merge gate / release gate, the two gate pattern this lesson uses: a source level gate at PR time, and an artifact/infrastructure level gate immediately before deploy, matched to where each check type can actually first run.
Required status check, the branch protection mechanism (introduced in L04) that makes a CI check literally block the merge button, as distinct from a check that merely runs and reports.
Aggregation / composite check, a CI job whose only purpose is to depend on other jobs and reduce their combined output to a single decision, so developers and branch protection have one thing to look at instead of many.
Gate probation, a deliberate, time boxed period where a newly added check runs in warn mode only, while its false positive rate is measured, before it's promoted to blocking.

Going deeper.
supply chain security, the broader program (SBOMs, provenance, build pipeline hardening) that the SCA and IaC checks in this lesson's gate are one PR time slice of.
cicd pipelines, the general mechanics of required status checks, branch protection, and job dependency graphs this lesson's gate design is built on top of; read this for the non security specific pipeline architecture.
testing in ci, how the abuse case tests from L06 sit in the same CI test pyramid infrastructure the gate depends on.
code review, the human review discipline that governs changes to the policy and exceptions files themselves, since those are code too.
risk management, the general framework for reasoning about severity, likelihood, and exposure that underlies every block/warn threshold decision in this lesson.
Sibling L04, SAST, Secrets, and the Security PR Checklist and L05, Your Dependencies Are Part of Your Codebase, both sketch a block/warn policy for their own single check type; this lesson generalizes that pattern into one gate covering every check type at once.
Sibling L06, Testing for What Breaks on Purpose, the abuse case and DAST checks that feed directly into this lesson's merge and release gates.
Sibling L08, Secure by Default, Part Two, Deploy and Runtime, the image scanning and infra hardening checks that feed the release gate, and what happens to a workload after it clears this lesson's gates.
Sibling L10, Designing a Secure SDLC for an Organization, scales gate ownership from one team's CODEOWNERS entry to a multi team security champions model, and covers spotting a gate that's degraded into theater.
Open Policy Agent's own documentation on Rego is worth reading directly once, it's the policy engine underneath Checkov, Conftest, and a large share of real world gate aggregators, and understanding its evaluation model makes debugging a gate's decisions far less mysterious than treating it as a black box.


Part 12. Secure Deploy And Runtime.

L08, Secure by Default, Part Two, Deploy and Runtime.

Intuition.

L03 taught you to make the safe choice the only choice inside your code, fail closed, validate at the boundary, deny by default. This lesson takes that same instinct and points it at everything that happens after: the image your code ships in, the identity it runs as, where it gets its secrets, and whether anyone finds out when it starts behaving strangely at 2 a.m.

Here's the uncomfortable truth most teams learn the hard way: a perfectly reviewed, SAST clean, dependency pinned, gate passed pull request can still ship a vulnerability, because the deployment introduced it. The code was never the problem. The container ran as root. The IAM role could read every S3 bucket in the account instead of just its own. The database password was a build ARG baked into a public image layer. Nobody was watching the logs, so the breach ran for eleven months before a customer noticed their data on a paste site.

Secure by default doesn't stop at the compiler. It has to survive, and 3 a.m. on a Tuesday when nobody's looking. This lesson is about making the deployed, running system just as hard to misuse as the code that produced it, and making sure that when something does go wrong, a signal fires instead of silence.

Two named failure modes worth holding in your head as you read the rest of this lesson, because they're the ones that recur across nearly every real world breach postmortem: over privileged blast radius (the compromise itself was small, but the identity it ran under could reach everything) and silent compromise (the compromise was detectable, but nothing was watching, so it ran for months instead of minutes). Neither is a code defect. Both are deploy/runtime defaults that were never set.

What's actually happening.

Think of your SDLC as having two very different trust boundaries. Up through CI/CD gates (L01, L07), you're defending the artifact, the code, the dependency tree, the built image. But an artifact sitting in a registry can't hurt anyone. The moment it becomes a running workload, a whole second set of defaults kicks in, and most teams don't design those defaults with the same rigor they apply to code:
Who is this process allowed to be? Every workload runs as some identity, a Linux user inside the container, a cloud IAM role, a Kubernetes service account. If nobody deliberately narrows that identity, it inherits the broadest permissions that were convenient to grant, which in practice means "admin," because admin never breaks anything in staging.
What does this workload know that it shouldn't have to remember? Database passwords, API keys, signing certs. If they're not in the code, where are they? A shocking number of teams answer "in an environment variable set at build time, baked into the image", which means the secret now lives forever in every layer of every registry that ever hosted that image, readable by anyone who can pull it.
What is this workload standing on? The base image. pulled fresh from Docker Hub today is not the same bits as pulled six months ago, same tag, different CVEs, potentially different maintainer. If you don't pin and scan the base layer, you've imported someone else's supply chain risk (see L05) at the exact layer that's hardest to audit because it's "just infrastructure."
Does anyone notice when it misbehaves? A workload with perfect deploy time hardening can still get compromised through a zero day, a leaked credential, or an insider. The question that separates a contained incident from a six month breach is: does the system emit a signal when behavior looks wrong, and does that signal reach a human who can act on it?

The pattern across all four questions is the same one from L03: explicit, minimal, and enforced by the platform, not by discipline. A developer remembering to chown the container to a non root user is discipline. A base image that has no root capable shell at all is a default. Discipline fails under deadline pressure. Defaults don't, because there's nothing to remember.

The other shift in mindset: deploy and runtime hardening is not a security team deliverable bolted onto ops. It's part of the same Infrastructure as Code (IaC) and Dockerfile changes that a feature engineer already owns. If the Terraform module that provisions your service's IAM role lives in the same repo, under the same PR review and CI gates as your application code (L07), hardening isn't a separate program, it's just another line in the diff.

It also helps to be explicit about where each earlier lesson's defenses stop and this one's begin, otherwise "secure deploy" quietly becomes "redo code review on infra," which nobody has time for:

That last row is the mental model worth keeping: testing and code review reduce the odds of compromise. Deploy and runtime hardening reduce the damage when the odds don't hold, which they eventually won't, for every system, given enough time.

The workflow.

Walk one service from "builds a working image" to "runs safely in production" using four defaults, in this order:

1. Harden the base image.
Pin the base image by digest, not just tag, a tag can be repointed; a digest cannot.
Prefer minimal/distroless images. Fewer packages means fewer CVEs to track and a smaller attack surface if someone does get a shell.
Run a container image scanner (Trivy, Grype, or your registry's built in scanner) in the same CI stage as your SAST/dependency gates from L07, same block/warn threshold logic, just pointed at the built image instead of the source tree.
Multi stage builds: compile with a full SDK image, ship only the runtime artifact in a slim final stage. The build toolchain (compilers, package managers, curl) has no business existing in the production image, it's pure attack surface with no runtime purpose.
Pin transitively too: a Dockerfile that pins your base image by digest but then s unpinned OS packages has moved the supply chain risk from L05 down one layer instead of closing it. Either pin package versions explicitly or accept that the scan step (not the pin) is your real control for that layer.

2. Run as least privilege identity, at both the container and infra layer.
Container layer: USER directive to a non root UID, where the app allows it, drop all Linux capabilities and add back only what's needed (, then explicit cap add for anything genuinely required, rare). In Kubernetes this is a securityContext, not a Dockerfile line:
Infra layer: the workload's IAM role / service account gets a policy scoped to the exact resources and actions it uses, not on, but / on the three specific buckets this service touches. Write the policy by reading the code's actual AWS/GCP/Azure SDK calls, not by copying a broader policy that "definitely covers it."
No workload should be able to escalate its own privileges, no service account with unless that's its literal job (e.g., a deploy orchestrator).
Every service gets its own identity. Sharing one broad "app role" IAM identity across ten microservices means a compromise of the least important service grants access equal to the most important one, the opposite of blast radius containment.

3. Inject secrets at runtime; never bake them into the image.
Secrets come from a secrets manager (AWS Secrets Manager, HashiCorp Vault, GCP Secret Manager) or an orchestrator native mechanism (Kubernetes Secrets backed by an external provider, not raw base64 manifests checked into git).
The image and its build process never see the plaintext secret. ARG and ENV in a Dockerfile are both wrong places for secrets, ARG values persist in image history ( reveals them), and ENV values persist in the running container's environment, visible to anything with or process list access.
The workload authenticates to the secrets manager using its own IAM identity from step 2 (not a static credential), fetches secrets at startup or on demand, and holds them only in memory.
Rotation becomes possible for free: rotate in the secrets manager, workload picks up the new value on next fetch/restart, no redeploy required.
Concretely, this looks like a Kubernetes ExternalSecret (via the External Secrets Operator) syncing from the manager into a native Secret that's mounted as a file or env var at pod start, the plaintext exists only inside the cluster's secret store and the running pod's memory, never in a manifest checked into git and never in an image layer:

The plaintext secret never touches a Dockerfile, an image layer, or a checked in manifest, only the operator, the cluster secret store, and the running pod's memory see it.

4. Define what "wrong" looks like at runtime, and route it to a human.
Pick a small number of security relevant signals, not "CPU is high," but "this service account just called an API it has never called before," "five failed auth attempts from one IP in ten seconds," "a process spawned inside the container that isn't in the expected binary allowlist."
Each signal needs: a detection query/rule, a severity, and a named routing destination (PagerDuty, Slack channel, on call). A signal nobody reads is a checkbox, not a control.
Log the security relevant fields at the source: auth decisions (allow/deny, principal, resource), not just "request completed." You cannot alert on data you never captured, this is the runtime mirror of L02's "put the requirement in the design doc before you need it." Compare the two log lines below; only the second one is usable for detection:
Set at least one security SLO, e.g., "mean time to detect an anomalous auth pattern 15 minutes", so the signal has a bar to clear, not just a rule that technically exists.
Distinguish a security signal from a general ops alert by what action it implies: an ops alert says "go fix performance," a security signal says "go determine whether this is an attacker," and the two should never share a queue, or the security one gets triaged with the same laziness as a flaky test alert.
Not every signal deserves a page. Calibrate severity to routing deliberately, the same way L07 calibrates block vs warn:

A signal that always pages regardless of severity trains the on call rotation to snooze it, the runtime equivalent of the alert fatigue pitfall below.

Produce the artifact.

The artifact for this lesson is a hardened deployment config for one real service in your stack, plus one defined production security signal with its alert routing. Concretely, produce:

A. The hardened Dockerfile diff (before becomes after), showing at minimum:

B. The least privilege IAM/role policy for the service, scoped to what it actually calls, a JSON/HCL snippet showing the narrowed policy next to a one line note on what the old (broad) policy granted and why each removed permission was unused:

C. The secrets wiring, in whatever form your stack uses (Terraform resource for a Secrets Manager entry + the workload's fetch call at startup, or a Kubernetes ExternalSecret manifest). Show that the secret's plaintext never appears in the Dockerfile, the image layers, or a checked in manifest.

D. One defined production security signal, written as a short spec:

That table, plus the three config artifacts above, is the full deliverable, a service that's harder to compromise and one tripwire proving someone will know if it is. Before calling it done, verify each piece the way you'd verify any other control:
Grep the built image's layers (, or a registry layer inspector) for the secret value, it should not appear anywhere.
Attempt an action outside the new IAM policy's scope from inside the workload and confirm it's denied, not just that in scope actions succeed.
Kill the workload's pod/instance and confirm it restarts cleanly, re authenticates to the secrets manager, and comes back healthy, a hardened config that can't recover from a restart isn't production ready.
Trigger the condition behind the defined security signal in a non prod environment and confirm the alert actually routes to the destination in the table, not just that the detection query returns a match.

Pitfalls.
"We'll harden it after launch." The unhardened version ships, gets traffic, and becomes the thing nobody wants to touch because "it's working." Hardening deferred past launch is hardening that doesn't happen, same cost of fix curve as L01, just moved to the infra layer.
Scanning the image but not gating on it. Running Trivy in CI and printing the output to a log nobody reads is theater. It needs the same block/warn threshold treatment as source level SAST (L07), or it's not a control.
Broad IAM "to unblock the sprint," never revisited. gets attached under deadline pressure with a mental note to narrow it later. Later doesn't arrive until an incident forces it. Time box the broad grant explicitly (e.g., a ticket with a date, per L07's exception process) rather than leaving it implicit.
Secrets in ENV instead of ARG, thinking that's safer. It's marginally better (no image history leak) but still puts the plaintext in every process listing and call inside the running container. Both are wrong; only runtime injection from a secrets manager is right.
Rotating secrets in the manager but never testing that the workload actually picks up the new value. Rotation that silently fails leaves you running on a stale credential with a false sense of security, worse than no rotation, because nobody's watching for it to break.
Alert fatigue from over broad signals. "Alert on every 4xx" produces so much noise that the one real signal drowns. Fewer, sharper, security specific signals (per step 4) beat a firehose of generic error alerts.
A signal with no owner or routing. A Grafana panel that shows something bad happening, but no alert, no on call, no Slack channel, is a dashboard, not detection. If nobody's paged, it isn't monitored, it's decorated.
Treating base image CVEs as someone else's problem. "It's a Docker Hub image, not our code" is exactly the supply chain blind spot from L05, just one layer deeper (the OS packages inside the image, not your package.json).
Root by default because it's the path of least resistance. Most official base images default to root; overriding with USER is one line. Skipping it because "the container is isolated anyway" ignores that container escapes and misconfigured volume mounts are exactly the failure modes root in container was supposed to prevent.
One shared IAM identity across many services "for simplicity." Convenient until one low value service gets popped and the attacker inherits access to everything the shared role could touch, the blast radius mistake called out in step 2.
Copy pasting the previous service's policy instead of deriving this service's from its actual calls. The fastest way to "least privilege" a new service is to skim its own SDK/API call sites, not to start from a sibling service's policy and prune, pruning from a working broad policy under deadline pressure quietly turns into "leave it as is, it works."
No test for the negative case. Teams verify the scoped IAM policy lets the service do its job, then stop. They never verify it denies the actions it shouldn't have, the same fail open blind spot from L03, just relocated to a cloud policy instead of an if statement.

Terms used.
Least privilege (infra), an identity (IAM role, service account, container user) granted only the specific actions and resources it demonstrably needs, nothing broader "to be safe."
Secrets manager, a dedicated service (Vault, AWS/GCP Secrets Manager) that stores credentials encrypted at rest, controls access via IAM, and supports rotation; the intended alternative to secrets in env vars or config files.
Baked in secret, a credential embedded in a container image at build time (via ARG/ENV/COPY), persisting in every image layer and readable by anyone who can pull the image.
Base image hardening, minimizing and pinning the OS/runtime layer a container is built from: minimal package set, pinned digest, regular CVE scanning.
Distroless / minimal image, a container base with no shell, package manager, or unnecessary OS tooling, reducing the tools available to an attacker who gets code execution inside the container.
Image digest pinning, referencing a container base by its immutable SHA256 content hash rather than a mutable tag, so the same build always resolves to the same bits.
Runtime security monitoring, detection tooling and logging aimed at the running system's behavior (auth decisions, API call patterns, process activity), as distinct from build time static checks.
Security relevant signal, a specific, named, alertable condition (not a generic error or performance metric) that indicates a plausible security event, with defined detection logic and routing.
Alert routing, the explicit path a signal takes from detection to a human who can act, which channel, which on call rotation, what severity triggers a page versus a message.
Security SLO, a measurable target for a security process, most commonly mean time to detect or mean time to respond for a defined class of signal.
Capability dropping, removing Linux kernel capabilities (CAP NET RAW, CAP SYS ADMIN, etc.) from a container so a compromised process has fewer kernel level actions available even with root inside the container.
Immutable infrastructure, the practice of never patching a running instance/container in place; instead rebuilding and redeploying a new hardened artifact, so the running system always matches a known good, scanned build.
Blast radius, the scope of resources and data an attacker can reach once they've compromised a given workload; least privilege is the primary lever for shrinking it.
External Secrets Operator (or equivalent syncer), a controller pattern that mirrors entries from an external secrets manager into native platform secret objects (e.g., Kubernetes Secrets), so application manifests reference a synced secret rather than embedding one.
Policy as code for infra, expressing IAM/role policies as versioned, reviewable files (Terraform, CloudFormation) rather than console click ops, so least privilege changes go through the same PR review as application code.

Going deeper., the full lifecycle of a secrets manager: rotation, access policies, break glass procedures, and audit trails, beyond the "don't bake it in" default covered here., extends L05's dependency hygiene to the base image and build toolchain layer covered in this lesson's step 1., where the image scanning gate from this lesson plugs into the broader pipeline architecture from L07., the SLO discipline this lesson borrows for security signals originates here; read it to see how error budget thinking generalizes to security detection., what happens the moment the signal from step 4 actually fires; this lesson stops at "alert routes to a human," IR picks up from there (see also L09, next)., deepens the least privilege identity model from step 2, particularly for service to service auth patterns beyond simple IAM role scoping., a narrower, HTTP specific instance of the same "safe default enforced by the platform, not by developer memory" principle, applied at the edge instead of the deploy layer.
Continue to L09, Closing the Loop: Incidents Rewrite the Model  to see how a real firing of the signal defined in this lesson's artifact feeds back into every earlier stage, design docs, gates, and defaults alike.


Part 13. Closing The Feedback Loop.

L09, Closing the Loop, Incidents Rewrite the Model.

Intuition.

A postmortem that doesn't touch anything upstream of the code that broke is an apology with a timeline attached. It feels like due diligence, there's a doc, there are action items, someone presented in the all hands, but if nothing about how the next engineer builds the next feature changed, the org just paid the full cost of an incident and bought nothing with it.

The question that matters after any incident or near miss isn't "how do we fix this instance." That's the cheap part, rotate the secret, patch the dependency, add the missing if. The question that actually pays for the postmortem is: which artifact, if it had existed or fired correctly, would have made this instance impossible, and did we go edit that artifact?

Think of it like a factory recall. You don't just replace the one part that failed; you fix the die that stamps the part, or the incident repeats on the next batch. The die, in software, is the design doc template, the PR checklist, the SAST ruleset, the dependency gate, the CI policy, the deploy default, the alert threshold, every artifact built in Lessons 1 through 8. This lesson is the mechanism that takes a real world failure and pushes it back into whichever of those artifacts should have caught it earliest. Every other lesson in this guide built a gate. This lesson is what makes the gates learn.

The same mechanism runs whether the trigger is a confirmed breach or a secret that almost leaked but got caught by a scanner an hour before merge. Both are the SDLC telling you, in the most credible way it can, that a model you wrote down in L02, L08 was wrong somewhere. Ignore that signal and you keep re deriving the same threat model by trial and error, one incident at a time, forever. Close the loop and the model gets strictly better with every cycle, which is the entire difference between a security program and a security incident log.

What's actually happening.

The SDLC is a loop, not a pipeline. Lessons 1, 8 each installed a control at a specific phase, design, code, dependency, test, CI, deploy, runtime, under the threat model you had at the time you wrote that control. Every one of those controls is a snapshot of what you knew. Reality is the only thing that reliably tells you what you didn't know: a real incident, or a near miss that almost became one, is evidence that a gate didn't exist, didn't fire, or fired and got overridden. Closing the loop means treating that evidence as a required input back into the artifacts, not just into the affected system.

Incident vs. near miss, both are signal, and near misses are the cheaper kind.
A security incident is a confirmed unauthorized access, action, or exposure with real or potential impact: an attacker executed code, a secret was live and reachable, a customer's data was actually read by someone who shouldn't have read it.
A near miss is the same causal chain, the same missing check, the same broken default, but it did not result in confirmed impact. It was caught by luck, by a secondary control, or reported before anyone exploited it.

Teams that only run postmortems on confirmed incidents are learning at a fraction of the rate of teams that also postmortem near misses, because near misses are the exact same root cause delivered without the breach notification cost, the customer trust cost, or the legal exposure. A near miss is a free lesson. Treat it with the same rigor as an incident or you're deliberately discarding your cheapest signal.

Classification isn't cosmetic, it determines who gets notified, what SLA the postmortem runs on, and whether legal/privacy has to be looped in, so get it right rather than defaulting everything to the least alarming label:

The severity label changes urgency and who's in the room; it should never change whether a backward trace to the upstream artifact happens. A Sev3 with a lazy postmortem is a Sev1 waiting for a slightly worse day.

This only works if the org runs blameless postmortems, not covered in depth here (see the incident response guide), but the load bearing fact for this lesson is: if reporting a near miss gets someone individually blamed, people stop reporting near misses, and the loop closing mechanism starves itself of its best inputs.

Postmortem to upstream artifact tracing. For every incident or near miss, you build a backward chain through the phases this guide has already built controls for:

design doc (L02) becomes secure defaults (L03) becomes PR checklist / SAST / secrets (L04) becomes dependency hygiene (L05) becomes security testing / abuse cases (L06) becomes CI/CD gates (L07) becomes deploy & runtime hardening (L08) becomes runtime monitoring/detection

At each phase you ask three questions: was a control present, did it fire, and if it fired was the signal actually actioned or was it ignored/overridden? The earliest phase where the answer is "no" is your primary target, the earliest point a fix is both possible and cheap. That's the "leftmost feasible fix." It is not always the design doc; sometimes the cheapest generalizing fix is a new CI gate or a new lint rule, and going all the way back to the design doc template is the secondary fix that prevents the next unrelated feature from having the same class of gap baked in at conception.

Patch vs. closed loop, these are not the same deliverable, and a postmortem owes you both:

A postmortem that stops at "we rotated the key and revoked the token" produced a patch. It's necessary, do it first, do it fast, but it is not the deliverable of this lesson. The deliverable is the second row: an artifact somewhere in the repo or the design doc template that is measurably different after the incident than before it.

How you'd know the loop is actually closing, org wide, without reading every postmortem. A handful of leading indicators separate a program that's genuinely learning from one that's just generating incident reports: the percentage of postmortems whose systemic action items merged within the committed due date (not just "were filed"); the recurrence rate of a given root cause tag over rolling quarters, which should trend down, not flat or up, if fixes are generalizing; and the ratio of near miss to incident postmortems, which should be meaningfully above zero, a program with zero near miss postmortems either has an unusually well defended system or, far more likely, a reporting culture that's punishing disclosure. None of these require sophisticated tooling; they require the action items to be structured and tagged consistently enough to query, which is the whole reason the template later in this lesson exists.

The workflow.

Who runs this isn't a detail to skip. A postmortem that closes loops needs someone who can actually authorize a design doc template edit or a CI gate change, not just the engineer closest to the bug, otherwise step 6 below produces a list of "should"s with no path to becoming real diffs. A workable minimum: an incident owner (usually the engineering lead of the affected system, accountable for the timeline and the patch items), and a loop closure facilitator (usually AppSec or a security champion, see the security champions material folded into L10, Designing a Secure SDLC for an Organization, accountable for the backward trace and for making sure systemic action items get real owners outside the incident team if the artifact belongs to a different group). Neither role needs to be the postmortem's author; both need to be named before the postmortem is considered complete.
Trigger. An incident or near miss is detected, alert, external report, bug bounty, a reviewer catching something in code review, an audit finding. Near misses count as triggers on equal footing with incidents; don't gate postmortems on "did it actually get exploited."
Assemble the timeline. What happened, when, who or what detected it, how it was contained. (This is incident response territory, borrow that guide's process; this lesson picks up once containment is done.)
Root cause past the human error stop sign. Run 5 whys or a fishbone, but don't stop at "the engineer forgot" or "the reviewer missed it." That's not a root cause, it's a description of the outcome. Keep asking until you land on a system fact: "the PR checklist had no question that would have surfaced this," or "the default was fail open, not fail closed." If your root cause is a person, ask one more "why."

Concretely: "Why was the invoice exposed?" becomes "The handler didn't check ownership." becomes "Why didn't it check ownership?" becomes "The author left a TODO and ran out of time." becomes "Why did that TODO reach production?" becomes "The reviewer approved it." becomes "Why did the reviewer approve it?" becomes "The checklist had nothing prompting an authorization check." Stop there, you've reached an artifact, not a person.
Backward trace across the phase gates. Build a table, Phase Control present? Fired? Actioned? Verdict, walking every phase from design doc through runtime monitoring. This is mechanical and that's the point: it forces you to check phases you'd otherwise skip because "obviously that's not where the bug was." Watch for a specific trap here: "control present, fired, but overridden through a legitimate exception process" (see the block vs warn exception path in L07, The Pipeline Won't Ship What It Can't Verify ) is a different verdict than "control absent entirely", the former means the exception process itself needs a postmortem driven review (was the exception justified? does it need an expiry?), while the latter means you're building the control for the first time. Conflating the two produces the wrong action item.
Identify the earliest "no." That phase gets the primary systemic action item. Don't stop there, note every other "no" too, because a single incident commonly reveals gaps at three or four phases simultaneously, and each is worth closing even if only one was strictly load bearing for this instance.
Write artifact level action items, not intentions. "Improve dependency review" is not an action item. "Add to the list in pipeline.yml" is. Name the file. Name the diff. If you can't name the file, you haven't found the artifact yet, keep tracing.
Split patch items from systemic items and give both real owners and dates. Patch items are usually same day. Systemic items get a sprint or two, but "someday" is not a due date, an action item with no date is a wish, and wishes don't survive the next reorg.
Verify the fix actually closes the loop before closing the postmortem. Tabletop the original causal chain against the new control. If you added a PR checklist question, replay the actual PR that shipped the bug and confirm a reviewer following the new checklist would have caught it. If you can't demonstrate that, the loop isn't closed yet, it's still a patch with paperwork.
Publish and link both directions. The postmortem becomes a corpus artifact in its own right, and the artifact you changed should reference why, a comment in the PR checklist, a footnote in the design doc template, a next to the new CI gate. Future engineers need to know a rule exists for a reason, not just that it exists.
Track recurrence. Tag the root cause category. If the same category shows up again after you marked the loop "closed," that's a direct signal the fix didn't actually generalize, it patched the instance and missed the class.

A postmortem is not a form you fill out once and file. Steps 6, 8 in particular are where most postmortems quietly die: writing the finding is easy, editing someone else's checklist or someone else's CI config is a real PR that competes with roadmap work, gets deprioritized, and slips. Treat systemic action items as tickets with the same severity weighted priority as the incident itself, not as a wishlist attached to a Google Doc nobody re opens.

Produce the artifact.

Below is a mini postmortem for a realistic incident, traced back to the artifacts that should have caught it, with action items scoped as patch vs. systemic.

Mini Postmortem, INC 2026 014: Cross Tenant Invoice Access via Sequential Resource ID (IDOR).

Summary: returned invoice records (line items, amounts, billing contact email) without verifying that the invoice's account id matched the requesting user's session tenant. A customer noticed IDs were sequential, incremented the ID in the URL out of curiosity, and viewed three invoices belonging to two other tenants before self reporting via support.

Classification: Security incident (confirmed unauthorized cross tenant access to production customer data), not a near miss, three records were actually viewed by an unauthorized party.

Impact: Two tenants' invoice data (amounts, line items, one billing contact email each) exposed to a third party. No evidence of automated enumeration beyond the reporter's manual testing (rate limited access logs reviewed for the 24h window).

Root cause (past the human error stop sign): The handler queried the invoice by primary key only. An ownership check existed as a code comment, left by the original author, who ran out of sprint time before implementing it. The PR was approved because the review checklist had no question that would have surfaced a missing authorization check on a by ID lookup. No test in the suite exercised cross tenant access; the billing service's tests covered only the same account happy path.

Backward trace:

Earliest feasible catch point: the PR checklist (Phase 3), cheapest, immediate, generalizes to every by ID endpoint written from tomorrow onward. The design doc trigger question (Phase 1) is the fix that stops the next new feature from being built with the same gap baked into its architecture. Both get action items; the CI gate (Phase 6) is what upgrades the checklist item from "a reviewer might catch it" to "the pipeline will not merge without it."

Action items:
Patch, immediate, owner: Backend Billing, due: same day Add the ownership check to the live endpoint, deploy hotfix, audit access logs to confirm no access beyond the three known records, notify the two affected tenants per breach disclosure obligations (see the privacy compliance law guide).
Systemic, PR checklist, owner: AppSec, due: this week Add to the PR template: "If this handler accepts a user supplied resource ID, does it call requireOwnership/assertTenantScope, or is the query already scoped by session tenant id? Link: INC 2026 014."
Systemic, secure default, owner: Platform, due: next sprint Make requireOwnership the only sanctioned path to fetch a tenant scoped resource by ID; add a static analysis rule flagging direct ORM findById calls on tenant scoped models outside the helper. (Ties to L03.)
Systemic, CI gate, owner: Platform/CI, due: 2 sprints Add the required check shown above; any changed route touching a tenant scoped model must ship with a matching test or the pipeline blocks merge. (Ties to L06/L07.)
Systemic, design doc, owner: design doc template owner, due: this week Add the trigger question under "Security Requirements": "Does this feature expose any resource lookup by ID? If yes, describe the authorization boundary and add a cross tenant test case to the test plan." (Ties to L02.)
Systemic, detection, owner: SRE/Security, due: next sprint Alert when a session requests more than N distinct IDs of a tenant scoped resource type within a rolling window without a matching tenant id filter hit, route to on call. (Ties to L08 and the sre reliability engineering guide.)
Verification, owner: AppSec, due: before closing this postmortem Replay the original PR that introduced the bug against the updated checklist and the new CI gate. Confirm the gate would have blocked the merge. The postmortem does not close until this step passes.

Loop closure status: Open until item 7 confirms the replayed PR is blocked by the new gate. Track recurrence under root cause tag.

Contrast: a near miss, closed the same way.

Not every trigger is a breach. Two weeks earlier, a different mini postmortem ran on a near miss, worth including here because it shows the same backward trace discipline applied when nothing was actually exposed:

NM 2026 009: Live cloud storage key committed, caught pre push. An engineer hardcoded a staging bucket service account key in a local while debugging, then accidentally 'd it into a feature commit. The repo's pre commit secret scanner (see L04, Catching It Before It's Committed ) flagged the pattern and blocked the commit locally; the key never reached the remote, never reached a log, and was rotated as a precaution anyway. No confirmed exposure, classified as a near miss, not an incident.

Backward trace found the control that was supposed to catch this fired correctly, the near miss "worked as designed." But the trace also surfaced two gaps one layer over: (1) the staging service account key had permissions broad enough to read production adjacent buckets, which the pre commit scanner catching it made moot but shouldn't have needed to; and (2) this was the third near miss of this exact shape on this team in two months, and nobody had noticed the pattern because near misses caught locally were never aggregated anywhere.

Action items: tighten the staging key's scope to least privilege regardless of the scanner catching it (systemic, ties to L03, Secure by Default, a control working as designed is not a reason to leave a second layer overprivileged); and add local secret scanner catches (not just remote/CI catches) to a lightweight weekly near miss tally so a repeating pattern gets noticed on the third occurrence, not never. Neither of these required a design doc change or a CI gate, the earliest feasible fix here was one layer below the checklist, in the credential's own scope, which is exactly what the backward trace is for: it doesn't assume the fix is always upstream, it finds wherever the real gap is.

Reusable action item template.

Whatever ticketing system holds these, give every systemic action item the same shape so a monthly audit (see Pitfalls, below) can query for orphaned or stale ones without reading every postmortem by hand:

The phase and tag fields are what make recurrence tracking (workflow step 10) queryable instead of anecdotal, six months in, "how many postmortems have we had" should be a one line query, not a research project.

An action item isn't done at merge, it only reaches verified closed after a replay proves the control works, and recurrence reopens it.

Put side by side, the two examples are the same mechanism run against opposite outcomes: INC 2026 014 is a control that was missing, traced back to the earliest phase where adding one would generalize; NM 2026 009 is a control that worked, but the trace still found two real gaps the working control was masking. A loop closing postmortem asks the backward trace questions every time, regardless of whether the incident is embarrassing or the near miss is a quiet non event, the questions don't change; only the severity and notification path do.

Pitfalls.
Postmortem theater. The doc gets written, action items get listed, everyone nods in the retro, and 90 days later the checklist, the gate, and the template are byte for byte unchanged. Run a periodic audit (monthly is enough) that checks whether the artifact actually changed, not whether the doc exists.
Patch only closure. The incident gets marked resolved because the instance is fixed, key rotated, dependency bumped, endpoint patched, but the artifact that would have prevented the class never gets touched. The same root cause resurfaces weeks later under a different CVE number or a different endpoint.
Blame kills the near miss signal. The moment a postmortem assigns individual blame, near miss reporting drops to zero, because nobody self reports something that gets them written up. You lose the cheapest, earliest warning signal you have and start learning exclusively from expensive confirmed incidents.
Vague action items. "Improve security awareness," "be more careful with authorization," "increase code review rigor", none of these name an artifact, none are verifiable, all evaporate by the next sprint planning.
No owner, no date. An action item without both is a wish. Track postmortem action items in the same system, with the same accountability, as customer facing bugs, not in a separate doc nobody revisits.
Fixing the leaf and skipping the root, or the reverse. Only adding the CI gate (leaf) leaves every future feature to independently rediscover the authz requirement at design time. Only updating the design doc template (root) does nothing for the ten similar endpoints already in production. Do both; grade the postmortem on whether it did both.
Stopping the 5 whys at the first human shaped answer. "The engineer forgot" is where root causing goes to die. Ask why the system allowed a forgettable manual step to be load bearing for tenant isolation in the first place.
No recurrence tracking. Twenty well written postmortems with no shared root cause taxonomy means you can't tell if you're actually reducing the rate of a given failure class or just generating paperwork per incident.
Grading by blast radius instead of by systemic gap size. A zero impact near miss can reveal a far bigger process hole than a low impact confirmed incident. Size the action items to the size of the gap in the artifact, not to how bad this particular instance happened to be.
Assuming the fix is always upstream. The instinct after reading this lesson is to always chase the design doc. Sometimes the real gap is one layer below the code, an overprivileged credential, an infra default, and the backward trace should find the actual gap, not perform a ritual escalation to the earliest possible phase regardless of fit.
Treating "the control fired" as "we're done." A near miss where the scanner caught the secret is a success story for that control, but it's not evidence the surrounding system is fine, see the NM 2026 009 example, where the key's own scope was still wrong even though nothing leaked.
One and done postmortems with no loop closure re check. Verifying the fix at close time (step 8) is necessary but not sufficient, a gate can regress (someone marks a required check optional under deadline pressure) months later with nobody noticing until the same class of incident recurs. Recurrence tracking exists specifically to catch this.
Orphaned systemic action items with no queryable status. If action items live as free text scattered across a dozen Google Docs, nobody can answer "how many of last quarter's systemic fixes actually merged" without re reading every postmortem. Give every systemic item a consistent shape (phase, artifact, owner, due, status, see the template above) and audit it on a schedule, the same way you'd audit any other backlog with a security label.

Terms used.
Postmortem, the structured writeup produced after an incident or near miss: timeline, root cause, backward trace, and action items with owners and dates. Not a blame report.
Feedback loop, the mechanism by which evidence from production (incidents, near misses) is routed back into the upstream artifacts (design docs, checklists, gates, defaults) that are supposed to prevent that class of defect.
Security incident, confirmed unauthorized access, action, or exposure with real or potential impact.
Near miss, the same causal chain as an incident, caught before confirmed impact; equally valuable as a learning signal, cheaper to have happened.
Blameless postmortem, a postmortem process that examines systems and decisions, not individuals, specifically to keep near miss and incident reporting honest and frequent.
Root cause analysis / 5 whys, repeatedly asking "why" past the first plausible explanation until you reach a system level fact rather than a description of human error.
Backward trace / upstream artifact, walking the incident's causal chain back through each SDLC phase to find which artifact (design doc, checklist, gate, default) should have caught it.
Leftmost feasible fix, the earliest phase in the SDLC where a control could realistically and cheaply have caught the defect; the primary target for a systemic action item.
Patch vs. systemic action item, a patch fixes this instance; a systemic item changes an artifact so the whole class of defect is caught going forward.
Loop closure / loop closure verification, the step of proving, by replay or tabletop, that the new control would actually have caught the original causal chain, before the postmortem is considered done.
Recurrence tracking, tagging postmortems by root cause category to detect whether a "closed" loop is actually preventing the class of defect from returning.
Severity (Sev1, Sev3), the urgency/notification tier of an incident, driven by confirmed impact and data sensitivity; changes who's in the room and the postmortem SLA, not whether a backward trace happens.
Gate regression, a previously closed control that later gets weakened or bypassed (e.g., a required check downgraded to optional) without a corresponding new incident to flag it; the reason loop closure needs periodic re verification, not just a one time check.

Going deeper.
L01, The Cost Curve, the economic argument for why catching things upstream (which is what this lesson forces) is cheaper than catching them downstream; this lesson is that argument applied retroactively, using a real incident as the cost data point instead of a hypothetical.
L02, Security Requirements Live in the Design Doc, the design doc trigger questions this lesson's backward traces most often land on; every postmortem that reaches Phase 1 should produce a diff to that lesson's template, not just a note.
L03, Secure by Default  and L04, Catching It Before It's Committed, the two most common "leftmost feasible fix" landing spots in practice, and the two artifacts a loop closure facilitator should expect to touch most often.
L05, Your Dependencies Are Part of Your Codebase, a common source of near misses (a vulnerable transitive dependency caught by a scanner before exploitation) worth running through the same backward trace even when the artifact appears N/A at first glance, as it did in the worked example.
L06, Testing for What Breaks on Purpose  and L07, The Pipeline Won't Ship What It Can't Verify, where a postmortem action item usually needs to graduate from a reviewer reminder into an enforceable, non optional check; see the gate in the worked example.
L08, Secure by Default, Part Two, the detection layer gap the worked incident's trace exposed; runtime monitoring is frequently the cheapest near term catch even when the "real" fix lives further upstream in a design doc.
L10, Designing a Secure SDLC for an Organization, how an organization tracks loop closure at scale across dozens of concurrent postmortems, aggregates the recurrence tags from this lesson into a maturity signal, and tells the difference between real progress and a postmortem template nobody's artifacts actually reflect., the containment, timeline, and stakeholder communication process this lesson picks up after; that guide owns "how do we stop the bleeding," this lesson owns "how do we make sure the wound can't reopen the same way.", the specific control class (ownership/tenant scoping checks) at the center of the worked incident, for the deeper implementation patterns behind requireOwnership., how to weigh and prioritize a growing backlog of systemic action items across many postmortems against ordinary roadmap work without either starving security debt or letting it block all feature delivery., breach notification obligations that intersect with the patch side of an incident like the worked example, including timelines that may be legally mandated rather than merely best practice., the general review discipline the PR checklist action item extends, not replaces; loop closure items should read like natural additions to an existing checklist, not a bolt on security only process., security SLOs and alerting patterns that make detection layer action items concrete and measurable rather than aspirational "we should probably alert on that someday" line items.
Continue to L10, Designing a Secure SDLC for an Organization  to see how loop closure discipline scales from a single postmortem to a program metric across an entire org.


Part 14. Secure Sdlc Program Design.

L10, Designing a Secure SDLC for an Organization.

Intuition.

Every lesson before this one handed you a lever: write better security requirements, catch secrets before merge, gate a pipeline, harden a runtime, close a feedback loop. Each lever, pulled well, makes one phase of the SDLC safer. None of them tells you which lever to pull this quarter, with the three engineers and one part time security hire you actually have.

That's a different job. It's the job of a staff engineer or security lead who's been asked to "own" secure SDLC for an org of, say, 40 200 engineers spread across a dozen services. You don't get to demand a rewrite. You don't get a blank check. You get a maturity snapshot that's mediocre in every phase, a backlog of things people have been meaning to do, and a leadership team that wants to know "are we secure" answered in a sentence they can repeat to a board or an auditor.

The skill this lesson teaches is portfolio management for security investment, not more security technique. You already know the techniques (L01 L09). Now: how do you look at five uneven phases, decide where a marginal hour of engineering time buys the most risk reduction, build an ownership model that survives you leaving the company, pick metrics that can't be gamed into meaninglessness, and, this is the part almost nobody does, build a way to catch your own program lying to you.

Security theater at the individual control level looks like a SAST tool nobody reads the output of. Security theater at the program level looks like a slide with five green checkmarks that everyone in the room knows is fiction, and nobody says so, because saying so is a career risk and the deck is due Friday.

Every other lesson in this guide, you could do alone at your desk, write the ADR, wire the gate, harden the deploy config, and the artifact is done when the code merges. This one you cannot do alone. The artifact here is a decision that other people have to fund, staff, and live inside of for the next six months, which means the real skill being tested is whether you can make a security argument that survives contact with a budget conversation, not whether you know the right controls. That's what makes this the architect rung lesson: everything upstream builds your technical credibility, this lesson spends it.

What's actually happening.

A secure SDLC program has three moving parts that fight each other, and program design is the discipline of managing the fight.

1. Coverage vs. depth vs. speed. You can go broad (every team does a little bit of everything, light threat modeling, light scanning, light gating), or deep (one team gets a fully mature pipeline with hard gates and dedicated champions while others get nothing), or fast (ship the org wide policy today, accept it's shallow, iterate). Real programs are a portfolio allocation across these three, and the allocation should be visible and justified, not accidental. Most immature programs default to broad and shallow because it's the path of least resistance for a policy document, write one policy, email it to everyone, declare victory. That produces exactly the theater this lesson exists to name.

2. Centralized control vs. distributed ownership. A five person security team cannot review every PR in a 150 engineer org. The only way security scales past a certain headcount ratio (roughly: past 1 security engineer per 20 30 developers, the math stops working for centralized review) is to push judgment out to the teams that own the code, while keeping enough centralized visibility to catch systemic drift. This is what "security champions" programs are trying to solve, and most of them fail, not because the idea is wrong, but because they're implemented as a title with no time budget, no escalation path, and no feedback loop back to the center.

3. Maturity is not a single number. "We're at level 3 out of 5" is a marketing sentence, not an engineering one. Real programs are uneven by phase, you might have excellent CI/CD gates (L07) and terrible runtime monitoring (L08), because two years ago a pen test scared everyone into fixing the pipeline and nobody has revisited operations since. Program design means scoring each phase honestly, on its own axis, and resisting the urge to average them into a single comforting number.

The organizational failure mode that ties all three together: leadership wants a status they can report upward, security teams want credit for effort, and engineering teams want to be left alone to ship. Absent deliberate design, the system converges on the artifact that satisfies all three cheaply, a policy doc, a dashboard of green checkmarks, a "security champions" Slack channel with a pinned intro message from 14 months ago. That convergence is what you're designing against.

Picture a concrete case: a 90 engineer fintech, two years post Series B, with a 3 person security team. Eighteen months ago a pen test found a broken access control issue in the billing service, so leadership funded a hard CI/CD gate (L07), it's excellent now, blocking real issues weekly. Nobody has touched threat modeling (L02) since the one workshop that followed the pen test; it produced a Confluence page that's cited in onboarding decks and read by no one during actual feature work. Runtime monitoring (L08) is "handled" by a WAF a platform engineer configured once and never revisited. If you asked this org "are we secure," the honest answer is: unevenly, in a way that's invisible from the outside, and getting more uneven every quarter because the well funded phase keeps improving while the neglected ones don't even get maintenance. That unevenness, not the absence of any single control, is the actual risk a program design has to manage.

This isn't a fintech scale only problem, and the shape doesn't fundamentally change with headcount, only the levers do. At 15 engineers with no dedicated security hire, "the program" might be one senior engineer spending 4 hours a week across all five phases, and the honest maturity snapshot is going to show mostly 0s and 1s, that's fine, as long as it's honest 0s and 1s with a plan, not a policy doc pretending otherwise. At 2,000 engineers with a 40 person security org, the same five phase snapshot still applies, but now it's federated across dozens of sub orgs, each potentially at a different maturity level, and the program design job becomes as much about not forcing false consistency across teams with genuinely different risk profiles (a marketing site vs. a payments API) as it is about raising any single number. The framework in this lesson scales down further than it scales up cleanly, past a few hundred engineers, expect to need per business unit variants of the same memo rather than one org wide snapshot.

The workflow.

Program design is a repeatable loop, not a one time exercise. Run it roughly every 2 quarters, or after any material incident.

Step 1, Score each phase honestly, independently.

Use a simple 0 4 scale per phase, and force yourself to write the evidence, not the vibe:

Score against the five phases this guide has been building toward: (1) design/requirements (L02), (2) implementation/code (L03, L04, L05), (3) testing (L06), (4) delivery/CI CD (L07), (5) deploy/runtime (L08). Do this scoring with people from at least two different teams in the room, not just the security team, self grading by the people who built the thing is the single most common source of an inflated snapshot.

Expect disagreement, and treat it as signal rather than noise to resolve quickly. If the platform team scores CI/CD delivery a 3 and a product team scores the same phase a 1, the gap itself is the finding, it usually means the gate is genuinely enforced for services on the golden path and effectively absent for anything off it (a legacy service, a contractor built integration, a recently acquired team's codebase). Write the score as the lower of the two until you've verified which team is right, and record the disagreement in the evidence column rather than settling on a number that averages away the disagreement. An org wide score that hides a two tier reality is worse than an honest split score, because it tells leadership the floor is higher than it actually is for the team least equipped to compensate.

Step 2, Find the phase where the next dollar buys the most.

This is a cost curve argument, the same shape as L01's cost of fix curve, but applied to program investment instead of a single bug. Ask three questions per phase:
Leverage: does raising this phase from its current level prevent classes of bugs from ever reaching later, more expensive phases? (Design and implementation phase investment has the highest leverage, a fixed vulnerability class never even ships. Runtime monitoring has the lowest leverage on prevention, though it's essential for containment.)
Cost to raise one level: is this an engineering hours problem (write a linter rule, wire a gate) or an organizational change problem (get 12 team leads to agree to a new required review)? Org change problems cost 5 10x more calendar time for the same nominal effort.
Current pain: is this phase's weakness actively causing incidents, or is it theoretical? A phase scoring "1" that has never caused a production issue is a lower priority than a phase scoring "2" that caused two incidents last quarter.

Plot phases on leverage vs. cost. The phase you invest in next is the one in the upper left, high leverage, low cost to move one level, not the one that's most embarrassing on a slide. This is the same shift left logic as L01, but the "bug" is now "the next unit of program maturity."

Worked example, continuing the fintech from above:

The honest verdict here is design/requirements, precisely because it's not the phase leadership is most anxious about (that's CI/CD, because that's what the pen test touched), it's the phase where a fixed rule this quarter prevents the next pen test finding from ever being written as code. Writing this table down, with real numbers instead of gut feel, is what makes Step 2 defensible when someone in the room wants to fund the phase that feels most urgent instead of the one with the best return.

Step 3, Design the ownership model for the phase you're investing in.

Every phase level improvement needs an owner who isn't the central security team, or it won't survive the security team member who championed it leaving. This is where security champions come in, but a champions program only works if it has four concrete things, not a title:
Explicit time allocation. "10% of your sprint capacity" written into the role, defended by their manager, not squeezed in around feature work. A champion with zero protected time is a name on a wiki page.
A narrow, named scope. "Champion for dependency hygiene in the payments team's services" is a job. "Security champion" with no scope is a diffusion of responsibility that nobody actually holds.
A two way feedback channel to the center. Champions surface friction ("this gate blocks legitimate work weekly") and the center actually changes the gate in response. Without this, champions become unpaid enforcers of rules they don't believe in, and they quit the role within two quarters.
Visible standing, e.g., in promotion packets, a recurring show and tell, or budget for training, something that makes the role a credential, not a chore.

The failure mode worth naming explicitly: a well meaning security lead recruits five champions in one enthusiastic kickoff meeting, sets up a Slack channel, and calls it done. Six months later, three of the five have changed teams, nobody backfilled the role, the two remaining champions have never once used the feedback channel because the one time they did, the friction they raised sat unanswered for five weeks, and the central team is still reporting "5 champions across the org" on the maturity dashboard. The program looks alive on paper and is dead in practice, which is exactly the gap Step 5's theater detection test exists to catch.

Step 4, Choose 2 4 metrics that measure outcome, not activity. (Detail in the next section.)

Step 5, Build one theater detection test and run it before you trust the dashboard. (Detail two sections down.)

Step 6, Write the memo, get it reviewed by someone who didn't write it, and set the next review date. A program design that isn't dated for re evaluation quietly calcifies into policy.

Sequencing across quarters, not just picking one phase. A single memo answers "what's next," but the program is a multi year investment, and it helps to sketch, even loosely, even non bindingly, the two or three moves after this one, so the current investment reads as a step in a sequence rather than an isolated ask. For the fintech example: Q3 invests in design/requirements (cheap, high leverage); Q1 the following year, once threat model triggers are running, the natural next move is implementation phase triage (already scored as a "cheap follow on" in the Step 2 table); the phase intentionally deferred, testing, waits until there's budget for real test infrastructure, and gets re scored at every checkpoint in case an incident moves it up the queue. Nothing in that sequence is a commitment; it's there so that when someone asks "what about testing," the answer is "deliberately deferred, here's why, here's roughly when," not silence.

Produce the artifact.

Write a secure SDLC program memo. Keep it to something a VP of Engineering will actually read, 1 2 pages, plus an appendix if you need one. Structure:

Fill in real content, not placeholders, this memo is graded on whether a skeptical VP believes it, not on whether it's formatted correctly. Notice in the filled example above that the theater detection test result actively disciplined a score, this is what separates a memo that will survive scrutiny from one that's just restating the writer's prior belief in different words.

Picking metrics that matter vs. vanity metrics.

The single most damaging habit in security programs is measuring activity and reporting it as outcome. A table to keep on your desk:

The general rule: a vanity metric counts something that's easy to produce regardless of whether security improved. A real metric measures either (a) how fast the org detects and fixes a real problem, or (b) how much of the right kind of problem is escaping to a more expensive phase. Pick metrics you'd be embarrassed to fake.

The theater detection test.

Pick one test you can run in an afternoon that would falsify your own dashboard if the program were theater. Some that work well:
The "kill a real PR" test: take a PR you know introduces a real, moderate severity issue (a slightly too broad IAM permission, a dependency with a known non critical CVE) and push it through the normal flow. Does the gate actually catch it, or does everyone wave it through because the SLA pressure is real and the gate is soft? If it sails through, your CI/CD gate score (Step 1) is inflated.
The "ask five engineers" test: pull five engineers, not from the security team, and ask them to name the one security control that would fire if they made a specific unsafe change (e.g., "what happens if I commit an AWS key?"). If fewer than 4 of 5 can answer correctly, the control exists on paper but not in the org's working knowledge, that's theater regardless of what the dashboard says.
The "champion silence" test: check whether any champion has raised friction or a false positive in the last 60 days. Total silence from every champion is not evidence of a smoothly running program, it's usually evidence the feedback channel is dead and champions have quietly stopped engaging.
The "exception pile" test: pull the exception log for a hard gate. If exceptions are granted routinely, without an expiry date, and by the same two people rubber stamping without reading, the gate has become a formality, it blocks nothing that anyone actually contests.

Run one of these before you finalize the maturity snapshot in Step 1. If it contradicts your scores, believe the test, lower the score, and say so in the memo. A memo that admits a downgrade after a theater test is more credible than one that doesn't mention having looked.

A quick reference for what you're listening for when you run these tests:

If most rows land in the right column, the memo you're about to write is describing a program that doesn't yet exist as much as leadership believes it does, say that plainly rather than smoothing it into the snapshot.

Pitfalls.
Averaging the five phase scores into one number. A program at "2.6 out of 4 average" hides that testing is at 0 and CI/CD is at 4. Leadership will anchor on the single number and stop asking about the weak phase. Report the vector, not the mean.
Naming a champion with no time budget. This is the single most common cause of champions programs dying quietly within a year. If you can't get a manager to sign off on 10% protected time, you don't have a champions program, you have a list of names.
Investing where the CISO is scared, not where the leverage is. Post incident, the instinct is to over invest in whatever the incident touched, even if that phase was already at level 3 and the marginal dollar has more leverage elsewhere. Use the leverage/cost framework from Step 2 to check the instinct, not to override the incident's real lessons (L09), both matter, but they answer different questions.
Treating the champions program as a substitute for centralized ownership, instead of a complement. Distributed ownership without any center means every team invents its own bar, and inconsistency becomes its own risk (one team's "secure" is another team's "we didn't get to that"). The center still owns policy, tooling, and the exception process; champions execute and feed back.
Picking metrics your own program controls the definition of, unaudited. If the security team both sets the bar for "critical" vulnerability and reports "0 criticals in prod," the metric can be gamed by redefining "critical" quietly over time. Prefer metrics with an external or at least cross team definition (e.g., CVSS score bands, not an internal ad hoc severity label).
Running the theater detection test once and then never again. A test run once at program launch and never repeated becomes its own piece of theater, "we checked, it's fine" from 18 months ago proves nothing about today. Put it on the same cadence as the maturity re scoring.
Confusing "we wrote a policy" with "we changed a phase's maturity level." A policy document with no enforcement mechanism and no owner is a level 1 artifact no matter how thorough it reads. Don't let memo writing itself become the deliverable that satisfies the program design urge, the deliverable is a changed level, evidenced next quarter.
Scoring your own phase. Teams and individuals scoring the maturity of the practices they themselves built have a structural conflict of interest, even with the best intentions. Cross team scoring (Step 1) isn't bureaucratic overhead, it's the control against this specific bias.
Building a champions program before you have a floor everyone can execute on. If phase 1 (design/requirements) is at level 0 org wide, deputizing champions to enforce a threat model trigger they've never seen documented sets them up to fail and burns their credibility. Sequence: floor practice defined centrally first (even at level 1), then push execution to champions.
Letting the loudest incident set the whole program's priorities. A single dramatic near miss can pull the entire next quarter's budget toward one phase, even when the leverage/cost table says otherwise, treat the incident as one data point feeding Step 2's "current pain" column, not as a veto over the framework itself.
Writing the memo for security people instead of for the budget holder. A memo full of control names and CVE counts that a VP can't restate in their own words won't survive the next re org or budget cycle. If the reader can't repeat the "why this phase, not another" paragraph back to you in their own words, rewrite it plainer.

Terms used.
Secure SDLC maturity model, a framework (this lesson uses a simple 0 4 scale per phase) for scoring how consistently and how effectively security practices are embedded across the software delivery lifecycle, as opposed to whether they merely exist somewhere.
Security champion, an engineer embedded in a product/feature team who holds a named, scoped, time budgeted responsibility for security practice in that team's code, distinct from being a full time security engineer.
Distributed ownership, a program design where responsibility for day to day security judgment sits with the teams producing the code, with a small central team owning policy, tooling, and cross cutting visibility rather than doing all the review itself.
Vanity metric, a measurement that is easy to produce and looks favorable, but doesn't correlate with the actual outcome (fewer/faster caught vulnerabilities) it's meant to represent.
Escaped defect rate, the proportion of security defects discovered after a given phase (most commonly, in production) versus the total found across all phases; a falling rate over time is the clearest sign a program is genuinely shifting left rather than just doing more activity.
Security theater (program level), practices, dashboards, or programs that create the visible appearance of security assurance without measurably reducing risk; distinguished from individual control theater (L04 L08) by operating at the scale of the whole program and often surviving specifically because it satisfies political incentives for every party involved.
Cost curve (applied to program investment), the same shift left economic argument from L01, generalized from "cost to fix one bug" to "cost to raise one phase's maturity by one level," used to rank where the next unit of investment has the highest risk reduction return.
Exception process, the accountable, logged, expiring mechanism by which a hard security gate can be overridden for a specific, justified case, as opposed to an ad hoc or undocumented override that erodes the gate's meaning over time.
Maturity vector, reporting a program's status as five independent per phase scores rather than one averaged number, so an org can't hide a weak phase behind a strong one; the antidote to the "single number maturity" habit named in Pitfalls.
Federated program design, running the phase by phase snapshot and investment decision per business unit or sub org rather than once for the whole company, used once an org is large enough (roughly hundreds of engineers) that a single org wide score would flatten genuinely different risk profiles into false consistency.

Going deeper.
Revisit./threat modeling/ index and L02 for the design phase floor a champions program needs before it can push threat model triggers out to teams.
Revisit./cicd pipelines/ index and L07 for what "hard gate with an accountable exception process" concretely requires in tooling before Step 3's ownership model can rely on it.
Revisit./incident response/ index and L09 for how the feedback loop this lesson assumes is running actually gets built, program design without a working feedback loop is scoring a system that can't self correct.
Revisit./risk management/ index for how to translate a phase by phase maturity snapshot into the risk register language a CISO or board actually consumes, and for more formal treatments of leverage vs cost prioritization than the quadrant sketch in Step 2.
Revisit./release management/ index for how program level gate decisions (Step 3, CI/CD phase) interact with release cadence and rollback practice, a gate that's right for security but wrong for release velocity gets quietly bypassed.
Revisit./engineering safely/ index for the broader organizational safety patterns (blameless postmortems, error budgets) that the champions feedback channel and the theater detection tests in this lesson borrow their spirit from.
Revisit./code review/ index for what champions actually do day to day once the ownership model in Step 3 is live, the champion role mostly cashes out as a specific kind of review judgment on their team's PRs, not a separate process.
Revisit./testing in ci/ index and./quality assurance/ index for the concrete work behind raising the testing phase, which the worked example in Step 2 deliberately defers, useful to read before that phase becomes the next investment.
Revisit./privacy compliance law/ index for how the same phase by phase maturity snapshot doubles as evidence for a SOC 2 or similar compliance audit, auditors ask nearly the same "show me the evidence, phase by phase" question this memo is built to answer.
For an external reference point on maturity scoring beyond the simple 0 4 scale here, look at OWASP SAMM (Software Assurance Maturity Model) and BSIMM (Building Security In Maturity Model), both formalize phase by phase scoring at a level of detail this memo intentionally simplifies for a first pass.


Part 15. Debug.

Secure SDLC, Shifting Security Left: Debugging at Staff Level.
The staff level playbook for when the security practice itself misfires, a gate that blocks the wrong thing, a scanner drowning the team in noise, a suspected live incident, and how to tell "we're under attack" from "our tooling is lying to us" fast enough to act.

Debugging in this domain has two faces, and confusing them is the first mistake. Sometimes the system is compromised, a live security incident. Sometimes the practice is broken, a gate, scanner, or control that's failing quietly while looking green. A staff engineer treats both as debugging problems with evidence, hypotheses, and bisection, and refuses to let panic collapse the distinction: most "we've been breached" pages are misconfigured detections, and most "the scanner is fine" reassurances are theater. Your job is to know which is which, fast, without corrupting the evidence you'll need later.

How this layer fails.

The characteristic failure modes here are not crashes and stack traces, they're silent gaps and false confidence. The whole practice is designed to be invisible when working, which means its failures are invisible too, until an incident makes them loud. The specific shapes:
The green but blind gate. Every check passes, the dashboard is all green, and the vulnerable code shipped anyway, because the check that would have caught it was never written, ran in warn only mode, or ran after merge instead of gating it. This is the most dangerous failure because it actively manufactures confidence.
The always overridden gate. A block mode check that fires on nearly every PR, so the team has normalized force merging past it. It's technically enforcing and practically ignored, the dictionary's security theater in its purest form.
The noise collapsed scanner. SAST or SCA tuned so hot that it produces hundreds of low value findings, training developers to dismiss without reading. The one true positive in the pile gets clicked away with the rest.
The scoped out scan. A tool that runs but only sees part of reality, shallow git history so old leaks are invisible, an unauthenticated DAST that never touches post login routes, an SBOM missing a transitive dependency. It reports clean on the slice it can see and stays silent on the slice it can't.
The drift gap. IaC scanning passed, but the deployed resource was edited by hand in the console and no longer matches the definition. The declaration is secure; the running system isn't.
The suppression graveyard. A finding suppressed months ago with no reason attached, now masking a real regression because a rule update re flagged the same location and the old dismissal silently ate it.
The detection that never fired. Runtime monitoring exists, the attack happened, and no alert went out, because the signal wasn't instrumented, the threshold was wrong, or the alert routed to a channel nobody watches.

Notice the pattern: almost every failure here is a false negative that presents as success. That inverts normal debugging instinct. You are not chasing a loud error, you are hunting for the sensor that stayed quiet when it shouldn't have.

The triage sequence, the first fifteen minutes.

Order matters because the wrong first move corrupts evidence or wastes the only window where mitigation is cheap.

First: classify, incident or practice failure? Before anything else, decide which face you're looking at. Is production actively being exploited (attacker in the system, data moving, auth failing in bulk), or did a control simply fail to catch something that hasn't been abused yet? This decides everything downstream: a live incident means mitigate first, root cause later; a practice failure means root cause carefully, nothing is on fire. Get this wrong and you'll calmly root cause while an attacker exfiltrates, or you'll slam an emergency rollback for a false alarm.

Second (if incident): preserve evidence before you touch anything. Snapshot logs, capture the affected instance's state, note timestamps, then mitigate. The reflex to "fix it fast" destroys the forensic trail you'll need to answer "how did they get in" and "what did they reach." Staff engineers mitigate in a way that quarantines rather than erases: isolate the instance, don't terminate it; rotate the credential, don't just delete the key. You look at logs and detection signals first because they're the perishable evidence, they roll over, they get overwritten, and once gone you're guessing.

Third: establish scope and blast radius. What's affected, what's reachable from there, what data or privilege is exposed. You look at this second (after evidence) and not last because scope decides the severity of your mitigation, a leaked read only test key and a leaked production admin credential are the same event with wildly different responses. For a practice failure, scope means "how many repos / services / past releases have this same blind gap," because a gap in one pipeline is almost never in only one pipeline.

Fourth: reproduce the sensor's behavior, not just the bug. Whether it's an incident or a misfire, confirm what the tooling actually saw. Re run the scan in the exact scope, re read what the gate evaluated, check whether the detection rule matched. You do this fourth because it's how you separate "the tool is broken" from "the tool was never asked the right question", and that distinction determines whether you fix a config or fix a coverage gap.

The reason for this specific order: evidence is perishable and mitigation is time sensitive, so those come first; scope sizes the response; and only then do you spend time understanding the sensor, because understanding is the part that can wait a few minutes without getting worse.

Localizing the fault.

The core question is always "where did the sensor go blind, or where did the attacker get in?", and in a lifecycle with five phases, you bisect across phases to cut the search space.

Bisect along the lifecycle. A vulnerability reached production. Walk the phases design becomes code becomes test becomes deploy becomes run and ask, at each, "what control existed here, and did it run against this change?" The phase where a control should have caught it but a green result came back is your fault location. This is bisection because each phase either has coverage or doesn't, you're binary searching for the first phase where the sensor lied.

Bisect the diff against the last known secure state. For a regression in the practice, "the scanner used to catch this", the search space is the set of changes since it last worked: a rule update, a config change, a dependency bump in the tool itself, a branch protection setting someone toggled. Compare the current gate config against the last version where it demonstrably blocked the thing it should. Git history of your policy as code and CI config is the bisection substrate; that's why those live in version control.

Bisect scope, not just time, for leaks. For a secret or a CVE, the question "where else?" is a bisection over your inventory. Full history scan halves "when did it leak"; SBOM queries halve "which services carry it." You're not debugging one location, you're partitioning your entire estate into affected and clean.

Bisect declaration vs. reality for infra. When IaC scanning passed but the deployed thing is wrong, the fault is on one side of the declaration/reality boundary. Diff the live resource against the IaC definition: if they match, your policy is wrong; if they differ, you have drift and the fault is an out of band change. That single comparison halves the search instantly.

The hard bugs.

The heisenbug of intermittent detection. An alert fires sometimes and not others for what looks like the same event. The cause is almost always sampling, rate limiting, or a threshold sitting right at the traffic's noise floor, the detection is probabilistic and you're seeing the dice. Staff engineers corner it by replaying a fixed input against the detection rule in isolation, removing live traffic's variance, until the rule fires deterministically or provably doesn't. You cannot debug a detector against a moving target; freeze the input first.

The prod only vulnerability. Everything's clean in staging, exploitable in prod. The gap is environmental: staging has synthetic data and permissive but different IAM, prod has real data and the actual trust boundaries. The classic version is an authz bug invisible in staging because every test user is an admin. Corner it by reproducing prod's identity and data model in a controlled environment, not prod's scale, its permissions, because the bug lives in the difference between who can do what across environments, and DAST against an unauthenticated staging box will never see it.

The time bomb dependency. Code that was secure at merge becomes vulnerable months later when a CVE is published against a pinned dependency that never changed. Nothing in your diff caused it; the world changed under static code. This defeats engineers who only scan on change, because there was no change to trigger the scan. The staff counter is the daily sweep of the default branch against fresh vulnerability feeds, you re ask "are we still secure" of code that hasn't moved, because the answer moves even when the code doesn't.

The clock and token failure. Auth and security controls that work until a certificate expires, a token TTL lapses, a signing key rotates, or clock skew between services pushes a signature outside its validity window. These fail closed if you're lucky (an outage) and open if you're not (validation silently skipped on error). They're nightmares because they're time triggered, the deploy that introduced them passed every check and worked for weeks. Corner them by testing the expiry and rotation paths explicitly, not just the happy path, and by alerting on impending expiry before it bites.

The cache poisoned authorization. A permission or session decision gets cached, a user's access changes, and the stale cached grant keeps letting them in, or a shared cache key leaks one user's data to another. Devastating because the code is correct and the cache is the bug, so it reads clean everywhere you look in the source. Staff engineers corner it by tracing the full lifetime of the cached security decision: what invalidates it, what key scopes it, and what happens on cache miss vs. hit, the fail open on miss case is where the exploit usually lives.

False trails.

Symptoms in this domain that reliably point people at the wrong cause:
"The scanner is green, so we're secure." Green means the checks that ran, passed, it says nothing about the check that was never written or the scope the tool never saw. Green is the single most misleading signal in the practice. Ask "what would have to be true for this to be green and vulnerable?", the answer is usually a missing sensor, not a passing one.
"A finding fired, so it's the problem." SAST and DAST flag patterns, not proven exploits. Chasing the loudest finding first often burns your window on a false positive while the real issue (a logic flaw no tool flagged) sits untouched. Triage by reachability and severity, not by which alert shouted loudest.
"The alert fired, so we're under attack." Most security pages are misconfigured detections, a threshold too tight, a deploy that spiked failed auth because a config was wrong, a scanner probing your own staging. Confirm the actor is hostile before you escalate; treating every alert as a breach exhausts the team and trains them to ignore the real one.
"We caught the secret before merge, so we're fine." If it was ever committed and left the machine, it's compromised regardless of whether the merge was blocked. The "we caught it" relief is exactly what makes teams skip rotation, and skipped rotation is the actual incident.
"IaC passed, so the infrastructure is correct." It validates the file, not the running resource. Drift and click ops changes are invisible to it. A passing IaC scan and a misconfigured live bucket coexist happily.
"It's an application bug." A surprising amount of "app is broken" turns out to be an expired cert, a rotated key, or clock skew in a security control. When the failure started at a suspiciously round time and nothing was deployed, suspect the clock before the code.

When to stop debugging.

The hardest staff judgment here is knowing when root causing is the wrong activity. During a live incident, every minute spent understanding how is a minute the exploit keeps running. The rule: when the system is actively being harmed, mitigate first and root cause from the wreckage. Stabilize, isolate the instance, rotate the credential, roll back the deploy, pull the feature flag, block the offending traffic, and only then, from a safe state, reconstruct what happened.

The trigger to switch from debugging to mitigating: the moment you can answer "is harm ongoing?" with yes. You do not need to understand the vulnerability to stop it, you need to cut the attacker's access or remove the exposed surface. Understanding is a next day activity; containment is a right now one.

But mitigation must preserve evidence, or you've traded an incident for a mystery. The staff discipline: quarantine, don't destroy. Isolate the compromised instance from the network but leave it running for forensics, don't terminate it. Rotate the leaked key but record where it appeared, don't just delete it. Roll back the deploy but keep the artifact and logs, don't garbage collect them. Snapshot before you change. The goal is a system that's safe and an evidence trail that's intact, so that once the fire's out you can run the real postmortem, and, per L09, turn it into the upstream fix (a new SAST rule, a new gate threshold, a new detection) that makes this class of incident impossible to repeat rather than merely patched once.

The reciprocal judgment for a practice failure: when you've confirmed nothing is being actively exploited, do not rush. A blind gate or a noisy scanner is a slow leak, not a fire, the right move is a careful root cause and a durable fix, because a hasty patch to a control usually just moves the blind spot. Speed is for incidents; rigor is for the practice.

See also.
Tools, the sensors whose failures this playbook diagnoses.
Concepts, the lifecycle phases you bisect across when localizing a fault.
Closing the Loop, Incidents Rewrite the Model, turning the postmortem into an upstream fix.
The Pipeline Won't Ship What It Can't Verify, Security Gates in CI/CD, gate design, block vs warn, and the exception process behind the "always overridden gate" failure.
OWASP Top 10, the vulnerability catalog behind most of the hard bugs above.
Incident Response, the broader live incident discipline this playbook's mitigation half plugs into.


Part 16. Tools.

Secure SDLC, Shifting Security Left: Tools.
The staff engineer's instrument panel, the concrete scanners, gates, and detectors that turn "we should be more secure" into a control that runs on every commit, and how to read what each one is actually telling you.

Every tool in this guide is a sensor wired to a phase of the lifecycle. The novice question is "which tool is best." The staff question is "which phase is blind, and what sensor closes that gap cheaply." A security program isn't a pile of scanners, it's a set of sensors placed so that each class of defect meets a control before it gets expensive, exactly the cost of fix curve from Concepts rung 1. Read every finding as a signal from a specific sensor with a specific blind spot, never as ground truth.

The toolbox at a glance.

The columns are the point. If you can't answer "what question does this answer" for a tool you're running, you're running theater, not a control, the exact failure the dictionary calls security theater.

Core tools, deeply.

SAST, static application security testing.

What it is. A linter with a security rule set. It reads source text (never runs it) and pattern matches against known dangerous constructs: string concatenated SQL, eval on user input, disabled TLS verification, MD5 for password hashing, XML parsers that resolve external entities. Semgrep and Bandit are fast surface level pattern matchers; CodeQL builds a queryable data flow model and can trace "user input from this handler reaches this SQL call three functions away."

How a staff engineer actually uses it. Not by turning on every rule. The tutorial move is "enable the full ruleset and triage the output", which produces 500 findings, burns a week, and ends with the tool quietly disabled (see L04). The staff move is to run it in diff mode against the PR only, gate on high/critical severity, warn on the rest, and treat the ruleset as code you curate, pruning noisy rules, adding org specific ones ("flag any use of our LegacyAuthBypass helper"). You tune signal to noise as a first class ongoing job, not a one time setup.

Power move. Write a custom rule the day after an incident. When a postmortem finds "an engineer called the raw DB client instead of the sanitizing wrapper," you don't write a wiki page asking people to remember, you write a SAST rule that fails the build on the raw call. That is the feedback loop of L09 expressed in tooling: the incident becomes a permanent, automated sensor.

Blind spot. SAST cannot see logic. Broken access control, IDOR, "this authz check compares the wrong two IDs," "any authenticated user can fetch any other user's invoice by changing a query param", all read as syntactically perfect code. A green SAST run is proof of pattern cleanliness, never of authorization correctness. If your only security signal is "SAST is green," you will ship the bug that gets you breached.

Secret scanning.

What it is. A high precision matcher for credential shapes, a 40 char AWS secret key, a block, a sk live Stripe prefix, a three segment JWT, plus entropy heuristics for keys that don't match a known template.

How a staff engineer actually uses it. As a two layer control, because the failure mode is unrecoverable. Layer one is a local pre commit hook that blocks the commit before it ever hits the network, the only place you can stop a leak before it happens. Layer two is the same scan server side as a required PR check, because pre commit hooks are opt in and exists. Staff engineers never trust the local hook alone; they assume every developer will eventually skip it and put the enforcing copy where it can't be bypassed.

Power move. Run a one time full history scan the day you adopt the tool, separate from the per PR scan. Per PR scanning only sees the current diff; a key committed two years ago and never scanned is still live in and still crawlable. The full history sweep answers the question the ongoing scan structurally can't: "is anything already leaked that we've never caught?"

Blind spot. A clean scan is not proof of no leaked secrets, only proof that nothing in scan scope matched a known shape. Novel credential formats, secrets split across lines, secrets in a binary blob, or history the shallow clone never fetched all slip through. And the scan says nothing about whether a caught secret was already exposed: if it ever left the machine, treat it as compromised and rotate, catching it pre merge does not un leak it.

SCA, software composition analysis (dependency / supply chain).

What it is. A matcher between your resolved dependency tree and known vulnerability databases (OSV, GitHub Advisory, vendor feeds). Trivy and Grype scan lockfiles and images; Dependabot and Renovate additionally open the update PRs.

How a staff engineer actually uses it. As a PR time gate on lockfile changes, not a quarterly audit, a dependency bump is a code change and deserves review time scrutiny (Concepts rung 5, L05). The real skill is reachability triage: a critical CVE in a function your code never calls is lower priority than a medium in your hot path. Staff engineers wire SCA to report reachability where the tool supports it, and configure auto merge for low risk patch bumps so the update stream doesn't drown the team, because the dangerous state isn't "a CVE exists," it's "we're so far behind that upgrading is a migration project."

Power move. Generate and store an SBOM (software bill of materials) on every build. When the next Log4Shell class 0 day drops, the question "are we affected, and where?" becomes a query against stored SBOMs answered in minutes, instead of a frantic multi day grep across every repo and container while the clock runs.

Blind spot. SCA only knows published, catalogued vulnerabilities. A malicious package that was never flagged (typosquat, compromised maintainer, a backdoor shipped as a feature) has no CVE to match, so SCA waves it through. It tells you about known bad, never unknown bad, dependency confusion and supply chain injection attacks live entirely in its blind spot.

DAST and fuzzing.

What it is. The runtime counterpart to SAST. DAST (OWASP ZAP, Burp) attacks a running application from the outside with real malicious requests, injection payloads, auth bypass attempts, misconfiguration probes. Fuzzers throw malformed/boundary input at a parser or endpoint, often coverage guided, to find the crash or the state SAST can't reason about.

How a staff engineer actually uses it. Against a real deployed staging build with representative data and auth, not an empty test instance, DAST is only as good as the surface it can reach, and an unauthenticated scan misses every post login vulnerability. Staff engineers seed it with authenticated sessions and a route inventory so it exercises the app's real depth, and they run fuzzers continuously against the highest risk parsers (anything eating untrusted bytes) rather than as a one shot.

Power move. Point the fuzzer at the exact input class named in your last incident and leave it running in CI as a regression fuzzer. A crash the fuzzer finds today is a bug that never reaches prod; a corpus that grows with every incident becomes an ever sharper sensor for the one input shape that keeps hurting you.

Blind spot. DAST only finds what it can reach and recognize. A vulnerability behind a workflow it can't navigate (multi step form, unusual auth), or one that produces no externally visible signal, stays invisible. It's slow, it's noisy on timing, and it can't tell you where in the code the flaw lives, only that the running system misbehaved.

IaC scanning.

What it is. Static analysis for infrastructure definitions, Checkov, tfsec, Trivy's config mode, Terrascan reading Terraform, CloudFormation, and Kubernetes manifests to catch an over permissive IAM policy, a public storage bucket, an unencrypted volume, a security group open to, before apply, not after the breach.

How a staff engineer actually uses it. As a pre apply PR gate on infra repos, tuned to the org's actual baseline rather than a generic policy pack that flags every deviation from an idealized default. The staff move is recognizing that infra misconfig is where least privilege and fail closed (Concepts rung 8, L08) either hold or collapse, one wildcard IAM statement silently undoes a year of careful code level authz.

Power move. Encode your org's hard rules as custom policies ("no public buckets, ever," "every role must name its resources, no ") so the default pull request can't introduce them. You've moved the secure choice from "the reviewer has to notice" to "the pipeline won't allow it", secure by default pushed past the code boundary into infrastructure.

Blind spot. IaC scanning validates the declaration, not the deployed reality. Anything changed by hand in the console (click ops), anything created outside the tracked IaC, and any drift since the last apply is invisible to it. A perfect scan of a Terraform file says nothing about the resource someone edited live at 2 a.m. during an incident.

Policy as code and the CI/CD gate engine.

What it is. The consolidation layer where scattered scanner outputs become one enforced decision. OPA with Conftest (or a native pipeline policy engine) evaluates versioned, testable rules, "block on any critical, warn on medium, require an SBOM, require the secret scan to have run", as code in the merge/deploy path (L07).

How a staff engineer actually uses it. To set the break the build threshold deliberately, not "block everything" (developers route around it) and not "block nothing" (theater), but a defended line per check, paired with a named, logged exception process. The gate's legitimacy comes entirely from that override path: a gate with no fast, accountable escape hatch gets bypassed with admin force merge, and now you have neither a gate nor a record.

Power move. Make the gate emit a machine readable, versioned record of every pass, block, and override, who, what, why, for how long. That artifact is what turns "we have security gates" into "here is proof of what shipped and who accepted the risk", the difference an auditor or incident responder cares about six months later.

Blind spot. Policy as code enforces exactly what you wrote, no more. It can't tell you your thresholds are wrong, that a whole category has no check at all, or that every override on a given rule means the rule is miscalibrated. It's a faithful executor of your judgment, which means it faithfully executes your blind spots too.

Runtime security monitoring and detection.

What it is. The only sensor that sees production under real traffic, Falco watching syscalls/container behavior, cloud native threat detection, SIEM correlation rules over security relevant logs, alerting on failed auth spikes and anomalous access (Concepts rung 9).

How a staff engineer actually uses it. By defining security SLOs the same way you define availability SLOs, an explicit target, a monitored signal, a routed alert, so that "someone is enumerating user IDs" pages a human instead of scrolling past in a log nobody reads. The staff move is instrumenting the security relevant events before the incident, because some attack classes (credential stuffing, insider access abuse, live exploitation of a fresh 0 day) are only ever visible at runtime.

Power move. Write the detection rule from the postmortem. Every incident that surprised you is a signal you weren't watching; the fix isn't only patching the hole, it's adding the alert that would have caught it on minute one next time. Detection coverage that grows with every incident is the runtime half of the L09 feedback loop.

Blind spot. Runtime detection is the last line, not the first, by the time it fires, the attacker is already in your system. It's drowning in false positives if untuned, blind to anything you didn't instrument, and it tells you an attack is happening, rarely how the vulnerability got there. It catches the burglar in the house; it never stops the window from being unlocked.

Choosing under pressure.

"A key just got committed / pushed." Secret scanning is already too late as a preventer here, pivot to response. Rotate the credential first (assume compromise the moment it left the machine), then use the scanner's full history mode to find whether the same key or its siblings leaked elsewhere. Cleaning git history is secondary to rotation; a scrubbed history with a live key is still an incident.

"We shipped a feature and something feels off in prod." Runtime detection and logs first, is this an active attack or a bug? Pull the security relevant signals (auth failures, anomalous access) before you touch code. If it's live exploitation, mitigate/rollback before root causing (see the debugging playbook). SAST/DAST come after you've stabilized, to find the underlying flaw.

"A critical CVE just dropped in a popular library." SBOM query first, are we even affected, and where? Don't start upgrading blind. SCA plus your stored SBOMs answer scope in minutes; reachability triage tells you whether the vulnerable function is actually called. Only then decide between emergency patch, virtual patch (WAF rule), or scheduled fix.

"New external facing endpoint going out this sprint." This trips the threat model trigger (L02), design review first, tools second. Then the security PR checklist for the authz logic SAST can't see, SAST/secret scanning on the diff automatically, and DAST against the deployed endpoint in staging before it faces real traffic.

Setup that pays rent.

The staff truth: the incident is not the time to add logging. Every control below has to exist before you need it, because each one answers a question you'll be asked under maximum pressure, when there's no time to build it.
Secret scanning at commit time, on day one. The cheapest, highest value control there is, it prevents an unrecoverable class of mistake. Set it up first, before anything else in this list.
A one time full history secret scan at adoption. Answers "what's already leaked" once, so you're not discovering two year old keys during an actual incident.
SBOM generation on every build, stored and queryable. The single artifact that turns the next 0 day from a multi day panic into a minutes long query. You cannot generate it retroactively for a build that already shipped.
Required status checks wired to branch protection, not just running. A scanner that runs and fails but doesn't block the merge is theater. Enforcement lives in the branch protection config, and that's the part teams forget until after the bypass.
Security relevant logging and at least a baseline detection rule set, live in prod before launch. Failed auth spikes, anomalous access, privilege escalation, instrumented ahead of time. You can't retroactively log an attack that already happened.
A written, fast, accountable exception process for every gate. Decide who can override, what gets recorded, and for how long, before the first legitimate false positive forces a 2 a.m. decision. A gate without an escape hatch gets bypassed the first time it's wrong.
A curated, org specific ruleset checked into a repo. Your SAST and IaC policies as versioned code, so the lessons from each incident accumulate as permanent sensors instead of evaporating into tribal memory.

See also.
Concepts, the ladder these tools instrument, rung by rung.
Debugging at Staff Level, what to do when the tools disagree, or when the incident is already live.
Dictionary, precise definitions for SAST, SCA, DAST, break the build threshold, and the rest.
OWASP Top 10, the vulnerability catalog most SAST and DAST rulesets are built around.
Secrets Management, what happens after a secret is caught: rotation, vaulting, runtime injection.
Code Review, the human review discipline the security checklist plugs into.


Part 17. Dictionary.

Secure SDLC, Shifting Security Left: Dictionary.

Abuse case
A scenario describing how a feature could be misused or attacked rather than how it's meant to be used, the security testing counterpart to a use case. Abuse cases are the source material for authz bypass, injection, and boundary/fuzz test cases.

Break the build threshold
The severity or count level at which a CI/CD security check fails the build outright rather than just warning. Setting this deliberately (not defaulting to "block everything" or "block nothing") is what separates a real gate from noise.

Cost of fix curve
The empirical pattern that a vulnerability costs roughly an order of magnitude more to fix at each later SDLC phase, cheapest in design, most expensive after a production incident. It's the economic argument underpinning shift left.

DAST (dynamic application security testing)
Security testing that probes a running application from the outside, sending real requests to find vulnerabilities like injection or misconfiguration. Complements SAST, which reads source code without executing it.

Defense in depth
Layering multiple independent security controls so that no single failure exposes the whole system. At the code level this means not relying on one gate (e.g., only a firewall) when input validation, authz checks, and secure defaults could each independently catch the same issue.

Exception process (gate override)
The defined, accountable path for shipping past a failed security gate anyway, who can approve it, what gets recorded, and for how long the exception is valid. Without one, engineers route around gates informally and the gate stops meaning anything.

Fail securely / fail closed
The principle that when something goes wrong (an error, a timeout, a missing config), the system should default to denying access rather than granting it. The opposite, failing open, turns bugs into security holes.

Hardened base image
A container or VM base image that has been stripped of unnecessary packages, patched, and configured with secure defaults before any application code is added, so every service built from it inherits a smaller attack surface.

IaC scanning (infrastructure as code scanning)
Static analysis run against infrastructure definitions (Terraform, CloudFormation, Kubernetes manifests, etc.) to catch misconfigurations, like an overly permissive IAM policy or a public storage bucket, before they're ever applied.

Least privilege
Granting a user, service, or process only the access it needs to do its job, nothing more. It's the design tenet behind secure defaults: start from zero access and add exactly what's required.

Policy as code
Expressing security and compliance rules (what's allowed, what blocks a merge or deploy) as versioned, testable code rather than a wiki page or a person's memory, so the rules run automatically in the pipeline.

Reachability (finding triage)
Whether a flagged vulnerability is actually exploitable in how the code is used, e.g., a vulnerable function in a dependency that's never called by the app. Reachability analysis is the main tool for separating true signal from noise in scanner output.

SAST (static application security testing)
Security analysis that scans source code (without running it) for known vulnerable patterns, SQL injection, hardcoded secrets, insecure deserialization, and similar. Typically wired into pre commit hooks or PR checks so findings surface before merge.

SCA (software composition analysis)
Scanning a project's dependency tree against known vulnerability databases to flag vulnerable or outdated third party packages. The mechanism behind dependency hygiene enforced at PR time rather than a periodic audit.

Secret scanning
Automated detection of credentials, API keys, and tokens accidentally committed to source code, run at commit or PR time so a leaked secret is caught (and ideally blocked) before it's merged, not after it's already exposed in history.

Secure default
A configuration or code behavior chosen so that the safe option is the one that happens automatically, without the engineer having to remember to opt in to it. Least privilege and fail secure are the two most common instances of this principle.

Secure SDLC maturity model
A framework for honestly scoring how far a secure SDLC practice has progressed across each lifecycle phase (design, code, test, deploy, run), used to identify the weakest phase and justify where to invest next.

Security champion
An engineer embedded in a regular product team (not on a central security team) who carries extra security context and ownership for that team's code, spreading security practice without requiring a central gatekeeper to review everything.

Security debt
Accumulated, unaddressed security risk, missing controls, unpatched dependencies, un threat modeled features, treated the same way as technical debt: it doesn't block you today, but it compounds and gets more expensive to pay down the longer it sits.

Security gate (block vs. warn)
A checkpoint in the CI/CD pipeline where a security check either fails the build (block) or reports the issue without stopping it (warn). Deciding which category a given check belongs in is a policy decision, not just a tooling default.

Security signal / security SLO
A defined, monitored production metric or log pattern that indicates a security relevant event (failed auth spikes, anomalous access patterns) with an explicit target and alert routing, the runtime equivalent of an availability SLO.

Security theater
A control, gate, or review that exists and looks like it's protecting something but isn't actually reducing risk, e.g., a checklist nobody reads, or a gate that's always overridden. Detecting it requires checking whether the control has ever actually caught or blocked anything real.

Shift left
Moving security activities (threat modeling, testing, review) earlier in the SDLC, toward design and code, instead of concentrating them at the end as a pre release audit. The name refers to moving left on a left to right timeline diagram of the SDLC phases.

Threat model trigger
A defined condition (e.g., new external facing endpoint, new data classification, new trust boundary) that signals a feature needs a full threat model review, so threat modeling happens selectively and predictably instead of either never or for everything.


Part 18. Design.

Design: Secure SDLC, Shifting Security Left.

Cluster: security
Scope: Security as a lifecycle phase woven through design becomes code becomes test becomes deploy becomes run; threat modeling early, security gates in CI, secure defaults, security as continuous rather than a final audit.

Concepts Ladder.
Shift left economics: the cost of fix curve and security as a continuous discipline, not a pre launch gate
Security requirements as design doc/ADR content, knowing when a feature needs a threat model trigger, not the STRIDE technique itself
Secure defaults & least privilege by default coding habits (fail securely, defense in depth as code level design tenets)
Static analysis & secret scanning as a pre merge habit (SAST signal vs noise triage)
Dependency/supply chain hygiene enforced at PR time, not just periodic audits
Security testing as a first class test category alongside functional tests (DAST, fuzzing, abuse case derived tests)
CI/CD security gates & policy as code, block vs warn thresholds with an accountable exception process
Secure deployment defaults & infrastructure hardening (least privilege infra, hardened images, secrets injected not baked)
Runtime security monitoring & detection signals (security relevant logging, alerting, security SLOs)
The feedback loop, incidents and near misses rewriting upstream threat models, gates, and defaults
Security champions & distributed ownership, the practice surviving without a single gatekeeper
Secure SDLC maturity & program design at organizational scale (honest phase scoring, metrics that matter, spotting security theater)

Lessons.

Rubric Dimensions.
Shift left economics fluency, can make the cost of fix argument concretely on a real bug, not just recite the slogan
Design phase integration, design docs/ADRs routinely carry a security section and a threat model trigger check
Secure coding defaults, services default to least privilege/fail secure without needing a checklist reminder
Pre merge detection discipline, SAST/secret scanning findings get triaged (signal from noise), not rubber stamped or ignored
Supply chain hygiene at review time, dependency changes get the same scrutiny as code changes, every PR not just a quarterly scan
Security test coverage, abuse case derived tests exist alongside functional tests, not deferred entirely to pen testing
CI/CD gate design, security checks have explicit block/warn thresholds and an accountable exception path
Deploy & runtime hardening, infra defaults, secrets handling, and security relevant alerting are treated as part of the same practice as code
Feedback loop discipline, postmortems reliably produce upstream artifact changes, not just point patches
Shared ownership, the practice survives without one person personally gatekeeping every PR or review
Program level prioritization, can honestly maturity score each lifecycle phase and justify where to invest next
Detecting security theater, can name the tell that a given control, gate, or review is performative rather than protective

Crosslinks to Existing Corpus Guides.
threat modeling
owasp top 10
secrets management
security headers
supply chain security
cicd pipelines
testing in ci
incident response
code review
authorization
web auth
privacy compliance law
risk management
release management
design docs adrs
quality assurance
sre reliability engineering
engineering safely

No missing concept guides were flagged in the design spec.
