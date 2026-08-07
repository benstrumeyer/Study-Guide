# Secure SDLC — Shifting Security Left: Tools

> The staff engineer's instrument panel — the concrete scanners, gates, and detectors that turn "we should be more secure" into a control that runs on every commit, and how to read what each one is actually telling you.

Every tool in this guide is a *sensor* wired to a *phase* of the lifecycle. The novice question is "which tool is best." The staff question is "which phase is blind, and what sensor closes that gap cheaply." A security program isn't a pile of scanners — it's a set of sensors placed so that each class of defect meets a control before it gets expensive, exactly the cost-of-fix curve from [Concepts](./concepts.md) rung 1. Read every finding as a signal from a specific sensor with a specific blind spot, never as ground truth.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **SAST** (Semgrep, CodeQL, SonarQube, Bandit) | "Does my source code contain a known-dangerous *pattern*?" | Pre-merge, on every PR diff — the automated floor for code-level footguns |
| **Secret scanning** (Gitleaks, TruffleHog, native provider scanning) | "Did a credential-shaped string get committed?" | Commit time first, PR time second — the earliest possible, because leaks are unrecoverable |
| **SCA / dependency scanning** (Trivy, Grype, Dependabot, Renovate, OSV) | "Does anything in my dependency tree have a known CVE?" | On every PR that touches a lockfile, plus a daily sweep of the default branch |
| **DAST / fuzzing** (OWASP ZAP, Burp Suite, coverage-guided fuzzers) | "What breaks when I attack the *running* system from outside?" | Against a deployed staging build — catches what static analysis structurally can't |
| **IaC scanning** (Checkov, tfsec, Trivy config, Terrascan) | "Is my infrastructure definition misconfigured before it's applied?" | On PRs to Terraform / CloudFormation / K8s manifests, pre-apply |
| **Policy-as-code / gate engine** (OPA + Conftest, native pipeline policy) | "Does this change satisfy the org's block/warn rules?" | The consolidation layer in CI/CD — where scattered scanners become one enforced gate |
| **Runtime detection** (Falco, cloud-native threat detection, SIEM rules) | "Is something security-relevant happening in prod *right now*?" | Always-on in production — the only sensor that sees live-traffic attacks |

The columns are the point. If you can't answer "what question does this answer" for a tool you're running, you're running theater, not a control — the exact failure the [dictionary](./dictionary.md) calls *security theater*.

## Core tools, deeply

### SAST — static application security testing

**What it is.** A linter with a security rule set. It reads source text (never runs it) and pattern-matches against known-dangerous constructs: string-concatenated SQL, `eval` on user input, disabled TLS verification, MD5 for password hashing, XML parsers that resolve external entities. Semgrep and Bandit are fast surface-level pattern matchers; CodeQL builds a queryable data-flow model and can trace "user input from this handler reaches this SQL call three functions away."

**How a staff engineer actually uses it.** Not by turning on every rule. The tutorial move is "enable the full ruleset and triage the output" — which produces 500 findings, burns a week, and ends with the tool quietly disabled (see [L04](./lessons/L04-sast-secrets-pr-checklist.md)). The staff move is to run it in *diff mode against the PR only*, gate on high/critical severity, warn on the rest, and treat the ruleset as code you curate — pruning noisy rules, adding org-specific ones ("flag any use of our `LegacyAuthBypass` helper"). You tune signal-to-noise as a first-class ongoing job, not a one-time setup.

**Power move.** Write a custom rule the day *after* an incident. When a postmortem finds "an engineer called the raw DB client instead of the sanitizing wrapper," you don't write a wiki page asking people to remember — you write a SAST rule that fails the build on the raw call. That is the feedback loop of [L09](./lessons/L09-closing-the-feedback-loop.md) expressed in tooling: the incident becomes a permanent, automated sensor.

