# L04 — Catching It Before It's Committed — SAST, Secrets, and the Security PR Checklist

## Intuition

Picture two versions of the same mistake. In version one, a developer hardcodes an AWS access key to test something locally, means to remove it, forgets, and it merges to `main`. Three weeks later a bot scanning public GitHub repos finds it and someone's cloud bill spikes by $40,000 overnight from crypto-mining instances. In version two, the same developer makes the same slip — but a pre-commit hook on their laptop refuses the commit with `error: AWS Access Key detected in config.py:14`, and they delete the key and swap in an environment variable before anyone else ever sees it.

Nothing about the developer changed between those two stories. What changed is where the mistake was caught. That's the entire premise of this lesson: security defects are not something you review for at the end, they're something you catch at the same moment the code is created — same as a linter catching a typo, same as a compiler catching a type error. If your linter runs in your editor and your security scanner runs in a quarterly audit, you've built two very different feedback loops, and only one of them changes behavior in real time.

This lesson is about closing that gap: wiring static analysis (SAST) and secret scanning directly into the path code has to travel to reach `main`, so that "the scanner would have caught that" becomes "the scanner did catch that, before it was a problem."

## What's actually happening

Three distinct mechanisms are doing work here, and it's worth being precise about what each one actually does, because teams that blur them end up with tooling gaps.

**Static Application Security Testing (SAST)** reads your source code — not running code, not deployed infrastructure, just the text of the program — and pattern-matches it against a catalog of known-dangerous constructs: string-concatenated SQL queries, `eval()` on user input, disabled certificate validation, use of a broken crypto primitive like MD5 for password hashing, XML parsers configured to resolve external entities. It's essentially a linter with a security-specific rule set. Tools like Semgrep, CodeQL, SonarQube, and Bandit (Python-specific) all do this. Crucially, SAST doesn't know if the vulnerable-looking code is actually reachable by an attacker — it flags *patterns*, not *proven exploits*. That's the source of the "noise" problem covered below.

**Secret scanning** is a narrower, higher-precision cousin: instead of looking for dangerous patterns, it looks for strings that match the *shape* of a credential — a 40-character AWS secret key, a `-----BEGIN PRIVATE KEY-----` block, a Stripe `sk_live_` prefix, a JWT with three base64 segments. Tools like Gitleaks, TruffleHog, and GitHub's native secret scanning specialize in this because the failure mode is different from a code-quality bug: a leaked secret is exploitable the second it's pushed to a remote, even if the commit is later reverted, because git history keeps it forever and bots crawl public repos continuously. This is why secret scanning belongs at commit time, ideally before the push even leaves your machine — reverting a bad commit doesn't un-leak a key that already sat in `git log` for five minutes.

**Security-focused code review** is the human layer that neither tool replaces. SAST catches syntactic patterns; it does not catch "this authorization check compares the wrong two IDs" or "this endpoint allows any authenticated user to fetch any other user's invoice by changing a query parameter" — that's a *logic* flaw, not a *pattern* flaw, and it requires a human (or an LLM with actual context on the feature) reading the diff and asking "what happens if the caller isn't who we expect."

The mental model: SAST and secret scanning are the automated floor — cheap, fast, catches the mechanical stuff, runs on every single commit with zero human effort. Security review is the ceiling — catches business-logic and design-level flaws that no pattern-matcher will ever find, but costs a human's attention, so it's reserved for the PR, not every keystroke.

## The workflow

Here's how this actually gets wired into a real repo, end to end.

**1. Secret scanning at commit time (local, pre-commit hook).**

