---
title: "Security Testing — Tools"
type: tools
tags: [security, security-testing, tools]
---

# Security Testing: Tools

> The staff engineer's instrument panel — what each scanner class actually answers, how to wield it past the tutorial, and the one blind spot that will burn you if you forget it.

The mistake juniors make with security tooling is treating it as a single button labeled "find the bugs." There is no such button. Each tool class answers exactly one kind of question, sees exactly one slice of your system, and is structurally blind to everything else. A SAST scanner can read every line of your source and still have no idea whether that line is reachable from the internet; a DAST scanner can prove an endpoint is exploitable from the outside and never be able to point you at the line to fix. The staff skill is not running more tools — it's holding a mental map of which instrument answers which question, and reaching for the right one before the incident, not during it.

Everything below assumes the vocabulary from [Concepts Ladder](./concepts.md) and the [Dictionary](./dictionary.md): source, sink, taint flow, CWE vs CVE vs CVSS, reachability, and the confirmed / false-positive / accepted-risk verdict trio from [L02](./lessons/L02-reading-a-sast-report.md).

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **SAST** (Semgrep, CodeQL, Checkmarx, Fortify, Coverity, Bandit) | "Is there a dangerous source→sink path in code we wrote?" | Every PR (fast rules) and nightly (deep interprocedural); earliest signal, before anything runs |
| **SCA / dependency scanning** (Dependabot, Snyk, `npm audit`, OWASP Dependency-Check, Trivy) | "Are we shipping a package with a known CVE, and can we even reach the vulnerable function?" | Every build + on every lockfile change; the moment a CVE drops, to answer "are we affected?" |
| **Secret scanning** (gitleaks, TruffleHog, GitHub secret scanning) | "Did a credential land in git — this commit or anywhere in history?" | Pre-commit (block before it lands) and CI (catch what slipped); full-history sweep once, up front |
| **DAST** (OWASP ZAP, Burp Suite, Nuclei) | "Can I break this from the outside, with no source access, against the deployed config?" | Against a running staging build; for runtime/config bugs SAST structurally can't see (auth, headers, TLS) |
| **IAST** (Contrast, runtime agents) | "Which of my dynamic test traffic actually reached a dangerous sink, in the real code path?" | When you already have solid integration/E2E traffic and want DAST accuracy with SAST-level line precision |
| **Fuzzing** (AFL++, libFuzzer, Jazzer, coverage-guided harnesses) | "What input that nobody wrote a test for crashes, hangs, or corrupts this function?" | On parsers, decoders, deserializers, and any code eating untrusted bytes; runs continuously, not once |
| **Pentest / red team** (humans + Burp) | "What business-logic abuse and chained-low-severity path does every scanner miss?" | Before a major launch, on a schedule, and continuously via bug bounty; where automation hits its ceiling |