**Blind spot.** SAST cannot see logic. Broken access control, IDOR, "this authz check compares the wrong two IDs," "any authenticated user can fetch any other user's invoice by changing a query param" — all read as syntactically perfect code. A green SAST run is proof of *pattern* cleanliness, never of *authorization* correctness. If your only security signal is "SAST is green," you will ship the bug that gets you breached.

### Secret scanning

**What it is.** A high-precision matcher for credential *shapes* — a 40-char AWS secret key, a `-----BEGIN PRIVATE KEY-----` block, a `sk_live_` Stripe prefix, a three-segment JWT — plus entropy heuristics for keys that don't match a known template.

**How a staff engineer actually uses it.** As a two-layer control, because the failure mode is unrecoverable. Layer one is a local pre-commit hook that blocks the commit before it ever hits the network — the only place you can stop a leak *before* it happens. Layer two is the same scan server-side as a required PR check, because pre-commit hooks are opt-in and `--no-verify` exists. Staff engineers never trust the local hook alone; they assume every developer will eventually skip it and put the enforcing copy where it can't be bypassed.

**Power move.** Run a one-time full-history scan the day you adopt the tool, separate from the per-PR scan. Per-PR scanning only sees the current diff; a key committed two years ago and never scanned is still live in `git log` and still crawlable. The full-history sweep answers the question the ongoing scan structurally can't: "is anything *already* leaked that we've never caught?"

**Blind spot.** A clean scan is not proof of no leaked secrets — only proof that nothing in *scan scope* matched a *known shape*. Novel credential formats, secrets split across lines, secrets in a binary blob, or history the shallow clone never fetched all slip through. And the scan says nothing about whether a caught secret was already exposed: if it ever left the machine, treat it as compromised and rotate — catching it pre-merge does not un-leak it.

### SCA — software composition analysis (dependency / supply-chain)

**What it is.** A matcher between your resolved dependency tree and known-vulnerability databases (OSV, GitHub Advisory, vendor feeds). Trivy and Grype scan lockfiles and images; Dependabot and Renovate additionally open the update PRs.

**How a staff engineer actually uses it.** As a PR-time gate on lockfile changes, not a quarterly audit — a dependency bump is a code change and deserves review-time scrutiny (Concepts rung 5, [L05](./lessons/L05-dependency-supply-chain-hygiene.md)). The real skill is reachability triage: a critical CVE in a function your code never calls is lower priority than a medium in your hot path. Staff engineers wire SCA to report reachability where the tool supports it, and configure auto-merge for low-risk patch bumps so the update stream doesn't drown the team — because the dangerous state isn't "a CVE exists," it's "we're so far behind that upgrading is a migration project."

**Power move.** Generate and store an SBOM (software bill of materials) on every build. When the next Log4Shell-class 0-day drops, the question "are we affected, and where?" becomes a query against stored SBOMs answered in minutes, instead of a frantic multi-day grep across every repo and container while the clock runs.

**Blind spot.** SCA only knows *published, catalogued* vulnerabilities. A malicious package that was never flagged (typosquat, compromised maintainer, a backdoor shipped as a feature) has no CVE to match, so SCA waves it through. It tells you about *known-bad*, never *unknown-bad* — dependency-confusion and supply-chain-injection attacks live entirely in its blind spot.

### DAST and fuzzing

**What it is.** The runtime counterpart to SAST. DAST (OWASP ZAP, Burp) attacks a *running* application from the outside with real malicious requests — injection payloads, auth bypass attempts, misconfiguration probes. Fuzzers throw malformed/boundary input at a parser or endpoint, often coverage-guided, to find the crash or the state SAST can't reason about.

**How a staff engineer actually uses it.** Against a real deployed staging build with representative data and auth, not an empty test instance — DAST is only as good as the surface it can reach, and an unauthenticated scan misses every post-login vulnerability. Staff engineers seed it with authenticated sessions and a route inventory so it exercises the app's real depth, and they run fuzzers continuously against the highest-risk parsers (anything eating untrusted bytes) rather than as a one-shot.