This is the cheapest, highest-value control in this entire lesson, and it should be the first thing you set up because it prevents an *unrecoverable* class of mistake (once a secret is pushed, rotating it is now mandatory — you can't just "fix the code").

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.4
    hooks:
      - id: gitleaks
```

Installed via `pre-commit install`, this runs `gitleaks protect --staged` on every `git commit`, scanning only the staged diff (fast — under a second on most commits). If it finds a match, the commit is blocked locally, before anything touches the network.

**2. Secret scanning again at the PR/push level (server-side, defense in depth).**

Pre-commit hooks are opt-in per developer — someone can `git commit --no-verify`, or simply never run `pre-commit install` on a fresh clone. So the same scan needs to run again server-side, where it can't be skipped:

```yaml
# .github/workflows/security.yml
name: security
on: [pull_request]
jobs:
  secrets:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: gitleaks/gitleaks-action@v2
```

This is the same tool, same rules, just running as a required PR check instead of a local hook. If a secret slips past the local hook, it still can't merge.

**3. SAST as a required PR check.**

```yaml
  sast:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: returntocorp/semgrep-action@v1
        with:
          config: p/owasp-top-ten
```

Semgrep with a community ruleset (`p/owasp-top-ten`, `p/ci`, or a language-specific pack) is a reasonable default: fast, low false-positive rate compared to older tools, easy to write custom rules for org-specific footguns (e.g., "flag any use of our internal `LegacyAuthBypass` helper"). CodeQL is the deeper, slower alternative — it builds a semantic model of the code (a queryable database of data flow), catching things pattern-matching alone misses, like "user input from this HTTP handler eventually reaches this SQL call three functions later," at the cost of longer CI runtimes.

Both are configured to **block the merge on high/critical severity, warn-only on medium/low** — this distinction is the crux of making the gate survivable, covered in detail below and expanded further in L07.

**4. Security-focused code review, guided by a PR checklist addendum.**

Automated tools don't replace the reviewer, they focus the reviewer. A generic PR template asks "does this work, is it tested, is it readable." A security addendum asks reviewers to specifically look at the handful of things scanners are structurally blind to:

```markdown
### Security checklist
- [ ] New/changed endpoints: is authorization checked, not just authentication?
- [ ] User-controlled input: validated/sanitized before use in a query, command, or file path?
- [ ] New dependency added: checked for known CVEs (see L05)?
- [ ] Secrets/config: no credentials in code, all pulled from env/secret manager?
- [ ] Error handling: do failure paths fail closed (deny) not open (allow)?
```

Five items, five yes/no questions a reviewer can answer in under two minutes on a typical PR. This isn't a full threat model (that's L02's job, and only for features that trip the threat-model trigger) — it's a fast, repeatable sweep that catches the "wait, this new `/admin/users/:id` route has no role check" class of bug that SAST will never flag because syntactically the code is fine.

**5. Triage the findings — the step teams skip, to their own detriment.**

A scanner that fires on every PR and gets ignored is worse than no scanner — it trains developers to click "dismiss" without reading. Every finding gets a disposition, recorded, not just clicked away:

| Finding | Verdict | Action |
|---|---|---|
| Hardcoded API key in `test_fixtures.py` | True positive | Fix now — move to env var, rotate the key even though it's a test key (it was still pushed) |
| `subprocess.run(cmd, shell=True)` in deploy script | True positive | Fix now — `cmd` is built from user input via CLI args |
| MD5 used in `cache_key_helper.py` | False positive (context) | Suppress with reason: "used for cache key generation, not security-relevant, no sensitive input" |
| SQL built with string formatting in `report_generator.py` | True positive | Fix now — switch to parameterized query |
| "Insecure randomness" flag on `random.shuffle()` for a card game | False positive | Suppress with reason: "gameplay shuffle, not a security token, cryptographic randomness not required" |

The rule of thumb: **every suppression needs a reason, attached to the code, that survives the next reviewer's "why is this suppressed?" question** — not a silent dismiss in a web UI that leaves no trail. Most tools support inline suppression comments for exactly this purpose:

```python
# nosemgrep: python.lang.security.insecure-hash-algorithm
# Reason: cache key derivation only, no security boundary crosses this value
cache_key = hashlib.md5(payload).hexdigest()
```

That comment does three jobs at once: it silences the specific finding (not the whole file, not the whole rule org-wide), it's version-controlled next to the code it applies to, and it's a permanent, auditable answer to "who decided this was fine, and why" — which is exactly what an auditor or incident responder needs six months later.

## Produce the artifact

Build this against a real repository you control (a side project, a work repo where you have admin rights, or a scratch repo created for this exercise). The artifact has three parts:

**Part 1 — the wiring.** Add both a secret scanner and a SAST tool as either a pre-commit hook, a CI check on pull requests, or both. Minimum bar: one tool from each category (secrets, SAST), producing output on a real PR against real code, not a fresh empty repo where nothing fires. If your repo is genuinely clean, temporarily commit an obviously fake test secret (`AKIAIOSFODNN7EXAMPLE`, AWS's own published example key, is safe to use for this — it's a real *format* match with no real credential behind it) to confirm the hook actually blocks it, then remove it.

**Part 2 — the triage table.** Run the scanners against your real codebase's history or current state, and produce a table like the one above with every finding the scan actually returned: finding, true/false positive, and the specific action taken (fixed, or suppressed with a written reason). Five findings is a fine minimum if your repo is small and clean — the goal is to demonstrate the *triage discipline*, not to prove your codebase is riddled with bugs.

**Part 3 — the PR template addendum.** A `.github/pull_request_template.md` (or equivalent) containing the 5-item security checklist, committed to the repo so it auto-populates on every new PR.

Verification: open (or simulate) a PR against your repo and confirm the CI check appears as a named, required status check — not just a log line buried in a build step nobody reads. If your CI supports required status checks (GitHub branch protection, GitLab merge request approval rules), turn that on for the SAST and secret-scan jobs specifically — otherwise the checks run, fail, and get merged past anyway, which is theater, not a gate.

## Pitfalls

**Turning on every rule at once and drowning in noise.** A fresh SAST integration against an existing codebase of any real size will produce hundreds of findings on day one, most of them low-severity or contextually fine. Teams that try to triage all of it at once burn a week, get discouraged, and quietly disable the tool. The fix: start with a small, high-confidence rule set (critical/high severity only, OWASP Top 10 category), get it to zero, *then* widen scope incrementally. A scanner with 5 real findings that get fixed beats a scanner with 500 findings that get ignored.

**Scanning only on push to `main`, not on the PR.** If the check runs after merge, you've built a very fast incident-detection system, not a prevention system — the vulnerable code already shipped. The check has to gate the merge, not follow it.

**No suppression trail — findings get dismissed in a web UI with no reason attached.** Six months later nobody, including the person who dismissed it, can tell you why. Worse, the next scan run (after a rule update) may re-flag the same "already handled" finding because the dismissal lived in a tool's database, not in the code. Inline suppression comments with a reason, committed alongside the code, survive tool migrations and personnel changes; UI-only dismissals don't.

**Treating a clean secret scan as proof there are no leaked secrets.** Secret scanners only look at what's in the current scan scope — typically the current diff or, if configured, full git history. A secret committed two years ago and never scanned (because the tool was added last month with default shallow scanning) is still live in history and still exploitable. Run a **one-time full-history scan** (`gitleaks detect --source . --log-opts="--all"` scans every commit, not just staged/recent ones) when you first adopt the tool, separate from the ongoing per-PR scan.

**Secret rotation gets skipped because "we caught it before it merged."** If a secret was ever `git add`-ed and `git commit`-ed — even if the push was blocked, even if the commit was later amended or the branch deleted — treat it as compromised if it existed in any local `.git` history that left the machine (pushed to a fork, shared via a bundle, backed up to a cloud-synced folder). When in doubt, rotate; a rotated key costs an afternoon, a leaked key that wasn't rotated costs an incident.

**SAST as a substitute for security review, not a supplement to it.** The most damaging bugs — broken access control, business-logic flaws, trust boundary violations — are almost never things a pattern-matcher catches, because they're not syntactically wrong, they're *contextually* wrong. A team that ships with "SAST is green" as their sole security signal will still get breached by an IDOR (insecure direct object reference) bug that reads perfectly clean to a scanner and is exploitable in thirty seconds by a human. The checklist in step 4 exists precisely because it's the only layer that catches that class of flaw.

**Blocking merges on tools with a track record of false positives, without a fast override path.** If "fix now" is the only allowed outcome and there's no accountable exception process for genuine false positives, developers will find workarounds — disabling the check, force-merging with admin rights, or (worst case) writing code specifically to dodge the pattern-matcher rather than to be more secure. A gate needs a legitimate, fast, logged escape hatch, or it gets bypassed entirely. This is expanded fully in L07's block-vs-warn design.

## Terms used

- **SAST (Static Application Security Testing):** analyzes source code without executing it, matching against known-dangerous patterns (injection, weak crypto, disabled TLS validation, etc.).
- **DAST (Dynamic Application Security Testing):** the runtime counterpart — attacks a *running* application, covered in L06; mentioned here only to distinguish from SAST.
- **Secret scanning:** detects credential-shaped strings (API keys, tokens, private keys) in code or commit history, distinct from SAST because it matches shape/entropy, not logic patterns.
- **Pre-commit hook:** a script that runs locally before `git commit` completes, able to block the commit outright; configured via tools like the `pre-commit` framework.
- **True positive / false positive:** a true positive is a real, exploitable issue; a false positive is a pattern match that isn't actually a security problem in its actual context.
- **Suppression:** deliberately silencing a specific finding, ideally via an inline, version-controlled comment with a stated reason — not a silent dismiss.
- **Required status check:** a CI check configured (via branch protection rules) such that a PR literally cannot merge until it passes — the mechanism that turns a scanner from advisory into enforced.
- **Signal-to-noise ratio:** the proportion of scanner findings that are true positives worth acting on versus false positives that waste reviewer time; the central tuning problem of any SAST rollout.
- **IDOR (Insecure Direct Object Reference):** an authorization bug where an object identifier (like a URL parameter) is trusted without verifying the caller is allowed to access that specific object — a canonical example of a logic flaw SAST cannot detect.

## Going deeper

- Semgrep's own registry of community rules (`p/owasp-top-ten`, `p/ci`, language-specific packs) is the fastest way to get useful SAST coverage without hand-writing rules — start there before reaching for CodeQL's deeper but slower semantic analysis.
- Gitleaks and TruffleHog both support full-history scanning; run one of them once, org-wide, as a one-time audit even if your PR-time scanning is already solid — it answers "is there anything already leaked that we haven't caught yet."
- See [[../owasp-top-10/_index.md]] for the vulnerability categories SAST rulesets are built around — this lesson is the *mechanism* for catching them, the OWASP guide is the *catalog* of what you're catching.
- See [[../secrets-management/_index.md]] for what happens *after* a secret is caught or leaked — rotation, vaulting, and injection patterns that reduce how much damage a single leaked credential can do.
- See [[../code-review/_index.md]] for the general review discipline this lesson's security checklist plugs into as an addendum, not a replacement.
- L05 ([[./L05-dependency-supply-chain-hygiene.md]]) extends this same "catch it before merge" philosophy to a class of vulnerability SAST doesn't touch at all: known-CVE bugs living in your dependencies rather than your own code.
- L07 ([[./L07-cicd-security-gates.md]]) goes deep on the block-vs-warn threshold design and exception process this lesson only sketches — read it before rolling this out to a team larger than a handful of people, since gate design is where most real-world SAST rollouts succeed or fail.