Read that table as a coverage map, not a menu. SAST and SCA cover *code you can read* (yours and your dependencies'). DAST and IAST cover *behavior you can only observe at runtime*. Fuzzing covers *inputs no human imagined*. Pentest covers *intent* — the gap between "working as written" and "working as designed." The domains barely overlap, which is exactly why a mature program runs one of each rather than three of the same kind.

## Core tools, deeply

### SAST — the very fast, very literal reader

**What it is.** Static analysis reads source, bytecode, or binaries without executing them, builds a model (AST, call graph, dataflow graph), and traces whether attacker-influenced data flows from a source to a dangerous sink without hitting a sanitizer. Tools split into two tiers: fast syntactic/shallow-taint (Semgrep default rules, ESLint security plugins, Bandit) that run in seconds on every PR, and full interprocedural dataflow (CodeQL, Checkmarx, Fortify, Coverity) that follow values across file boundaries and ship framework models, at the cost of minutes-to-hours.

**How a staff engineer actually uses it.** Not "run it and read the report." A staff engineer runs the *cheap* tier as a blocking PR gate and the *expensive* tier async off the critical path (nightly / weekly), because gating a PR on a two-hour CodeQL run trains developers to hate security. More importantly, they *teach the tool their codebase*: when the team ships a custom `escapeForShell()` or `validatePath()` helper, they write a one-time rule extension or sanitizer allowlist so the tool stops flagging every downstream call site. The junior dismisses fifty false positives one at a time each scan; the staff engineer models the sanitizer once and never re-litigates it. They also pin and version the ruleset — an unpinned ruleset that silently updates turns a green pipeline red overnight and destroys trust.

**One power move.** When a real vulnerability class ships to prod, don't just fix the instance — write a *custom SAST rule that matches the pattern* and add it to the blocking ruleset. Now the bug can never come back, and every engineer gets the lesson at PR time instead of in a postmortem. Turning one incident into one permanent rule is the highest-leverage move in the whole discipline.

**Blind spot.** SAST cannot tell you whether a flagged path is *reachable from the real world*. It has no model of your auth, your network topology, your deployment, or whether that route is even wired up. A "High" SQLi in an admin-only script fed a hardcoded value outranks nothing; a "Medium" reflected XSS on your public login page is on fire. It's also structurally blind to dynamic dispatch, reflection, `eval`, and config-driven routing — absence of a finding is proof the model didn't reach the code, not proof the bug is absent.

### SCA — the inventory that answers "are we affected?"

**What it is.** Software composition analysis walks your full dependency tree — direct *and* transitive — and matches every package version against CVE feeds, optionally emitting an SBOM. Your own code is a sliver of what ships; the transitive graph is the rest, and it's the least-visible slice of your attack surface.

**How a staff engineer actually uses it.** They separate two failure modes that juniors conflate: "we have a vulnerable version installed" and "we actually call the vulnerable function." The first is what basic `npm audit` reports and it drowns you in noise — most CVEs sit in code paths you never execute. The better tools (and the staff move) add *reachability analysis*: does your call graph actually reach the vulnerable function? A critical CVE in a package you import but whose affected API you never touch is a backlog item, not a 2 a.m. page. They also wire SCA to the *lockfile*, not the manifest, because the manifest lies about transitive versions. And they pre-write the answer to "are we affected by $NEW_CVE?" by keeping SBOMs queryable — when the next Log4Shell-class event hits, the org that can answer in five minutes wins.

**One power move.** Turn on the *malicious-package / dependency-confusion* dimension, not just the known-CVE dimension. Configure the registry so internal package names can't be shadowed by a public upload, and scan for newly-published packages matching your internal namespace. Known-CVE scanning is table stakes; supply-chain-injection detection is where the current attacks actually live.

**Blind spot.** SCA only knows about *disclosed* vulnerabilities with a CVE. A zero-day in a dependency is invisible to it, by definition. It also can't judge exploitability in your context — CVSS deliberately excludes whether the path is reachable in *your* app — so a raw CVSS 9.8 on an unreachable code path will scream at you with no way to know it's harmless without the reachability layer you have to add yourself.

### Secret scanning — the credential tripwire

**What it is.** Pattern- and entropy-based detection of credentials, API keys, and tokens committed to source control. Pattern detection catches known formats (an AWS key shape, a Stripe `sk_live_` prefix); entropy detection flags high-randomness strings that don't match a template.

**How a staff engineer actually uses it.** They run it in two places with two different jobs. *Pre-commit* is the tripwire that stops the secret from ever landing — cheap, local, fast, and the only layer that actually prevents the leak. *CI* is the backstop for whatever slipped past a developer who skipped the hook. But the staff move is understanding that catching a secret is only step one: git history is forever, so a leaked credential must be treated as *compromised the instant it was pushed* — the response is rotate-the-secret first, purge-history second, never the reverse. Scrubbing history on a key you didn't rotate is theater. They also sweep *full history* exactly once when adopting the tool, because the scary secrets are the ones already sitting in commits from 2021.

**One power move.** Wire secret detection to *automatic revocation* where the provider supports it (GitHub's partner program will invalidate a leaked token on push for participating vendors). A secret that's dead the moment it's detected can't be used in the window between leak and human response — which is otherwise measured in minutes for keys scraped off public repos.

**Blind spot.** It can't catch a secret that doesn't look like one — a high-value credential encoded, split across variables, or stored in a format below the entropy threshold sails through. And it says nothing about secrets that never touch git: the ones baked into a container image, a CI log, or an environment variable dump. See [secrets-management](../secrets-management/_index.md) for the half of this problem that lives outside source control.

### DAST — attacking your own running app

**What it is.** Black-box testing against a live target: it sends real HTTP requests and reads real responses, with no source access. It finds the class of bug SAST structurally cannot — misconfigured security headers, TLS problems, auth/session flaws, and injection that only manifests in the deployed configuration.

**How a staff engineer actually uses it.** The naive DAST run is unauthenticated and finds nothing but the login page. The staff move is *authenticated, stateful* scanning: feed the scanner a valid session so it can reach the 95% of your app that lives behind login, and give it a seed of real request flows (from your integration tests or a recorded browsing session) so it isn't blindly guessing URLs. They also run it against a *production-like* build — same headers, same TLS config, same reverse proxy — because DAST tests the deployment, and a scan against `localhost` with debug mode on tells you nothing about prod. Crucially, they scope it hard: an unscoped active scan that starts hammering a shared staging environment, or worse a third-party API, is how you cause the incident you were trying to prevent.

**One power move.** Run DAST against a *diff of two environments* — scan the current release and the release candidate, and alert only on newly-introduced findings. This turns a noisy full-app scan into a tight "did this deploy add an exposure?" signal that a team will actually act on, instead of a 400-row report everyone ignores.

**Blind spot.** DAST can prove an endpoint is exploitable but can't tell you *which line of code* to fix — no source access, no stack trace. It's also only as good as its coverage: anything it didn't crawl, it didn't test, so a route reachable only through an obscure state machine or a JS-heavy SPA flow may never get scanned at all. It sees the front door; it doesn't know how many doors there are.

### IAST and fuzzing — the instrumented pair

**What IAST is.** Instrumentation embedded inside the running app that watches actual execution while the app is exercised by your existing tests, a DAST scan, or real traffic. Because it sees the runtime path *and* the code, it correlates "this request" with "this exact sink on this line" — DAST's runtime truth with SAST's precision, and a false-positive rate lower than either because it observed the flow rather than inferring it.

**How a staff engineer uses IAST.** They don't buy it to replace SAST/DAST — they layer it on top of an *already strong integration test suite*, because IAST only sees what your tests actually exercise. No traffic through a code path means no coverage, so IAST's value is directly proportional to the quality of the test suite driving it. If your E2E coverage is thin, IAST is an expensive way to confirm you have thin coverage.

**What fuzzing is.** Automated, usually coverage-guided generation of malformed input to crash, hang, or corrupt a target function — finding bugs no one thought to write a test case for. The coverage guidance is the magic: the fuzzer watches which code paths each input reaches and steers future inputs toward unexplored branches.

**How a staff engineer uses fuzzing.** They point it at the code that *eats untrusted bytes*: parsers, decoders, deserializers, protocol handlers, file-format readers, anything at a trust boundary. They write a *harness* — a small function that maps fuzzer bytes to one API call — and they treat fuzzing as a *continuous* process, not a one-shot scan, because coverage-guided fuzzers keep finding new paths for days. The staff move is seeding the corpus with real, valid inputs so the fuzzer starts from structurally-plausible data and mutates outward, instead of wasting a week rediscovering that your JSON parser rejects random bytes.

**Combined blind spot.** Both are coverage-bound. IAST is blind to paths your tests don't drive; fuzzing is blind to bugs that require valid multi-step state it can't reach from a single input, and it excels at crashes/memory-safety but says little about logic correctness. Neither finds a business-logic flaw, because to the machine the code is working exactly as written.

### Pentest and red team — the humans

**What it is.** A time-boxed, scoped engagement where a human actively tries to exploit the system like a real attacker (pentest), or a stealthy adversary simulation against the org's detection-and-response capability (red team). Bug bounty makes this continuous and crowdsourced.

**How a staff engineer uses it.** They spend the budget where automation is *structurally* blind: business-logic abuse (skip the payment step, replay the discount, escalate through a role boundary the tool thinks is fine), and *chained* low-severity issues that individually rate "Low" but combine into RCE. They write tight rules of engagement — scope, allowed techniques, timing, emergency-stop — so the test doesn't become the incident. And the staff move is *feeding pentest findings back into automation*: every business-logic flaw a human finds becomes, where possible, an automated regression test or a SAST rule, so you don't pay a human to re-find it next year.

**Blind spot.** It's a point-in-time snapshot of a moving target — a clean pentest in Q1 says nothing about the vulnerability you shipped in Q2. It's also expensive and doesn't scale to every change, which is precisely why it sits *on top of* continuous automation rather than replacing it. Humans are the ceiling, not the floor.

## Choosing under pressure

**"A CVE just dropped and leadership is asking if we're exposed."** SCA first, against your lockfiles, and query the SBOM if you have one — that answers "do we have the vulnerable version installed?" in minutes. Then apply reachability: do we actually call the affected function? Do *not* start reading source or spinning up DAST; this is an inventory question, and SCA is the inventory tool. The org that pre-built queryable SBOMs answers before the org that's still running `npm ls` by hand.

**"We're about to ship a major new feature to a public endpoint."** SAST on the diff (blocking) catches source→sink bugs you wrote; DAST against a production-like staging build catches the header/auth/config bugs SAST can't see; and if the feature involves money, roles, or a multi-step workflow, book a human pentest for the business-logic layer no scanner will touch. Run them in that order because each is cheaper and earlier than the next.

**"A credential may have leaked."** Treat it as compromised *now*. Rotate the secret first — that closes the exposure. Then run secret scanning across full history to find every place it landed and purge them, and audit access logs for use in the leak window. History-scrubbing before rotation is the classic inverted-priority mistake; the key is live until you kill it, no matter how clean the history looks.

**"Our SAST report has 300 findings and the pipeline is red."** Don't triage 300 things. First separate the tiers: is this the noisy fast/syntactic tool or the high-fidelity interprocedural one? Then sort by *reachability × exposure*, not the tool's severity column — public-unauthenticated-confirmed at the top, admin-only-hardcoded at the bottom — and work the top. Most of the pile is sanitizer-blindness on custom validators; find the pattern, model the sanitizer once, and watch two-thirds of the report evaporate. See [L02](./lessons/L02-reading-a-sast-report.md) for the per-finding trace and [L09](./lessons/L09-triage-at-scale-signal-noise-slas.md) for doing this at volume.

## Setup that pays rent

The incident is not the time to add logging, and the CVE drop is not the time to build an SBOM. Everything here is cheap to set up cold and priceless when you need it hot.

- **A queryable SBOM, generated on every build.** The single highest-ROI pre-work in this domain. When the next Log4Shell-class event hits, "are we affected?" becomes a database query instead of a week of archaeology across dozens of repos. Generate it automatically, store it, make it searchable by package and version.

- **Pinned, versioned scanner rulesets.** Pin the SAST ruleset and the SCA feed to explicit versions and update them deliberately. An unpinned ruleset that auto-updates turns a green pipeline red with no code change, and nothing destroys developer trust in security tooling faster than a gate that fails for reasons the developer didn't cause.

- **A sanitizer/suppression baseline, checked into the repo.** Before you turn on blocking SAST, establish a baseline so the existing backlog doesn't block every PR on day one, and teach the tool about your custom sanitizers up front. Store suppressions in-repo, scoped to a line and a reason with an owner — never a global rule-disable — so they're reviewable and rot-resistant.

- **Authenticated-scan session plumbing for DAST.** Wire up the ability to hand a scanner a valid authenticated session *before* you need a security scan, because standing that up under deadline is how you end up running an unauthenticated scan that tests only your login page and calls it clean.

- **Secret scanning at pre-commit, org-wide, with rotation runbooks written.** The pre-commit hook prevents the leak; the written runbook (rotate-then-purge, per credential type, with the exact revocation steps) is what lets whoever's on call respond in minutes instead of googling how to rotate an AWS key while the clock runs.

- **A "one incident → one permanent rule" habit.** Make it standard that every confirmed vulnerability class produces a custom SAST rule or an automated regression test before the ticket closes. This is what compounds: a program that converts incidents into permanent guardrails gets safer every quarter; one that only fixes instances fights the same bug forever.

- **Severity-to-SLA policy agreed in advance.** Decide *before* the findings arrive what critical/high/medium/low each mean in remediation days, who owns exceptions, and what blocks a release versus what's advisory. Negotiating SLAs during an active finding is negotiating with a gun on the table — see [L08](./lessons/L08-wiring-into-the-pipeline.md) and [L09](./lessons/L09-triage-at-scale-signal-noise-slas.md).

## See also

- [Debugging at Staff Level](./debug.md) — when the tooling itself is what's broken, and how to diagnose it
- [Concepts Ladder](./concepts.md) — the rung-by-rung route these tools sit on
- [Dictionary](./dictionary.md) — every term used here, defined
- [secrets-management](../secrets-management/_index.md) — the secret-handling problem beyond git
- [supply-chain-security](../supply-chain-security/_index.md) — SCA's home discipline, dependency-confusion and beyond
- [owasp-top-10](../owasp-top-10/_index.md) — the vulnerability classes these scanners are built to find
