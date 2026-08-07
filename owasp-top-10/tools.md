# OWASP Top 10: Tools

> The staff engineer's instrument panel for finding, proving, and killing the vulnerability classes — the scanners, proxies, and analyzers that turn "this feels unsafe" into "here is the source, the sink, and the missing control."

Security tooling has a trap built into it: every instrument here can produce a green checkmark that means nothing and a wall of red that means less. The tools do not find vulnerabilities — they find *candidates*. The judgment of the [attacker's mindset](./lessons/L02-attacker-mindset.md) is what turns a candidate into a confirmed bug or dismisses it as noise. Read this panel as leverage on your own reasoning, never as a replacement for it. The moment you start shipping because the scanner was quiet, you have handed your threat model to a pattern-matcher that has never seen your business logic.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| **SAST** (semgrep, CodeQL) | "Where in *my* source does untrusted data reach a dangerous sink?" | On every diff, in CI — the source-to-sink review of [L08](./lessons/L08-reading-a-diff-like-an-attacker.md) mechanized |
| **DAST / intercepting proxy** (Burp Suite, OWASP ZAP) | "What does the running app actually accept when I lie to it?" | When you can hit a live instance and want to tamper with real requests |
| **SCA / dependency scanner** (Snyk, Dependabot, `npm audit`, Trivy) | "Which of my dependencies has a known CVE, and does a fix exist?" | Continuously — the misconfiguration/outdated-component leg of [L07](./lessons/L07-deserialization-misconfig-crypto.md) |
| **Secret scanner** (gitleaks, trufflehog, GitHub push protection) | "Did a credential just enter the repo or the history?" | As a pre-commit hook and a CI gate — the crypto-failure of [L07](./lessons/L07-deserialization-misconfig-crypto.md) |
| **CSP Evaluator + browser DevTools** | "Would my Content-Security-Policy actually stop an injected script?" | When hardening the XSS blast radius of [L04](./lessons/L04-xss-three-faces-and-csp.md) |
| **`sqlmap`** | "Is this parameter genuinely injectable, and how deep does it go?" | To *prove* a suspected SQL injection from [L03](./lessons/L03-injection-sql-and-friends.md), never as a discovery sweep |
| **Container/IaC scanners** (Trivy, Checkov) | "Is my image or my Terraform shipping an insecure default?" | On the infra side of secure-by-default work ([L10](./lessons/L10-designing-classes-out-of-existence.md)) |
| **The exploit test** (your own test suite) | "Does the vulnerability actually fire, and does my fix stop it?" | Every remediation — the proof step of [L09](./lessons/L09-remediation-patterns-defense-in-depth.md) |

The last row is the one juniors skip and staff engineers treat as non-negotiable. A written test that exploits the bug against the old code and fails against the new code is the only instrument on this panel that answers "is it *fixed*" rather than "does it *look* fixed."

## Core tools, deeply

### Static analysis (semgrep, CodeQL)

**What it is.** A SAST tool reads your source without running it and traces data flow — CodeQL by treating the codebase as a database you write queries against, semgrep by matching syntactic-plus-dataflow patterns you can author in a few lines. Both are trying to do by machine exactly what you do by eye in [L08](./lessons/L08-reading-a-diff-like-an-attacker.md): follow a source to a sink and check whether a control sits on the path.

**How a staff engineer actually uses it.** Not by running the default ruleset and triaging the firehose — that path leads to alert fatigue and a disabled check within a quarter. The staff move is to *write rules for your own footguns*. When you find an IDOR because someone called the raw data-access method instead of the ownership-checked wrapper, you do not just fix that instance; you write a semgrep rule that flags every future call to the raw method outside the authorization layer. The tool becomes the institutional memory of "we got burned by this exact shape before," which is how you get the class-elimination of [L10](./lessons/L10-designing-classes-out-of-existence.md) enforced in CI instead of living in a wiki nobody reads.

**One power move.** Author a project-specific rule the first time a vulnerability class bites you, and make it a *blocking* CI check, not an advisory one. A rule that warns is a rule people learn to scroll past; a rule that fails the build is a rule that changes behavior. The unsafe path becomes the one an engineer has to fight the tooling to take.

**Its blind spot.** SAST cannot see intent or authorization semantics. It knows `db.query(userInput)` is a sink, but it has no idea whether `getOrder(id)` is supposed to check ownership — that is a business rule living in your head, not the syntax. Broken access control, the highest-impact class in [L05](./lessons/L05-broken-access-control-idor.md), is precisely where SAST is weakest, because "may this principal touch this object" is invisible to a pattern-matcher. It also cannot follow flows across service boundaries or through a message queue. Treat a clean SAST run as "no *known-shape* injection sinks were left dangling," never as "this code is safe."

### Intercepting proxy / DAST (Burp Suite, OWASP ZAP)

**What it is.** A proxy that sits between a browser and the server so you can watch, pause, and rewrite every request and response. Burp is the commercial standard; ZAP is the OWASP open-source equivalent. This is the attacker's mindset from [L02](./lessons/L02-attacker-mindset.md) made physical: it lets you edit the "suggestions" — hidden fields, disabled buttons, dropdowns with three options — that the client was only pretending to enforce.

**How a staff engineer actually uses it.** The tutorial teaches you to run the automated scanner. The real value is manual tampering. You log in as a low-privilege user, capture a request, and change the object ID, the role field, the tenant identifier, the price — then watch what the server does. This is how you find the IDOR and mass-assignment bugs of [L05](./lessons/L05-broken-access-control-idor.md) that no automated tool reliably catches, because the exploit is "a valid request from a valid user asking for something they shouldn't have." You are testing authorization, and authorization only reveals itself when a legitimately-authenticated actor reaches for someone else's resource.

**One power move.** Capture the same action performed by two different users and diff the requests, then replay user A's request carrying user B's session — or user B's object ID under user A's session. If it succeeds, you have a confirmed access-control break with a reproduction already in hand. The two-account diff is the single highest-yield manual technique in this entire domain.

**Its blind spot.** A proxy only exercises the paths you drive it down. It has no map of your code, so it cannot tell you about the vulnerable endpoint you forgot exists, the admin route nobody linked, or the flaw behind a feature flag. DAST sees the front door you walk through, not the whole attack surface — pair it with the code-level view of SAST, and enumerate endpoints from the route table, not from clicking around.

### Software composition analysis (Snyk, Dependabot, `npm audit`, Trivy)

**What it is.** A scanner that reads your lockfiles and manifests, resolves the exact dependency versions, and cross-references them against known-vulnerability databases. This is the "unpatched components" and "known-vulnerable library" corner of the misconfiguration cluster in [L07](./lessons/L07-deserialization-misconfig-crypto.md), and it is where a huge share of real breaches actually originate — you did not write the bug, you *imported* it.

**How a staff engineer actually uses it.** By ruthlessly triaging on *reachability and exploitability*, not on the CVSS number the tool prints. A critical CVE in a transitive dependency whose vulnerable function your code never calls ranks below a medium CVE in a library sitting on your request path. The staff skill is refusing to let severity labels set your priority — the same prioritize-by-real-exploitability judgment the master applies in [L10](./lessons/L10-designing-classes-out-of-existence.md). You also wire it to open pull requests automatically for patch bumps so the low-risk churn handles itself and your attention goes to the upgrades that carry breaking changes.

**One power move.** Gate the build on *new* vulnerabilities introduced by a diff, not on the total count. A repo with a stubborn backlog of unpatched transitive CVEs will make a "fail on any vulnerability" gate useless within a week — everyone learns to override it. "This PR introduced a new vulnerable dependency" is a signal people will actually respect, because it points at a decision someone just made.

**Its blind spot.** SCA only knows about *disclosed* vulnerabilities with a CVE. A zero-day, or a bug in your own first-party code, is invisible to it. It also frequently cannot tell whether the vulnerable code path is reachable from your application, which is why it over-reports and trains people to ignore it if you let raw counts drive the gate.

### Secret scanners (gitleaks, trufflehog, platform push protection)

**What it is.** Pattern-and-entropy scanners that look for credentials — API keys, tokens, private keys, connection strings — in source, config, and git history. This targets the hardcoded-secret failure of [L07](./lessons/L07-deserialization-misconfig-crypto.md), which is quietly one of the most common real-world credential-compromise vectors.

**How a staff engineer actually uses it.** In two layers: a pre-commit hook that stops the secret from ever being committed locally, and a server-side push-protection gate that catches what slips past the hook. The critical understanding is that once a secret reaches a shared branch, *deleting it in a later commit does nothing* — it lives in the history forever and must be treated as compromised and rotated. So the staff response to a hit is never "remove the line"; it is "rotate the credential, then scrub the history." Prevention at the pre-commit boundary is worth far more than detection after the fact.

**One power move.** Scan the *entire history*, not just the current tree, when you onboard a repo or inherit a service. Secrets committed years ago and "removed" are still sitting in old commits, and an attacker who clones the repo gets all of them. Finding and rotating those is a high-value afternoon.

**Its blind spot.** Secret scanners work on shape and entropy, so they miss credentials that do not look like credentials — a password that reads like an English word, a custom token format the ruleset does not know. They also cannot tell a live secret from a dead placeholder, so expect false positives on example configs and test fixtures.

### CSP Evaluator and browser DevTools

**What it is.** The CSP Evaluator is a checker that reads a Content-Security-Policy and tells you where it is toothless; DevTools shows you which resources loaded, which the policy blocked, and every violation report. Together they are the instrument for the second layer of XSS defense in [L04](./lessons/L04-xss-three-faces-and-csp.md).

**How a staff engineer actually uses it.** To answer one honest question: *if a script injection got through, would this policy actually stop it?* A policy studded with `unsafe-inline` answers "no" — it is theater. You use the evaluator to catch exactly that self-defeating directive, then use DevTools' violation reports (and a report-only rollout) to tighten the policy against real traffic without breaking legitimate resources. The staff framing, straight from [L04](./lessons/L04-xss-three-faces-and-csp.md), is that CSP is a blast-radius reducer layered *on top of* contextual output encoding, never a substitute for it.

**One power move.** Deploy the policy in report-only mode first and collect violations from production traffic before you enforce. This tells you what would break *before* it breaks for users, turning a risky big-bang tightening into a data-driven one.

**Its blind spot.** CSP does nothing about the primary XSS bug — an app that reflects unescaped input is still injectable; CSP just hopes to stop the payload from executing. And it is silent on data exfiltration that stays within policy, and on the DOM-XSS sinks that never touch a script tag. A green CSP report is a statement about blast radius, not about whether you have an injection.

### `sqlmap` and the exploit test

**What it is.** `sqlmap` is an automated SQL-injection confirmation-and-exploitation tool: point it at a parameter you already suspect and it will determine whether it is injectable and how far the hole goes. The exploit test is the humbler, more important instrument — a test in your own suite that performs the attack.

**How a staff engineer actually uses them.** `sqlmap` is for *proof and impact assessment*, not discovery — you use it to convert "this concatenated query from [L03](./lessons/L03-injection-sql-and-friends.md) looks vulnerable" into "here is confirmed data extraction," which is what turns a hand-waved review comment into a bug nobody can dismiss. (Run it only against systems you are authorized to test.) The exploit test is the backbone of remediation from [L09](./lessons/L09-remediation-patterns-defense-in-depth.md): write the request that *does* inject the fragment, *does* read another user's order, *does* reach the internal URL; confirm it succeeds against the vulnerable code, apply the fix, and watch the same test fail to exploit. Now you own a regression guard.

**One power move.** Keep every confirmed exploit as a permanent test in the suite. Each becomes a tripwire that will scream if a future refactor reopens the hole — the difference between "we fixed it once" and "it cannot come back silently."

**Their blind spot.** `sqlmap` confirms injection you already suspect; it is not a code auditor and will not find the injectable parameter you never pointed it at. And a test only guards the exact exploit you thought to write — it proves the specific hole is closed, not that a sibling variant does not exist.

## Choosing under pressure

**A pull request needs a security sign-off, now.** Read the diff yourself first with the source-to-sink lens of [L08](./lessons/L08-reading-a-diff-like-an-attacker.md) — that is the tool that catches the authorization bugs the scanners miss. Let SAST run in parallel to catch the mechanical injection/XSS sinks you might skim past. SCA tells you if the PR pulled in a vulnerable dependency. Reach for a proxy only if the change touches a URL-fetch or an object-access path you want to actually tamper with.

**A pentest or bug bounty just reported "IDOR on the orders endpoint."** Skip the scanners entirely — this is authorization, their weakest ground. Open the intercepting proxy, get two accounts, and run the two-account diff-and-replay. Confirm it, capture the request, and that capture becomes your exploit test.

**A dependency CVE alert just fired.** Do not panic-patch. Ask SCA (and your own reading) whether the vulnerable code path is reachable from your app. If it is on a request path, prioritize it; if it is a transitive dependency you never invoke, schedule it. Severity label is an input, not the decision.

**"Is this parameter injectable?"** Read the code first — is the query parameterized as in [L03](./lessons/L03-injection-sql-and-friends.md)? If the source shows concatenation, you likely already have your answer and your fix. Use `sqlmap` on an authorized instance only when you need to *prove impact* to move a skeptical team, not to discover what the code already told you.

## Setup that pays rent

The staff move is temporal: the incident is not the time to add logging, and the breach is not the time to discover you cannot answer "who accessed this record." Instrument before you need it.

- **Wire SAST, SCA, and secret scanning into CI as gates from day one** — blocking on *new* findings, advisory on the backlog. Retrofitting a security gate onto a mature repo with a giant finding-backlog is painful precisely because the noise trains everyone to ignore it. Start clean and it stays clean.

- **Make authorization decisions *loggable*.** The centralized default-deny authorization layer from [L05](./lessons/L05-broken-access-control-idor.md) should emit a structured event on every deny and every sensitive allow — principal, action, resource. When someone later asks "did an attacker walk our order IDs," this is the difference between an answer and a shrug. You cannot add this log after the enumeration already happened.

- **Turn on CSP in report-only mode early**, even before you plan to enforce, so you are collecting violation data from real traffic. When you finally tighten it, you tighten against evidence instead of guesses.

- **Stand up secret rotation *before* the leak.** Know, for every credential class, how you would rotate it — because a secret scanner hit is worthless if "rotate the database password" is a two-day fire drill nobody has rehearsed. The capability to rotate fast is what makes detection actionable.

- **Keep an endpoint inventory the proxy and reviewers can work from.** DAST and manual testing only cover the routes you know about; a generated route table means the forgotten admin endpoint gets tested instead of found by an attacker.

Every one of these moves the control from "we'll deal with it during the incident" to "the platform already handled it," which is the same secure-by-default philosophy the master applies to vulnerabilities themselves in [L10](./lessons/L10-designing-classes-out-of-existence.md). The instrument panel is only as good as the wiring you did before the alarm went off.

## See also
- [Debugging at Staff Level](./debug.md) — diagnosing a suspected or confirmed vulnerability once the tools have flagged it
- [Concepts ladder](./concepts.md) — the ten-rung route from naming the flaws to designing them out
- [Security testing](../security-testing/_index.md) — the discipline of testing for these flaws systematically
- [Threat modeling](../threat-modeling/_index.md) — finding the trust boundaries before the code is written
- [Code review](../code-review/_index.md) — the review craft the source-to-sink read plugs into