**Power move.** Point the fuzzer at the exact input class named in your last incident and leave it running in CI as a regression fuzzer. A crash the fuzzer finds today is a bug that never reaches prod; a corpus that grows with every incident becomes an ever-sharper sensor for the one input shape that keeps hurting you.

**Blind spot.** DAST only finds what it can reach and recognize. A vulnerability behind a workflow it can't navigate (multi-step form, unusual auth), or one that produces no externally visible signal, stays invisible. It's slow, it's noisy on timing, and it can't tell you *where in the code* the flaw lives — only that the running system misbehaved.

### IaC scanning

**What it is.** Static analysis for infrastructure definitions — Checkov, tfsec, Trivy's config mode, Terrascan reading Terraform, CloudFormation, and Kubernetes manifests to catch an over-permissive IAM policy, a public storage bucket, an unencrypted volume, a security group open to `0.0.0.0/0` — before `apply`, not after the breach.

**How a staff engineer actually uses it.** As a pre-apply PR gate on infra repos, tuned to the org's actual baseline rather than a generic policy pack that flags every deviation from an idealized default. The staff move is recognizing that infra misconfig is where least-privilege and fail-closed (Concepts rung 8, [L08](./lessons/L08-secure-deploy-and-runtime.md)) either hold or collapse — one wildcard IAM statement silently undoes a year of careful code-level authz.

**Power move.** Encode your org's hard rules as custom policies ("no public buckets, ever," "every role must name its resources — no `Resource: *`") so the *default* pull request can't introduce them. You've moved the secure choice from "the reviewer has to notice" to "the pipeline won't allow it" — secure-by-default pushed past the code boundary into infrastructure.

**Blind spot.** IaC scanning validates the *declaration*, not the *deployed reality*. Anything changed by hand in the console (click-ops), anything created outside the tracked IaC, and any drift since the last apply is invisible to it. A perfect scan of a Terraform file says nothing about the resource someone edited live at 2 a.m. during an incident.

### Policy-as-code and the CI/CD gate engine

**What it is.** The consolidation layer where scattered scanner outputs become one enforced decision. OPA with Conftest (or a native pipeline policy engine) evaluates versioned, testable rules — "block on any critical, warn on medium, require an SBOM, require the secret scan to have run" — as code in the merge/deploy path ([L07](./lessons/L07-cicd-security-gates.md)).

**How a staff engineer actually uses it.** To set the *break-the-build threshold* deliberately — not "block everything" (developers route around it) and not "block nothing" (theater), but a defended line per check, paired with a named, logged exception process. The gate's legitimacy comes entirely from that override path: a gate with no fast, accountable escape hatch gets bypassed with admin force-merge, and now you have neither a gate nor a record.

**Power move.** Make the gate emit a machine-readable, versioned record of every pass, block, and override — who, what, why, for how long. That artifact is what turns "we have security gates" into "here is proof of what shipped and who accepted the risk" — the difference an auditor or incident responder cares about six months later.

**Blind spot.** Policy-as-code enforces exactly what you wrote, no more. It can't tell you your *thresholds* are wrong, that a whole category has no check at all, or that every override on a given rule means the rule is miscalibrated. It's a faithful executor of your judgment, which means it faithfully executes your blind spots too.

### Runtime security monitoring and detection

**What it is.** The only sensor that sees production under real traffic — Falco watching syscalls/container behavior, cloud-native threat detection, SIEM correlation rules over security-relevant logs, alerting on failed-auth spikes and anomalous access (Concepts rung 9).

**How a staff engineer actually uses it.** By defining security SLOs the same way you define availability SLOs — an explicit target, a monitored signal, a routed alert — so that "someone is enumerating user IDs" pages a human instead of scrolling past in a log nobody reads. The staff move is instrumenting the security-relevant events *before* the incident, because some attack classes (credential stuffing, insider access abuse, live exploitation of a fresh 0-day) are only ever visible at runtime.

