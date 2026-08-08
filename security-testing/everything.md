Security Testing. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/security-testing/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/security-testing/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/security-testing/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/security-testing/high-level-lesson.md)
5. [Your First Vulnerability](https://github.com/benstrumeyer/Study-Guide/blob/main/security-testing/lessons/L01-your-first-vulnerability.md)
6. [Reading A Sast Report](https://github.com/benstrumeyer/Study-Guide/blob/main/security-testing/lessons/L02-reading-a-sast-report.md)
7. [Dependencies Are Attack Surface](https://github.com/benstrumeyer/Study-Guide/blob/main/security-testing/lessons/L03-dependencies-are-attack-surface.md)
8. [Secrets Dont Belong In Git History](https://github.com/benstrumeyer/Study-Guide/blob/main/security-testing/lessons/L04-secrets-dont-belong-in-git-history.md)
9. [Attacking Your Own App Dast](https://github.com/benstrumeyer/Study-Guide/blob/main/security-testing/lessons/L05-attacking-your-own-app-dast.md)
10. [Instrumented Testing Iast Fuzzing](https://github.com/benstrumeyer/Study-Guide/blob/main/security-testing/lessons/L06-instrumented-testing-iast-fuzzing.md)
11. [Human Layer Pentesting Red Teaming](https://github.com/benstrumeyer/Study-Guide/blob/main/security-testing/lessons/L07-human-layer-pentesting-red-teaming.md)
12. [Wiring Into The Pipeline](https://github.com/benstrumeyer/Study-Guide/blob/main/security-testing/lessons/L08-wiring-into-the-pipeline.md)
13. [Triage At Scale Signal Noise Slas](https://github.com/benstrumeyer/Study-Guide/blob/main/security-testing/lessons/L09-triage-at-scale-signal-noise-slas.md)
14. [Architect Org Wide Security Program](https://github.com/benstrumeyer/Study-Guide/blob/main/security-testing/lessons/L10-architect-org-wide-security-program.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/security-testing/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/security-testing/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/security-testing/dictionary.md)
18. [Design](https://github.com/benstrumeyer/Study-Guide/blob/main/security-testing/_design.md)


Part 1. Index.

Security Testing, SAST, DAST, Dependency Scanning & Pentest.

Security testing is the set of disciplines, static analysis, dependency and secret scanning, dynamic and interactive analysis, fuzzing, and human led pentesting, that finds vulnerabilities before an attacker does. This guide builds from reading a single SAST finding correctly up to designing an org wide, multi team security testing program: which scanner runs at which pipeline stage, how findings get triaged at scale, and how tradeoffs get communicated to non security leadership.

Map.
Rubric, how to rate yourself 1 10 across the discipline's core skills
Concepts Ladder, the route from a single finding to a program
Dictionary, every term in this guide, defined

Lessons.
Your First Vulnerability
Reading a SAST Report Like an Engineer
Your Dependencies Are Your Attack Surface
Secrets Don't Belong in Git History
Attacking Your Own Running App: DAST
Instrumented Testing: IAST and Fuzzing
The Human Layer: Pentesting and Red Teaming
Wiring It Into the Pipeline
Triage at Scale: Signal, Noise, and SLAs
The Architect: Designing an Org Wide Security Testing Program


Part 2. Rubric.

Rubric.

Rate yourself 1 10 on each dimension. Anchors describe what that score range looks like in practice.


Part 3. Concepts.

Concepts Ladder.

The route up, one rung at a time.
Vulnerability classes and severity (CWE/CVSS), Before you can scan for anything, you need a vocabulary for what a "finding" is: a CWE names the class of weakness (e.g. SQL injection), CVSS scores how bad it is. Everything downstream, triage, SLAs, prioritization, depends on this shared language.
Static analysis (SAST), Source level scanning that traces data from untrusted inputs ("sources") to dangerous operations ("sinks") without running the code. It catches real bugs early but produces false positives when it can't fully model runtime context.
Dependency scanning (SCA), Your own code is a small fraction of what ships; third party and transitive packages are the rest. SCA tools match your dependency tree against CVE feeds and can produce an SBOM documenting exactly what's in your software supply chain.
Secret scanning, Credentials committed to git, even briefly, live in history forever unless purged. Secret scanning catches them via pattern and entropy detection, ideally before the commit ever lands.
Dynamic analysis (DAST), Black box testing against a running application, sending real requests and observing real responses. It finds runtime and configuration issues that static analysis structurally cannot see, at the cost of needing a live, often authenticated, target.
Interactive analysis (IAST), A hybrid: instrumentation inside the running app correlates dynamic test traffic with the actual code path executed, combining DAST's runtime accuracy with SAST's code level precision.
Fuzzing, Automated, often coverage guided, generation of malformed or unexpected input to crash or hang a target function, exposing bugs no one thought to write a test case for.
Manual pentest and red teaming, Human adversaries find what tooling can't: business logic flaws, chained low severity issues, and creative abuse of intended functionality. This is where automation hits its ceiling.
Triage and false positive management, Once multiple tools are running, the bottleneck stops being "find vulnerabilities" and becomes "tell signal from noise", dedup across tools, suppression rules, and accepted risk tracking at volume.
Shift left pipeline placement, Every scan type belongs at a specific SDLC stage (pre commit, PR, build, scheduled) with an explicit blocking vs advisory policy. Placement decisions trade developer velocity against how early a class of bug gets caught.
Remediation workflows and severity SLAs, Findings need an owner, a deadline tied to severity, and a documented path for exceptions, otherwise triage work evaporates and backlogs rot.
Org wide program design and maturity, At scale, security testing is a portfolio decision: which tools to consolidate, how to tier risk across repos and teams, how to build a security champions culture, and how compliance drivers (SOC2, PCI) shape the roadmap.


Part 4. High Level Lesson.

Security Testing: A Complete Mini Course.

Security testing is the discipline of finding a system's exploitable weaknesses before an attacker does, using a portfolio of techniques that each see a different slice of the problem: some read source code without running it, some attack a live app from outside, some watch a running app from inside, some throw adversarial garbage at a function until it breaks, and some are just a skilled, motivated human trying to subvert your business rules. No single technique covers everything, that's the central fact this whole course is built around. By the end of Level 10 you'll be able to: read a single SAST/DAST finding and correctly judge whether it's real; generate and use a dependency inventory (SBOM) to triage supply chain risk; catch and respond to a leaked credential; run and interpret dynamic, instrumented, and fuzz based testing against a live app; scope and consume a human pentest; build a triage system that survives thousands of findings a month without burning out your team; and design the org wide program, tiering, tooling, culture, compliance, that makes all of the above actually happen at scale instead of by accident.

The ten levels build in a deliberate order: Levels 1, 4 teach you to find bugs in code you can see (your own source, then your dependencies, then your secrets). Levels 5, 7 teach you to find bugs you can only see by touching a running system, black box (DAST), instrumented (IAST/fuzzing), and human (pentest/red team). Levels 8, 10 zoom out from "find a bug" to "run a program": where scans live in your pipeline, how you survive the resulting flood of findings, and how you architect the whole thing across an org. Each level assumes the vocabulary of the ones before it, CWE and CVSS, introduced in Level 1, are used without re explanation from Level 2 onward.

How to use this lesson.

Read it top to bottom once, out loud if you're using voice, each level is short enough to sit in working memory before the next one builds on it. Then use it as a sparring partner: pick a level, explain the concept back in your own words, and ask "why" until you hit something you can't answer, that gap is exactly what to drill on. The worked examples (the vulnerable SQL query, the negative quantity checkout, the Range header parser bug) are meant to be re derived from memory, not memorized verbatim.

The 10 Level Map.

Level 1, Vulnerability Classes and Severity (CWE/CVSS), and Your First SAST Finding.

Capability: Trace a taint path and read a CWE/CVSS pair on a single finding, enough to turn "the tool said so" into "I can see exactly why."

Concepts in this level's cluster: vulnerability classes and severity (CWE/CVSS); static analysis (SAST) as the entry technique; taint tracking (sources, sinks, sanitizers).

Teaching

Every vulnerability has two independent properties you must never conflate. CWE (Common Weakness Enumeration), a MITRE taxonomy, names the category of mistake, CWE 89 is SQL Injection, CWE 79 is Cross Site Scripting, CWE 22 is Path Traversal, CWE 798 is Use of Hard coded Credentials. CWE answers "what kind of bug is this." CVSS (Common Vulnerability Scoring System) is a 0.0, 10.0 score for a specific instance of a weakness, built from an exploitability/impact vector (attack complexity, privileges required, network vs. local reachability, confidentiality/integrity/availability impact). CVSS answers "how urgent is this one." The same CWE class can land anywhere on the CVSS scale depending on context: a SQL injection reachable from an unauthenticated public endpoint is 9.8/Critical; the identical code pattern reachable only by an already authenticated admin typing into a field nobody else sees might be 5/Medium. Treating every instance of a CWE as equally urgent, instead of scoring each occurrence's actual exploitability, is the single most common reason security backlogs become unmanageable, a theme that recurs all the way through Level 9.

A SAST (Static Application Security Testing) tool is the mechanism that produces most of your first findings. It never executes your program, it parses source into an AST/call graph and simulates data flow using taint tracking: it marks sources (points where attacker influenced data enters, HTTP params, headers, file uploads, form fields) and asks whether that tainted value reaches a sink (a dangerous operation, a SQL query string, a shell command, an eval, unescaped HTML output, a file path) without passing through a sanitizer (parameterized query binding, an allow list validator, an HTML escaping function, plus a prefix check) somewhere on the path. If a tainted value reaches a sink with nothing sanitizing it in between, that's a finding.

This mechanism explains both SAST's power and its central limitation. Its power: it can catch bugs a human skimming code would miss, because the source and sink can be four function calls and two files apart, and the tool exhaustively walks every path. Its limitation: it has zero runtime visibility. It's a structural claim about the source ("this path exists with no sanitizer on it as written"), not a claim about what's actually reachable in your deployed system, which is exactly why a single finding needs a human to confirm it's a true positive, and why SAST alone can never prove a system secure (it can only prove "no known pattern matched," which is not the same as "no vulnerabilities exist"). Business logic flaws, a missing authorization check, for instance, are usually invisible to SAST entirely; that gap is what Level 7 exists to close.

The worked example: a Flask endpoint builds where order id comes straight from, an unauthenticated query string source flowing unmodified into a SQL execution sink. Semgrep flags it as CWE 89 with a full data flow trace (source line becomes propagation becomes sink line), Severity ERROR ( CVSS 9.1 given the unauthenticated, network reachable read). The fix is always at the sink, not the source: replace string concatenation with a parameterized query, because sinks are a small, enumerable set and sources are not, fixing at the sink protects you even against sources you haven't thought of yet. A common bad fix, blocklisting single quote characters before concatenating, is fragile and doesn't generalize; attackers find the character you missed. After the fix, re running the scanner (not eyeballing the diff) is your actual proof.

Prove it: Produce a three part bundle for a real (or intentionally planted) vulnerability: the vulnerable snippet, the raw SAST finding (CWE + severity + full data flow trace), and the fixed snippet with a clean re scan. This before/before finding/after clean shape is the anatomy every future SAST fix in your career will take, whether the tool is a free CLI or a $50k/year enterprise product.

Level 2, Reading a SAST Report Like an Engineer.

Capability: Triage a real, multi finding SAST report, confirmed / false positive / accepted risk, fast and correctly, across unfamiliar code.

Concepts in this level's cluster: interprocedural vs. pattern based taint analysis and their tradeoffs; the confirmed/false positive/accepted risk triage framework; prioritizing by reachability and exposure rather than tool assigned severity alone.

Teaching

Not all SAST tools model your code with the same fidelity, and knowing which tier you're using tells you how much of the tracing work is already done for you. Pattern matching / lightweight taint tools (Semgrep default rules, ESLint security plugins) do mostly syntactic matching plus a shallow, often single function taint model, fast enough for every PR, but they over approximate: any function they don't recognize as a sanitizer gets treated as taint preserving, producing lots of false positives on codebases with custom validation helpers. Interprocedural dataflow analysis (CodeQL, Checkmarx, Fortify, Coverity) builds a real cross file call graph and ships framework aware models (it knows auto escapes but doesn't), higher fidelity, but slower, and it still misses dynamic dispatch, reflection, and anything resolved at runtime. Neither tier eliminates the need for human judgment; it only changes how much of the trace the tool has pre walked for you. A raw SAST severity label is usually a static property of the rule, not a measure of your exposure, what actually matters for prioritization is severity no reachability no exposure, not the tool's severity column alone.

The disciplined workflow for any finding: trace backward from the sink to find where the tainted variable's value originated (is it a request param, or a hardcoded constant only an admin can set?), then trace forward hop by hop asking at each step whether a real sanitizer sits in the path (a sanitizer for path traversal is plus a prefix check, path.join alone does not sanitize ). Then classify into exactly one of three buckets: Confirmed (real, reachable, unsanitized, gets a ticket with an SLA), False positive (the source isn't actually attacker controlled, or a sanitizer exists that the tool's rule simply doesn't model, gets a scoped, documented suppression tied to the exact rule+line, never a blanket rule disable), or Accepted risk (the taint path is genuinely real, but a compensating control, network segmentation, auth gating, a WAF rule, reduces practical risk enough to defer the fix; this classification is only valid with a named owner and a re review expiry date, because an accepted risk with neither is just an unaddressed finding with better paperwork). Write a one sentence taint flow justification for every disposition, that sentence is the artifact that lets a reviewer months later re verify your call without re deriving the whole trace.

Once you have your confirmed pile, rank by exposure, not the tool's severity label: a public unauthenticated endpoint gets fixed immediately regardless of nominal severity; the identical CWE reachable only from an admin only internal tool goes to the backlog. The biggest failure mode here is rubber stamping "false positive" to turn CI green under deadline pressure without actually walking the flow, this is how confirmed SQL injection ships to production with an undead comment beside it. The mirror failure is sanitizer blindness causing mass false positives: if your codebase has a custom escapeForShell the tool doesn't recognize, every call site gets flagged, and the fix is to teach the tool about your sanitizer once (a rule extension or allowlist), not to individually dismiss each occurrence forever. A subtler trap is chaining blindness, a Low path traversal "arbitrary file read" next to a Medium insecure deserialization finding can chain into remote code execution if the traversal lets an attacker read a file the deserializer then loads; triage findings in context, not purely in isolation.

Prove it: Take a multi finding SAST report (8+ findings across several files/CWE classes) and produce a triaged table: one row per finding with verdict (Confirmed/False positive/Accepted risk) and a one sentence taint flow justification, plus a summary table of file:line, CWE, and verdict.

Level 3, Your Dependencies Are Your Attack Surface (SCA, SBOM).

Capability: Build and interpret an SBOM, and prioritize dependency upgrades by exploitability, not raw CVSS.

Concepts in this level's cluster: dependency scanning (SCA); transitive dependencies; SBOM generation and format; CVE feeds; reachability driven upgrade triage.

Teaching

Most of what ships in production is code your team never wrote and never reviewed line by line, direct dependencies pull in transitive ones (dependencies of dependencies), often 70, 90% of a project's total dependency count, invisible until something goes wrong (Log4Shell is the textbook case: a critical flaw four layers deep in a dependency tree, exposing teams who never wrote a vulnerable line themselves). SCA (Software Composition Analysis) asks a cheaper question than SAST does: not "is this code written safely," but "what packages, at what exact versions, are in this build, and does a known vulnerability feed (NVD, GHSA, OSV) have a record for that exact package version pair?" It's inventory plus lookup, not taint tracking.

The artifact that makes this tractable is the SBOM (Software Bill of Materials), a machine readable ingredients label listing every component's name, version, supplier, license, and a canonical identifier (a purl, e.g. ), usually in CycloneDX or SPDX format. Generate it from the lockfile (not package.json, which expresses intent, semver ranges mean two developers can have genuinely different installed trees; the lockfile is what's actually installed), automated as a CI step on every build, not a quarterly manual chore. Its value isn't that it looks good in an audit folder, it's that on the day the next Log4Shell scale event drops, you can answer "are we affected?" in minutes instead of days of grepping across forty repos.

The single biggest source of SCA noise: a CVE plus a CVSS score tells you a vulnerability exists somewhere in that package's code, it doesn't tell you whether your app actually calls the vulnerable function with attacker controlled input on a reachable path. A 9.8 Critical CVE in a dev only build script that never ships to production is not a 9.8 risk to you. This is why the real triage artifact is a decision matrix, not the raw scanner output: for each flagged package, assess depth (direct vs. transitive, a vulnerable transitive dependency might have no fix available at your level at all, requiring an override that can break assumptions the intermediate package made), reachability (confirmed via grep or a reachability aware tool like Socket or Snyk's reachable vulnerabilities feature), and fix availability, then decide Patch now (reachable, real severity, non breaking fix, ship this week), Schedule (real risk but needs a compatibility pass or owner verification, backlog with a named owner and sprint), or Accept risk (genuinely low exploitability for this specific deployment, or no viable fix yet, requires written rationale, named owner, and an expiry date).

Pitfalls worth internalizing: scanning package.json instead of the lockfile misses the actually resolved transitive tree entirely. Blindly running an auto fix to "latest" can silently break your app via a major version API change, or introduce a newer, less vetted, equally unvetted version. Dependency confusion is a different attack from "known CVE in a legitimate package", an attacker publishes a malicious package under a name that resolves ahead of your intended internal package, and SCA vulnerability scanning won't catch it (it only checks packages already known vulnerable in a feed). And a "0 findings" scan means "no known issues today," not "this dependency is safe", a flaw can sit undisclosed for years (as Log4Shell's core flaw did) before a CVE is ever assigned, which is exactly why fuzzing and pentesting (Levels 6, 7) exist as separate disciplines that find the unknowns inventory and lookup structurally cannot.

Prove it: Generate a real SBOM for a project ( or an ecosystem native tool), scan it against a vulnerability feed ( or ), and produce a triage decision matrix (package, depth, CVSS, reachable?, fix available?, decision, rationale) for every flagged package.

Level 4, Secrets Don't Belong in Git History.

Capability: Design a secret leak incident runbook covering detection, revocation, rotation, and blast radius audit.

Concepts in this level's cluster: secret scanning; pattern/signature detection vs. entropy detection; why git history retains "deleted" secrets; shift left placement for this specific check; the rotate then scrub incident response order.

Teaching

A leaked secret isn't a bug in the SAST/SCA sense, it's a physical fact: a real, working credential now sits inside 's object store, a data structure designed to never forget anything and to be trivially copied. The mean time from "secret pushed to a public repo" to "secret used by an attacker" is commonly measured in minutes, because credential harvesting bots scan continuously.

Detection uses two complementary strategies. Pattern matching (signature based) exploits the fact that known credential formats have recognizable shapes, AWS keys start, GitHub tokens start ghp, Stripe live keys start sk live, giving very low false positive rates for known vendors. Entropy detection is the catch all underneath it: it flags any string with unusually high randomness regardless of format, which is the only thing that catches your internal API keys and JWT signing secrets that don't match any published vendor pattern. Production tools (gitleaks, detect secrets, trufflehog) combine both, and the best of them add live verification, actually attempting to use a candidate secret (e.g., for an AWS key) to tell you whether it's live right now versus an expired test fixture, which collapses your triage queue dramatically.

The mechanical reason history matters: git is content addressed. creates a new tree without the file, but the old tree, and the blob containing the secret, is still in, reachable via the earlier commit SHA or the reflog by anyone with clone access, forever. Worse, anyone who already cloned or fetched before your "fix" has their own permanent copy on their own disk, in their own CI cache, in their own fork, a history rewrite (, BFG) can scrub your canonical remote, but it cannot reach clones that already exist. This is exactly why the remediation order is fixed: rotate the credential first, scrub history second, as cleanup, not as the fix. Deleting the file is cosmetic; issuing a new credential is the actual repair.

Placement follows a shift left layering, each layer with a different enforceability: an IDE lint plugin is advisory and trivially ignored; a pre commit hook is locally enforced but bypassable (, or a hook nobody installed on a fresh clone); a required CI check on every PR is the first layer that's actually blocking, because you can't push code without CI passing if branch protection requires it; a scheduled full history sweep catches drift and anything that predates the program; and platform level push protection (GitHub's own secret scanning) is the network level backstop that rejects the itself, with no developer opt out. The rule: local hooks are a courtesy that saves round trips; CI required status checks and platform level protection are the actual control. If your CI check isn't a required, blocking status check, you have secret scanning theater.

The incident runbook, once a live secret is confirmed, has a strict order: Detect (confirm it's live, not a fixture, target under 15 minutes) becomes Contain (do not force push a history rewrite yet; if the repo was ever public, treat this as a public disclosure incident) becomes Revoke (deactivate at the source of truth, prefer hard delete over a toggle some providers let an attacker with console access re enable) becomes Rotate (issue new credential, update every consumer before the old one is fully killed to avoid a self inflicted outage) becomes Audit blast radius (check access logs for the full exposure window starting at commit time, not discovery time, and assume any repo that was ever briefly public was scraped) becomes Remediate history (the best effort cleanup, force push, notify every collaborator to re clone, not just re pull) becomes Postmortem (how did it bypass every layer above, and what tooling gap gets closed). Severity tiered SLAs (e.g., verified live prod credential in a public repo: 1 hour; unverified/likely test fixture: 3 business days) turn this from aspiration into an enforceable clock.

Prove it: Produce a working (default ruleset + org specific pattern and entropy rules + an allowlist for known safe fixtures), a pre commit hook config, a CI workflow with both a PR blocking diff scan and a scheduled full history sweep, and a one page incident runbook with the detect becomes contain becomes revoke becomes rotate becomes audit becomes remediate history becomes postmortem sequence and a severity/SLA table.

Level 5, Attacking Your Own Running App: DAST.

Capability: Configure and interpret an authenticated DAST scan against a live application.

Concepts in this level's cluster: dynamic analysis (DAST); crawling/spidering to map attack surface; active vs. passive scanning and their oracles; DAST's structural blind spots (business logic, unreachable code).

Teaching

Where SAST is a building inspector reading blueprints, DAST is a locksmith who shows up at the finished building and tries every door and window from outside, it doesn't know or care what the source says, only what's actually reachable right now. This makes DAST the only technique here that catches certain classes of bug structurally: a misconfigured reverse proxy silently stripping auth headers, a session cookie missing Secure/HttpOnly because of a deploy time flag rather than a code path, an API gateway enforcing auth on but not on. None of these live in a single function you could grep for, they emerge from the running system's actual config and topology. The trade: DAST can't tell you why something's broken (no file, no line number), and its coverage is bounded strictly by what its crawler can reach, not by the app's true surface area.

A DAST scan is two phases. Crawling/spidering builds a map of every URL, parameter, header, cookie, and form field the scanner can find, following links like a browser with no fixed itinerary, modern scanners supplement this with OpenAPI/Swagger import (feed the spec directly instead of guessing) and traffic driven seeding (recording real clicks or an existing test suite's network log), which is essential for JS heavy SPAs where a classic link follower sees only an empty. Everything found here is the empirically discovered attack surface. Active attack then substitutes known bad payloads for legitimate values at every mapped entry point and inspects the response for an oracle, the observable signal confirming the payload did something wrong: a reflected tag for XSS, a database error string or a five second delay for blind SQLi, cloud metadata content or an out of band callback for SSRF, a different user's 200 OK record for IDOR. Passive checks run alongside without injecting anything, missing security headers, verbose stack traces, cookies missing Secure/HttpOnly, safe to run anywhere including production, and cheap enough that every serious scan runs a passive pass before ever firing an active payload.

The same CWE/CVSS pairing from Level 1 applies here: CWE tells you the shape of the bug (CWE 639 is Authorization Bypass Through User Controlled Key, the formal name for IDOR), CVSS tells you how loudly to yell about this specific instance.

The workflow's real hazards live in setup, not in reading results. Auth drift mid scan is the most insidious: a scanner's session expires 20 minutes into a 90 minute crawl, silently downgrades to unauthenticated requests, the crawl "completes successfully," and three quarters of the app was actually scanned as an anonymous user, a clean report looks identical to a report that never reached the interesting parts. The fix is scripted re authentication (fetch a fresh session, not a static form fill) and alerting if the 401/403 rate spikes mid run. Active scans belong on staging only, never production, SQLi probes can write garbage rows, XSS probes can trigger real outbound emails, and a full active scan can look indistinguishable from a fraud attack to downstream rate limiters and fraud systems. A WAF or CDN in front of staging can produce false positives where the scanner attacks the WAF's generic block page instead of your app. And a zero findings DAST report answers "did we find any of the vulnerability classes we know to test for," not "is this app secure", business logic flaws like negative quantity checkout have no generic payload, which is exactly the gap Level 7's human testers close.

Prove it: Write an authenticated DAST scan configuration (scripted login, scoped includes/excludes, a non destructive "staging safe" active policy with irreversible endpoints hard excluded) and produce one confirmed finding write up in professional format: CWE, CVSS vector, endpoint, a reproducible curl request, impact, and a suggested fix with a regression test recommendation.

Level 6, Instrumented Testing: IAST and Fuzzing.

Capability: Write a fuzz harness for a real function/endpoint and interpret a crash; understand what IAST confirms that neither SAST nor DAST can.

Concepts in this level's cluster: interactive analysis (IAST) as instrumented, traffic riding taint confirmation; fuzzing, especially coverage guided; the complementary blind spots between the two.

Teaching

SAST tells you "this pattern is dangerous" without knowing if an attacker can ever reach it. DAST tells you "this attack worked" without knowing which code executed or why it was reachable. IAST and fuzzing are both answers to "give me runtime truth," arrived at from opposite directions.

IAST injects an agent into your running application process, the same mechanism as an APM agent (a Java agent, a Python import hook, the.NET Profiler API), that hooks known sources (request params, headers, cookies) and known sinks (SQL execution, shell exec, file path construction, deserialization, HTML output) pre wired for common vuln classes (SQLi, XSS, path traversal, SSRF, insecure deserialization). As real traffic flows through the app, your functional test suite, QA clicking around, or a DAST scanner's attack payloads running against the same instrumented environment, the agent tracks whether a value from a source reaches a sink unsanitized. When it does, IAST reports not "this looks like it could be SQL injection" (SAST's necessary hedge) but a confirmed finding with the exact triggering HTTP request and stack trace: proof of reachability, delivered automatically. The catch is symmetrical to SAST's virtue: IAST only sees what gets exercised. If no test or scan ever sends a request down a given code path, IAST is silent about it, not because the path is safe, but because nobody drove past it. IAST trades completeness for confidence; SAST trades confidence for completeness. (IAST's instrumentation lineage is shared with RASP, Runtime Application Self Protection, which uses the identical hooking technique but to block dangerous sink calls live in production, rather than merely report them in test.)

Fuzzing feeds a target, a parser, a deserializer, an endpoint, a stream of malformed or mutated input and watches for a crash, hang, or assertion failure. Coverage guided fuzzing (AFL++, libFuzzer, Go's built in testing.F since 1.18, Atheris for Python, Jazzer for Java) is the modern default: the binary is instrumented to report which branches executed on each run, and the fuzzer keeps mutations that reach new code paths, discarding ones that don't, mutation steered by a feedback loop, the same conceptual move as IAST being taint tracking steered by live traffic instead of static assumption. Pairing a fuzzer with a memory sanitizer (ASan/UBSan) turns silent memory corruption into a loud, immediate crash instead of a subtle bug surfacing three requests later. Fuzzing finds bug classes neither SAST nor DAST catch well: unbounded recursion, catastrophic backtracking regexes (ReDoS), integer overflow leading to out of bounds access, and parser differentials.

Picking a fuzz target is a judgment call: fuzz the boundary where untrusted bytes first meet your code and do manual, low level work on it (string slicing, index arithmetic, recursive descent), a function that just calls a well typed JSON decoder isn't a great target since the decoder is already fuzzed upstream by its maintainers; a hand rolled parser built on top of that decoded data is exactly where bugs live. The worked example: a Go ParseRange function that splits an HTTP Range header on commas and dashes panics with a slice bounds out of range error when a segment has no at all, because strings.IndexByte returns and becomes. A coverage guided fuzz harness  finds this crashing input within seconds; the fix is the boring, correct one, check explicitly and return an error instead of indexing.

The two techniques' blind spots are mirror images, which is the real lesson of pairing them. Flip the ParseRange example: if the parsed value were concatenated directly into a SQL query, the fuzz harness would never notice, there's no crash, nothing for its default "did it crash" oracle to catch. IAST, watching the same tainted string flow into, flags it immediately and with certainty. Conversely, a pure availability bug like the slice bounds panic has no dangerous sink in the taint sense, so most IAST engines, built to detect known source to sink flows, would miss it entirely even if traffic happened to trigger it. Fuzzing needs an oracle, and "did it crash" is the cheap default one; anything without a memory safety or hang signature needs either a purpose built assertion or a different technique (IAST, or a human, per Level 7). On CI economics: IAST rides opportunistically on tests you already run, costing no extra time budget; fuzzing needs sustained CPU hours to find rare bugs, so it belongs in a continuous/nightly lane with only the accumulated crash corpus replayed as a fast, deterministic PR blocking gate, never the open ended campaign itself.

Prove it: Write a coverage guided fuzz harness for a real hand written parser/endpoint, run it long enough to find a crash, minimize the reproducer, fix the root cause, and commit the minimized crashing input into a regression corpus that gets replayed on every future run.

Level 7, The Human Layer: Pentesting and Red Teaming.

Capability: Scope and commission a pentest with a real Rules of Engagement document, and translate a pentest report into prioritized engineering tickets.

Concepts in this level's cluster: manual pentest vs. red team as distinct disciplines; business logic vulnerabilities as the class only humans reliably find; Rules of Engagement (RoE) as the artifact that makes testing legal.

Teaching

Every tool from Levels 1, 6 shares one trait: it checks your system against a pattern it already knows, a CVE, a taint flow, a crash signature. Here's the flaw that beats all of them: a checkout API accepts, computes, and the payment processor happily refunds the negative total to the user's card as a credit. No CWE fires. No dependency is vulnerable. No sanitizer was skipped because there was nothing to sanitize, the input was a syntactically valid integer. The code did exactly what it was written to do; it was written wrong. That's a business logic vulnerability, and finding it requires something that understands intent, tries to subvert it, and adapts, a human.

Pentesting is scoped, time boxed, adversarial testing against agreed targets, with defenders usually aware it's happening (at least a liaison); the deliverable is a ranked vulnerability report. Red teaming is adversarial testing against an objective ("exfiltrate customer PII," "get a wire transfer approved") rather than a system, typically unknown to the defending SOC, explicitly testing detection and response, not just prevention, a red team that achieves its objective while triggering zero alerts has found something more valuable than the objective itself. Conflating the two is the most common buying mistake: if your real question is "would our SOC notice a real intrusion," a scoped, defender aware pentest cannot answer it.

Common families of business logic vulnerability: price/quantity manipulation (negative quantities, coupon stacking, race conditions on "apply once" discounts); workflow/state machine bypass (calling step 4's API directly, skipping steps 1, 3); authorization logic that's syntactically fine but semantically wrong (checking "does this user own a resource of this type" instead of "does this user own this specific resource", IDOR's subtler cousin); rate/volume abuse of a legitimate feature (an uncapped "forgot password" flow turned into a spam cannon); and trust boundary assumptions (a mobile app trusting client side price calculation because "the app enforces it," ignoring that the API is directly callable). None of these trip a signature, they were "tested" in the sense that happy path unit tests exist; what's missing is a human deliberately playing the villain.

The engagement's actual shape: define objectives and scope becomes negotiate Rules of Engagement becomes reconnaissance (often reusing DAST style crawling as a starting point, but a human decides what's interesting, not just what's reachable) becomes exploitation attempts (chaining findings, testing sequences no fuzzer would generate because they require understanding what the workflow is for) becomes documentation as they go (screenshots, request/response pairs, so your engineers can reproduce without the tester present) becomes a CVSS/CWE scored report becomes a retest (commonly 30, 90 days later) to verify fixes actually closed the hole rather than merely changing the error message. Red team engagements add a debrief with the blue team, walking the SOC through exactly what happened and comparing it against what their tools alerted on; that gap between the full attack path and what actually lit up a dashboard is the entire point of running a red team instead of another pentest.

The RoE is the single most important artifact in this discipline, because without it a pentest is indistinguishable from a crime (unauthorized access to computer systems is a federal crime under the CFAA in the US), it nails down exact scope boundaries and explicit exclusions, a time window with blackout dates, which testing types are authorized (social engineering? physical intrusion? DoS is usually explicitly forbidden), data handling rules for real customer PII encountered mid test, an emergency contact and a pre agreed stop work phrase, and a signed authorization letter the tester carries in case they're caught by security guards or law enforcement. Skipping the RoE, or a tester going outside it "while I was in there" without an amendment, turns a legitimate test into unauthorized access after the fact.

Prove it: Write a pentest Statement of Work / scope document (objectives, in/out of scope targets, test type, RoE with a stop work phrase and emergency contact, retest window) and one mock finding in professional pentest report format (severity, CVSS vector, CWE, description, reproducible steps, impact, root cause, remediation guidance, retest status).

Level 8, Wiring It Into the Pipeline.

Capability: Place each scanner type correctly in CI/CD with a reasoned blocking vs advisory gate policy.

Concepts in this level's cluster: shift left pipeline placement; the placement no gate matrix as two independent decisions.

Teaching

Owning seven scanners doesn't automatically produce a working program, a scan placed at the wrong stage breaks the pipeline in one of two symmetric ways: run a 12 minute DAST suite as a blocking PR check, and a flaky staging dependency blocks unrelated PRs three times a week until engineers merge with; run full depth SAST with every rule pack as a pre commit hook, and developers disable the hook globally within a week after nine false positives per run. Both failures trace to the same root cause: a scan was placed at a stage that couldn't tolerate its cost, speed, and false positive profile.

Two variables decide where a scan goes. First, does it need a deployed, running system? SAST, SCA, and secret scanning operate on source or build artifacts and can run anywhere, including a laptop before a single commit exists; DAST and IAST need something listening on a port, which is a structural fact, not a policy choice, DAST can never be a pre commit hook. Second, what's its speed versus its false positive rate, and can whoever's waiting tolerate both, a developer waits 2 seconds, a PR reviewer waits 5 minutes, a release manager waits 20, and nobody is "waiting" on a nightly job, so it can take an hour and run every rule you own. This gives the shift left principle precisely: push a scan as far left as its speed and precision allow, and no further, shifting a slow, noisy scan left doesn't make you more secure, it makes engineers bypass the gate.

Placement (when it runs) and gate policy (what happens on failure) are genuinely separate axes, don't conflate "runs early" with "blocks the pipeline." A blocking (hard) gate stops the pipeline outright; reserve it for findings that are both high confidence (low false positive rate) and high severity by objective criteria, because if you block on anything less you'll get override requests, and one granted override means the gate has no teeth. An advisory (soft) gate records the finding without stopping anything, appropriate for lower severity findings and, critically, for every newly introduced scanner's first 2, 6 weeks, so its real false positive rate can be measured before it's granted veto power; flipping a noisy new gate straight to blocking is the single most common way security teams lose developer trust permanently.

The concrete matrix: pre commit gets diff only secret scanning, blocking (the only job cheap enough for a single engineer mid thought, sub second or it gets disabled). The PR check is the workhorse, the last point before merge, where the audience tolerates minutes not seconds, running incremental/diff aware SAST and SCA (scanning only changed files or newly added dependencies), because this lets you write an enforceable gate rule ("no new Critical/High findings introduced by this PR") instead of an unenforceable one ("zero findings in the whole repo," which blocks the very first PR after you turn the scanner on). Merge/build gets full repo depth SAST and a full SBOM regenerate, blocking only on Critical/High. Post deploy to staging is where DAST and IAST live, because they need a deployed, instrumented instance, inherently slower and environment dependent, so it should start advisory and graduate to blocking only after weeks of measured false positive rate. Scheduled/nightly runs everything expensive (deep SAST rule packs, fuzzing corpus campaigns, full authenticated DAST) as advisory, filing tickets with an SLA rather than blocking anything, because nobody is waiting on it in real time. Pentests and red teams are calendar scheduled, human led engagements measured in weeks, they don't belong in the word "pipeline" in the CI/CD sense at all; they feed the same ticket/SLA system from a different door.

The recurring pitfall pattern: a "security theater" pipeline where every stage blocks and the PR check takes 45 minutes, so developers route around it within a month; DAST or fuzzing mistakenly wired as a blocking PR check (the diagnostic: if a check requires a deployed environment, it categorically cannot run before deploy); gate policy documented on a wiki page while the actual pipeline YAML has no enforcement wired to it, or worse has a stray left over from an incident; and a single blocking threshold applied uniformly regardless of service criticality, which either over constrains a low risk service or under protects a high risk one, a preview of Level 10's risk tiering.

Prove it: Write CI configuration covering all four automatable stages (pre commit, PR check, merge/build, scheduled) for at least two scan types, with explicit, versioned gate logic (not a wiki description) showing which severities block and which are advisory at each stage.

Level 9, Triage at Scale: Signal, Noise, and SLAs.

Capability: Design a triage workflow that survives thousands of findings without fatigue, dedup, baselining, SLA driven routing, at volume.

Concepts in this level's cluster: triage and false positive management as a systems problem; remediation workflows and severity SLAs; the precision layer built on top of tools tuned for recall.

Teaching

An ER doesn't treat patients in arrival order, it sorts by urgency, using a protocol, before a doctor ever sees them. Something similar has to happen once you're running five tools (SAST, SCA, secrets, DAST, IAST/fuzzing) across dozens of repos: a realistic mid size org can generate 1,200, 2,000+ raw findings a month, forever, on top of existing backlog. Every tool from Levels 2, 7 is individually tuned to maximize recall (don't miss a real vulnerability), which necessarily sacrifices precision, a lot of what it reports isn't real or isn't worth fixing now. Triage at scale is the precision layer built on top, because nobody downstream can consume raw tool output directly.

Three things must happen to the firehose before a human ever sees an item. Deduplication and correlation: the same underlying issue re appears on every scan run until it's fixed, and without a stable identity ("this is the same finding as yesterday"), every run looks like a fresh incident. The fix is a fingerprint, a deterministic hash of stable attributes (rule ID, normalized file path, sink line hash, or CVE+package for SCA), used as the dedup key so a finding has one lifecycle across many scans. Auto triage before human triage: a rules layer (not ML, at least to start) disposes of the easy cases automatically, known test fixtures, unreachable dependency paths, findings in archived repos, turning "review 1,600 raw findings a month" into "review the 150, 250 that actually need judgment." This rules layer is code and should be reviewed like code, because a bad suppression rule silently drops real vulnerabilities, which is why any suppress rule beyond dead simple cases (test fixtures) carries a mandatory human sign off and an expiry that forces re check, since auto suppressing wrongly is a much worse failure than auto escalating wrongly. Severity becomes priority: CVSS is an input, not the output, the actual priority also has to weigh reachability and asset criticality (internet facing and PII handling vs. internal only and dev only). Two findings with identical CVSS 9.8 can have wildly different real urgency, and an SLA policy that ignores that distinction gets gamed or ignored by exhausted engineers.

Once deduped, auto triaged, and prioritized, a finding gets an SLA clock, a deadline tied to priority tier, starting at ticket creation (post confirmation), not first detection, with four possible human dispositions: Confirmed (ticket created, SLA starts, assigned via a CODEOWNERS style mapping, not "whoever's free"); False positive (recorded with a reason, fed back to tune the tool's ruleset over time); Risk accepted (a formal exception requiring a named approver whose seniority scales with severity, an engineer self approving their own Critical exception is a rubber stamp, not a control, a written justification, and an expiration date, because an exception with no expiry is a permanent suppression wearing a fig leaf); or Needs more info (bounced to the finding owner with a specific question, running in parallel rather than pausing the clock indefinitely).

The metrics layer is what tells you whether the system is actually working or just generating motion: backlog age by severity (surfaces findings quietly aging past SLA before they show as "breached"), SLA compliance percentage per priority tier, MTTR trend (with reopened findings tracked as a separate line, since blending them hides verification gaps), false positive rate by tool (the feedback signal for tuning rulesets, not a "triagers need to work faster" signal), and an exception register sorted by days until expiry so accepted risks don't silently become permanent. The recurring failure modes: alert fatigue from skipping the dedup/auto suppress layer, which trains engineers to ignore the security label entirely by the time something truly critical appears; SLA gaming, where tickets get closed as "fixed" under deadline pressure without real remediation, countered by requiring an automated re scan to confirm the fix before a ticket can close, never a self attestation; suppression with no expiration date, which is how a real vulnerability sits unaddressed for years under a label that says it's handled; and tool sprawl without correlation, where the same CVE reported by SCA across twelve services that share a vulnerable library gets triaged and ticketed twelve separate times instead of once with twelve affected assets.

Prove it: Write a triage runbook (identity confirmation, validation, priority assignment, disposition, escalation), a severity based remediation SLA policy table (priority band becomes fix SLA becomes escalation on breach), and a metrics dashboard spec (backlog age, SLA compliance, MTTR, false positive rate by tool, exception register) that together let two different triagers, six months apart, handle the same finding the same way.

Level 10, The Architect: Designing an Org Wide Security Testing Program.

Capability: Design a multi repo, multi team security program with a funded, staffed, milestone tied maturity roadmap.

Concepts in this level's cluster: org wide program design as portfolio allocation; risk tiering; tool consolidation; security champions culture; compliance drivers (SOC2, PCI) as roadmap sequencing forces.

Teaching

Every discipline in Levels 1, 9 is individually cheap to justify, "turn on Semgrep, it's free and finds real bugs." The trap is assuming a security program is just the union of all these tools turned on everywhere, all blocking, all the time. At ten engineers that posture works; at two hundred engineers across twelve teams, it produces ninety thousand open findings, four SAST vendors because every team picked their own, a pentest that happened once years ago, and a three person security team drowning in triage. The tools didn't change, the math did. The architect's job is a portfolio allocation problem: given fixed security team headcount, engineering tolerance for friction, and audit deadlines, which testing capability goes on which service, enforced by whom, blocking what, in what order this year. Underneath every tiering, tooling, and champions decision is a hard capacity constraint, a security team of three people has maybe 90 productive hours a week total, and every commitment in the roadmap is really a decision about where those hours go; an "ideal" program that needs 400 hours a week isn't a program, it's a wish list, and a roadmap that doesn't show its capacity math will get rewritten by whoever controls headcount anyway.

Four moving parts a single repo view never surfaces. Risk tiering assigns each service a tier from concrete signals, not vibes: processing payment card data means Tier 1 automatically; internet facing exposure or holding session tokens each bump severity by a tier; internal only with no sensitive data is a Tier 3 baseline. The tier then determines which scans are mandatory, which are blocking, and what SLA remediation gets, treating a marketing page and a payments service identically either overspends on the page or underspends on payments. A genuinely useful tiering rubric produces real pushback (teams placed in Tier 2/3 feeling undervalued), that pushback is a feature, evidence the tiering is actually differentiating instead of just renaming "turn everything on." A tiering rubric also has to catch the "looks unimportant but isn't" case: an unowned internal cron script that holds a standing production database credential is functionally Tier 1 regardless of how boring it looks, because "looks unimportant" and "is unimportant" are different questions and only the second should set testing rigor.

Tool consolidation addresses organic growth, Team A adopted one SCA tool, Team B another, and nobody can answer "what's our SCA coverage" without querying three dashboards. Consolidation isn't picking the "best" tool in a vacuum; it's picking the tool that gives a single pane of glass for compliance reporting and consistent enforcement, weighed against the real migration cost (retraining, losing tacit knowledge like tuned custom suppressions a team built over years). The discipline here: overlap, then sunset, never rip out an old tool before the new one has run clean on that repo for at least one full cycle, or you silently lose coverage on whatever CVE class the old tool caught and the new one, configured differently, doesn't.

Security champions are the scaling mechanism: a central team of 3, 5 people cannot review findings for 200 engineers or be in every design review, so an engineer embedded per team, not a security expert, but someone with extra training, a direct line to the security team, and informal authority to triage and push back in code review, becomes the force multiplier. Naming someone a champion with no dedicated sprint time and no real standing produces a title with no function; the role needs explicit carved out capacity (commonly 10, 20%) to actually work.

Compliance drivers (SOC2, PCI DSS) don't ask "do you have good security", they ask for specific, auditable evidence: proof code is scanned before merge, proof vulnerabilities are tracked and remediated within defined SLAs, proof of an annual penetration test. Compliance should shape the roadmap's sequencing, not be the target itself, building exactly enough coverage to pass a specific expected audit sample, then letting it lapse, is technically passing and actually failing, and auditors often re check the following year (regression is a worse finding than never having had the control). Because SOC2 Type II attests that controls operated effectively over an observation window, evidence has to predate the window opening, not be scrambled together at the end, which is why Tier 1 coverage needs to land months before the audit period starts, not during it.

The workflow sequence: inventory everything that actually exists (pulled from the source control org's API, not a stale wiki page, most orgs discover their real repo count is meaningfully higher than believed, and the surprises are disproportionately the highest risk ones) becomes build a current state coverage matrix (which scan runs where, blocking or advisory, when it last ran, usually depressingly sparse) becomes risk tier every service becomes define a target state maturity model per tier across all disciplines from Levels 1, 9 becomes build a tool consolidation plan becomes sequence a 12 month roadmap against real compliance deadlines, Tier 1 first always (auditors sample, and they pick your highest risk services to check) becomes recruit and fund champions becomes define the exceptions process before you need it (the moment a scan flips from advisory to blocking, someone will hit a true positive they can't fix before a release deadline, without a pre defined, time boxed waiver path, they'll go around the gate instead, and once one team learns the bypass exists it spreads) becomes publish a RACI so "the security team owns security" becomes an operationally meaningful sentence instead of implicitly meaning "three people do everything."

Enforcement only becomes real when "blocking" is a required, admin non bypassable status check in branch protection ( is the setting most orgs skip and regret), a policy statement in a maturity model table is not a control until it's wired into the pipeline mechanics from Level 8. Recurring pitfalls: tiering everything Tier 1 to be "safe," which just recreates the resourcing problem tiering was meant to solve; a central team that stays the single point of approval for every exception regardless of tier or severity, becoming exactly the bottleneck the champions program was supposed to eliminate; and treating a 12 month roadmap as static when a security incident, new compliance requirement, or major re architecture should force a quarterly revisit.

Prove it: Produce a security testing program charter: a current state coverage matrix, a target state maturity model by tier, a tool consolidation plan with migration order and sunset dates, a 12 month roadmap mapped to specific compliance milestones, a RACI table, a written exceptions process, and a compliance control mapping showing exactly which artifact section supplies evidence for each named control.

Glossary.
SAST (static application security testing), Source level analysis without execution, tracing data from untrusted inputs to dangerous sinks. Runs early, prone to false positives from unmodeled runtime context.
DAST (dynamic application security testing), Black box testing of a running app via real requests, judged purely by responses. Catches runtime/config issues SAST can't see; needs a live target and can't point to a source line.
IAST (interactive application security testing), In process instrumentation observing real code execution during live traffic, combining DAST's runtime accuracy with SAST's line level precision.
SCA (software composition analysis), Inventorying third party/transitive dependencies and matching them against known vulnerability databases.
SBOM (software bill of materials), A machine readable inventory of every component and version in a build, used to answer "are we affected?" quickly and support supply chain risk assessment.
CVE (Common Vulnerabilities and Exposures), A standardized identifier for a specific, publicly disclosed vulnerability instance.
CWE (Common Weakness Enumeration), A taxonomy of vulnerability classes (e.g., CWE 89 SQLi, CWE 79 XSS), distinct from CVE's specific instances.
CVSS (Common Vulnerability Scoring System), A 0, 10 numeric score and vector describing severity and exploitability; deliberately excludes whether the vulnerable path is actually reachable in your app.
Taint analysis / taint tracking, Marking untrusted data as "tainted" and tracing whether it reaches a sensitive sink without passing through a sanitizer.
Coverage guided fuzzing, Automated adversarial input generation steered by runtime code coverage feedback toward unexplored paths.
Secret scanning, Automated detection of credentials committed to source control via pattern and/or entropy detection, ideally pre commit and across full git history.
Entropy detection, Flagging high randomness strings as likely credentials, catching secret formats no vendor pattern matches.
Pentest / penetration test, A scoped, time boxed engagement where a human actively attempts to exploit a system the way a real attacker would.
Red team / purple team, A red team simulates a real adversary against detection/response capability, typically unknown to defenders; a purple team runs it collaboratively for maximum learning over stealth.
Bug bounty program, An ongoing, crowdsourced program paying researchers for responsibly disclosed vulnerabilities, complementing scheduled pentests with continuous testing.
False positive / false negative, A false positive is a reported finding that isn't actually exploitable; a false negative is a real vulnerability the tool missed.
Triage, Reviewing raw scanner output and classifying each finding as confirmed, false positive, or accepted risk, then routing confirmed findings to an owner.
Suppression rule / baseline, A recorded decision to ignore a specific finding or class going forward, so triage isn't repeated every scan.
Severity SLA, A policy tying a maximum remediation time to a finding's severity.
Risk acceptance / security exception, A documented, time bound decision to knowingly leave a finding unremediated, requiring sign off from someone with authority to accept that risk.
Shift left, Moving security testing earlier in the SDLC so vulnerabilities are cheaper to fix and less likely to reach production.
Security gate (blocking vs. advisory), A blocking gate fails the build/PR on qualifying findings; an advisory gate surfaces findings without stopping the pipeline.
Attack surface, The complete set of points where an unauthorized user could attempt entry or data extraction.
Business logic vulnerability, A flaw in the application's intended workflow/rules rather than in code level implementation; the code is "working as written," just not as intended.
Rules of engagement (RoE), The formal document defining a pentest's scope, allowed techniques, timing, exclusions, and emergency stop procedures.
Dependency confusion, A supply chain attack publishing a malicious package under a name that resolves ahead of an intended internal/private package.
Transitive dependency, A dependency of a dependency, pulled in indirectly, often the largest and least visible slice of an app's attack surface.
Pre commit hook, A script running automatically before a commit finalizes, commonly used for fast secret scanning or lint checks.
Security champion, An engineer embedded in a product team who acts as the local point of contact for security practices, scaling culture without every team needing a dedicated security engineer.
MTTR (mean time to remediate), Average time between a vulnerability's discovery and its fix, tracked alongside backlog age and false positive rate.


Part 5. Your First Vulnerability.

L01, Your First Vulnerability.

Intuition.

You already know what a linter does: it reads your source code without running it and tells you "this line is wrong" before anyone ships it. A SAST (Static Application Security Testing) tool is a linter with a security brain. It doesn't execute your program, doesn't need a running server, doesn't need test data, it reads the text of your code, builds a model of how data flows through it, and flags the places where a value an attacker controls could end up somewhere dangerous.

The gap this lesson closes: most engineers think of "security" as a separate discipline practiced by a separate team, using separate skills, running on a separate schedule. The truth is duller and more useful, a huge share of real world vulnerabilities are the exact same category of mistake you already know how to avoid (unvalidated input, unchecked buffer, unescaped string), just not in a place you were looking. The first time a SAST tool flags code you personally wrote, that abstraction collapses. "Security" becomes "a bug I understand, in a place I wasn't looking, that has a name and a severity number." That collapse is the whole point of this lesson.

What's actually happening.

Two things are happening under the hood, and you need both to read a SAST finding intelligently.

1. Vulnerability classification (CWE) and severity (CVSS).

Every known category of software weakness has an ID in the CWE (Common Weakness Enumeration), a taxonomy maintained by MITRE. "SQL Injection" is CWE 89. "Cross Site Scripting" is CWE 79. "Path Traversal" is CWE 22. "Use of Hard coded Credentials" is CWE 798. The CWE is the category, it answers "what kind of mistake is this."

Severity is a separate axis, answered by CVSS (Common Vulnerability Scoring System). CVSS scores a specific instance of a weakness from 0.0, 10.0 based on things like: how easy is it to trigger (attack complexity), does it need authentication, what does the attacker gain (confidentiality/integrity/availability impact), and can it be triggered over a network vs. only with local access. A textbook SQL injection reachable from an unauthenticated HTTP endpoint that lets an attacker read your entire user table is a CVSS 9.8 ("Critical"). The same CWE 89 class weakness, but only reachable by an already authenticated admin who has to intentionally paste malicious input into a field nobody else can see, might score CVSS 5 ("Medium").

This distinction matters because CWE tells you what to fix, CVSS tells you how urgently. A report full of "Critical: CWE 798 hard coded AWS key in prod config" needs a same day fix. A report full of "Low: CWE 489 leftover debug code" can go in next sprint's backlog. Conflating the two, treating every SQL injection finding as equally urgent regardless of exploitability, is the single most common reason security backlogs become unmanageable (more on this in L09).

2. Static analysis and taint tracking.

A SAST engine parses your code into an AST (abstract syntax tree) or a more detailed intermediate representation, then simulates data flow without executing anything. The core technique is taint tracking:
Sources are places untrusted data enters your program: HTTP request parameters, form fields, headers, file uploads, database reads of user generated content, environment variables in some threat models.
Sinks are places where data becomes dangerous if it's untrusted: a SQL query string, a shell command, an eval, an HTML template that isn't auto escaping, a file path used to open a file.
Sanitizers are functions that neutralize taint: parameterized query binding, an allow list validator, an HTML escaping function, path.resolve + a prefix check.

The engine walks every path from every source to every sink through your call graph and asks: did this value pass through a sanitizer before it reached the sink? If a tainted value reaches a sink with no sanitizer on the path, that's a finding. This is why SAST can catch bugs a human skimming the code would miss, the source and the sink might be four function calls and two files apart, and it's also why SAST produces false positives: the tool doesn't understand your business logic, so it might not recognize that a value was already validated by a check it doesn't model, or that the "attacker controlled" input is actually coming from a trusted internal service.

The other thing worth internalizing now: SAST runs before the code executes. It has zero runtime visibility, it can't tell you "this query actually got hit by a malicious payload in production." It can only tell you "this path from source to sink exists in the code as written, with no sanitizer between them." That's a structural property of the source, not a runtime observation, which is exactly why it's cheap to run on every commit, and exactly why it needs a human (or a later stage like DAST) to confirm real world reachability.

The workflow.

Here's the loop you'll run every time you touch a SAST tool, whether it's Semgrep, CodeQL, SonarQube, Bandit, or a vendor product like Snyk Code:
Write or find a code path with a real source to sink flow. For your first pass, don't hunt for something exotic, the classics (SQL string concatenation, unescaped template output, subprocess with ) exist in real codebases constantly.
Run the scanner against the file or the whole repo. Most SAST tools have a CLI mode built for exactly this, no CI required to try it locally.
Read the raw finding. Note the CWE, the severity/confidence, the exact line, and, critically, the data flow trace if the tool provides one (source line becomes intermediate line becomes sink line). This trace is the tool showing its work; don't skip it.
Decide: true positive or false positive? Trace the flow yourself. Is the "source" actually attacker reachable in this deployment? Is there a sanitizer the tool didn't recognize (e.g., an ORM method it doesn't have a rule for)?
Fix the true positives at the sink, not by trying to sanitize every possible source. (Why: sinks are a small, enumerable set; sources are not. Fixing at the sink means you're safe even against sources you haven't thought of yet.)
Re run the scanner. A clean re scan on the specific rule is your proof of fix, not your own eyeballing of the diff.

Produce the artifact.

The example below uses Semgrep ( / rulesets, free, no account needed, or ) against a small Python/Flask snippet. The same shape of before/after applies with CodeQL, Bandit, SonarQube, or any other SAST tool, only the CLI invocation and the finding's exact JSON schema differ.

Before: the vulnerable code.

The source is, fully attacker controlled from the query string. It flows unchanged into a string concatenated query, which reaches the sink. No parameterization, no allow list, no escaping anywhere on the path. An attacker requesting reads every row in the table; a slightly more motivated attacker uses this same entry point to exfiltrate the entire database via.

Running the scan.

The raw finding.

This is the artifact's centerpiece: notice the finding gives you the CWE (classification), a severity/confidence pair (urgency + how sure the tool is), and the actual data flow trace from source to sink. That trace is what turns "the tool said so" into "I can see exactly why."

The fix.

The fix is at the sink: replace string concatenation with a parameterized query, so the database driver, not string interpolation, is responsible for treating order id strictly as data, never as SQL syntax.

Re running the scan clean.

The annotated diff (the actual deliverable).

Save that three part bundle (before snippet + raw finding + after snippet with clean re scan) as your artifact. This is the shape every future SAST fix in your career will take, whether the tool is Semgrep, CodeQL, or a $50k/year enterprise product, the ceremony scales up, but the anatomy of the artifact doesn't change.

Pitfalls.
"The scanner didn't flag it, so it's fine." SAST tools ship a finite rule set. No findings means "no known pattern matched," not "no vulnerabilities exist." Business logic flaws (e.g., an authorization check that's just missing) are usually invisible to SAST entirely, that's what manual review and pentesting (L07) are for.
Fixing the symptom instead of the sink. A common bad fix for the example above is to blocklist single quote characters in order id before concatenating. This is fragile (attackers find the character you missed) and doesn't generalize. Fix at the sink with parameterization/escaping APIs designed for that sink, not with ad hoc string surgery at the source.
Treating every finding as equally urgent. Without triaging CWE + CVSS + actual reachability together, teams either panic fix low risk findings or, more commonly, get finding fatigue and start ignoring everything, including the critical ones. (This is the exact failure mode L09 exists to prevent.)
Dismissing a finding as a false positive without tracing it. It's tempting to mark anything you don't immediately understand as noise. Walk the actual data flow trace the tool gives you before you suppress anything, SAST source to sink chains are frequently longer than they look and cross files you didn't expect.
Confusing "no sanitizer the tool recognizes" with "no sanitizer at all." Custom validation helpers, ORMs, and framework level auto escaping are common causes of genuine false positives, because the scanner's model of your code doesn't include every library's internals. This is a real category, but it should be the conclusion you reach after tracing, not the default assumption.
Running SAST once and calling it done. A clean scan today says nothing about the pull request landing tomorrow. Static analysis is only valuable as a repeated practice, this is the seed of shift left thinking that L08 develops fully.

Terms used.
CWE (Common Weakness Enumeration): MITRE's taxonomy of vulnerability categories (e.g., CWE 89 = SQL Injection, CWE 79 = XSS). Answers "what kind of bug is this."
CVSS (Common Vulnerability Scoring System): A 0.0, 10.0 severity score for a specific instance of a weakness, based on exploitability and impact. Answers "how urgent is this one."
Finding: A single reported issue from a scanning tool, one instance of one rule matching one location (or data flow path) in the code.
Static analysis: Examining code without executing it (as opposed to dynamic analysis, which observes a running program, see L05).
Taint tracking: The technique of following a value from a source through the program to see whether it reaches a sink unsanitized.
Source: A point where untrusted, attacker influenceable data enters the program (request params, headers, file uploads, etc.).
Sink: A point where untrusted data becomes dangerous if not sanitized (a query, a shell command, an HTML template, a file path).
Sanitizer: Code that neutralizes taint on the path from source to sink (parameterized queries, escaping functions, allow list validators).
False positive: A finding that isn't actually exploitable, usually because the tool didn't recognize an existing sanitizer or misjudged reachability.
Rule / ruleset: The specific pattern (or pattern bundle, like ) a SAST tool checks code against. Rulesets are swappable and extensible.

Going deeper./owasp top 10/ index.md, CWE 89 (SQL Injection) sits inside A03:2021 Injection; the Top 10 gives you the full map of vulnerability categories this lesson's classification axis draws from./threat modeling/ index.md, sources and sinks are the mechanical version of the trust boundary thinking threat modeling does at the design stage, before any code (or scanner) exists./secrets management/ index.md, CWE 798 (hard coded credentials) is a SAST detectable weakness class that overlaps with, but isn't identical to, dedicated secret scanning (L04)./code review/ index.md, SAST findings are most effective when they land as PR comments a human still has to read and judge, not as a silent gate; this lesson's triage step ("true positive or false positive?") is a code review skill wearing a scanner's clothes.
Next: L02, Reading a SAST Report Like an Engineer  takes the single finding from this lesson and scales it to a real report with dozens of findings, teaching you to prioritize and disposition at volume.


Part 6. Reading A Sast Report.

L02, Reading a SAST Report Like an Engineer.

One line: Understand taint tracking well enough to know which findings are real without running the code.

Intuition.

A SAST (Static Application Security Testing) tool is a very fast, very literal reader. It never runs your app, never sends a request, never sets a breakpoint. It reads source text, builds a model of your code (an AST, a call graph, sometimes a simplified dataflow graph), and asks one repeating question: if I trace this value from where it enters the program to where it gets used dangerously, does anything stand between the two?

Think of it like a copy editor who has memorized every sentence pattern that has ever caused a car crash, "if a sentence starts with an unverified claim and ends in a command, flag it", but who has never actually driven the car and has no idea whether the road is closed, whether there's a guardrail, or whether that sentence is even reachable from the front page. Most of what it flags is structurally plausible danger, not proven danger. Some of it is real. Some of it is a pattern that looks dangerous but is guarded three lines up by code the tool didn't understand. Some of it is dead code nobody has called since 2019.

The job of an engineer reading a SAST report is not to trust the tool's verdict, it's to trust the tool's pointer. It found a source (attacker controlled input) and a sink (a dangerous operation) that are connected by some path. Your job is to walk that path yourself, in your head, and decide: is this path actually open, and does anything sanitize the value along the way? That single skill, reading a taint flow and mentally executing it, is what separates an engineer who can triage a 200 finding SAST report in an afternoon from one who either rubber stamps everything "false positive" to make the pipeline green, or panics and reopens tickets for code that's been provably safe since the last refactor.

What's actually happening.

Every SAST finding is built from three ingredients:
Source, a point where attacker influenced data enters your program. HTTP request params/body/headers, query strings, file uploads, environment variables in some threat models, data read back from a database that was itself written by an untrusted actor (second order/stored injection).
Sink, a dangerous operation: building a SQL query, writing to innerHTML/rendering unescaped HTML, opening a file path, spawning a shell command, deserializing an object, making an outbound HTTP request from a URL you don't control.
Taint flow, the sequence of assignments, function calls, and returns connecting source to sink. Somewhere in that flow there may be a sanitizer (parameterized query binding, HTML escaping, an allowlist regex, path.resolve + prefix check, schema validation) that neutralizes the taint. If a sanitizer sits between source and sink, the finding is a false positive, if the tool doesn't already know about that sanitizer.

Tools differ in how faithfully they model this:
Pattern matching / lightweight taint (Semgrep in its default and rules, ESLint security plugins) does mostly syntactic matching plus a shallow, often single function taint model. Fast, easy to run in CI on every PR, but it over approximates: any function call it doesn't recognize as a sanitizer, it treats as taint preserving. This produces a lot of false positives on codebases with custom validation helpers.
Interprocedural dataflow analysis (CodeQL, Checkmarx, Fortify, Coverity) builds a real call graph and tracks values across function and even file boundaries, and ships models for common frameworks (Express, Django, Spring) so it knows, for example, that auto escapes but doesn't. Higher fidelity, but slower, and it still misses dynamic dispatch, reflection, and anything resolved at runtime (config driven routing, eval, dynamically required modules).

Neither tool "knows" your app's actual reachability from the internet, your auth model, or your deployment topology. That's why a finding is not automatically a vulnerability, it's a candidate.

The practical upshot: fast/syntactic tools are what you run as a blocking PR check because they're cheap; deep/interprocedural tools are what you run nightly or weekly because they're expensive but catch more of the flow. Neither tier removes the need for the triage skill in this lesson, it only changes how much of the tracing work the tool has already done for you before you start reading.

Findings vs. CWE vs. severity.

A finding is the tool's structured claim: rule X matched at file:line, and it maps to CWE Y. CWE (Common Weakness Enumeration) is the class of bug, CWE 89 is SQL Injection, CWE 79 is Cross Site Scripting, CWE 22 is Path Traversal, CWE 78 is OS Command Injection, CWE 918 is SSRF, CWE 502 is Insecure Deserialization. CWE tells you what kind of bug it is, not how bad it is in your app.

Severity, as printed by the SAST tool, is usually a static property of the rule (SQL injection rules are almost always "High/Error"; a missing header rule is "Low/Info") combined with the tool's confidence in the match (did it see a clean, unbroken taint path, or did it have to guess across a branch it couldn't fully resolve?). This is different from CVSS, which is the scoring system used for known, disclosed vulnerabilities, mostly relevant to dependency findings (see L03), because CVSS needs a specific exploit scenario to score, and a raw SAST finding in your own first party code doesn't have one yet. What you actually need to prioritize on is severity no reachability no exposure, not the tool's severity column alone: a "High" SQL injection rule firing on an admin only internal script that only runs against a hardcoded input is a lower real world priority than a "Medium" reflected XSS finding sitting on your public login page.

The workflow.
Run the scanner against the repo. Example with Semgrep, using a security focused ruleset:
Open one finding at a time. Each finding gives you: file, line, rule ID, a CWE tag, a message describing source and sink, and a severity/confidence pair. A raw entry looks like this:
Trace backward from the sink to find the source. Open. Walk up the function until you find where the tainted variable first got its value. Is it req.query, req.body, req.params, a header, a file name from an upload, or is it a hardcoded constant, a config value, or something only an authenticated admin with a specific role can set?
Trace forward from the source to the sink, hop by hop. At every assignment or function call in between, ask: does attacker controlled content survive this hop unchanged (or attacker influenced), and is there a sanitizer here? A sanitizer for SQLi is parameter binding ( placeholders / prepared statements), not string escaping you wrote yourself. A sanitizer for path traversal is plus a check that the result still starts with the intended base directory, path.join alone does not sanitize.
Classify the finding:
Confirmed, the path from source to sink is real, reachable from an untrusted entry point, and no effective sanitizer sits between them.
False positive, the tool matched the pattern, but either the "source" isn't actually attacker controlled (hardcoded, admin only, build time constant), the "sink" isn't actually dangerous in this specific call (e.g., a query built entirely from an internal enum), or a sanitizer exists that the tool's rule doesn't model (a custom validator function, a framework auto escape it isn't aware of).
Accepted risk, the finding is real (there is a genuine, unsanitized taint path), but it is intentionally not being fixed right now because a compensating control reduces the practical risk (network segmentation, auth gated/internal only endpoint, WAF rule) or the fix cost currently outweighs the exposure. This classification is only valid with a named owner and a re review date, an accepted risk with no owner and no expiry is just a finding nobody wants to deal with.

Quick reference for the three verdicts:
Write a one sentence taint flow justification for every row, in the form (line N) flows unmodified through into (line M) becomes. This sentence is the artifact, it's what lets a reviewer six months from now (including future you) re verify your call without re deriving the whole trace.
File it. Confirmed findings become tickets with a severity driven SLA (see L09). False positives get a scoped suppression (inline comment with the rule ID and reason, or a suppression file entry) tied to the specific line, never a blanket rule disable. Accepted risks get logged with owner + expiry so they resurface for re review instead of rotting silently.

Prioritizing the confirmed pile.

Not every confirmed finding gets fixed today. Once you have your confirmed list, rank it by exposure, not just by the tool's severity label:

This is the same reachability question from step 4 of the workflow, applied at the portfolio level instead of the single finding level, it's the bridge into L09's SLA model.

Worked trace, end to end.

req.query.q (1) is attacker controlled, no auth required on this route, no length or character restriction. It reaches (2) inside a template literal with no escaping function applied anywhere in between, no escapeHtml, no framework auto escape (res.send does not escape). One hop, no sanitizer, reachable from the internet. Confirmed CWE 79 reflected XSS.

Compare with:

The tool flags exec with a non literal argument as CWE 78 command injection, correctly, as a pattern. But the value is validated one line above against an allowlist regex that rejects spaces, semicolons, backticks, and shell metacharacters entirely; nothing that reaches exec can break out of the command. The taint path is real, but a sanitizer the tool doesn't model sits directly in front of the sink. False positive, with a one line comment  so the next person doesn't have to re derive this.

Produce the artifact.

Below is a triaged findings table from a run against a small internal Node/Express service. Each row is the required artifact: verdict plus a one sentence taint flow justification.

Finding 1, CWE 89 SQL Injection

Finding 2, CWE 89 SQL Injection

Finding 3, CWE 79 Reflected XSS

Finding 4, CWE 79 Stored XSS

Finding 5, CWE 22 Path Traversal

Finding 6, CWE 78 OS Command Injection

Finding 7, CWE 918 SSRF

Finding 8, CWE 502 Insecure Deserialization

Summary

Four confirmed findings become tickets today. Two false positives get inline suppressions scoped to their exact rule + line. Two accepted risks get logged with an owner and a hard re review date, not closed, not forgotten.

Pitfalls.
Rubber stamping "false positive" to turn CI green. The single most common failure mode. Under deadline pressure, engineers dismiss findings without tracing the flow, because the tool is noisy and the pipeline is blocking. This is how confirmed SQL injection ships to production with a comment next to it that nobody re derived.
Trusting the tool's severity label over actual exploitability. A "High" finding in a script only an internal admin can trigger, against a hardcoded value, is not actually high priority. A "Medium" finding reachable from an unauthenticated public endpoint often is. Severity is a property of the CWE class; priority is a property of your system.
Sanitizer blindness causing mass false positives. If your codebase has a custom escapeForShell or validatePath helper the tool doesn't recognize, every call site downstream gets flagged. The fix is not to individually dismiss each one, write a custom rule extension or a taint sink allowlist that teaches the tool about your sanitizer once, or you'll re litigate the same trace every scan.
Scope blindness: stopping the trace at the function boundary. Lightweight tools (and lazy humans) often only look one function deep. A value can be "sanitized looking" locally but the actual dangerous use is three calls away in a different file. Always trace to the literal sink, not to the nearest function call that looks safe.
Treating "no path found in this scan" as "not exploitable." Dynamic dispatch, reflection, eval, plugin systems, and config driven routing are common blind spots for every SAST tool. Absence of a finding is not proof of absence of the bug, it's proof the tool's model didn't reach it.
Chaining blindness, dismissing low severity findings that combine into something serious. A path traversal "arbitrary file read" rated Low next to an "insecure deserialization" rated Medium can chain into remote code execution if the traversal lets an attacker read a file that the deserializer then loads. Triage findings in the context of what's near them, not purely in isolation.
Accepted risk with no owner and no expiry. This is a false positive with better paperwork. If nobody is on the hook to re look at it and there's no date forcing a re review, it will still be "accepted" five years and three security incidents later.
Suppression rot after refactors. An inline suppression comment tied to a specific sanitizer call goes stale the moment someone deletes or moves that sanitizer without noticing the suppression referencing it. Suppressions need periodic re validation, not permanence, this is exactly what L09's triage at scale process exists to catch.
Assuming compiled languages have fewer false positives than dynamic ones. Duck typed, dynamically dispatched languages (Python, JS, Ruby) give static analyzers far less to reason about than typed, compiled ones, expect a meaningfully higher false positive rate in JS/Python codebases and budget triage time accordingly.

Terms used.
Taint tracking, the analysis technique of following a value from an untrusted origin through the program to see where it's used.
Source, the point where attacker influenced data enters the program (request params, headers, uploaded files, sometimes stored/second order data).
Sink, a dangerous operation that should never receive unsanitized attacker influenced data (query builder, shell exec, HTML render, deserializer, outbound HTTP call).
Sanitizer / propagator, code that neutralizes taint (parameterized queries, output encoding, allowlist validation, canonicalization + prefix check) as opposed to code that merely passes taint through unchanged.
CWE (Common Weakness Enumeration), the standard taxonomy for the class of bug (e.g., CWE 89 SQL Injection, CWE 79 XSS, CWE 22 Path Traversal, CWE 78 Command Injection, CWE 918 SSRF, CWE 502 Insecure Deserialization).
CVSS (Common Vulnerability Scoring System), a numeric severity score used mainly for known, disclosed vulnerabilities (CVEs) in dependencies; not typically assigned to a fresh first party SAST finding, which instead gets a tool defined severity/confidence pair.
False positive, a finding where the flagged pattern matches but no real exploitable path exists (unreachable source, unmodeled sanitizer, or a sink that isn't actually dangerous in that call).
False negative, a real vulnerability the scanner didn't flag at all, typically due to dynamic dispatch, reflection, or an unmodeled framework/sink.
Confidence vs. severity, confidence is how sure the tool is that the match is a genuine taint path (based on how much of the flow it could resolve); severity is how bad the bug class is if the match is real. A finding can be high severity, low confidence.
Interprocedural analysis, dataflow analysis that follows values across function and file boundaries, as opposed to single function/local analysis.
AST pattern matching, syntactic matching against the parsed structure of the code, without necessarily modeling runtime values or cross function flow.
Suppression, a scoped, documented decision to silence a specific finding at a specific location, with a stated reason (as opposed to disabling a whole rule globally).
Reachability, whether a given code path can actually be triggered from an entry point an attacker controls (an unauthenticated route, a public API, a file an untrusted user can upload).

Going deeper.
Sibling lessons: L01 Your First Vulnerability./L01 your first vulnerability.md gives you the vocabulary this lesson assumes; L03 Your Dependencies Are Your Attack Surface./L03 dependencies are attack surface.md covers the sibling discipline, SCA, for bugs that live in dependencies rather than your own source; L09 Triage at Scale./L09 triage at scale signal noise slas.md scales this exact per finding workflow to thousands of findings across dozens of repos; L10 The Architect./L10 architect org wide security program.md covers how an org decides which SAST tool to standardize on and where it sits in the SDLC.
Corpus guides: owasp top 10./owasp top 10/ index.md for the vulnerability classes SAST rules are built around; threat modeling./threat modeling/ index.md for reasoning about reachability and blast radius before you even run a scan; code review./code review/ index.md for how SAST findings fit into a human review process; cicd pipelines./cicd pipelines/ index.md for where in the pipeline these scans typically run.
Hands on: run against any real open source repo you use and manually triage the first 15 findings using this lesson's workflow, you'll hit real sanitizer blindness false positives within the first five. Then look up the OWASP Benchmark project, a deliberately vulnerable Java test suite built specifically to measure a SAST tool's true/false positive and negative rates, running it (or reading published results) is the fastest way to build calibrated trust in any given tool's signal quality.


Part 7. Dependencies Are Attack Surface.

L03, Your Dependencies Are Your Attack Surface.

Intuition.

You wrote maybe 5% of the code that runs in production. The other 95% came from strangers on the internet, express, lodash, requests, log4j, whatever your package manager pulled down last Tuesday. Nobody on your team reviewed that code line by line. Nobody on your team even knows most of it exists, because your direct dependencies pull in their dependencies, which pull in more dependencies, four or five layers deep, until a single drags in 900 packages to run a to do list app.

That 95% is not "someone else's problem." It runs with the same permissions as your code, reads the same environment variables, touches the same database, and ships in the same container. When Log4Shell hit in December 2021, it didn't matter that your team never wrote a single vulnerable line, if was sitting four levels deep in some other library's dependency tree, you were exposed, and you probably didn't know it was there.

L01 taught you what a vulnerability looks like in code you can see. L02 taught you how a scanner reads code you wrote. This lesson is about the code you didn't write and mostly can't see: the dependency tree. The skill here is twofold, first, know exactly what's in your tree (that's the SBOM), and second, know which of those things are dangerous enough to act on right now versus next sprint versus never (that's SCA triage). Most teams are blind on the first and undisciplined on the second. Fix both and you've closed the biggest, least glamorous hole in most security programs.

What's actually happening.

Static analysis (SAST, from L02) looks at code you own. Dependency scanning, usually called Software Composition Analysis (SCA), looks at code you use. Instead of asking "is this code written safely," it asks a much cheaper question: "what packages, at what exact versions, are in this build, and does any known vulnerability database have a record for that exact package version pair?"

That's it. SCA tools almost never analyze the dependency's source code themselves. They build an inventory (a list of package names and versions, walked recursively through the whole dependency graph) and match it against vulnerability feeds, the National Vulnerability Database (NVD), GitHub Security Advisories (GHSA), the Open Source Vulnerability database (OSV), and vendor specific feeds. If is in your tree and there's a published CVE against, you get a finding. No taint tracking, no control flow analysis, just inventory plus lookup.

Three things make this harder than it sounds:

1. Transitive dependency risk. You installed express. You did not install qs, send, finalhandler, or the other 60 packages express pulls in on your behalf. Those are transitive (or "indirect") dependencies, dependencies of your dependencies. Studies of npm and PyPI ecosystems consistently find that transitive dependencies make up 70 90% of a typical project's total dependency count, and the overwhelming majority of vulnerability findings come from packages the engineering team never directly chose, never read the README for, and doesn't know they depend on. A CVE in (which really happened, CVE 2024 45296, a ReDoS) affects every app using a version of express that pulled in the vulnerable range, whether or not anyone on the team has ever typed the string "path to regexp."

Depth matters for two opposite reasons. A vulnerable direct dependency is usually easy to fix, bump the version in package.json. A vulnerable transitive dependency might not have a fix available at your level at all, you may need to wait for the intermediate package to bump its own pin, or force an override/resolution, which can break things the intermediate package assumed about the version it shipped with.

2. SBOM, Software Bill of Materials. An SBOM is the artifact that makes the above tractable: a structured, machine readable inventory of every component in a piece of software, name, version, supplier, license, and a unique identifier (a package URL / purl, and ideally cryptographic hashes), usually expressed in one of two standard formats, CycloneDX or SPDX. Think of it as an ingredients label for software. You generate it once per build (ideally as part of CI, not as a one off manual exercise), and it becomes the input to everything downstream: vulnerability matching today, license compliance checks, and, critically, the ability to answer "are we affected?" in under an hour the next time a Log4Shell scale event happens, instead of days of manually grepping lockfiles across forty repos. This became a formal expectation, not just a good idea, after US Executive Order 14028 (2021) pushed federal software vendors toward SBOM requirements, and it has since become standard practice well beyond government contracts.

3. The CVE is necessary but not sufficient. A CVE record plus a CVSS score (L02 introduced this) tells you a vulnerability exists somewhere in that package's code. It does not tell you whether your application actually calls the vulnerable function, with attacker controlled input, in a reachable code path. This is the single biggest source of SCA noise: a "Critical" CVE in a package you use only for a build time script that never runs in production is not a critical risk to you, no matter what the scanner's severity column says. Reachability analysis (some modern SCA tools attempt this, Socket, Snyk's "reachable vulnerabilities," Semgrep Supply Chain) tries to bridge SAST style code analysis with SCA style inventory matching, but most SCA tooling still can't tell you this automatically, so a human has to reason about it. That reasoning is the core of this lesson's artifact.

The workflow.

A dependency scanning workflow, end to end, looks like this:
Resolve the exact dependency tree. Not package.json (your intent), the lockfile (, yarn.lock, requirements.txt with pinned hashes, Gemfile.lock, go.sum). The lockfile is ground truth for what actually gets installed. If your project doesn't commit a lockfile, stop and fix that first, you can't scan what you can't pin.
Generate the SBOM from the resolved tree. This should be an automated CI step, triggered on every build or at minimum every release, not a quarterly manual chore. Store it alongside the build artifact it describes.
Feed the SBOM (or the lockfile directly) into a vulnerability scanner. The scanner matches each against CVE/GHSA/OSV feeds and returns findings with CVSS scores, affected version ranges, and (where available) fixed versions.
Triage each finding. For every flagged package: is it a direct or transitive dependency? Is the vulnerable code path actually reachable from your application (is it a runtime dependency, a dev/build only dependency, or dead code you never call)? Is there a non breaking upgrade path? What's the CVSS/exploitability, and is there a known exploit in the wild (check CISA's Known Exploited Vulnerabilities catalog, not just the CVSS score)?
Decide and record: patch now, schedule for a specific sprint, or formally accept the risk with an expiry date and an owner. Never leave a finding "open" with no decision attached, that's how backlogs of 4,000 "Critical" findings happen and everyone starts ignoring the dashboard (more on this in L09).
Re scan continuously. New CVEs get published against packages you already shipped with all the time, this is not a one time gate, it's an ongoing feed. A package that was clean at merge time can become vulnerable a month later with zero code changes on your end.

Produce the artifact.

You're going to generate a real SBOM for a real project, run a vulnerability scan against it, and produce a triage decision matrix. Use any small to medium repo you have handy, a Node service works well for this walkthrough because the ecosystem's tooling is mature and the tree is usually deep enough to have interesting transitive findings.

Step 1, Generate the SBOM.

For a Node project:

Or, ecosystem agnostic (works on nearly any project type by reading the filesystem directly), using Anchore's Syft:

Open the result and skim it. You'll see something like this per component:

Note the purl, that's the canonical identifier scanners key off. Also note: this SBOM has zero mention of vulnerabilities. That's correct, an SBOM is an inventory, not a report. It's the ingredients label. The vulnerability data comes next, from a separate lookup against a live feed, because CVEs get published continuously and you don't want stale vulnerability data baked into a document you might not regenerate for months.

Step 2, Scan the SBOM against vulnerability feeds.

or, for a lockfile based scan without a separate SBOM step:

Real (representative) output looks like:

Step 3, Build the upgrade decision matrix.

This is the actual deliverable, not the raw scanner output (which is noise until a human reasons about it), but a triage table. For each flagged package, work through: depth (direct/transitive), reachability (is the vulnerable function on a path your app actually executes with untrusted input), fix availability, and blast radius if exploited. Then assign one of three decisions.

Decision definitions, so the matrix isn't arbitrary:
Patch now, reachable vulnerable code, meaningful severity, and a non breaking fix exists. No reason not to ship it this week. This is a same sprint, often same day, change.
Schedule, real risk, but either the fix requires a compatibility pass, or reachability is plausible but not confirmed and needs a code owner to verify. Goes on the backlog with a target sprint and a named owner, not an open ended "someday."
Accept risk, genuinely low exploitability for this specific deployment context (not "the CVSS score didn't scare me"), and/or no viable fix exists yet. Requires: a written rationale, a named owner, and an expiry date that forces re review. An "accepted risk" with no expiry date is just a finding nobody looked at twice, see L09 on why that's exactly how triage backlogs rot.

Save all three artifacts together, sbom.json, the raw scanner output, and the decision matrix, as your deliverable for this lesson. In a real pipeline, the SBOM and scan run automatically in CI (L08 covers exactly where); the decision matrix is the human judgment layer that no tool produces for you.

Pitfalls.

Treating CVSS score as the whole triage decision. A 9.8 Critical CVE in a dev only dependency that never ships to production is not a 9.8 risk to you. A 5.5 Medium in a directly reachable auth code path might be your worst finding of the quarter. CVSS measures the vulnerability in isolation, not your exposure to it, that's what the reachability and blast radius columns in the matrix are for.

Scanning package.json instead of the lockfile. package.json expresses your intent ("I want lodash 4.17.0"); the lockfile expresses what's actually installed. Scan the lockfile, or you'll miss the real, resolved transitive tree entirely, and semver ranges mean two developers on the same package.json can have genuinely different installed trees.

No SBOM until the incident already happened. The value of an SBOM is that it lets you answer "are we affected?" in minutes on the day a new zero day drops (Log4Shell being the textbook case), not that it looks good in an audit folder. If you only generate one after someone asks for it, you've missed the entire point, by the time you're generating it under pressure, you're also under pressure to answer the CVE question, and you'll do both badly.

Ignoring license data in the SBOM. SCA tooling usually surfaces license info for free alongside vulnerability data. A or dependency that snuck into a proprietary codebase is a legal risk finding, not a security one, but it comes out of the exact same scan, don't throw it away because it's not a CVE.

Pinning to "latest" as the fix for everything. Blindly running or bumping every flagged package to its newest major version can silently break your app (a major version bump routinely changes APIs) or, worse, introduce a newer, less vetted version with its own undiscovered issues. Read the fixed version's changelog, or at minimum run your test suite (see and in the corpus) before merging an auto generated dependency PR.

Dependency confusion and typosquatting, a different attack, same surface. Not every dependency risk is "known CVE in a legitimate package." Attackers publish malicious packages with names close to popular ones (lodash vs lodahs), or exploit misconfigured private registry fallback so a request for an internal package name resolves to a public, attacker controlled package of the same name. SCA vulnerability scanning won't catch this, it only checks packages that are already known vulnerable in a feed, not packages that are malicious from day one. That's a supply chain integrity problem (lockfile integrity hashes, scoped/private registries, and provenance attestation) sitting one layer below what this lesson covers.

Treating a "0 findings" scan as "0 risk." Vulnerability feeds only contain vulnerabilities that have been found and disclosed. A dependency can have an unknown, unpatched flaw sitting in it for years before a CVE ever gets assigned (Log4Shell's core flaw existed in log4j for years before disclosure). A clean SCA scan means "no known issues today," not "this dependency is safe." This is exactly why manual pentest and red teaming and fuzzing (L06, L07) exist as separate disciplines, they find the unknowns that inventory and lookup tools structurally cannot.

Terms used.
SCA (Software Composition Analysis), the practice/tooling category of inventorying third party dependencies and matching them against known vulnerability databases.
SBOM (Software Bill of Materials), a structured, machine readable inventory of every component in a build (name, version, supplier, license, identifiers), typically in CycloneDX or SPDX format.
Transitive dependency, a dependency of a dependency; something pulled into your tree indirectly, without your team choosing it or usually even knowing about it.
purl (Package URL), a standardized identifier format  used to unambiguously refer to a specific package and version across ecosystems and tools.
Lockfile, the file (, yarn.lock, go.sum, etc.) that pins the exact, resolved dependency tree actually installed, as opposed to the version ranges declared in a manifest file.
CVE / GHSA / OSV, vulnerability record identifiers and feeds: CVE (MITRE/NVD, the industry standard identifier), GHSA (GitHub Security Advisories), OSV (Google's Open Source Vulnerabilities database, aggregating multiple ecosystem feeds).
Reachability analysis, determining whether the specific vulnerable function/code path in a dependency is actually invoked by your application, as opposed to merely being present in the installed tree.
Dependency confusion, a supply chain attack where an attacker publishes a malicious package under a name that resolves ahead of (or in place of) an intended internal/private package.
Accepted risk (risk acceptance), a formal, time boxed, owned decision to knowingly leave a known finding unfixed, as opposed to silently ignoring it.

Going deeper.
Sibling lessons: L02, Reading a SAST Report Like an Engineer for how CVSS/CWE findings are structured before this lesson applies them to third party code; L04, Secrets Don't Belong in Git History for the sibling supply chain risk of leaked credentials rather than vulnerable code; L08, Wiring It Into the Pipeline for where SBOM generation and SCA scanning actually sit in CI (blocking vs advisory); L09, Triage at Scale for what happens when the decision matrix from this lesson needs to run across hundreds of repos instead of one; L10, The Architect for how SCA tool choice and SBOM policy fit into an org wide program.
Existing corpus: (vulnerable/outdated components is its own numbered category, A06:2021); (for reasoning about blast radius and reachability systematically rather than ad hoc); (adjacent supply chain concern); and (where SBOM/SCA steps get automated); and (for why you run your test suite before merging an auto generated dependency bump PR); (the framework behind formal risk acceptance with an owner and expiry).
External: the CycloneDX and SPDX specifications (the two competing but converging SBOM standards); the OSV.dev schema and API; CISA's Known Exploited Vulnerabilities (KEV) catalog for prioritizing beyond raw CVSS; the original Log4Shell (CVE 2021 44228) writeups as the canonical case study for why transitive dependency visibility matters at organizational scale.


Part 8. Secrets Dont Belong In Git History.

L04, Secrets Don't Belong in Git History.

Intuition.

Every other lesson so far in this guide has been about bugs in code, a bad taint path (L02), a vulnerable transitive dependency (L03). A leaked secret isn't a bug. It's a physical fact: a real, working credential now sits inside a data structure, 's object store, that is designed to never forget anything and to be trivially copied.

That distinction matters because it changes the cost curve completely. A SAST finding costs you a code review comment. A leaked AWS key costs you whatever an attacker can do with that key between the moment it's committed and the moment someone notices, and "someone notices" is not guaranteed to be you. GitHub, GitGuardian, and organized credential harvesting bots all scan public (and increasingly private, breached, or misconfigured public) repos continuously. The mean time from "secret pushed to a public repo" to "secret used by an attacker" is commonly measured in minutes, not days.

The other thing that makes this lesson different: fixing the file does not fix the problem. If you commit a secret and then delete it in the next commit, the secret is still there, it's in the git object for the earlier commit, reachable via, or the reflog, forever, for anyone with clone access. Contrast this with a SQL injection bug: you patch the code, redeploy, the vulnerability is gone. A committed secret behaves more like a vulnerability that's already been exploited by the act of committing it, the only real fix is to treat the credential as burned and issue a new one. Deleting the file is cosmetic. Rotating the credential is the fix.

This lesson teaches you to catch secrets before they enter git history (cheap), and what to do in the well defined, unavoidable case where one gets in anyway (an incident, not a bug ticket).

What's actually happening.

Two detection strategies, used together:
Pattern matching (signature based). Known credential formats have recognizable prefixes and shapes: AWS access keys start, GitHub personal access tokens start ghp, Slack tokens start, Stripe live keys start sk live, private key files contain. A scanner with a maintained ruleset of these regexes catches the vast majority of real world leaks with very low false positive rates, because the format itself is the signal.
Entropy detection (statistical). Pattern matching only catches known formats. Your internal API keys, a customer's database password pasted into a config for "just testing," a JWT signing secret, none of these match a public vendor's regex. Entropy detection flags any string with unusually high randomness (a 32 character mixed case plus digits blob is almost certainly a secret; is low entropy and gets ignored; is medium and often a keyword list false positive). Entropy is the catch all net under the pattern matching trapeze, noisier, but it's the only thing that catches your secrets, not just famous vendors' secrets.

Production tools (gitleaks, detect secrets, trufflehog) combine both, plus a third layer some tools add:
Live verification. Trufflehog in particular will take a candidate secret and actually attempt to use it (call for an AWS key, hit a lightweight authenticated endpoint for a Stripe key) to tell you whether it's live right now versus expired/revoked/a fixture. This collapses your triage queue dramatically, a verified live AWS key is a P0 by definition; an unverifiable pattern match might be a test fixture.

Why history matters, mechanically: git is content addressed. A commit doesn't "contain" a diff, it points to a full tree of blobs, and old blobs are retained as long as any ref (branch, tag) or the reflog points to a commit that references them. creates a new tree without the file, but the old tree, and the blob with the secret, is still in, reachable by anyone who runs or checks out the earlier SHA. Worse: anyone who already d or ed before your fix has their own full copy of that history, permanently, on their own disk, in their own CI cache, in their own fork. History rewriting (, BFG Repo Cleaner) can scrub your canonical remote, but it cannot reach into every clone that already exists. This is exactly why remediation is rotate first, scrub history second (as cleanup, not as the fix).

The incident runbook's real ordering constraint: history only gets rewritten after the credential is already dead, rewriting first and rotating later leaves a live, working secret sitting in every clone.

Shift left placement, where each check lives and what it's worth:

The local hooks are cheap and fast but optional by construction, git will always let a developer skip a client side hook. That's fine, as long as you don't rely on it as your only gate. The rule: local hooks are a courtesy that saves round trips; CI + platform level protection are the actual control. If your CI check isn't a required status check blocking merge, you don't have secret scanning, you have secret scanning theater.

The workflow.
Pick your tool. For this lesson: gitleaks, open source, single static binary, fast enough for a pre commit hook, git history aware, TOML rule config, active pattern library, widely adopted so PR reviewers already recognize its output format. (detect secrets is a solid alternative if your org prefers a Python native baseline file workflow; trufflehog is worth layering in specifically for live verification on your scheduled full history scan.)
Write org specific rules. The default ruleset catches AWS/Stripe/Slack/GitHub/etc. It does not know your internal token format (e.g., panelops live. or a JWT signing secret shaped like a UUID). Add custom regex rules for anything your org issues.
Install the pre commit hook so every developer gets the check for free on, before anything leaves the laptop.
Add a required CI check on every PR, scoped to the diff (fast, seconds, not minutes) so it doesn't slow down the merge queue, and make it a blocking, required status check in branch protection.
Run one full history scan, once, on every existing repo before you turn this into policy. This step is not optional and it is usually the most alarming ten minutes of the whole rollout, it's extremely common to find live secrets from years ago still sitting in history. Budget time for the incident response this will trigger.
Schedule a recurring full history scan (weekly is reasonable) as a safety net for anything that slipped past local hooks and CI (e.g., merged via an admin override, or committed to a branch that predates the CI check).
Route every real detection through remediation, not just a Slack ping, a finding with no owner and no deadline is a finding that will still be open in six months. See the SLA table below.
On any confirmed hit, follow the incident runbook in the artifact below, rotate before you scrub, always.

Produce the artifact.

Two deliverables: a working scanning config (local + CI), and a one page runbook for the day a secret actually lands in history., pattern + entropy rules., local hook.

Install once per clone (this is exactly the bypassable, courtesy layer from the table above, cheap, not sufficient alone):
CI gate, GitHub Actions, required check on every PR + scheduled full history sweep.

Branch protection requirement (do this or the workflow above is advisory, not blocking): in repo settings becomes branches becomes protect main becomes require status check to pass before merge, and disallow admin bypass. Also turn on GitHub's own push protection (Settings becomes Code security becomes Secret scanning becomes Push protection) as the platform level backstop from the table above, it rejects the itself for known vendor formats, before your CI even runs.
One page incident runbook, "a secret just got committed".

Together, the config files (items 1, 3) are what stops the next leak. The runbook (item 4) is what you execute the day this lesson's premise fails anyway, because it will, eventually, for every org. Save both as, and in the real repo.

Pitfalls.
"We deleted the file in the next commit." The blob is still in and reachable via the earlier commit SHA or the reflog. Deleting the file fixes the working tree, not the history. This is the single most common mistake and the reason step 4 of the runbook (rotate) is non negotiable and comes before step 6 (history rewrite).
Rotating the secret but skipping the history scrub, and skipping the reason why. If you rotate but never figure out how the old one got in, the same gap in tooling produces the next leak. Postmortem isn't optional ceremony here.
Force pushing a history rewrite on a shared branch without warning collaborators. Everyone who has an existing clone or fork still has the secret in their local history, rewriting the canonical remote doesn't reach them, and a silent force push also breaks everyone else's (diverged history), which turns one incident into a second, self inflicted one.
Disabling entropy detection because of false positive fatigue. Entropy rules will flag UUIDs, base64 encoded test fixtures, and lorem ipsum hashes. The fix is an allowlist for known safe paths/patterns, not turning off the only detector that catches secrets with no known vendor format (which is most of your own org's secrets).
Scanning only application source, not config/infra files. Real leaks routinely hide in (inline values), Terraform state files, files someone "temporarily" filled with a real value, Postman/Insomnia collection exports, and Jupyter notebook cell outputs (which get committed even when the source cell looks clean). Point the scanner at the whole repo, not a source code subfolder.
No baseline/allowlist mechanism at all. Without one, every legitimate test fixture (a dummy AWS key used only in unit tests) blocks CI forever, and the team's rational response is to disable the scanner entirely, the tool dies from friction, not from being wrong.
A detection with no owner. A Slack message that says "hey gitleaks found something in that PR" with no assigned owner and no SLA clock starts is a finding that quietly ages into next quarter. Route every real hit into a ticket with an owner and the SLA table above, this is remediation workflow discipline, not just tooling (see L09 for the general triage at scale version of this).
"It's a private repo, so it's fine." Private repo scope reduces exposure, it doesn't eliminate it, any laptop compromise, any CI runner with build log exposure, any insider, any misconfigured visibility toggle turned it public even briefly. Treat "private" as reduced likelihood, not zero risk, when scoping severity.
Deactivating instead of truly revoking. Some platforms let a "deactivated" API key be reactivated by anyone with console access, including an attacker who already compromised the account that owns it. Prefer hard delete/full rotation over toggles wherever the provider supports it.
Coverage gaps: forks, vendored copies, and archived repos never get scanned. A scheduled sweep that only targets main on actively maintained repos misses the fork someone made two years ago, or the archived repo nobody remembers exists. Secret scanning coverage needs an inventory, not just a per repo config, this is exactly the org wide program design problem covered in L10.

Terms used.
Secret scanning, automated detection of credential shaped strings (API keys, tokens, passwords, private keys) in source code, config, or git history, via pattern matching, entropy analysis, or both.
Pattern/signature detection, regex matching against known vendor token formats (e.g., AKIA. for AWS). Low false positive rate, but only catches known formats.
Entropy detection, statistical flagging of high randomness strings assigned to credential shaped variable names, used to catch unknown/internal secret formats that don't match any published pattern.
Live verification, actively testing whether a discovered candidate secret still authenticates against its real service, collapsing "is this a fixture or a live credential" from a human triage question into an automated one.
Blast radius (audit), the scope of what a compromised credential could have accessed or done during its exposure window; auditing it means checking access/usage logs for that entire window, not just "since discovery."
Shift left (pipeline placement), running a check as early in the SDLC as feasible (editor becomes pre commit becomes CI becomes platform) so the cost of a finding is paid before the code ever leaves the developer's machine, rather than after deployment.
Blocking vs. advisory gate, whether a failed check prevents the action (merge/push) outright, or merely produces a ticket/notification for later follow up. Local git hooks are inherently bypassable and thus advisory in practice; a required CI status check or platform push protection is the actual blocking control.
History rewrite (BFG / ), tooling that rewrites git history to remove a blob from every commit that references it, requiring a force push to the canonical remote. Necessary cleanup, but does not reach existing clones/forks and is never a substitute for credential rotation.
Allowlist / baseline, an explicit list of known safe findings (test fixtures, documentation examples) that a scanner should not re flag, distinct from ignoring or disabling a whole rule class.
Severity SLA, a mapping from finding severity to a maximum allowed time to remediate (e.g., P0 verified live prod credential in a public repo becomes 1 hour), used to make remediation workflows and severity slas measurable rather than aspirational.
Push protection, a platform level (e.g., GitHub) control that inspects content at time and rejects the push itself if it matches a known secret pattern, enforced outside of and in addition to repo level CI configuration.

Going deeper.
secrets management, the sibling discipline to this lesson: how to store and issue secrets correctly (vaults, short lived credentials, env injection at runtime) so there's less to leak in the first place. This lesson is about catching leaks of secrets; that guide is about reducing how many long lived secrets exist to leak.
cicd pipelines and github actions, the mechanics of wiring a required, blocking status check into branch protection, referenced directly in the CI artifact above.
incident response, the general incident handling framework this lesson's runbook is a specialized instance of; useful if you need to escalate a leaked secret incident into a formal org wide incident process.
threat modeling, useful for reasoning about blast radius before an incident: what could this specific credential actually reach, and is that scope itself the thing to fix (least privilege) independent of the leak.
risk management, the severity/SLA framing in this lesson is a small instance of the general risk tiering discipline covered there.
code review, human reviewers are a real, if unreliable, backstop; worth knowing what a reviewer should flag on sight (any string that looks like a credential, any file in a diff) versus what to leave to tooling.
Sibling lesson L03, Your Dependencies Are Your Attack Surface, a different "supply chain" risk with the same shape: something enters your repo/build that you didn't author and can't fully see, and you need automated, continuous scanning rather than one time manual review.
Sibling lesson L08, Wiring It Into the Pipeline, goes deep on shift left pipeline placement as a general problem across all scan types (SAST, SCA, secrets, DAST), not just this one.
Sibling lesson L09, Triage at Scale: Signal, Noise, and SLAs, goes deep on remediation workflows and severity slas as a general problem: how do you route thousands of findings across many scanners without an owner less backlog.
Sibling lesson L10, The Architect: Designing an Org Wide Security Testing Program, covers the coverage gap pitfall above (forks, archived repos, vendored copies) at the program design level: building an inventory so "did we scan everything" has a real answer.


Part 9. Attacking Your Own App Dast.

L05, Attacking Your Own Running App: DAST.

One line: Automated black box testing against a live app finds what static analysis structurally can't see.

Intuition.

SAST is a building inspector reading the blueprints. It can tell you a load bearing wall is missing a stud, that a wire is under gauge, that a pipe was routed through a wall it shouldn't touch, all without ever visiting the site. DAST is different: it's a locksmith who shows up at the finished building at night and tries every door, every window, every vent. It doesn't know or care what the blueprints say. It only cares what's actually reachable, right now, from outside, with nothing but the building's exterior to work with.

That distinction matters because some classes of vulnerability are structurally invisible to a tool that only reads source:
A misconfigured reverse proxy that strips the Authorization header on retries, silently letting requests through as anonymous.
A session cookie that's missing Secure and HttpOnly because of a deploy time config flag, not a code path.
An API gateway that enforces auth on but not on the identical route behind a trailing slash.
A business logic flaw where changing in a checkout request produces a negative charge and a positive account credit.

None of these live in a single function you could grep for. They emerge from the running system: its config, its middleware chain, its deployed topology, the actual bytes going over the wire. DAST is the category of testing built to see exactly that, it sends real HTTP requests at a real running instance and judges the app purely by what comes back, the same vantage point an external attacker has on day one, before they've seen a single line of your code.

The trade a team makes for that vantage point: DAST can't tell you why something is broken (no file, no line number, no stack trace pointing at the bug), and it can only find what it can reach. Coverage is bounded by the crawler's map of the app, not by the app's actual surface area. Lesson 2 covered SAST's failure mode (structurally blind but precise); this lesson is its mirror image (structurally sighted but shallow).

What's actually happening.

A DAST scan is two phases bolted together: map the attack surface, then attack it.

Phase 1, surface mapping (crawling / spidering). The scanner acts like a browser with no fixed itinerary. It requests the seed URL, parses the response for links, forms, and script referenced endpoints, follows them, and repeats, building a graph of every URL, parameter, header, cookie, and form field it can find. Modern scanners supplement this with:
OpenAPI/Swagger or GraphQL introspection import, instead of guessing, hand the scanner your API spec directly so it knows every route and parameter type without discovery.
Traffic driven seeding, point a proxy at a manual click through or an existing Playwright/Selenium test suite, and the scanner builds its map from real recorded traffic instead of link following (essential for JS heavy single page apps where a classic spider sees an empty ).

Everything found in this phase is the attack surface: the enumerated set of entry points where untrusted input crosses into the app. This is the same concept whether you're doing DAST, threat modeling, or incident response, it's just that DAST is the only technique in this ladder that discovers it empirically, by touching it, rather than by reading a diagram or the source.

Phase 2, active attack. For every entry point found, the scanner substitutes known bad payloads for legitimate values and inspects the response for an oracle, a signal that the payload did something it shouldn't have:

Passive checks run alongside without injecting anything destructive: missing security headers, verbose error stack traces, cookies missing Secure/HttpOnly/SameSite, server version banners. These are cheap, safe to run against anything including production, and catch a surprising fraction of real findings, this is why every serious scan runs a passive pass before it ever fires an active payload.

What a "finding" actually is. A raw scanner alert is not a finding until it's classified. The two axes every finding needs:
CWE (Common Weakness Enumeration), what kind of bug this is, structurally. CWE 79 is Cross Site Scripting, CWE 89 is SQL Injection, CWE 639 is Authorization Bypass Through User Controlled Key (the formal name for IDOR), CWE 918 is SSRF. This is the taxonomy; it's what lets you say "we've had 40 CWE 79 findings this quarter" and mean something comparable across a hundred different endpoints.
CVSS (Common Vulnerability Scoring System), how bad this specific instance is, on a 0, 10 scale, computed from a vector of metrics: Attack Vector (network vs local), Attack Complexity, Privileges Required, User Interaction, and Impact to Confidentiality/Integrity/Availability. Two findings with the same CWE can land at wildly different CVSS scores depending on what's actually reachable, an XSS in an internal admin tool behind SSO is not the same severity as the identical payload on a public signup form.

CWE tells you the shape of the bug; CVSS tells you how loudly to yell about it. Every finding in this lesson's artifact gets both.

The workflow.
Define scope. Pick the target explicitly, a staging URL, never production for active scans (see Pitfalls). Set include/exclude rules so the scanner doesn't wander into a third party payment iframe or a marketing CMS you don't own. Scope creep is the single most common way a DAST run turns into an accidental outage.
Provision a scanner identity. Create a dedicated, low privilege test account the scanner will authenticate as. Never point a scanner at a shared or personal account, active scans mutate state (create orders, send emails, reset passwords) and you want that blast radius contained and attributable.
Wire up authentication. This is where most DAST setups actually fail (see Pitfalls), script the login flow (form POST, OAuth exchange, or a bearer token fetch) so the scanner can re authenticate mid scan when its session expires.
Passive scan first. Crawl and observe without attacking. Fix the free stuff (headers, cookie flags, verbose errors) before spending active scan budget on it.
Active scan. Run the injection phase against the mapped surface, scoped to the vulnerability classes relevant to your stack (skip SQLi checks against an app with no SQL database, skip XXE if you don't parse XML anywhere).
Triage. Every raw alert gets manually confirmed before it's a finding, reproduce it by hand, classify CWE, score CVSS, and only then does it go into a ticket. Un triaged scanner output is noise, not a security posture (L09 owns this in depth).
Re scan to close the loop. After a fix ships, re run the same scan against the same target and confirm the specific finding no longer reproduces, don't just trust that the code changed; DAST is black box, so verification has to be black box too.

Produce the artifact.

Part 1, authenticated DAST scan configuration against staging.

This is an OWASP ZAP Automation Framework config, the free, widely used reference DAST tool. It scripts login against staging, restricts scope to the app's own domain, runs passive then active, and emits a report.

Notes that matter more than the YAML itself:
The active scan policy explicitly disables scan rules known to be destructive (e.g., ones that hammer rate limited endpoints or send account deletion shaped payloads), a stock "attack everything" policy against an app with real side effects (email sends, webhook fan out) will cause real damage.
excludePaths under the active scan job is a second, belt and suspenders guard on top of the destructive rule exclusion, endpoints with irreversible side effects get hard excluded by URL regardless of policy.
The login script  is checked into the repo; the password is not. CI injects $DAST SCANNER PASSWORD from the secrets manager at scan time (see L04, this credential is subject to the exact same rotation and no hardcoding rules as any other secret).
maxDuration bounds are set explicitly so a hung crawl doesn't eat the whole CI job budget, see shift left placement note in Going Deeper.

Part 2, findings write up for one confirmed issue, with a reproducible curl request.

Pitfalls.
Scanning production with an active policy. Active scans inject real payloads, SQLi probes can write garbage rows, XSS probes can trigger real outbound emails if reflected into a notification template, and a full active scan can look indistinguishable from a fraud attack to downstream systems (rate limiters, WAFs, even law enforcement integrations). Active DAST runs against staging. Only passive/header checks are safe to point at production.
Auth drift mid scan. The scanner's session expires 20 minutes into a 90 minute crawl, silently downgrades to unauthenticated requests, and the crawl "completes successfully", except three quarters of the app was scanned as an anonymous user. The report shows zero findings behind login and nobody notices, because a clean report looks identical to a report that never reached the interesting parts. Fix: script based re authentication (as in the config above), and alert if the percentage of 401/403 responses spikes mid run.

A clean looking report and a report that silently stopped being authenticated look identical unless something watches the 401/403 rate mid crawl.
CSRF tokens and one time nonces break naive crawlers. A scanner that fills out a login form once and reuses the same CSRF token on every subsequent POST will get rejected by the app's own CSRF protection, and some scanners silently treat that rejection as "endpoint doesn't accept this input" rather than "my token is stale," undercounting real findings. Use a scripted auth handler that fetches a fresh token per request, not a static form fill.
False positives from a WAF or CDN in front of staging. The scanner attacks the WAF's block page, not your app, a 403 with a generic "blocked" HTML body can get flagged as a reflected XSS finding because the scanner's own payload appears in the WAF's diagnostic response. Either scan an internal, un fronted target, or explicitly allowlist the scanner's IP/user agent at the WAF so it's actually reaching the app.
JS heavy SPA coverage gaps. A classic link following spider against a React/Vue SPA sees one HTML shell and nothing else, every route the client renders after JS execution is invisible. Traffic driven seeding (proxy recorded clicks, or feeding it your Playwright suite's network log) or a headless browser based crawler is required, otherwise the "scan" only ever covers the login page.
Alert fatigue from unfiltered output. A default policy against a mid size app easily produces hundreds of raw alerts, the overwhelming majority informational (missing header, cookie flag, banner disclosure) rather than exploitable. Shipping that raw list to engineers as is trains them to ignore DAST output entirely. Triage down to confirmed, CVSS scored findings before anything reaches a ticket queue, this is the whole subject of L09.
Rate limits and self inflicted denial of service. An active scan with no throttling can send thousands of requests a minute at a staging environment sized for a fraction of that, taking it down for everyone else using it, or tripping a third party API's rate limit from a shared staging integration (e.g., a sandboxed payment provider) and burning the team's quota for the day.
Treating a clean report as "no vulnerabilities." DAST coverage is strictly bounded by what the crawler reached and what payload library it ran. Business logic flaws, negative quantity checkout, race conditions on a "redeem coupon" endpoint, price manipulation via a hidden form field a generic scanner doesn't know is meaningful, are usually invisible to it entirely, because there's no generic payload for "this specific business rule is wrong." A zero findings DAST report answers "did we find any of the vulnerability classes we know to test for," not "is this app secure." That gap is exactly what manual pentesting (L07) exists to close.

Terms used.
Attack surface, the complete set of entry points where untrusted input can reach the running application: every URL, query param, form field, header, cookie, and API operation. DAST's first phase (crawling) exists specifically to discover this empirically, by touching the live app, rather than by reading a spec or source tree.
Dynamic analysis / DAST (Dynamic Application Security Testing), automated black box testing that attacks a running instance of the app over the network, judging it purely by request/response behavior, with no access to or knowledge of source code.
Vulnerability class and severity (CWE / CVSS), CWE (Common Weakness Enumeration) classifies what kind of bug a finding is (e.g., CWE 79 XSS, CWE 639 IDOR); CVSS (Common Vulnerability Scoring System) scores how severe a specific instance is on a 0, 10 scale from a vector of exploitability and impact metrics. Every DAST finding needs both before it's actionable.
Spidering / crawling, the surface mapping phase: following links, forms, and (via traffic recording or headless rendering) client side routes to build a map of everything the app exposes.
Passive scan, observation only checks (headers, cookie flags, error verbosity) that never send attack payloads; safe to run anywhere, including production.
Active scan, the injection phase: sending known malicious payloads at every mapped entry point and inspecting the response for exploitation evidence. Has real side effects; staging only.
Oracle, the observable signal that confirms a payload succeeded (an error string, a response time delay, a reflected value, an out of band callback). Different vulnerability classes need different oracles, which is why blind/time based SQLi and out of band SSRF need different detection techniques than simple reflected XSS.
False positive, a scanner alert that doesn't represent a real, exploitable condition (commonly caused by WAF interference, generic error pages, or a check that doesn't apply to this stack). Distinct from a finding, which is a manually confirmed, classified issue.
IDOR / BOLA (Insecure Direct Object Reference / Broken Object Level Authorization), CWE 639; an endpoint accepts a user controlled identifier (an ID in a URL or body) and returns or mutates the referenced object without verifying the requester actually owns or is authorized to access it.

Going deeper.

Within this guide./L02 reading a sast report.md, the source level counterpart; read this to understand what DAST doesn't need to see (line numbers, taint paths) and why the two techniques don't compete, they cover different blind spots./L06 instrumented testing iast fuzzing.md, IAST instruments the running app from the inside (agent in the runtime) to get DAST's live traffic coverage with SAST's source level precision; fuzzing generates the malformed inputs DAST's canned payload library doesn't think to try./L07 human layer pentesting red teaming.md, picks up exactly where this lesson's last pitfall leaves off: business logic and multi step attack chains no automated scanner can reason about./L08 wiring into the pipeline.md, where in CI/CD an active DAST run belongs (hint: rarely blocking, given scan duration and staging dependency) versus where passive checks can run on every build./L09 triage at scale signal noise slas.md, turning a raw scanner alert list into a triaged, SLA'd findings queue; the discipline this lesson's "Produce the artifact" section did by hand for one finding, at scale./L10 architect org wide security program.md, where DAST fits in an org wide tool portfolio, and how to decide scan cadence and blocking policy across dozens of services.

Existing corpus, the vulnerability classes a DAST payload library is built to detect map directly onto this list; useful as a checklist for policy coverage., background on session and token mechanics, needed to understand why scripted authentication (not simple form fill) is required for scanner login., the passive scan half of this lesson (missing CSP, HSTS, cookie flags) is entirely about the concepts in that guide.
and, for wiring the scan config in this lesson's artifact into an actual pipeline job., attack surface as a design time concept (what should be exposed) versus this lesson's runtime, empirical version (what is exposed), reading both closes the loop., what happens when a DAST finding turns out to already be exploited in the wild rather than caught first.


Part 10. Instrumented Testing Iast Fuzzing.

L06, Instrumented Testing: IAST and Fuzzing.

Intuition.

Picture three ways to find out if a car is safe to drive.

You could read the engineering blueprints and flag every part that looks under spec'd for the load it'll carry, that's static analysis sast SAST. You never start the engine, so you flag things that turn out fine in practice and miss things that only show up once metal is actually moving.

You could take the finished car and drive it around a test track, hitting it with the maneuvers a bad driver might attempt, hard braking, sudden swerves, and see what breaks. That's dynamic analysis dast DAST. You only learn what happens from outside the car; you have no idea why the axle cracked or which bolt was loose.

Now imagine a third option: you wire sensors into every joint of the car, strain gauges, thermocouples, accelerometers, and drive it around normally, or let the DAST driver do their test track routine on top. Now when something goes wrong you don't just see the outside symptom, you see the exact internal path that led to it: which bolt, at what torque, under what load. That's IAST, instrumentation riding along inside a running app, watching real code paths execute and confirming, with certainty, when tainted input reaches a dangerous sink.

Then there's a fourth option that doesn't care about blueprints or realistic driving at all: strap the car to a rig that throws thousands of adversarial conditions at it per second, potholes, deflated tires, a passenger who yanks the wheel, and mutates each attempt based on what got the car to react differently last time. That's fuzzing, especially the coverage guided kind. It doesn't know what "safe" means. It just knows the car crashed, and it can tell you exactly which sequence of inputs caused it.

SAST and DAST are the two techniques most teams meet first, and they leave a gap: SAST tells you "this pattern is dangerous" without knowing if an attacker can ever reach it; DAST tells you "this attack worked" without knowing which code executed or why it was reachable. IAST and fuzzing are both answers to "give me runtime truth", IAST by watching traffic that's already happening, fuzzing by generating adversarial traffic nobody thought to write a test for. Neither replaces a human. Both are how you find the bugs that only exist once the code is actually running.

What's actually happening.

IAST: instrumentation + taint tracking, live.

An IAST agent is injected into your application process the same way an APM agent (Datadog, New Relic) is, a Java agent on the JVM, a sitecustomize.py/import hook in Python, the.NET Profiler API, a Node.js require hook. It doesn't send any traffic itself.

Instead it hooks two categories of code:
Sources, places untrusted data enters: HTTP request params, headers, cookies, file uploads, query strings, deserialized request bodies.
Sinks, places that data could do damage if unsanitized: SQL execution, shell exec, file path construction, deserialization calls, HTML output, LDAP/XPath queries, redirect URLs.

A few concrete source becomes sink pairs, the kind an IAST engine ships pre wired for:

As real traffic flows through the app, your functional test suite, a QA engineer clicking around staging, or a DAST scanner running its attack payloads against the same environment, the agent tracks whether a value that originated at a source reaches a sink without passing through a recognized sanitizer in between. If it does, IAST reports a confirmed finding: not "this looks like it could be SQL injection" (SAST's hedge) but "request at 14:32:07 caused this exact tainted string to reach at, unsanitized." You get the stack trace, the triggering HTTP request, and proof of reachability, all in one artifact.

The catch is right there in the description: IAST only sees what gets exercised. If no test, no QA pass, and no DAST scan ever sends a request that reaches a given code path, IAST is silent about it, not because the path is safe, but because nobody drove past that pothole. This is the opposite failure mode from SAST, which sees every line of source whether it's ever executed or not. IAST trades completeness for confidence.

(IAST's runtime hooking technology is the same lineage as RASP, Runtime Application Self Protection, which uses identical instrumentation but to block dangerous sink calls in production instead of just reporting them in test. IAST is the test time observer; RASP is the prod time bouncer. Different guide, same family tree.)

Fuzzing: adversarial input generation, with feedback.

Fuzzing feeds a target, a function, a file parser, a network protocol handler, a CLI, an API endpoint, a stream of malformed, oversized, boundary violating, or randomly mutated inputs, and watches for a crash, hang, assertion failure, or sanitizer trip. The simplest form (dumb/random fuzzing) just throws garbage and hopes. Coverage guided fuzzing, AFL++, libFuzzer, Go's native testing.F, Atheris for Python, Jazzer for Java, is smarter: the binary is compiled or instrumented to emit a coverage signal (which branches executed) on every run, and the fuzzer keeps mutated inputs that reach new code paths while discarding ones that don't. This is why it's called "instrumented" too, it's not blind mutation, it's mutation steered by a feedback loop, the same way IAST is taint tracking steered by live traffic instead of static assumption.

There's a third flavor worth knowing: structure aware / grammar fuzzing, which mutates inputs while respecting a known format (valid JSON shape, valid protobuf, a file's magic byte header) so the fuzzer doesn't waste all its time getting rejected at the parser's front door. And API/property based fuzzing, tools like RESTler or Schemathesis, walk an OpenAPI/Swagger spec and mutate parameter values, header combinations, and call sequences against a live API, which is the closest fuzzing gets to looking like DAST.

Pair fuzzing with sanitizers (AddressSanitizer, UndefinedBehaviorSanitizer, MemorySanitizer in C/C++; Go's race detector) and silent memory corruption becomes a loud, immediate crash instead of a subtle heap corruption bug that surfaces three requests later. Without a sanitizer, a fuzzer can walk right past a use after free that happens not to crash on this particular run.

Fuzzing routinely finds bug classes that neither SAST nor DAST catch well: unbounded recursion and stack exhaustion, catastrophic backtracking regexes (ReDoS), integer overflow that leads to out of bounds access, parser differentials (two components disagreeing on what a malformed input means, classic request smuggling root cause), and deserialization edge cases that only misbehave on a specific malformed byte sequence a human would never think to write by hand.

The workflow.

IAST, step by step:
Pick an instrumentation agent for your stack (Contrast Security, Checkmarx IAST/Seeker, or an open source OpenTelemetry based taint hook, depending on language).
Deploy the agent in QA or staging, not production. The overhead (10 30%+ latency in many agents) and the fact that it's meant to observe test traffic, not real users, rule out prod. That's RASP's job.
Wire it in underneath whatever traffic already exists: your functional/regression test suite, manual QA passes, and, this is the multiplier, any DAST scan you already run. Running your DAST scanner against an IAST instrumented staging environment gets you DAST's attack coverage plus IAST's exact line confirmation in one pass.
Review the findings dashboard. Each finding carries a taint path (source becomes intermediate calls becomes sink) and the literal request that triggered it. Triage is fast because there's no "is this reachable?" question left to answer, reachability is the whole point of the finding.
File confirmed findings as tickets with the stack trace attached; treat "no findings" as "no findings in the paths we exercised," not "clean," and track functional test/QA coverage as a proxy for IAST coverage.

Fuzzing, step by step:
Pick a target that parses or processes untrusted input directly: a custom parser, a deserializer, a file format reader, an auth header parser, an image/document decoder. Anything doing manual string/byte indexing is a good candidate.
Write a harness, a thin function that takes fuzzer controlled bytes and calls the target with them, isolated from network I/O, global mutable state, and non determinism (those break reproducibility).
Seed the corpus with a handful of valid, representative inputs. Without this, a coverage guided fuzzer can burn hours just getting past a magic byte or format check before it ever reaches the interesting logic.
Run the fuzzer for a sustained window, minutes in a quick local check, hours to days in a real campaign (this is why OSS Fuzz runs continuously rather than per commit).
Triage crashes: dedupe by stack hash (the same root cause often produces dozens of "unique" crash files), minimize each reproducer to the smallest input that still triggers it, and file a bug with the minimized input attached.
Save the crash inducing inputs into a regression corpus that gets replayed on every future run, cheap, deterministic, and it turns "found a scary bug once" into "this bug can never silently come back."

Where each one fits, side by side:

Note the CI economics difference: IAST runs inline with your existing test execution stage, it's opportunistic, it doesn't need extra time budget beyond what your tests already take. Fuzzing needs sustained CPU time to find rare bugs, so it almost never belongs as a blocking PR gate (see./cicd pipelines/ index cicd pipelines and L08 on pipeline placement). The right shape is a continuous or nightly fuzzing lane (OSS Fuzz style) that accumulates a regression corpus, with only replay of that saved corpus wired into CI as a fast, deterministic gate.

Picking a fuzz target is a judgment call, not a default. Fuzz the boundary where untrusted bytes first meet your code, not internal business logic three calls deep. Good candidates share a shape: they take a byte string or structured blob straight from a source you don't control (HTTP body, uploaded file, message queue payload, a config file another team writes) and do manual, low level work on it, string slicing, index arithmetic, casting, recursive descent. A function that just calls json.Unmarshal into a well typed struct and moves on isn't a great target; the struct decoder is already fuzzed upstream by its maintainers. A function that hand parses a custom wire format, header syntax, or binary layout on top of that decoded data is exactly where hand written bugs like the one below live.

Tooling differs by language but the shape of the workflow doesn't: Go ships coverage guided fuzzing in the standard testing package since 1.18 (no dependency needed); Python's Atheris and Java's Jazzer both wrap libFuzzer under a thin language specific API; C/C++ typically pairs libFuzzer or AFL++ directly with ASan/UBSan since memory safety bugs are the whole point in those languages. If your target is an HTTP API rather than a single function, structure aware tools like Schemathesis (walks an OpenAPI spec, mutates params and header combinations) get you fuzzing coverage without writing a harness by hand at all, closer in spirit to DAST than to unit level fuzzing, but instrumented and mutation driven rather than payload list driven.

Produce the artifact.

Here's a realistic target: a Go function that parses an HTTP Range header, the kind of hand rolled parser every web framework has somewhere.

The bug: if a comma separated segment has no at all (strings.IndexByte returns ), then becomes, which is a slice bounds out of range panic in Go, not a clean error. A malformed Range header, with an empty spec, or, takes the whole request handling goroutine down.

The fuzz harness, Go has coverage guided fuzzing built into the standard toolchain since 1.18, no extra dependency needed:

Run it:

Within seconds this finds a crashing input, something like or (a segment with no ), and Go automatically minimizes and saves the reproducer to, e.g.:

Running from then on replays that saved corpus entry every time, the crash can never silently regress back in. That's the deterministic, cheap CI gate mentioned above; the campaign that found it doesn't need to re run in CI, only the fixed input set.

The fix is the boring, correct one: check for and return an error instead of indexing.

Wire the campaign, as opposed to the cheap regression replay, into a separate, non blocking nightly lane rather than the PR pipeline:

The PR blocking job stays cheap: alone, which replays whatever's already saved under in milliseconds. The nightly job is where new time is spent hunting; a hit there gets triaged and its minimized input committed into the repo, becoming tomorrow's instant regression check.

Notes on how an IAST agent would have flagged this differently, or not at all.

Run the unfixed ParseRange behind a real HTTP handler in an IAST instrumented staging environment, and drive a QA pass or DAST scan at it. Two outcomes are worth contrasting:
If nothing in your QA script or DAST payload set happens to send a Range header with a dash less segment, IAST reports nothing, the path was never exercised. This is the coverage blind spot in action: a fuzzer finds this in about three seconds because it doesn't need anyone to have thought of the input in advance; IAST needs the input to already be part of someone's traffic.
Even if traffic did hit that exact malformed value and the handler panicked, most IAST taint engines are built to detect source to sink flows for known vulnerability classes, SQL injection, XSS, path traversal, command injection, SSRF, insecure deserialization. A panic from a slice bounds violation has no dangerous sink in the taint sense (no exec, no, no filesystem write), it's a pure availability/logic bug, not a taint flow. Depending on the vendor, that crash might surface as a generic "unhandled exception" reliability signal in APM adjacent tooling, but it's not IAST's core finding type, and a team relying on IAST alone would likely miss it entirely.

Flip the example around and the asymmetry runs the other way: if startStr were instead concatenated directly into a SQL query, a fuzz harness on ParseRange alone would never notice, there's no crash, no sanitizer trip, nothing for the fuzzer's default oracle (a crash) to catch. IAST, watching the same tainted string flow from the HTTP source into, flags it immediately and with certainty. Fuzzing needs an oracle, and "did it crash" is the cheap default one; anything without a memory safety or hang signature, auth bypass, injection, business logic abuse, needs either a purpose built assertion in the harness or a different technique entirely (IAST, or a human, per L07).

That's the actual lesson of pairing them: fuzzing is deep and cheap on a narrow slice (one parser, exhaustively), IAST is broad and cheap on whatever traffic already flows, and each one's blind spot is close to the other's strength.

Pitfalls.
Fuzzing finds crashes, not automatically "vulnerabilities." A panic might be an annoying bug with zero security impact, or it might be an exploitable heap overflow. Without sanitizers (ASan/UBSan) attached, you often can't tell which from the crash alone, triage has to classify severity, not just count crash files.
IAST's coverage is only as good as the traffic underneath it. Treat "zero IAST findings" as "zero findings in code paths we exercised," and track functional/QA/DAST coverage as the real proxy metric, not the finding count.
IAST agent overhead is real. 10 30%+ latency instrumentation is normal for taint tracking agents. Scope it to QA/staging; never bolt it onto a production or load test environment expecting realistic numbers.
Non deterministic harnesses break fuzzing. A target that touches the network, reads wall clock time, or depends on goroutine/thread scheduling will produce crashes that can't be reliably reproduced or minimized. Isolate pure logic into the harness; mock or strip everything else.
No seed corpus wastes the campaign. A coverage guided fuzzer given zero example inputs can spend its entire budget failing a magic byte check instead of reaching real parsing logic. Seed with a handful of valid, realistic samples every time.
Duplicate crashes flood triage. One root cause commonly produces dozens of superficially "unique" stack traces. Dedupe by stack hash (most fuzzing frameworks do this automatically) before a human looks at anything, see L09 on triage at scale.
IAST is not a DAST replacement. IAST requires your own instrumented environment and your own test traffic; it tells you nothing about what an attacker with zero code or environment access can see from outside. Keep both in the pipeline; they answer different questions (see L05).
Fuzzing does not belong as a blocking PR gate. Finding rare crashes needs sustained CPU hours, which a per PR check can't afford, either it times out and finds nothing useful, or it gets disabled the first time it's inconvenient. Run it continuously/nightly and gate CI only on replaying the accumulated regression corpus (fast, deterministic).
A fuzzing corpus nobody triages is a rotting backlog. Standing up a fuzzer is easy; someone has to own reading the crash queue, minimizing reproducers, and filing tickets, or the campaign becomes theater.

Terms used.
CWE/CVSS, the taxonomy (CWE) and severity score (CVSS) behind what a "finding" is; see L01.
SAST, static source level scanning for dangerous patterns, no execution; see L02.
DAST, black box attack testing against a running app from outside; see L05.
IAST (Interactive Application Security Testing), runtime agent instrumentation that watches real traffic and confirms taint flows from source to sink with an exact stack trace and triggering request.
RASP (Runtime Application Self Protection), the production facing sibling of IAST: same instrumentation, but blocking dangerous sink calls live instead of reporting them in test.
Fuzzing, automated generation of malformed/adversarial input fed to a target to trigger crashes, hangs, or sanitizer trips.
Coverage guided fuzzing, fuzzing that uses runtime coverage feedback (which branches executed) to steer mutation toward unexplored code, rather than mutating blindly.
Structure aware / grammar fuzzing, fuzzing that respects a known input format so mutated inputs still pass initial parsing checks.
Sanitizer (ASan/UBSan/MSan), compile time instrumentation that turns silent memory corruption into an immediate, loud crash.
Taint tracking, following untrusted data from where it enters (source) to where it's used dangerously (sink) through intermediate code.
Source / sink, a source is where untrusted input enters (HTTP params, headers, files); a sink is a dangerous operation (SQL exec, shell exec, deserialization, HTML output).
Corpus / seed corpus, the set of example inputs a fuzzer starts from and the set of crash inducing inputs it accumulates and replays going forward.
Harness, the thin wrapper function that connects fuzzer controlled bytes to the target function under test.
Oracle, the rule a fuzzer uses to decide "this input is interesting/bad", by default, a crash; anything else (a logic bug, an auth bypass) needs a purpose built assertion.
ReDoS, regular expression denial of service via catastrophic backtracking, a common fuzzing find.
Minimized reproducer, the smallest input that still triggers a given crash, produced automatically by most modern fuzzers to make triage tractable.

Going deeper./owasp top 10/ index owasp top 10, the vulnerability classes IAST's taint engine is built to recognize (SQLi, XSS, SSRF, deserialization)./threat modeling/ index threat modeling, deciding which parsers and endpoints are worth a fuzzing campaign in the first place./testing in ci/ index testing in ci and./cicd pipelines/ index cicd pipelines, where the IAST riding on QA traffic pattern and the fuzzing regression corpus replay pattern actually get wired into automation./testing strategy/ index testing strategy, how fuzz harnesses and IAST coverage relate to your broader test pyramid./github actions/ index github actions, for standing up a nightly fuzzing workflow separate from your PR blocking test job./software quality metrics/ index software quality metrics, treating fuzz corpus growth and IAST traffic coverage as metrics worth tracking, not just pass/fail gates.
Real tools to know by name: OSS Fuzz (Google's free continuous fuzzing for open source), libFuzzer and AFL++ (C/C++), Go's native testing.F (stdlib since 1.18), Atheris (Python, libFuzzer based), Jazzer (JVM), Contrast Security / Checkmarx Seeker (commercial IAST), RESTler and Schemathesis (spec driven API fuzzing).
Sibling lessons: from./L05 attacking your own app dast L05 Attacking Your Own Running App: DAST and from./L02 reading a sast report L02 Reading a SAST Report for the two techniques IAST sits between; becomes./L07 human layer pentesting red teaming L07 The Human Layer for the business logic and auth bypass bugs neither IAST nor fuzzing has an oracle for; becomes./L08 wiring into the pipeline L08 Wiring It Into the Pipeline for exactly where each of these lanes lives in your SDLC; becomes./L09 triage at scale signal noise slas L09 Triage at Scale for crash dedup and finding SLA mechanics at volume; becomes./L10 architect org wide security program L10 The Architect for deciding, org wide, whether IAST and continuous fuzzing are worth the operational cost for your risk tier.


Part 11. Human Layer Pentesting Red Teaming.

L07, The Human Layer: Pentesting and Red Teaming.

One line: Automated tooling can't find business logic flaws, that's what you pay a human adversary for.

Intuition.

Every tool you've met so far in this guide, SAST, SCA, secret scanning, DAST, IAST, fuzzing, shares one trait: it checks your system against a pattern it already knows. A CVE database knows a version number is bad. A taint tracker knows unsanitized input reaching a sink is bad. A fuzzer knows a crash is bad. All of them are pattern matchers, and pattern matchers only catch things that match a pattern.

Here's the flaw that beats every one of them: your checkout API lets a user set, and your backend calculates, producing a negative total, which your payment processor happily refunds to the user's card as a credit. No CWE fires. No dependency is vulnerable. No secret leaked. No sanitizer was skipped, there was nothing to sanitize, the input was a syntactically valid integer. The code did exactly what it was written to do. It was written wrong.

That's a business logic vulnerability: the system correctly executes its own rules, and the rules are exploitable. A scanner can't find it because a scanner doesn't know what "correct" means for your business, it only knows what "well formed" means for a data type. Finding it requires something that understands intent, tries to subvert it, and adapts when the first ten attempts fail. That's a human. This lesson is about renting that human on purpose, on a schedule, inside a contract that protects everyone, and about the sibling discipline, red teaming, that goes one step further and stops telling you what it's testing at all.

What's actually happening.

Two related but distinct disciplines live in this lesson, and conflating them is the single most common mistake teams make when they buy this service.

Penetration testing (pentesting) is scoped, time boxed, adversarial testing against an agreed set of targets, with the explicit goal of finding as many exploitable weaknesses as possible before the engagement ends. The defenders usually know it's happening (or at least a small "white cell" does). The deliverable is a report. Think of it as a structured, professional stress test of a system, closer to a demolition inspector than a burglar.

Red teaming is adversarial testing against an objective ("exfiltrate customer PII from the CRM," "get a wire transfer approved," "gain domain admin") rather than a system. It deliberately tests your detection and response capability, not just your prevention capability, the blue team (your SOC/IR function) usually does not know it's happening. Success is measured partly by whether you noticed. A red team that achieves its objective but triggers zero alerts has found something more valuable than the objective itself: your detection is blind.

Both are humans exercising judgment a scanner doesn't have: chaining a low severity IDOR with a permissive password reset flow with a predictable session token to achieve full account takeover, three findings that are individually "medium" and jointly "critical." Humans build these chains by thinking like the attacker's incentive, not by matching a rule.

Business logic vulnerabilities, the artifact this lesson centers on, are the class of bug that specifically requires this human judgment, because they live in the gap between "the code is correct" and "the workflow is exploitable." Common families:
Price/quantity manipulation, negative quantities, currency rounding abuse, coupon stacking beyond intended limits, race conditions on "apply once" discount codes.
Workflow/state machine bypass, skipping a required approval step by calling step 4's API directly instead of going through steps 1, 3, or replaying an old state transition after a resource has moved on.
Authorization logic that's syntactically fine but semantically wrong, a multi tenant app that checks "does this user own a resource of this type" instead of "does this user own this specific resource" (a subtler cousin of IDOR, see./owasp top 10/ index.md A01).
Rate/volume abuse of a legitimate feature, a "forgot password" flow that's not brute forceable per se, but has no cap on total emails sent, turned into a spam cannon; a referral bonus system farmed by scripted fake signups.
Trust boundary assumptions, a mobile app that does client side price calculation and trusts the client's number at checkout because "the app enforces it," ignoring that the API is directly callable.

None of these trip a signature. All of them were "tested" in the sense that unit tests probably exist for the happy path. What's missing is a human deliberately playing the villain.

The workflow.

A pentest engagement, the deliverable this lesson's artifact focuses on, has a predictable shape:
Define objectives and scope. What's in bounds (which apps, IPs, environments), what's explicitly out (prod payment rails, third party SaaS you don't own), what type of test (black box, gray box with test credentials, white box with source access), and what methodology (OWASP Testing Guide, PTES, NIST SP 800 115).
Negotiate rules of engagement (RoE). This is the legal/operational contract layer, covered in depth below, that turns "hacking your company" from a crime into a service you paid for.
Reconnaissance. The tester maps the attack surface: exposed endpoints, tech stack fingerprinting, exposed staff/org info, third party integrations. Often reuses DAST style crawling as a starting point, but a human decides what's interesting, not just what's reachable.
Exploitation attempts. This is where the human diverges hardest from tooling, chaining findings, testing business logic by hand, trying sequences no fuzzer would generate because they require understanding what the workflow is for. A tester might spend an hour just reading your API docs and thinking about what assumptions the developers baked in.
Privilege escalation / lateral movement (if in scope), once a foothold exists, how far can it go.
Documentation as they go. Every finding gets screenshots, request/response pairs, and a timestamp, because the report has to let your engineers reproduce it without the tester in the room.
Reporting. Findings written up in a standard format (below), each with a severity score, so triage can happen the same way it happens for any other finding source, see./L09 triage at scale signal noise slas.md.
Retest. A competent pentest includes a follow up window (commonly 30, 90 days later) to verify fixes actually closed the hole, not just changed the error message.

Red team engagements follow a longer, less linear version of the same shape (recon becomes initial access becomes persistence becomes objective pursuit becomes exfiltration/impact, with detection evasion woven through every step), but they add one more phase pentests don't have: debrief with the blue team, where the red team walks the SOC through exactly what they did, and the SOC compares it against what their tools alerted on. That gap, full attack path vs. what actually lit up a dashboard, is the entire point of running a red team instead of "just another pentest."

A pentest's report is the deliverable; a red team's debrief, did the SOC ever notice, is the whole point.

Rules of engagement, in detail.

The RoE is the single most important artifact in this lesson, because without it, a pentest is indistinguishable from a crime. It typically nails down:
Scope boundaries, exact hostnames, IP ranges, repos, and environments in scope; explicit exclusions (e.g., "no testing against production payment processing," "staging only, not prod").
Time window, engagement start/end dates, and often blackout windows (don't run this during Black Friday).
Testing types authorized, is social engineering (phishing employees) allowed? Physical intrusion (badge tailgating)? DoS/DDoS testing (usually explicitly forbidden unless separately negotiated, because it can take down prod)?
Data handling rules, what happens if the tester finds real customer PII mid test (usually: stop, document minimally, don't exfiltrate, notify immediately).
Emergency contacts and a "stop work" phrase, a pre agreed signal either side can invoke to halt testing immediately if something goes wrong (a production outage, an unintended cascade).
Authorization letter / "get out of jail free" card, written, signed authorization the tester carries (physically, for on site work) proving the activity is sanctioned, in case they're caught by security guards, law enforcement, or your own IR team who wasn't looped in.
Legal basis, in the US, unauthorized access to computer systems is a federal crime under the Computer Fraud and Abuse Act (CFAA); the RoE, signed by someone with authority to grant it, is what converts the exact same technical actions from a felony into a contracted service.
Reporting and disclosure terms, who owns the report, how long you retain it, whether the vendor can reference the engagement (anonymized) in their marketing.

The RoE is why "manual pentest and red teaming" belongs in a security testing guide and not a security operations guide: it's a controlled experiment with a contract, not an incident.

Produce the artifact.

Two documents, matching how a real engagement actually starts and ends: the scope/SOW that authorizes the work, and a mock finding in the format the final report will use.
Pentest Scope / Statement of Work (excerpt).
Mock finding, in professional pentest report format.

Pitfalls.
Treating a pentest as a compliance checkbox. Buying "the cheapest pentest that produces a PDF for the auditor" gets you exactly that, a shallow, automated scanner plus rubber stamp report. A good pentest costs real money because it costs real analyst hours of a human actually trying.
Scoping too narrowly to protect the vendor relationship or avoid finding anything embarrassing. If checkout logic is excluded from scope because "that's the revenue critical path, we can't risk it," you've excluded the exact place business logic bugs live.
No retest window. A report full of findings that never gets re verified is a report full of findings that may still be open a year later. Insist on a retest clause in every SOW.
Confusing pentest with red team and buying the wrong one. If your actual question is "would our SOC notice a real intrusion," a scoped, known to the defenders pentest won't answer it, you need an unannounced red team with a detection/response debrief.
No stop work mechanism, or one nobody remembers under pressure. When a tester's SQL injection payload starts behaving unexpectedly against a prod database at 2am, everyone involved needs to already know exactly who to call and what phrase halts things. Rehearse it, don't just write it down.
Skipping the authorization letter. Testers doing on site or physical intrusion work without signed authorization in hand can be, and have been, arrested. This isn't a formality; it's the difference between a contracted service and a crime scene.
Findings that die in a PDF. A pentest report sitting in an inbox unread is worthless. It needs to flow into the same triage/ticketing pipeline as every other finding source (see./L09 triage at scale signal noise slas.md ), with severities normalized against your existing CVSS/CWE scale from./L01 your first vulnerability.md so a Critical from a human tester competes fairly for engineering attention against a Critical from your SAST tool.
One and done testing. Your app changes every sprint; a pentest from 18 months ago tells you nothing about the checkout refactor you shipped last week. Pentests need a cadence (annual minimum, plus triggered by major architecture changes), which is a program design decision, see./L10 architect org wide security program.md.
Ignoring rules of engagement violations from either side. If the tester goes outside scope ("while I was in there I also poked at your VPN") without amending the RoE, that's now unauthorized access even though it started as a legitimate test, the written scope isn't a suggestion.

Terms used.
Pentest (penetration test), scoped, time boxed, authorized adversarial testing against defined targets to find exploitable weaknesses.
Red team, adversarial testing against an objective rather than a system, typically unknown to the defending SOC, designed to also test detection and response.
Blue team, the defending side (SOC/IR) in a red team exercise; sometimes extended to "purple team" when red and blue collaborate openly to maximize learning instead of purely testing surprise.
Business logic vulnerability, a flaw where the system behaves exactly as coded, but the coded behavior is exploitable because it violates an unstated business rule (CWE 840).
Rules of engagement (RoE), the negotiated contract governing what's authorized: scope, timing, techniques, data handling, and emergency stop procedures.
Black box / gray box / white box testing, how much internal knowledge the tester starts with: none, partial (e.g., test credentials), or full (source code access).
Statement of work (SOW), the contractual document defining objectives, scope, deliverables, and timeline for an engagement.
Authorization letter, signed proof, carried by the tester, that the activity is sanctioned by someone with authority to grant it.
CVSS (Common Vulnerability Scoring System), the standardized 0, 10 severity score used to rank findings; see./L01 your first vulnerability.md for the full breakdown.
CWE (Common Weakness Enumeration), the taxonomy of vulnerability classes (e.g., CWE 840 for business logic errors) that a finding is tagged against.
Retest, a follow up engagement window to verify that reported findings were actually remediated, not just marked closed.
IDOR (Insecure Direct Object Reference), a common authorization flaw where an object identifier is trusted without verifying the requester actually owns that object; often the technical seed of a larger business logic chain.

Going deeper./owasp top 10/ index.md, A01 (Broken Access Control) and A04 (Insecure Design) are the OWASP categories most business logic findings fall under./threat modeling/ index.md, threat modeling done well before build time anticipates some of the same abuse cases a pentester finds after the fact; the two disciplines should feed each other./L01 your first vulnerability.md, refresher on CVSS/CWE and what a "finding" is structurally, before this lesson's report format layers a human narrative on top./L05 attacking your own app dast.md and./L06 instrumented testing iast fuzzing.md, the automated black box/gray box tooling a pentester often uses as a starting point for recon, before diverging into business logic testing tools can't do./L09 triage at scale signal noise slas.md, how a pentest finding gets ticketed, SLA'd, and tracked to closure alongside every other finding source./L10 architect org wide security program.md, how often to run pentests/red teams, how to pick a vendor, and how this fits a maturity model./incident response/ index.md, red team engagements are effectively a rehearsed, consent based version of the real incidents this guide covers; the debrief step is where the two disciplines meet directly./risk management/ index.md, how a Critical business logic finding gets weighed against other organizational risk when a full fix isn't possible before the SLA deadline.
PTES (Penetration Testing Execution Standard) and the OWASP Testing Guide, the two most widely used methodology references for scoping and structuring a pentest.


Part 12. Wiring Into The Pipeline.

L08, Wiring It Into the Pipeline.

Intuition.

You now own seven scanners: SAST, SCA, secret scanning, DAST, IAST, fuzzing, and (on a slower cadence) pentest engagements. Each one is individually correct, the SAST rules are tuned, the SCA feed is current, the fuzzer found a real crash. And yet the program can still fail, in one of two symmetric ways.

Fail mode one: someone runs the full DAST suite as a blocking check on every pull request. DAST needs a deployed, running app, spinning one up per PR takes twelve minutes, and a flaky staging dependency now blocks unrelated PRs three times a week. Engineers start merging with, or a well meaning platform team makes the check "advisory," and six months later nobody looks at DAST findings at all.

Fail mode two: someone runs full depth SAST with every rule pack enabled as a pre commit hook. It takes four minutes and throws nine false positives per run. Developers disable the hook in their global git config within a week.

Both failures have the same root cause: a scan was placed at the wrong stage. This lesson is entirely about placement, matching each scan's cost, speed, and false positive profile to a pipeline stage that can actually tolerate it, and then deciding, explicitly, whether a failure at that stage blocks the pipeline or just files a ticket. Get the placement and the gate policy right and the program runs itself. Get it wrong and you either bleed vulnerabilities into production or you train your engineers to route around security entirely.

The mental model: the SDLC has increasing scan cost and increasing scan confidence as you move right, and your job is to front load cheap and fast checks (that can afford to block) and back load slow and thorough checks (that can't).

What's actually happening.

Think of the pipeline as five gates, left to right, each with a different budget of developer patience:

The scans you learned in L01, L07 are not interchangeable, each has a natural home:

Two variables decide where a scan goes:
Does it need a deployed, running system? SAST, SCA, and secret scanning operate on source or artifacts, they can run anywhere, including a laptop before a single commit exists. DAST and IAST need something listening on a port. That single fact is why DAST can never be a pre commit hook and SAST lite can.
What's its speed vs. its false positive rate, and can whoever's waiting on it tolerate both? A developer at their desk will wait 5 seconds, tolerate 10 seconds grudgingly, and abandon the hook past 30. A PR reviewer will wait for a 3 5 minute CI job. A release manager will wait for a 20 minute build gate. Nobody is "waiting" on a nightly job, it reports asynchronously, so it can take an hour and run every rule you own.

This gives you the shift left principle in one sentence: push a scan as far left as its speed and precision allow, and no further, shifting a slow, noisy scan left doesn't make you more secure, it makes engineers bypass the gate.

Blocking vs. advisory: the second, orthogonal decision.

Placement answers "when does this run." Gate policy answers "what happens when it fails," and it is a genuinely separate axis, don't conflate "runs early" with "blocks the pipeline."
Blocking (hard gate): the pipeline stops. No merge, no deploy. Reserve this for findings that are (a) high confidence, low false positive rate, and (b) high severity by objective criteria (CVSS/CWE tier, or "this is a live credential"). If you block on anything less, you will get override requests, and once one override is granted the gate has no teeth.
Advisory (soft gate): the finding is recorded, a ticket, a dashboard entry, a Slack notification, but the pipeline proceeds. Use this for lower severity findings, for scans still being tuned (first 4 6 weeks of any new tool should almost always be advisory only so you can measure its false positive rate before it gets veto power), and for anything whose fix requires design discussion rather than a one line patch.

The matrix that actually matters is placement no gate, not placement alone:

A useful shorthand you can say out loud in a design review: "blocking gates must be fast and precise; slow or noisy scans must be advisory, regardless of severity." If a scan is both slow and needs to block something high severity, that's a sign the fix isn't gate policy, it's that the scan needs to run earlier and smaller (e.g., DAST against a smoke test subset in CI, full DAST nightly).

Why pre commit is special.

Pre commit hooks run on a developer's machine before code even reaches the remote. They are the only stage where the "audience" is a single engineer mid thought, so the budget is brutal, sub second to a couple seconds, or it gets disabled. This limits pre commit to essentially one job: diff only secret scanning (tools like gitleaks or detect secrets scanning the staged diff, not the whole repo). It's cheap because it's regex/entropy matching over a few changed lines, and it's high value because a secret that never gets committed never needs a git history rewrite (L04). Don't try to run SAST or SCA here, even "fast" SAST engines take longer than a developer will wait, and you'll train people to.

Why the PR check is the workhorse.

The PR/CI stage is where most of your blocking policy should live, because it's the last point before code merges and the audience (a reviewer, a CI dashboard) tolerates minutes, not seconds. This is also where you make your first real precision/recall tradeoff: run SAST and SCA in incremental mode, scanning only the diff or only newly introduced dependencies, both for speed and because it lets you write a gate rule that's actually enforceable: "no new Critical/High findings introduced by this PR," which is a fair bar, versus "zero Critical/High findings in the whole repo," which blocks the first PR after you turn the scanner on and every PR after that until someone does a multi week cleanup sprint.

Why DAST/IAST live at deploy, not before.

DAST needs a running instance; IAST needs an instrumented running instance under real traffic. Neither can execute before a build artifact exists and gets deployed somewhere. The natural home is: deploy to a staging/ephemeral environment as part of the pipeline, then run DAST against that environment as a post deploy step, with IAST running continuously in the background while your existing functional/QA test suite exercises the app (IAST's big advantage from L06, it needs no separate test writing, it rides on tests you already have). Because this stage is inherently slower and environment dependent (staging flakiness, network calls), it should start advisory and graduate to blocking only after you've measured its false positive rate over a few weeks.

Why fuzzing and pentests are scheduled, not per PR.

Fuzzing needs hours to days of continuous execution to build up coverage; running it per PR would mean either a 30 second budget (useless) or a multi hour CI queue (unacceptable). It belongs on a continuous background job (a long lived fuzzing cluster, or a scheduled job that runs against the latest build for a fixed budget, e.g., OSS Fuzz style). Pentests are worse still, they're calendar scheduled, human led engagements measured in weeks, and they test business logic and chained exploits a pipeline gate structurally cannot express. Neither belongs in the word "pipeline" in the CI/CD sense at all; they belong in the security program's calendar, feeding findings back into the same ticket/SLA system as everything else (L09).

The workflow.
Inventory your scans and classify each by the two variables: needs running app (Y/N) and typical execution time. This gives you a first pass stage assignment before you even think about gating.
For each stage, set a time budget the audience will actually tolerate (pre commit: 2s, PR: 5 min, build: 20 min, deploy: 15 min, scheduled: unbounded). Any scan that can't fit its stage's budget either needs a faster/incremental mode or a different stage.
Split each scan into fast/incremental vs. slow/full variants where the tool supports it (most SAST and SCA engines do, "changed files only" vs. "full repo"). Fast variant goes in the tight budget stage; full variant goes to the loose budget scheduled stage.
Decide blocking vs. advisory per finding severity, per stage, not per scan. The same SAST engine can be blocking on Critical at the PR stage and advisory on everything at the nightly full repo stage.
New scanner rollout rule: advisory only for the first 2 6 weeks, no exceptions. Measure the false positive rate against real PRs before it gets veto power. Flipping a noisy new gate straight to blocking is the single most common way security teams lose developer trust.
Write the gate logic as explicit, versioned config, not a wiki page describing intent. If it isn't in the pipeline YAML, it isn't enforced.
Give every blocking gate an escape hatch that is visible, not silent, a documented override process (e.g., a security team approved label that bypasses the check with an audit trail), never a quiet a developer adds unilaterally.
Re visit stage assignment quarterly. Tools get faster, teams get more mature, and a scan that was advisory only six months ago may be ready to block.

Produce the artifact.

A single GitHub Actions setup covering all four stages: a local pre commit config (installed via the repo, not GitHub hosted, but shown here for completeness), a PR check workflow, a build/merge workflow, and a scheduled workflow. Gate logic is explicit at each step.

(runs on developer machines via the framework, enforced in CI as a backstop), runs on every PR, fast + high confidence checks block, lower confidence checks are advisory, merge to main, full repo depth, blocking only on Critical/High, nightly, no one is waiting, everything runs, everything is advisory into the ticket system:

Notice the pattern across all four files: speed determines file placement, severity + confidence determines the / gate script argument. The same underlying tool (Semgrep, OSV Scanner) shows up three times with three different scopes and three different gate thresholds, that's not duplication, that's the whole lesson encoded in config.

Pitfalls.
The "security theater" pipeline. Every stage has a scan, every scan is blocking, and the PR check takes 45 minutes. Developers route around it with force merges or admin overrides within a month. Fix: audit total blocking path time; if it exceeds your team's tolerance (usually 5 10 min for PR checks), move scans to advisory or to a later stage.
DAST or fuzzing wired as a blocking PR check. This is the single most common placement error, someone reads "shift left" as "everything should run as early as possible" and forgets the "as its speed allows" clause. A 20 minute DAST scan as a blocking PR check means every PR queue backs up behind staging environment flakiness. Diagnostic: if a check requires a deployed environment, it cannot run before deploy, full stop.
New scanner goes straight to blocking on day one. Immediate flood of false positives, security team gets an override request storm, trust in the next gate you introduce is now permanently lower. Fix: mandatory advisory burn in period, with a published date/criteria for graduating to blocking.
Gate policy lives in a wiki page, not in the pipeline. "We block on Critical findings" is documented but the actual YAML has no flag wired to anything, or worse, has added by someone during an incident and never removed. Fix: gate logic must be code reviewed like any other code; treat pipeline security config changes as requiring the same review rigor as the scan rules themselves.
Confusing "runs early" with "found early." A scheduled nightly scan still finds things "early" relative to a pentest or an incident, it doesn't need to be pre commit to be shift left in spirit. Don't force every scan leftward past its natural stage just to claim a shift left badge.
No environment parity between the DAST staging target and production. If staging has debug mode on, auth disabled, or different feature flags than prod, DAST results are either false positives (noise, erodes trust) or false negatives (a real prod vuln that staging's config masks). Fix: staging config should mirror prod security posture even if functionally simplified.
One blocking threshold for the whole org regardless of service criticality. A payments service and an internal admin tool blocking on the same severity bar either over constrains the low risk service or under protects the high risk one. This is a preview of L10's risk tiering, worth flagging here so you don't hardcode a single value across every repo.
Silent gate bypass becomes normalized. One engineer adds to a scan step during a deadline crunch "just this once," doesn't revert it, and now the gate has been off for eight months and nobody noticed because nothing alerted on it. Fix: alert when a required security check is skipped or disabled in a workflow file, treat that diff itself as security sensitive and require a second reviewer.

Terms used.
Shift left: running security checks earlier in the SDLC (ideally pre commit/PR) rather than only at the end, so defects are cheaper to fix. Bounded by the check's speed and precision, not everything can shift all the way left.
Blocking gate (hard gate): a check whose failure stops the pipeline (no merge/deploy) until resolved or explicitly overridden through an audited process.
Advisory gate (soft gate): a check whose failure is recorded (ticket, dashboard, notification) but does not stop the pipeline.
Incremental/diff aware scan: a scan mode that analyzes only changed files or newly added dependencies rather than the entire codebase, trading completeness for speed so it fits a tight budget (PR checks).
Burn in period: a deliberate window (weeks) during which a newly introduced scan runs advisory only so its false positive rate can be measured before it's granted blocking power.
Ephemeral/staging environment: a short lived deployed instance created specifically to give DAST/IAST something to run against, ideally spun up and torn down per pipeline run to avoid state leakage between scans.
SBOM (Software Bill of Materials): a machine readable manifest of every dependency (direct and transitive) in a build artifact, generated at build time and used as the input to SCA gates (see L03).
Gate escape hatch / override: a documented, audited mechanism to bypass a blocking gate for a specific, justified case, distinct from an undocumented, silent bypass, which is a pitfall, not a feature.
Environment parity: how closely a non production environment (staging) matches production's security relevant configuration; low parity makes DAST results unreliable in both directions.

Going deeper., general CI/CD pipeline design patterns this lesson specializes for security gates., workflow syntax, job dependencies, and secrets handling referenced in the artifact above., the equivalent staged pipeline patterns if your org runs Jenkins instead of GitHub Actions., how functional test suites are staged in CI; IAST rides on this same infrastructure (see L06)., how blocking gates interact with release trains and hotfix paths, including override/exception processes.
Sibling lesson, what happens to every advisory finding this pipeline produces: dedup, ticketing, and SLA enforcement.
Sibling lesson, how blocking thresholds get tiered by service risk rather than applied uniformly, and how pipeline placement decisions roll up into org wide tool strategy.


Part 13. Triage At Scale Signal Noise Slas.

L09, Triage at Scale: Signal, Noise, and SLAs.

Intuition.

An ER doesn't treat patients in the order they walk in. It sorts them by how fast they'll die without intervention, and it does that sorting before a doctor ever sees them, a triage nurse with a protocol, not a queue. That's the jump this lesson is about.

Up through L08 you were reading reports. One SAST run, one dependency scan, one pentest writeup, a human being could open the file and reason about each finding individually. That stops working somewhere around a few hundred open findings, and it definitely stops working at 1,000+ findings streaming in continuously from five different tools (SAST, SCA, secrets, DAST, IAST/fuzzing) across dozens of repos and services.

At that scale, "review each finding" isn't a task, it's a fantasy. What replaces it is a system: automated dedup and correlation, a scoring model that turns raw severity into a priority, a queue with SLA clocks attached to each priority tier, an exception process for things that will never be fixed, and a dashboard that tells you whether the system is actually working or just generating motion. Triage at scale is an engineering problem in its own right, you're building a pipeline whose product is attention, spent on the smallest possible set of findings that captures the largest possible share of real risk.

The core tension this lesson resolves: every tool from L02, L07 is individually tuned to maximize recall (don't miss a real vulnerability), which necessarily sacrifices precision (a lot of what it reports isn't real, or isn't worth fixing right now). Triage at scale is the precision layer you build on top, because nobody downstream, not a developer, not a ticket queue, not an auditor, can consume raw tool output directly.

What's actually happening.

Five tools, running on a schedule, produce a firehose. A realistic mid size org, say 40 services, nightly SAST, SCA on every PR, weekly secrets re scan of full git history, DAST against staging, IAST/fuzzing on two crown jewel services, generates numbers like this:

Sum that and you're at 1,200, 2,000+ raw findings a month, every month, forever, on top of whatever backlog already exists. If your remediation capacity is (realistically) a few dozen fixed findings per engineering team per sprint, the queue grows monotonically unless triage removes noise faster than tools add it.

Three things have to happen to that firehose before a human should ever see an item in their queue:

1. Deduplication and correlation. The same underlying issue shows up over and over: SAST flags the same taint path on every nightly run until it's fixed; SCA flags the same CVE in every service that imports the vulnerable package; a re scan after a merge re reports findings that never actually changed. Without a stable identity for "this is the same finding as yesterday," every scan run looks like a new incident. The fix is a fingerprint, a deterministic hash computed from stable attributes of the finding (rule ID, normalized file path, code sink location, CVE+package for SCA), used as the dedup key so a finding has one lifecycle across many scans, not one ticket per scan run.

2. Auto triage before human triage. A layer of rules, not ML, just rules, at least to start, disposes of the easy cases automatically: known test fixtures, unreachable dependency paths, findings in deprecated/archived repos, low severity findings under an established suppression. This is the difference between a human reviewing 1,600 raw findings a month and reviewing the 150, 250 that actually need a judgment call.

3. Severity becomes priority. CVSS score, or whatever severity the tool assigns, is an input, not the output. The output, priority, also has to account for exploitability in your context (is this internet facing, is the code path reachable, is there a public exploit) and business impact (what does this service touch, PII, payments, nothing). Two findings with identical CVSS 9.8 can have wildly different real urgency; a scoring model that ignores that produces an SLA policy nobody trusts, and an untrusted SLA policy gets gamed or ignored.

Once findings are deduped, auto triaged, and prioritized, they get an SLA clock, a deadline tied to priority tier that starts the moment the finding is confirmed (not the moment it's first seen, see the runbook below for why that distinction matters), and the system's job becomes making sure that clock is visible, escalating when it's about to breach, and measuring, in aggregate, whether the org is actually closing the gap between findings in and findings fixed.

The workflow.

The end to end pipeline, from raw scanner output to a closed ticket:

Step 2, 3 in practice: a rules layer.

The auto triage layer is code, and it should be reviewed like code, because a bad rule silently drops real vulnerabilities. A minimal version looks like this:

Two things to notice. First, suppress and escalate are asymmetric in risk: auto suppressing wrongly hides a real vulnerability, so every suppress rule that isn't dead simple (test fixtures) carries and an expires after days, nothing gets suppressed forever without someone re looking. Second, the fingerprint rule is what makes "backlog age" mean anything: without it, every nightly re scan looks like 900 new findings instead of 3 new ones and 897 recurrences of ones you already know about.

Step 4: risk adjusted priority, not raw CVSS.

This table is the artifact of a real decision the security team has to own: what counts as "internet facing," what counts as "reachable" (static call graph? actual runtime coverage from IAST?), and who has authority to move something down a column. Skipping this step and SLA ing on raw CVSS alone is the single most common reason triage programs collapse under their own backlog, every dependency bump gets treated with the same urgency as an unauthenticated RCE, engineers learn to ignore the queue, and the SLA becomes theater.

Step 5, 6: the human queue and ticket routing.

Humans only see what survives steps 2, 4. Each item in the queue gets one of four dispositions:
Confirmed becomes ticket created in the owning team's tracker, SLA clock starts now, assignee is the service owner (from a CODEOWNERS style mapping, not "whoever's free").
False positive becomes disposition recorded with a reason, fed back to the tool/rule owner (this is how you tune the SAST ruleset over time, see L02).
Risk accepted becomes a formal exception: requires a named approver (usually a security lead or the service's eng manager for anything below Critical, and a VP/CISO sign off for Critical), a written justification, and, critically, an expiration date. An exception without an expiration date is a permanent suppression wearing a fig leaf.
Needs more info becomes bounced back to the finding owner with a specific question; doesn't stop the SLA clock, it just runs in parallel with a shorter internal check in.

Produce the artifact.

Three linked documents. In a real org these live together, the runbook and SLA policy are what the security team operates by, the dashboard spec is what a data/platform engineer builds against.
Triage Runbook.
Severity Based Remediation SLA Policy.
Metrics Dashboard Spec.

Together these three documents are the operating system for everything upstream: the runbook says what a human does with a finding, the SLA policy says how fast, and the dashboard says whether the whole apparatus is actually working, the deliverable this lesson asks for isn't "write some queries," it's "define the system well enough that two different AppSec engineers, six months apart, triage the same finding the same way."

Pitfalls.
Alert fatigue disguised as thoroughness. Routing every raw tool finding straight into an engineer's ticket queue with no dedup or auto suppress layer trains engineers to ignore the security label entirely, by the time something truly critical shows up, it's findings item number 400 that week.
SLA gaming. Once SLA compliance is a metric leadership watches, tickets get closed as "fixed" or "false positive" under deadline pressure without real remediation or real verification. Counter: re scan must confirm the fix before a ticket closes (automated, not self attested), and reopened findings get tracked as a distinct, visible metric.
Suppression without an expiration date. A "false positive" or "risk accepted" disposition that never gets revisited is how a real vulnerability sits unaddressed for years under a label that says it's handled. Every suppression needs a review date, full stop.
Severity ratings that ignore business context. Treating a CVSS 9.8 in a dead internal tool the same as a CVSS 9.8 in the public payments API burns the same 72 hour SLA on both, which either exhausts the team or trains them to quietly ignore the SLA. Reachability and asset criticality aren't optional inputs, they're what make the priority band trustworthy.
Tool sprawl without correlation. The same CVE, reported by SCA on 12 different services that all import the same vulnerable shared library, looks like 12 separate findings without a shared fingerprinting scheme, and gets triaged, ticketed, and tracked 12 separate times instead of once with 12 affected assets.
Metrics that measure activity, not risk reduction. "Number of tickets closed this month" goes up even if the team is closing 200 trivial Low findings and ignoring three aging Criticals. MTTR and SLA compliance by severity, not raw throughput, are the numbers that matter.
No clear ownership model. A finding without a mapped owning team sits in an "unowned" bucket indefinitely, this is often the largest hidden chunk of the backlog, and it's an org design failure (see L10), not a tooling failure.
Exception approval with no seniority gate. If any engineer can self approve a risk acceptance on their own Critical finding, the exception process is a rubber stamp, not a control, approval authority has to scale with severity.
Auto suppress rules that are too broad. A rule meant to catch test fixtures written as will also suppress a real credential accidentally committed to a directory named in production code. Suppress rules need the same code review rigor as the scanners themselves.

Terms used.
Fingerprint / dedup key, a deterministic hash of a finding's stable attributes (tool, rule, normalized location, CVE+package) used to recognize "this is the same finding as last scan," not a new one.
MTTR (Mean Time To Remediate), average time from ticket creation (post triage) to verified fix, usually tracked per severity tier.
MTTD (Mean Time To Detect), average time from a vulnerability existing in the codebase to a tool first flagging it; a separate metric from MTTR, upstream of triage.
SLA (Service Level Agreement) clock, the deadline attached to a finding's priority tier; when it starts, pauses, and what breaching it triggers are policy decisions, not defaults.
False positive rate, the share of triaged findings a human disposition as not real, tracked per tool as a feedback signal for tuning that tool's ruleset.
Reachability analysis, for SCA specifically, whether the vulnerable function in a dependency is actually called by your code (via static call graph or dynamic coverage), used to downgrade priority on findings that can't be exploited as shipped.
Backlog age, how long a confirmed, open finding has existed past its SLA clock start; the leading indicator that predicts SLA breaches before they happen.
Risk acceptance / exception, a formal, time boxed, approved decision not to fix a finding within its normal SLA, distinct from ignoring it.
Asset criticality / asset tag, a service level attribute (internet facing, handles PII, internal only, dev only) used alongside CVSS to compute risk adjusted priority.
Suppression, marking a finding as not requiring action (false positive or accepted noise), which should always carry a reason and, for anything non structural, an expiration.

Going deeper.
Ladder context for what a "finding" actually is./owasp top 10/ index.md./software quality metrics/ index.md
Where these findings come from,
Where triage output plugs into the delivery pipeline./cicd pipelines/ index.md./release management/ index.md
Ticketing/ownership mechanics./code review/ index.md./risk management/ index.md
What happens when a Critical finding turns out to be actively exploited rather than just theoretically dangerous./incident response/ index.md
Compliance driven SLA requirements (some regimes mandate remediation timelines by law)./privacy compliance law/ index.md
Scaling this system across an entire org rather than one team's queue, tool strategy, risk tiering, culture:


Part 14. Architect Org Wide Security Program.

L10, The Architect: Designing an Org Wide Security Testing Program.

Intuition.

Every lesson before this one taught you a tool: SAST catches taint bugs, SCA catches vulnerable dependencies, DAST catches runtime misconfigurations, pentest catches business logic abuse a scanner will never see. Individually each one is cheap to justify, "turn on Semgrep, it's free and finds real bugs." The trap is assuming a security program is just the union of all these tools turned on everywhere, all blocking, all the time.

It isn't. At ten engineers, you can run every scanner on every repo and read every finding personally. At two hundred engineers across twelve teams, that same posture produces ninety thousand open findings, four different SAST vendors because every team picked their own, a pentest that happened once in 2019, and a security team of three people drowning in triage. The tools didn't change. The math did.

The architect's job is not "run more scans." It's a portfolio allocation problem: given a fixed budget of security team headcount, engineering tolerance for friction, and audit deadlines, which testing capability goes on which service, enforced by whom, blocking what, and in what order over the next year? Get the allocation wrong and you either bleed engineering trust (blocking builds on noise) or bleed the auditors' trust (a coverage matrix full of holes when SOC2 asks "show me your SAST results for the payments service"). This lesson is about building that allocation deliberately instead of by accretion.

What's actually happening.

A mature security testing program has four moving parts that a single repo view never surfaces:

1. Risk tiering. Not every repo deserves the same testing rigor. A marketing landing page and a payments processing service are not the same risk, and treating them the same either overspends on the landing page or underspends on payments. Tiering assigns each service/repo a risk tier based on data sensitivity, blast radius, and exposure (internet facing vs. internal only), and the tier determines which scans are mandatory, which are blocking, and what SLA remediation gets.

2. Tool consolidation. Organic growth means Team A adopted Snyk, Team B adopted Dependabot, Team C is on Trivy, and nobody can answer "what's our SCA coverage" without querying three dashboards. Consolidation isn't about picking the "best" tool in a vacuum, it's about picking the tool that gives you a single pane of glass for compliance reporting, negotiates a better enterprise contract at volume, and doesn't require three different sets of pipeline YAML to maintain. The cost of consolidation (migration, retraining, losing a tool a team genuinely likes) has to be weighed against the cost of fragmentation (no unified metrics, no unified SLA enforcement, duplicated licensing spend).

3. Culture, security champions. A central security team of 3 5 people cannot review findings for 200 engineers, cannot own remediation for 40 repos, and cannot be in every design review. The scalable model is a security champion embedded per team: not a security expert, but an engineer on that team who gets extra training, a direct line to the security team, and informal authority to triage findings and push back on scope creep in code review. Champions are a force multiplier, without them, the central team becomes a bottleneck that either rubber stamps everything or blocks everything.

4. Compliance drivers. SOC2 and PCI DSS don't ask "do you have good security", they ask for specific, auditable evidence: "show me that code is scanned before merge" (SOC2 CC7.1, CC8.1), "show me that vulnerabilities are tracked and remediated within defined SLAs" (PCI DSS Req 6.3.2, 11.3), "show me penetration test results from the last 12 months" (PCI DSS Req 11.4). A program that isn't explicitly mapped to these controls will pass audits by accident or fail them by surprise. Compliance should shape the roadmap's sequencing, not because compliance is the point, but because "what evidence does an auditor need in month 6" is a forcing function that prevents endless scope debate.

These four parts interact. Risk tiering tells you where rigor goes. Tool consolidation tells you how it's enforced consistently. Champions tell you who keeps it running day to day. Compliance tells you when it has to be done by and what "done" provably means.

There's a fifth part underneath all of them that rarely gets named explicitly: budget as a hard constraint. A security team of three people has, say, 120 person hours a week. Reading every SAST finding personally across 40 repos, running manual triage on every DAST alert, and doing pentests in house all costs hours from that same pool. Every decision in this lesson, which tier gets blocking gates, which tool gets consolidated onto, how many champions get recruited, is really a decision about where those 120 hours go. Treat the program design exercise as capacity planning with a security label on it, not a purity exercise in "what would be ideal." An ideal program that needs 400 hours a week is not a program, it's a wish list. This is exactly the portfolio allocation framing from the Intuition section made concrete: you are choosing which bets get the scarce resource, and a charter that doesn't show its work on that trade off will get rewritten by whoever controls the headcount anyway.

A quick worked version of that math for Meridian: 3 security engineers, 30 productive hours/week each after meetings and on call = 90 hours. Tier 1 (4 services) at full maturity generates roughly 15 25 net new findings/week across SAST+SCA+DAST once blocking gates are live; at 20 minutes of central team triage per finding for the subset champions can't resolve themselves, that's 5 8 hours/week just for Tier 1 steady state triage. Add a quarterly external pentest cycle (scoping, retest coordination, roughly 15 20 hours spread across the quarter it runs) and the SOC2 evidence gathering push in months 5 6 (10+ hours/week for that stretch). That leaves well under half the team's capacity for Tier 2/3 rollout, tool migration work, and champion enablement, which is exactly why Tier 2/3 gets advisory only gates and a slower rollout in the roadmap below, not because those tiers don't matter, but because the arithmetic doesn't support blocking gates everywhere in year one. If your own numbers show Tier 1 alone consuming more than 60% of team capacity, that's a signal to request headcount before committing to the roadmap, not a signal to quietly under deliver on Tier 2.

Every discipline in the maturity model below is a lesson you've already worked through, this rung doesn't teach a ninth testing technique, it teaches how to combine the eight you know:

If any row in your own coverage matrix is empty, that's not a gap in this lesson, it's a gap in rollout, and the fix is to go implement the corresponding lesson on that repo, not to invent a tenth testing discipline.

The workflow.

Designing the program is itself a project. Here's the sequence that works in practice, roughly in order:

Step 1, Inventory. Before you can tier anything, you need a real list of what exists: every repo, every deployable service, its owning team, and, critically, what it touches (customer PII, payment card data, internal only tooling). Most orgs discover this list is wrong the first time they build it; shadow repos and abandoned services show up. Pull this from your source control org (GitHub/GitLab API), not from a wiki page someone stopped updating two years ago. At Meridian, pulling the GitHub org's repo list turned up 61 repositories against a wiki page that listed 38, the extra 23 included a repo, unowned since the engineer who wrote it left eighteen months earlier, that runs monthly against the production payments database via a cron job on someone's old laptop turned server. That single discovery is worth the entire inventory exercise on its own; it's also exactly the kind of Tier 1 exposure a coverage matrix built from the wiki page would never have surfaced.

Step 2, Current state coverage matrix. For every repo in the inventory, record: which scan types run today (SAST/SCA/secrets/DAST/IAST/fuzzing/pentest), which tool, whether it's blocking or advisory, and when it last ran. This matrix is usually depressing, it reveals the four different SAST tools, the repos with nothing running at all, and the "DAST" that's actually a Postman collection someone ran once. That's fine; the point of Step 2 is to see the gap, not to feel good about it.

Step 3, Risk tiering. Assign each service a tier using a small number of concrete signals, not vibes. A workable rubric:

Tier 1 = crown jewels (payments, auth, PII stores). Tier 2 = internet facing but lower sensitivity (marketing site with a lead gen form, internal admin tools exposed via VPN). Tier 3 = internal tooling, no sensitive data, no external exposure. Tiering isn't permanent, a service can be re tiered when its data model changes (e.g., "internal analytics tool" starts ingesting customer emails).

Walking from Step 1 through this rubric: it processes payment card data (Tier 1, automatic), it's not directly internet facing but it holds a standing database credential with production write access (functionally equivalent to +1 severity, a compromised laptop is now a path to the payments database), and it doesn't authenticate end users. Result: Tier 1, full stop, despite looking like a throwaway internal script. This is the case that tiering rubrics exist to catch, "looks unimportant" and "is unimportant" are different questions, and only the second one should set testing rigor.

Step 4, Target state maturity model. For each tier, define what "good" looks like across all eight testing disciplines from L01, L09 (see the discipline table above). This becomes your target, and the gap between Step 2 (current) and Step 4 (target) is your backlog.

Step 5, Tool consolidation plan. Pick one tool per category org wide (one SAST, one SCA, one secret scanner, one DAST), migrate the highest tier repos first, and set a sunset date for the tools being retired. Never rip out an old tool before the new one has run clean on that repo for at least one full cycle, you want overlap, not a coverage gap.

Step 6, Roadmap sequencing tied to compliance. Lay the 12 month plan against your actual compliance deadlines (SOC2 Type II audit window, PCI assessment date) and sequence Tier 1 work first, always. Compliance auditors sample; they will pick your highest risk services to check, not your easiest ones.

Step 7, Champions and governance cadence. Recruit one champion per team, define their time allocation (commonly 10 20% of a sprint), and set a recurring cadence (e.g., monthly champions sync, quarterly maturity review with engineering leadership).

Step 8, Define the exceptions process before you need it. The moment you flip a scan from advisory to blocking, someone will hit a true positive they can't fix before their release deadline (a transitive dependency CVE with no patch available yet, a SAST finding in vendored code you don't own). If there's no pre defined waiver process, the first blocked engineer either goes around the gate (disabling the check, merging with ) or escalates to whoever will unblock them fastest, usually not the security team. Define, in writing, before rollout: who can grant a time boxed exception, what the maximum duration is without re approval, and where exceptions are tracked so they show up in the next audit instead of being discovered by it. This single artifact is often the difference between "blocking" gates that actually hold and "blocking" gates that are blocking in name only.

Step 9, Publish the RACI. For each testing discipline, write down who's Responsible (does the work), Accountable (owns the outcome), Consulted (champions, platform team), and Informed (engineering leadership, compliance). Without this, "org wide program" quietly means "the three people on the security team personally do everything," which is Step 1's inventory problem wearing a different hat, it doesn't scale past the headcount you started with.

Produce the artifact.

The artifact for this lesson is a security testing program charter for a fictional but realistic mid size org, Meridian Health Analytics, 45 engineers across 12 teams, pursuing SOC2 Type II this year with a PCI adjacent payments integration launching in Q3.
Current state coverage matrix (excerpt).

Takeaway visible immediately: and are Tier 1 and have almost no enforced coverage. This is the single most important sentence in the whole charter, it's the thing that justifies the entire roadmap's Tier 1 first sequencing.
Target state maturity model.

This table is the policy. It answers "what does my team need to do" without anyone needing to ask the security team directly, and it's the thing new services get slotted into on day one via the inventory process.
Tool consolidation plan.

Rationale line for the charter: Snyk over Dependabot for Tier 1 because Snyk supports SBOM export required for the PCI assessment; gitleaks rolls out everywhere immediately because it's cheap, has near zero false positive cost, and closes the secrets in git history gap from L04 that the SOC2 pre audit flagged as a finding last quarter.
12 month roadmap tied to compliance drivers.

Notice the shape: Tier 1 gets full coverage by month 4, before the SOC2 observation window even opens in month 6, because SOC2 Type II checks whether controls operated effectively over the observation period, so evidence needs to exist before observation starts, not be scrambled together at the end.
RACI for ongoing operation.

This table is what turns "the security team owns security", a sentence that means nothing operationally, into something a new hire can actually read and know who to ping.
Exceptions process (excerpt from the charter).
A Tier 1 finding blocking a merge may be waived for up to 30 days by the team's security champion, logged in the tracker with: finding ID, justification, planned remediation date, and champion sign off. Waivers beyond 30 days, or any waiver on a Critical/CVSS 9+ finding, require Security Team Lead approval and are reviewed at the monthly champions sync. All open exceptions older than 60 days are escalated to the owning team's engineering manager automatically.

This is deliberately boring. The value of an exceptions process is that it's boring and predictable, a security review three months from now should be able to reconstruct exactly why a given finding was open for six weeks without anyone having to remember the conversation.
Enforcement mechanics (what "blocking" means in the pipeline).

The maturity model's "Blocking, every PR" column is a policy statement; it only becomes real when it's a required status check. A minimal GitHub branch protection snippet for a Tier 1 repo once Step 6 is live:

is the line most orgs skip and regret, without it, the exceptions process in section 6 gets bypassed by anyone with admin rights simply clicking "merge without waiting for checks," which puts you back to informal, unlogged waivers. If a check needs to be bypassed, it goes through the waiver process and a bot or the champion temporarily marks that specific finding as suppressed in the scanner's own suppression file (tracked in git, reviewable in the PR diff), the branch protection rule itself never gets weakened.
Compliance control mapping (sample).

Building this table is usually the single highest leverage hour spent on the whole charter, it's the direct translation from "we do security testing" (unfalsifiable) to "here is the artifact that proves control X operated" (exactly what an auditor's evidence request looks like).

Pitfalls.

Tiering everything Tier 1 to be safe. If thirty of your forty repos are "Tier 1," you haven't tiered anything, you've just renamed "turn everything on" and recreated the resourcing problem tiering was supposed to solve. Tiering only works if it's genuinely differentiated; expect real pushback from teams whose systems get placed in Tier 2 or 3 and who feel undervalued. That pushback is a feature, it means the tiering is doing its job of forcing prioritization.

Consolidating tools before validating parity. Swapping Dependabot for Snyk org wide in one sprint because "Snyk is better" without running them in parallel on your highest risk repo for a cycle first is how you silently lose coverage on a CVE class the old tool caught and the new one configured differently doesn't. Always overlap then sunset (see Step 5).

Champions without authority or time. Naming someone "security champion" as an unfunded mandate, no dedicated time, no real say in their team's sprint planning, produces a title with no function. The champion needs explicit sprint capacity carved out (even 10%) and the standing to say "this PR needs a security review" and have it stick.

Compliance driven theater. Building exactly enough coverage to pass the specific sample an auditor is expected to check, then letting it lapse, is technically passing and actually failing. Auditors often re check the following year, and "it regressed" is a worse finding than "it was never there." Build for the maturity model, let compliance be the sequencing forcing function, not the target itself.

No re tiering trigger. A service tiered "internal, low risk" in January that gets a customer facing feature bolted onto it in June stays untested at Tier 3 rigor unless something forces a re tier. Wire re tiering into your architecture/design review process (see threat modeling), not into a calendar reminder nobody reads.

Treating the roadmap as static. A 12 month roadmap built in January should be revisited quarterly. New compliance requirements, a security incident (see incident response), or a major re architecture will all invalidate sequencing. The charter is a living document, not a one time deliverable.

Ignoring the metrics layer. A program with no dashboard showing coverage by tier, findings by SLA status, and champion engagement is invisible to the leadership who funds it. Tie this into software quality metrics, the same instinct that says "measure code quality" applies to measuring security program health, not just individual finding counts.

Skipping the exceptions process and calling gates "blocking" anyway. A blocking gate with no legitimate escape hatch doesn't stay blocking, it gets bypassed informally the first time it collides with a launch deadline, and once one team learns the bypass exists, it spreads. A documented, time boxed waiver path (Step 8) is what keeps blocking gates credible under real deadline pressure instead of becoming security theater with extra YAML.

Central team as single point of approval. If every exception, every tool onboarding, and every DAST finding review has to route through the same three person security team regardless of tier or severity, that team becomes the bottleneck the champions program was supposed to eliminate. Push low stakes decisions (Tier 3 waivers, routine SCA patch scheduling) down to champions per the RACI, and reserve central team bandwidth for Tier 1 and anything Critical.

Forgetting that consolidation has a people cost, not just a tooling cost. The team that's been using Trivy happily for two years and gets migrated to org wide Snyk loses tacit knowledge (custom suppressions, tuned rulesets) that took time to build. Budget migration time for retraining and rule porting explicitly in the roadmap, don't just budget the vendor contract switch.

Terms used.
Risk tiering, Classifying services into tiers (e.g., 1 3) based on data sensitivity, exposure, and blast radius, so testing rigor scales with actual risk instead of being uniform.
Coverage matrix, A grid of every repo/service against every testing discipline, showing what runs, what tool, and whether it's blocking, the honest current state snapshot.
Maturity model, A defined target state per tier describing exactly which capabilities are required, used as the gap analysis baseline against the coverage matrix.
Tool consolidation, Reducing the number of vendors/tools per testing category org wide to get unified reporting, negotiating leverage, and consistent enforcement.
Security champions, Engineers embedded on each team, given dedicated time and standing, who act as the local extension of a small central security team.
Compliance driver, A specific audit requirement (SOC2 control, PCI DSS requirement) that maps to a testing capability and supplies both justification and deadline for building it.
SOC2 Type II, An audit attesting that security controls didn't just exist on paper but operated effectively over an observation window (commonly 3 12 months), meaning evidence must predate the window, not be assembled after.
PCI DSS, Payment Card Industry Data Security Standard; a compliance regime with explicit testing requirements (Req 6.x for secure development, Req 11.x for vulnerability scanning and pentesting) for anyone touching cardholder data.
SBOM (Software Bill of Materials), A machine readable manifest of every dependency in a build, increasingly required by compliance regimes and enterprise customers as proof of supply chain visibility.
Blast radius, How much damage a compromise of a given service could cause (data exposed, systems reachable from it), a core input to tiering alongside data sensitivity.
Governance cadence, The recurring meeting/reporting rhythm (champions sync, quarterly maturity review) that keeps a program from decaying back into ad hoc after the initial rollout.
RACI, A responsibility assignment framework (Responsible / Accountable / Consulted / Informed) used here to make ownership of each testing discipline explicit instead of implicitly defaulting to the central security team.
Exception / waiver, A time boxed, logged, approved bypass of a blocking gate for a specific finding, used when true positive remediation can't happen before a deadline; the mechanism that keeps blocking gates credible instead of getting silently disabled.
Portfolio allocation, The framing this whole lesson rests on: treating security team capacity, tooling budget, and engineering friction tolerance as a fixed resource to be deliberately allocated across risk tiers, rather than spent uniformly or reactively.

Going deeper.

This lesson closes the ladder, but it's the beginning of an ongoing discipline, not a one time deliverable. A few directions worth pursuing next:
risk management, the general purpose framework this lesson's tiering approach is a specialization of; read it to see how security risk tiering fits into a broader enterprise risk register.
threat modeling, the design time practice that should feed your re tiering triggers; a threat model done at design review is what catches "this internal tool just became customer facing" before it ships.
privacy compliance law, SOC2/PCI are two compliance regimes among several; if the org handles health data (as Meridian does) or EU users, GDPR/HIPAA obligations layer additional testing and documentation requirements on top of what's covered here.
software quality metrics, for building the dashboard layer that makes program health visible to leadership, not just to the security team.
incident response, a security testing program and an incident response plan are two halves of the same posture; a finding your program missed becomes an incident, and incident postmortems should feed back into re tiering and tool gaps.
release management, as you move testing capabilities from advisory to blocking (Step 6 in the workflow), you're changing what "ready to ship" means; coordinate the rollout with however release gates are already governed so you don't create two competing definitions of "green."
cicd pipelines, the mechanical layer underneath Step 6's blocking/advisory decisions; useful if you need to see how gate enforcement, required checks, and branch protection are actually implemented, not just policy.
code review, champions (Step 7) exercise most of their real influence in PR review; pairing this charter with your code review norms is what keeps a "security champion" from being a title with no daily behavior attached.

Related corpus concepts that this program design touches without teaching directly: owasp top 10 (the vulnerability taxonomy the coverage matrix is scanning for), secrets management (what happens after a secret is found and rotated, not just detected), and web auth and security headers (common Tier 1/2 findings your DAST rollout in Step 6 will surface immediately).

The honest measure of whether this charter worked isn't "zero findings", it's whether, a year from now, a new Tier 1 service gets the right testing automatically because it landed in the inventory and tiering process, instead of because someone remembered to ask.


Part 15. Debug.

Security Testing: Debugging at Staff Level.
When the scanners lie, the pipeline flaps, and a "confirmed critical" turns out to be nothing, how a staff engineer diagnoses the testing apparatus itself, not just the app under test.

Here is the twist that makes debugging in this domain different from debugging a normal service: the thing that's broken is usually not your application. It's your instrument. A SAST report screaming eighty criticals, a DAST scan that finds nothing on a demonstrably vulnerable app, a dependency alert that pages you at 2 a.m. for a CVE in code you never call, these are failures of the testing layer, and the bug is in how you're measuring, not in what you're measuring. The staff engineer's core move here is a kind of double vision: is this a real vulnerability, or is my tool wrong? Getting that question right, fast, is the whole game. Get it wrong toward "the tool is always right" and you burn weeks chasing ghosts and lose the team's trust in security entirely. Get it wrong toward "the tool is always noise" and you rubber stamp a real SQL injection to production with a comment next to it.

This builds directly on the triage skill from L02, reading a taint flow and mentally executing it, and the tool coverage map in tools.md. Read those first; this doc is about what to do when the tools misbehave.

How this layer fails.

Security testing has its own characteristic failure modes, distinct from the vulnerabilities it hunts. Learn to recognize these by shape, because each demands a completely different response.
The false positive flood. A scanner suddenly reports dozens of findings that are all the same underlying non issue, almost always sanitizer blindness: your codebase has a custom validatePath or escapeForShell helper the tool doesn't model, so every call site downstream lights up. The pipeline goes red, the team's trust craters, and the real findings drown in the noise. This is the single most common failure of a running security program.
The false negative, the bug the tool never saw. The scariest failure, because it's silent. SAST misses it because it lives behind dynamic dispatch, reflection, eval, config driven routing, or a framework sink the rule set doesn't model. DAST misses it because the crawler never reached that route. SCA misses it because it's a zero day with no CVE yet. Absence of a finding is never proof of absence of the bug, it's proof your tool's model didn't reach it.
Confirmed that wasn't. A finding traced, ticketed, and escalated as "confirmed critical" that turns out to be unreachable in production, the route is feature flagged off, the source isn't actually attacker controlled, or a compensating control the trace didn't account for sits outside the code path. You've spent an incident's worth of energy on a non event.
Scanner flakiness / non determinism. The same commit passes the scan on one run and fails on the next. Root causes: an unpinned ruleset that silently updated, a scan timeout that truncated analysis on a slow runner (partial analysis = missing findings, not a clean bill), a nondeterministic crawl order in DAST, or a shared staging environment whose state changed between runs. A flapping security gate is worse than no gate, it teaches the team to hit "re run" until green.
Environment drift between scan and reality. DAST scanned staging; staging has debug mode on, different security headers, a different reverse proxy, and self signed TLS. Every "finding" and every "clean" is now suspect because you tested a configuration that doesn't exist in production. The mirror image also bites: a scan against prod like config that flags a header the CDN actually injects at the edge.
Reachability mismatch. The finding is technically real, the taint path exists in source, but the code is unreachable from any attacker controlled entry point, so the "critical" is a backlog item. Or the inverse: the tool rated it low because it couldn't see that the "internal" endpoint is actually exposed through a misconfigured gateway.
Suppression rot. An inline suppression tied to a specific sanitizer call goes stale the instant someone deletes or moves that sanitizer. Now you have a real vulnerability wearing a comment that says "safe," and the tool dutifully stays quiet about it. Suppressions decay into false negatives.
CVSS driven panic. A dependency alert with a raw CVSS 9.8 pages the on call, who escalates, but CVSS deliberately excludes whether the path is reachable in your app. The score is a property of the vulnerability in the abstract, not of your exposure. Treating the number as your priority is how a program burns its credibility crying wolf.

The triage sequence.

The first fifteen minutes decide whether you spend the day fixing a bug or chasing a phantom. The order below is not arbitrary, each step is placed to disqualify the cheapest to rule out failure mode first, so you never do expensive work on a finding that a thirty second check would have killed.
Reproduce the finding deterministically, before anything else. Re run the exact scan, same ruleset version, same commit, same target. If it doesn't reproduce, you have a flakiness problem, not a vulnerability problem, and the two need opposite responses: don't triage a finding that won't stand still. This comes first because everything downstream assumes a stable signal, and building a trace on a flapping finding wastes the most time of any mistake here.
Confirm what version of the tool and rules produced it. Pin down the ruleset/feed version and the tool version. A "new" critical that appeared with no code change is usually a ruleset update, not a new bug, and that reframes the entire investigation from "what did we break?" to "what did the rule start flagging?" This is step two because it's a five second check that reclassifies a huge fraction of surprise findings.
Establish reachability, is the source actually attacker controlled and the code actually live? Before you trace sanitizers, ask the cheaper question: can an attacker even get here? Is the route wired up, un flagged, and reachable from an untrusted entry point? A perfect taint path in dead or admin only hardcoded code is not an emergency. Reachability comes before the detailed trace because it can disqualify the finding wholesale in one glance at the router.
Now trace the flow, source to sink, hop by hop. Only once the finding is stable, version explained, and reachable do you spend the expensive attention: walk the taint path and look for a sanitizer the tool didn't model. This is L02's core skill, and it's step four because it's the most costly step and you want to have eliminated the cheap explanations first.
Check the environment the finding came from. Especially for DAST/runtime findings: was this staging with debug on? Does the flagged header get injected at the edge in prod? Does the "clean" result come from a config that doesn't match production? Environment mismatch can turn both a finding and a clean bill into noise.

The discipline is cheap disqualifiers first. Juniors invert this, they see "critical SQLi" and immediately deep dive the taint flow (step 4), only to discover an hour later that it didn't reproduce (step 1) or the route is dead (step 3). Every step you do out of order is attention spent on a finding that a later, cheaper step would have killed.

Localizing the fault.

The search space question in this domain is unusual: you're often bisecting to find why the tool's output changed, not where a runtime bug lives. The move is always to cut the space in half with one decisive cut.
Bisect the noise: is it the tool, the rules, or the code? When findings spike, hold two of the three constant and vary the third. Run the previous ruleset version against the current code: if the flood vanishes, it's a rules change, not your code. Run the current ruleset against a previous commit: if the flood persists, it's the rules; if it disappears, your code introduced the pattern. Two runs collapse "eighty new criticals" into a definite cause.
Bisect a suppression regression with git. A finding that "should" be suppressed but isn't (or vice versa) is a shaped problem: find the commit where the sanitizer moved or the suppression's anchor drifted. Because suppressions are line and rule scoped, the breaking commit is usually the one that touched the sanitizer, not the one that touched the suppression comment.
Bisect DAST coverage by seeding the crawler. If DAST finds nothing on a route you know is vulnerable, the fault is almost always coverage, not the app. Cut the space by handing the scanner an authenticated session and a direct seed URL for that route. If it now finds the bug, the fault was the crawl (auth wall, JS heavy flow, unlinked route); if it still finds nothing, the fault is the scan config or the rule.
Bisect reachability with the call graph. For "is this dependency CVE real for us?", the halving cut is the call graph: does any path from your entry points reach the affected function? One reachability query splits "300 dependency alerts" into "the handful we actually call" and "the noise."
Bisect environment drift by diffing configs. When staging flags something prod doesn't (or vice versa), diff the two configurations directly, headers, TLS, proxy, debug flags, feature flags. The finding lives in the delta, and the delta is usually three lines long.

The hard bugs.

Every domain has its nightmares. Here are the ones that eat days.
The unreachable "critical" (the phantom emergency). A finding traced clean, escalated hard, war room spun up, and it's behind a feature flag that's off in prod, or the source is a build time constant the tool mistook for user input. It corners you because everything about it looks real; the taint path is genuine. A staff engineer defuses it by making reachability a mandatory field on every confirmed finding before escalation, "reachable from which untrusted entry point?" If that question has no answer, it's not a critical, it's a backlog item. The escalation criterion is exposure, never the tool's severity label.
Suppression rot masking a real bug (the silent killer). The most dangerous bug in the domain, because the tool has been told to stay quiet. A sanitizer got refactored away, but the comment three lines up still says "validated above." The tool trusts the comment; the vulnerability ships. You corner this only with periodic re validation of suppressions, treat every suppression as decaying, re run scans with suppressions disabled on a schedule, and diff. Suppressions must reference why they're safe in a way that breaks loudly when the reason disappears, not a bare rule ID silence.
The scanner heisenbug (flaky gate). The scan passes locally, fails in CI, passes on re run. Classic causes: a scan timeout on a slow runner silently truncating analysis (so "fewer findings" is missing findings, not no findings), an unpinned ruleset updating mid week, or DAST's nondeterministic crawl order. You corner it by making the scan deterministic and observable: pin every version, fail loudly on timeout/truncation rather than reporting a partial clean, and log the ruleset version and analyzed file count on every run so a short run is visibly a short run.
The environment drift false clean. DAST reports the app clean; the app is not clean. It scanned staging, which had a permissive CORS config and debug endpoints that prod doesn't, but also a WAF in front that ate the attack payloads prod wouldn't. The "clean" is an artifact of a configuration that ships nowhere. Corner it by scanning a build that is byte for byte the production config, and by treating any config delta between scan target and prod as invalidating the result until proven otherwise.
The chained low severity blind spot. Two findings each rated "Low", an arbitrary file read path traversal and an insecure deserializer, that individually get backlogged and together are remote code execution: the traversal reads a file the deserializer then loads. No single finding tool catches this because it triages each in isolation. A staff engineer corners it by triaging findings in the context of what's near them, especially reading + execution primitives in the same service, and by having humans (pentest, see L07) specifically hunt chains that automation rates as separately harmless.

False trails.

These symptoms reliably send people at the wrong cause. Recognizing them is a staff level shortcut.
"Eighty new criticals appeared, we must have introduced a huge regression." Almost always a ruleset update, not your code. Check the rules version before you touch the code. The tell: the findings cluster around one rule or one code pattern that's existed unchanged for months.
"The tool says High, so it's our top priority." Tool severity is a property of the bug class, not your exposure. A High in admin only code fed a constant outranks nothing; a Medium reflected XSS on the public login page is the actual fire. Priority is severity no reachability no exposure, the label alone is a false trail.
"The scan is clean, so we're secure." A clean scan means the tool's model didn't find anything it can see, it says nothing about dynamic dispatch, unreached routes, business logic, or zero days. "Clean" is a statement about tool coverage, not about safety.
"CVSS 9.8, drop everything." The score describes the vulnerability in the abstract; it excludes whether the affected code is reachable in your app. Run the reachability check before you run the war room. Most 9.8s in your dependency tree are in functions you never call.
"It reproduced once, so it's real." In a flaky scan situation, one reproduction among several clean runs points at non determinism (timeout, crawl order, shared state drift), not a stable vulnerability. Chase the flakiness first; a finding that won't stand still isn't ready to triage.
"The finding moved to a different line after a refactor, so it's a new bug." Line anchored findings drift when code moves. Diff the actual taint path, not the line number, it's usually the same finding wearing a new address.

When to stop debugging.

Root causing is a luxury that a live, exploitable exposure does not afford you. The staff judgment is knowing when to stop understanding why and start containing what.

Mitigate first / rollback first when the exposure is live and reachable. If a confirmed, reachable vulnerability is exposed in production, an unauthenticated SQLi, a leaked live credential, an actively exploitable SSRF, you stabilize before you root cause. The order is: cut the exposure (rotate the credential, pull the route, roll back the deploy, drop a WAF rule in front), then investigate at leisure. For a leaked secret specifically, this is non negotiable and has a fixed order: rotate first (the key is live until you kill it), purge history second. Debugging a live exposure while it's still exploitable is optimizing the wrong variable, every minute of investigation is a minute of open attack window.

Keep root causing when the finding is contained, unreachable, or non production. A finding behind a feature flag that's off, in an internal only tool, or caught pre merge is not an emergency, here the expensive thing is a bad fix or a false escalation, so slow down and trace it properly.

Preserve evidence while you stabilize. The mistake under pressure is to nuke the crime scene: force pushing over the leaked secret commit, rolling back and wiping the vulnerable build, restarting the box that holds the attacker's footprints. Before you mitigate, capture what you'll need for the postmortem and any potential incident response, snapshot the logs, note the exact vulnerable commit SHA and scan output, preserve access logs for the exposure window, screenshot the finding. Rotate the secret and keep the record of where it leaked; roll back the deploy and tag the bad build for analysis. Mitigation and evidence preservation are not in tension, you do both, mitigation for the attacker, evidence for the learning. Hand off to incident response the moment "we might be exploited" becomes plausible; that discipline owns the evidence and comms side while this one owns the find and fix side.

The meta signal that it's time to stop debugging and stabilize: when you catch yourself deepening your understanding of a live exposure without reducing it, stop. Understanding is for after the bleeding stops.

See also.
Tools, the instrument panel these failures happen on
Concepts Ladder, the rung structure this debugging sits within
L02, Reading a SAST Report, the per finding trace skill this doc assumes
L09, Triage at Scale, signal/noise, suppression hygiene, and SLAs at volume
incident response, where a confirmed live exposure hands off
threat modeling, reasoning about reachability and blast radius before the scan runs


Part 16. Tools.

Security Testing: Tools.
The staff engineer's instrument panel, what each scanner class actually answers, how to wield it past the tutorial, and the one blind spot that will burn you if you forget it.

The mistake juniors make with security tooling is treating it as a single button labeled "find the bugs." There is no such button. Each tool class answers exactly one kind of question, sees exactly one slice of your system, and is structurally blind to everything else. A SAST scanner can read every line of your source and still have no idea whether that line is reachable from the internet; a DAST scanner can prove an endpoint is exploitable from the outside and never be able to point you at the line to fix. The staff skill is not running more tools, it's holding a mental map of which instrument answers which question, and reaching for the right one before the incident, not during it.

Everything below assumes the vocabulary from Concepts Ladder and the Dictionary: source, sink, taint flow, CWE vs CVE vs CVSS, reachability, and the confirmed / false positive / accepted risk verdict trio from L02.

The toolbox at a glance.

Read that table as a coverage map, not a menu. SAST and SCA cover code you can read (yours and your dependencies'). DAST and IAST cover behavior you can only observe at runtime. Fuzzing covers inputs no human imagined. Pentest covers intent, the gap between "working as written" and "working as designed." The domains barely overlap, which is exactly why a mature program runs one of each rather than three of the same kind.

Core tools, deeply.

SAST, the very fast, very literal reader.

What it is. Static analysis reads source, bytecode, or binaries without executing them, builds a model (AST, call graph, dataflow graph), and traces whether attacker influenced data flows from a source to a dangerous sink without hitting a sanitizer. Tools split into two tiers: fast syntactic/shallow taint (Semgrep default rules, ESLint security plugins, Bandit) that run in seconds on every PR, and full interprocedural dataflow (CodeQL, Checkmarx, Fortify, Coverity) that follow values across file boundaries and ship framework models, at the cost of minutes to hours.

How a staff engineer actually uses it. Not "run it and read the report." A staff engineer runs the cheap tier as a blocking PR gate and the expensive tier async off the critical path (nightly / weekly), because gating a PR on a two hour CodeQL run trains developers to hate security. More importantly, they teach the tool their codebase: when the team ships a custom escapeForShell or validatePath helper, they write a one time rule extension or sanitizer allowlist so the tool stops flagging every downstream call site. The junior dismisses fifty false positives one at a time each scan; the staff engineer models the sanitizer once and never re litigates it. They also pin and version the ruleset, an unpinned ruleset that silently updates turns a green pipeline red overnight and destroys trust.

One power move. When a real vulnerability class ships to prod, don't just fix the instance, write a custom SAST rule that matches the pattern and add it to the blocking ruleset. Now the bug can never come back, and every engineer gets the lesson at PR time instead of in a postmortem. Turning one incident into one permanent rule is the highest leverage move in the whole discipline.

Blind spot. SAST cannot tell you whether a flagged path is reachable from the real world. It has no model of your auth, your network topology, your deployment, or whether that route is even wired up. A "High" SQLi in an admin only script fed a hardcoded value outranks nothing; a "Medium" reflected XSS on your public login page is on fire. It's also structurally blind to dynamic dispatch, reflection, eval, and config driven routing, absence of a finding is proof the model didn't reach the code, not proof the bug is absent.

SCA, the inventory that answers "are we affected?".

What it is. Software composition analysis walks your full dependency tree, direct and transitive, and matches every package version against CVE feeds, optionally emitting an SBOM. Your own code is a sliver of what ships; the transitive graph is the rest, and it's the least visible slice of your attack surface.

How a staff engineer actually uses it. They separate two failure modes that juniors conflate: "we have a vulnerable version installed" and "we actually call the vulnerable function." The first is what basic reports and it drowns you in noise, most CVEs sit in code paths you never execute. The better tools (and the staff move) add reachability analysis: does your call graph actually reach the vulnerable function? A critical CVE in a package you import but whose affected API you never touch is a backlog item, not a 2 a.m. page. They also wire SCA to the lockfile, not the manifest, because the manifest lies about transitive versions. And they pre write the answer to "are we affected by $NEW CVE?" by keeping SBOMs queryable, when the next Log4Shell class event hits, the org that can answer in five minutes wins.

One power move. Turn on the malicious package / dependency confusion dimension, not just the known CVE dimension. Configure the registry so internal package names can't be shadowed by a public upload, and scan for newly published packages matching your internal namespace. Known CVE scanning is table stakes; supply chain injection detection is where the current attacks actually live.

Blind spot. SCA only knows about disclosed vulnerabilities with a CVE. A zero day in a dependency is invisible to it, by definition. It also can't judge exploitability in your context, CVSS deliberately excludes whether the path is reachable in your app, so a raw CVSS 9.8 on an unreachable code path will scream at you with no way to know it's harmless without the reachability layer you have to add yourself.

Secret scanning, the credential tripwire.

What it is. Pattern and entropy based detection of credentials, API keys, and tokens committed to source control. Pattern detection catches known formats (an AWS key shape, a Stripe sk live prefix); entropy detection flags high randomness strings that don't match a template.

How a staff engineer actually uses it. They run it in two places with two different jobs. Pre commit is the tripwire that stops the secret from ever landing, cheap, local, fast, and the only layer that actually prevents the leak. CI is the backstop for whatever slipped past a developer who skipped the hook. But the staff move is understanding that catching a secret is only step one: git history is forever, so a leaked credential must be treated as compromised the instant it was pushed, the response is rotate the secret first, purge history second, never the reverse. Scrubbing history on a key you didn't rotate is theater. They also sweep full history exactly once when adopting the tool, because the scary secrets are the ones already sitting in commits from 2021.

One power move. Wire secret detection to automatic revocation where the provider supports it (GitHub's partner program will invalidate a leaked token on push for participating vendors). A secret that's dead the moment it's detected can't be used in the window between leak and human response, which is otherwise measured in minutes for keys scraped off public repos.

Blind spot. It can't catch a secret that doesn't look like one, a high value credential encoded, split across variables, or stored in a format below the entropy threshold sails through. And it says nothing about secrets that never touch git: the ones baked into a container image, a CI log, or an environment variable dump. See secrets management for the half of this problem that lives outside source control.

DAST, attacking your own running app.

What it is. Black box testing against a live target: it sends real HTTP requests and reads real responses, with no source access. It finds the class of bug SAST structurally cannot, misconfigured security headers, TLS problems, auth/session flaws, and injection that only manifests in the deployed configuration.

How a staff engineer actually uses it. The naive DAST run is unauthenticated and finds nothing but the login page. The staff move is authenticated, stateful scanning: feed the scanner a valid session so it can reach the 95% of your app that lives behind login, and give it a seed of real request flows (from your integration tests or a recorded browsing session) so it isn't blindly guessing URLs. They also run it against a production like build, same headers, same TLS config, same reverse proxy, because DAST tests the deployment, and a scan against localhost with debug mode on tells you nothing about prod. Crucially, they scope it hard: an unscoped active scan that starts hammering a shared staging environment, or worse a third party API, is how you cause the incident you were trying to prevent.

One power move. Run DAST against a diff of two environments, scan the current release and the release candidate, and alert only on newly introduced findings. This turns a noisy full app scan into a tight "did this deploy add an exposure?" signal that a team will actually act on, instead of a 400 row report everyone ignores.

Blind spot. DAST can prove an endpoint is exploitable but can't tell you which line of code to fix, no source access, no stack trace. It's also only as good as its coverage: anything it didn't crawl, it didn't test, so a route reachable only through an obscure state machine or a JS heavy SPA flow may never get scanned at all. It sees the front door; it doesn't know how many doors there are.

IAST and fuzzing, the instrumented pair.

What IAST is. Instrumentation embedded inside the running app that watches actual execution while the app is exercised by your existing tests, a DAST scan, or real traffic. Because it sees the runtime path and the code, it correlates "this request" with "this exact sink on this line", DAST's runtime truth with SAST's precision, and a false positive rate lower than either because it observed the flow rather than inferring it.

How a staff engineer uses IAST. They don't buy it to replace SAST/DAST, they layer it on top of an already strong integration test suite, because IAST only sees what your tests actually exercise. No traffic through a code path means no coverage, so IAST's value is directly proportional to the quality of the test suite driving it. If your E2E coverage is thin, IAST is an expensive way to confirm you have thin coverage.

What fuzzing is. Automated, usually coverage guided generation of malformed input to crash, hang, or corrupt a target function, finding bugs no one thought to write a test case for. The coverage guidance is the magic: the fuzzer watches which code paths each input reaches and steers future inputs toward unexplored branches.

How a staff engineer uses fuzzing. They point it at the code that eats untrusted bytes: parsers, decoders, deserializers, protocol handlers, file format readers, anything at a trust boundary. They write a harness, a small function that maps fuzzer bytes to one API call, and they treat fuzzing as a continuous process, not a one shot scan, because coverage guided fuzzers keep finding new paths for days. The staff move is seeding the corpus with real, valid inputs so the fuzzer starts from structurally plausible data and mutates outward, instead of wasting a week rediscovering that your JSON parser rejects random bytes.

Combined blind spot. Both are coverage bound. IAST is blind to paths your tests don't drive; fuzzing is blind to bugs that require valid multi step state it can't reach from a single input, and it excels at crashes/memory safety but says little about logic correctness. Neither finds a business logic flaw, because to the machine the code is working exactly as written.

Pentest and red team, the humans.

What it is. A time boxed, scoped engagement where a human actively tries to exploit the system like a real attacker (pentest), or a stealthy adversary simulation against the org's detection and response capability (red team). Bug bounty makes this continuous and crowdsourced.

How a staff engineer uses it. They spend the budget where automation is structurally blind: business logic abuse (skip the payment step, replay the discount, escalate through a role boundary the tool thinks is fine), and chained low severity issues that individually rate "Low" but combine into RCE. They write tight rules of engagement, scope, allowed techniques, timing, emergency stop, so the test doesn't become the incident. And the staff move is feeding pentest findings back into automation: every business logic flaw a human finds becomes, where possible, an automated regression test or a SAST rule, so you don't pay a human to re find it next year.

Blind spot. It's a point in time snapshot of a moving target, a clean pentest in Q1 says nothing about the vulnerability you shipped in Q2. It's also expensive and doesn't scale to every change, which is precisely why it sits on top of continuous automation rather than replacing it. Humans are the ceiling, not the floor.

Choosing under pressure.

"A CVE just dropped and leadership is asking if we're exposed." SCA first, against your lockfiles, and query the SBOM if you have one, that answers "do we have the vulnerable version installed?" in minutes. Then apply reachability: do we actually call the affected function? Do not start reading source or spinning up DAST; this is an inventory question, and SCA is the inventory tool. The org that pre built queryable SBOMs answers before the org that's still running by hand.

"We're about to ship a major new feature to a public endpoint." SAST on the diff (blocking) catches source becomes sink bugs you wrote; DAST against a production like staging build catches the header/auth/config bugs SAST can't see; and if the feature involves money, roles, or a multi step workflow, book a human pentest for the business logic layer no scanner will touch. Run them in that order because each is cheaper and earlier than the next.

"A credential may have leaked." Treat it as compromised now. Rotate the secret first, that closes the exposure. Then run secret scanning across full history to find every place it landed and purge them, and audit access logs for use in the leak window. History scrubbing before rotation is the classic inverted priority mistake; the key is live until you kill it, no matter how clean the history looks.

"Our SAST report has 300 findings and the pipeline is red." Don't triage 300 things. First separate the tiers: is this the noisy fast/syntactic tool or the high fidelity interprocedural one? Then sort by reachability no exposure, not the tool's severity column, public unauthenticated confirmed at the top, admin only hardcoded at the bottom, and work the top. Most of the pile is sanitizer blindness on custom validators; find the pattern, model the sanitizer once, and watch two thirds of the report evaporate. See L02 for the per finding trace and L09 for doing this at volume.

Setup that pays rent.

The incident is not the time to add logging, and the CVE drop is not the time to build an SBOM. Everything here is cheap to set up cold and priceless when you need it hot.
A queryable SBOM, generated on every build. The single highest ROI pre work in this domain. When the next Log4Shell class event hits, "are we affected?" becomes a database query instead of a week of archaeology across dozens of repos. Generate it automatically, store it, make it searchable by package and version.
Pinned, versioned scanner rulesets. Pin the SAST ruleset and the SCA feed to explicit versions and update them deliberately. An unpinned ruleset that auto updates turns a green pipeline red with no code change, and nothing destroys developer trust in security tooling faster than a gate that fails for reasons the developer didn't cause.
A sanitizer/suppression baseline, checked into the repo. Before you turn on blocking SAST, establish a baseline so the existing backlog doesn't block every PR on day one, and teach the tool about your custom sanitizers up front. Store suppressions in repo, scoped to a line and a reason with an owner, never a global rule disable, so they're reviewable and rot resistant.
Authenticated scan session plumbing for DAST. Wire up the ability to hand a scanner a valid authenticated session before you need a security scan, because standing that up under deadline is how you end up running an unauthenticated scan that tests only your login page and calls it clean.
Secret scanning at pre commit, org wide, with rotation runbooks written. The pre commit hook prevents the leak; the written runbook (rotate then purge, per credential type, with the exact revocation steps) is what lets whoever's on call respond in minutes instead of googling how to rotate an AWS key while the clock runs.
A "one incident becomes one permanent rule" habit. Make it standard that every confirmed vulnerability class produces a custom SAST rule or an automated regression test before the ticket closes. This is what compounds: a program that converts incidents into permanent guardrails gets safer every quarter; one that only fixes instances fights the same bug forever.
Severity to SLA policy agreed in advance. Decide before the findings arrive what critical/high/medium/low each mean in remediation days, who owns exceptions, and what blocks a release versus what's advisory. Negotiating SLAs during an active finding is negotiating with a gun on the table, see L08 and L09.

See also.
Debugging at Staff Level, when the tooling itself is what's broken, and how to diagnose it
Concepts Ladder, the rung by rung route these tools sit on
Dictionary, every term used here, defined
secrets management, the secret handling problem beyond git
supply chain security, SCA's home discipline, dependency confusion and beyond
owasp top 10, the vulnerability classes these scanners are built to find


Part 17. Dictionary.

Dictionary.

SAST (static application security testing), Analysis of source code, bytecode, or binaries without executing them, tracing data flow from untrusted inputs to dangerous operations to flag potential vulnerabilities. Runs early (IDE, pre commit, PR) but is prone to false positives since it can't observe runtime behavior.

DAST (dynamic application security testing), Black box testing that sends real requests to a running application and inspects the responses for vulnerabilities, with no access to source code. Catches runtime and configuration issues SAST can't see, but needs a live target and can't point to the exact line of code responsible.

IAST (interactive application security testing), Instrumentation embedded in a running application that observes actual code execution while the app is exercised (by tests, DAST scans, or users), combining DAST's runtime accuracy with SAST's code level precision.

SCA (software composition analysis), Scanning that inventories third party and transitive dependencies and matches them against known vulnerability databases (CVE feeds), the core technique behind dependency scanning.

SBOM (software bill of materials), A machine readable inventory of every component, library, and version that makes up a piece of software, used to answer "are we affected by this new CVE?" quickly and to support supply chain risk assessment.

CVE (Common Vulnerabilities and Exposures), A standardized identifier for a specific, publicly disclosed vulnerability in a specific product or library, used as the common key that connects scanners, advisories, and patches.

CWE (Common Weakness Enumeration), A taxonomy of vulnerability classes (e.g. CWE 89 SQL Injection, CWE 79 Cross Site Scripting), as distinct from CVE which identifies specific instances. SAST/DAST findings are typically tagged with a CWE.

CVSS (Common Vulnerability Scoring System), A standardized numeric score (0 10) and vector string describing how severe and how exploitable a vulnerability is, used to prioritize remediation, though it deliberately excludes context like whether the vulnerable code path is actually reachable in your app.

Taint analysis / taint tracking, The core technique behind SAST and IAST: marking data from untrusted sources (e.g. user input) as "tainted" and tracing whether it reaches a sensitive "sink" (e.g. a SQL query, a shell command) without passing through proper sanitization.

Coverage guided fuzzing, An automated testing technique that generates malformed or random input and uses code coverage feedback to steer future inputs toward unexplored paths, maximizing the chance of triggering a crash or hang.

Secret scanning, Automated detection of credentials, API keys, and tokens accidentally committed to source control, typically run pre commit and in CI, and often against full git history to catch what's already been pushed.

Entropy detection, A heuristic used by secret scanners that flags strings with unusually high randomness (entropy) as likely credentials or keys, complementing pattern based detection for secrets that don't match a known format.

Pentest / penetration test, A time boxed, scoped engagement where a human tester (internal or third party) actively attempts to exploit an application or system the way a real attacker would, going beyond what automated scanners can find.

Red team / purple team, A red team simulates a real adversary against an organization's detection and response capability, typically without defenders' foreknowledge; a purple team runs the same exercise collaboratively with defenders (blue team) to maximize learning over stealth.

Bug bounty program, An ongoing, crowdsourced program that pays independent researchers to find and responsibly disclose vulnerabilities, complementing scheduled pentests with continuous, adversarially motivated testing.

False positive / false negative, A false positive is a reported finding that isn't actually exploitable or real; a false negative is a real vulnerability the tool failed to catch. Every scanner trades off between these two failure modes.

Triage, The process of reviewing raw scanner output and classifying each finding as confirmed, false positive, or accepted risk, and routing confirmed findings to an owner, the step that turns noisy tool output into actionable work.

Suppression rule / baseline, A recorded decision to ignore a specific finding (or class of findings) going forward, either because it's a confirmed false positive or an accepted risk, so triage doesn't have to be repeated on every scan.

Severity SLA, A policy that ties a maximum remediation time to a finding's severity (e.g. critical: 7 days, low: 90 days), giving triage and remediation a measurable, enforceable deadline.

Risk acceptance / security exception, A documented, time bound decision to knowingly leave a finding unremediated because the cost or disruption of fixing it outweighs the risk, typically requiring sign off from someone with the authority to accept that risk.

Shift left, The practice of moving security testing earlier in the SDLC (into the IDE, pre commit, and PR stages) rather than only at the end, so vulnerabilities are cheaper to fix and less likely to reach production.

Security gate (blocking vs advisory), A pipeline checkpoint tied to a scan's results: a blocking gate fails the build/PR on qualifying findings, while an advisory gate surfaces findings without stopping the pipeline, the choice balances risk against developer velocity.

Attack surface, The complete set of points where an unauthorized user could attempt to enter or extract data from a system, every exposed endpoint, dependency, credential, and input field contributes to it.

Business logic vulnerability, A flaw in the application's intended workflow or rules (e.g. bypassing a payment step, manipulating a discount code) rather than in code level implementation, inherently hard for automated tools to find since the code is "working as written," just not as intended.

Rules of engagement (RoE), The formal document that defines a pentest's scope, allowed techniques, timing, exclusions, and emergency stop procedures, agreed by both the tester and the organization before testing begins.

Dependency confusion, A supply chain attack where a malicious package is published to a public registry using the same name as an internal/private package, tricking a misconfigured build into pulling the attacker's version instead.

Transitive dependency, A dependency of a dependency: a package your code doesn't import directly but that gets pulled in by something you do depend on, often the largest and least visible slice of an application's attack surface.

Pre commit hook, A script that runs automatically before a git commit is finalized, commonly used to run fast secret scanning or lint checks so problems are caught before they ever enter history.

Security champion, An engineer embedded in a product team (not on the security team) who acts as the local point of contact for security practices, helping scale security culture without every team needing a dedicated security engineer.

MTTR (mean time to remediate), A metric tracking the average time between a vulnerability being discovered and being fixed, used alongside backlog age and false positive rate to measure whether a security testing program is actually keeping up.


Part 18. Design.

Design: Security Testing.

Slug: Cluster: security

Scope: SAST, DAST, IAST, dependency/SCA scanning, secret scanning, fuzzing, and pentest as pipeline stages and disciplines; triage, false positives, shifting findings left.

Concepts Ladder.
vulnerability classes and severity (CWE/CVSS)
static analysis sast
dependency scanning sca
secret scanning
dynamic analysis dast
interactive analysis iast
fuzzing
manual pentest and red teaming
triage and false positive management
shift left pipeline placement
remediation workflows and severity slas
org wide program design and maturity

Lesson Table.

Rubric Dimensions.
Can read a SAST finding and correctly judge true/false positive without running the code
Can build and interpret an SBOM and prioritize dependency upgrades by exploitability, not just CVSS score
Can design a secret leak incident runbook (detect, rotate, audit blast radius)
Can configure and interpret an authenticated DAST scan against a live app
Can write a fuzz harness for a real function or endpoint and interpret a crash
Can scope and commission a pentest, and translate a pentest report into engineering tickets
Can place each scanner type correctly in a CI/CD pipeline with appropriate blocking vs advisory gates
Can design a triage workflow that survives thousands of findings without fatigue (dedup, suppression, SLA)
Can articulate what each tool class catches vs misses (SAST vs DAST vs IAST vs pentest coverage gaps)
Can set severity based remediation SLAs and defend a risk acceptance/exception decision
Can design a multi repo, multi team security testing program with a maturity roadmap
Can communicate security testing tradeoffs (cost, noise, coverage) to non security engineering leadership

Crosslinks to Existing Corpus Guides.
owasp top 10
threat modeling
secrets management
web auth
security headers
cicd pipelines
github actions
jenkins
testing in ci
testing strategy
code review
incident response
privacy compliance law
risk management
software quality metrics
release management