**Power move.** Write the detection rule *from* the postmortem. Every incident that surprised you is a signal you weren't watching; the fix isn't only patching the hole, it's adding the alert that would have caught it on minute one next time. Detection coverage that grows with every incident is the runtime half of the [L09](./lessons/L09-closing-the-feedback-loop.md) feedback loop.

**Blind spot.** Runtime detection is the last line, not the first — by the time it fires, the attacker is already in your system. It's drowning in false positives if untuned, blind to anything you didn't instrument, and it tells you an attack is *happening*, rarely *how the vulnerability got there*. It catches the burglar in the house; it never stops the window from being unlocked.

## Choosing under pressure

**"A key just got committed / pushed."** Secret scanning is already too late as a *preventer* here — pivot to response. Rotate the credential first (assume compromise the moment it left the machine), then use the scanner's full-history mode to find whether the same key or its siblings leaked elsewhere. Cleaning git history is secondary to rotation; a scrubbed history with a live key is still an incident.

**"We shipped a feature and something feels off in prod."** Runtime detection and logs first — is this an active attack or a bug? Pull the security-relevant signals (auth failures, anomalous access) before you touch code. If it's live exploitation, mitigate/rollback before root-causing (see the [debugging playbook](./debug.md)). SAST/DAST come *after* you've stabilized, to find the underlying flaw.

**"A critical CVE just dropped in a popular library."** SBOM query first — *are we even affected, and where?* Don't start upgrading blind. SCA plus your stored SBOMs answer scope in minutes; reachability triage tells you whether the vulnerable function is actually called. Only then decide between emergency patch, virtual patch (WAF rule), or scheduled fix.

**"New external-facing endpoint going out this sprint."** This trips the threat-model trigger ([L02](./lessons/L02-security-in-the-design-doc.md)) — design review first, tools second. Then the security PR checklist for the authz logic SAST can't see, SAST/secret scanning on the diff automatically, and DAST against the deployed endpoint in staging before it faces real traffic.

## Setup that pays rent

The staff truth: *the incident is not the time to add logging.* Every control below has to exist before you need it, because each one answers a question you'll be asked under maximum pressure, when there's no time to build it.

- **Secret scanning at commit time, on day one.** The cheapest, highest-value control there is — it prevents an unrecoverable class of mistake. Set it up first, before anything else in this list.
- **A one-time full-history secret scan at adoption.** Answers "what's already leaked" once, so you're not discovering two-year-old keys during an actual incident.
- **SBOM generation on every build, stored and queryable.** The single artifact that turns the next 0-day from a multi-day panic into a minutes-long query. You cannot generate it retroactively for a build that already shipped.
- **Required status checks wired to branch protection, not just running.** A scanner that runs and fails but doesn't *block* the merge is theater. Enforcement lives in the branch-protection config, and that's the part teams forget until after the bypass.
- **Security-relevant logging and at least a baseline detection rule set, live in prod before launch.** Failed-auth spikes, anomalous access, privilege escalation — instrumented ahead of time. You can't retroactively log an attack that already happened.
- **A written, fast, accountable exception process for every gate.** Decide who can override, what gets recorded, and for how long — before the first legitimate false positive forces a 2 a.m. decision. A gate without an escape hatch gets bypassed the first time it's wrong.
- **A curated, org-specific ruleset checked into a repo.** Your SAST and IaC policies as versioned code, so the lessons from each incident accumulate as permanent sensors instead of evaporating into tribal memory.

## See also

- [Concepts](./concepts.md) — the ladder these tools instrument, rung by rung.
- [Debugging at Staff Level](./debug.md) — what to do when the tools disagree, or when the incident is already live.
- [Dictionary](./dictionary.md) — precise definitions for SAST, SCA, DAST, break-the-build threshold, and the rest.
- [OWASP Top 10](../owasp-top-10/_index.md) — the vulnerability catalog most SAST and DAST rulesets are built around.
- [Secrets Management](../secrets-management/_index.md) — what happens after a secret is caught: rotation, vaulting, runtime injection.
- [Code Review](../code-review/_index.md) — the human review discipline the security checklist plugs into.
