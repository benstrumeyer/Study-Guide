# L04 — Secrets Don't Belong in Git History

## Intuition

Every other lesson so far in this guide has been about *bugs in code* — a bad taint path (L02), a vulnerable transitive dependency (L03). A leaked secret isn't a bug. It's a physical fact: a real, working credential now sits inside a data structure — `.git`'s object store — that is designed to never forget anything and to be trivially copied.

That distinction matters because it changes the cost curve completely. A SAST finding costs you a code review comment. A leaked AWS key costs you whatever an attacker can do with that key between the moment it's committed and the moment someone notices — and "someone notices" is not guaranteed to be you. GitHub, GitGuardian, and organized credential-harvesting bots all scan public (and increasingly private, breached, or misconfigured-public) repos continuously. The mean time from "secret pushed to a public repo" to "secret used by an attacker" is commonly measured in **minutes**, not days.

The other thing that makes this lesson different: fixing the *file* does not fix the *problem*. If you commit a secret and then delete it in the next commit, the secret is still there — it's in the git object for the earlier commit, reachable via `git log -p`, `git show <old-sha>`, or the reflog, forever, for anyone with clone access. Contrast this with a SQL injection bug: you patch the code, redeploy, the vulnerability is gone. A committed secret behaves more like a vulnerability that's already been exploited by the act of committing it — the only real fix is to treat the credential as burned and issue a new one. Deleting the file is cosmetic. Rotating the credential is the fix.

This lesson teaches you to catch secrets *before* they enter git history (cheap), and what to do in the well-defined, unavoidable case where one gets in anyway (an incident, not a bug ticket).

## What's actually happening

**Two detection strategies, used together:**

1. **Pattern matching (signature-based).** Known credential formats have recognizable prefixes and shapes: AWS access keys start `AKIA[0-9A-Z]{16}`, GitHub personal access tokens start `ghp_`, Slack tokens start `xox[baprs]-`, Stripe live keys start `sk_live_`, private key files contain `-----BEGIN ... PRIVATE KEY-----`. A scanner with a maintained ruleset of these regexes catches the vast majority of real-world leaks with very low false-positive rates, because the format itself is the signal.

2. **Entropy detection (statistical).** Pattern matching only catches *known* formats. Your internal API keys, a customer's database password pasted into a config for "just testing," a JWT signing secret — none of these match a public vendor's regex. Entropy detection flags any string with unusually high randomness (a 32-character mixed-case-plus-digits blob is almost certainly a secret; `"password123"` is low entropy and gets ignored; `"correct-horse-battery-staple"` is medium and often a keyword-list false positive). Entropy is the catch-all net under the pattern-matching trapeze — noisier, but it's the only thing that catches *your* secrets, not just famous vendors' secrets.

Production tools (gitleaks, detect-secrets, trufflehog) combine both, plus a third layer some tools add:

3. **Live verification.** Trufflehog in particular will take a candidate secret and actually attempt to use it (call `sts:GetCallerIdentity` for an AWS key, hit a lightweight authenticated endpoint for a Stripe key) to tell you whether it's *live* right now versus expired/revoked/a fixture. This collapses your triage queue dramatically — a verified-live AWS key is a P0 by definition; an unverifiable pattern match might be a test fixture.

**Why history matters, mechanically:** git is content-addressed. A commit doesn't "contain" a diff — it points to a full tree of blobs, and old blobs are retained as long as any ref (branch, tag) or the reflog points to a commit that references them. `git rm secrets.env && git commit` creates a *new* tree without the file, but the *old* tree — and the blob with the secret — is still in `.git/objects`, reachable by anyone who runs `git log --all -p` or checks out the earlier SHA. Worse: anyone who already `git clone`d or `git fetch`ed before your fix has their own full copy of that history, permanently, on their own disk, in their own CI cache, in their own fork. History rewriting (`git filter-repo`, BFG Repo-Cleaner) can scrub your canonical remote, but it cannot reach into every clone that already exists. This is exactly why remediation is **rotate first, scrub history second (as cleanup, not as the fix)**.

```mermaid
flowchart TD
    A["Secret detected in git history"] --> B["Confirm live<br/>(trufflehog --only-verified)"]
    B --> C["Revoke credential at source of truth"]
    C --> D["Rotate: issue new credential,<br/>update consumers"]
    D --> E["Audit blast radius<br/>(access logs, exposure window)"]
    E --> F["Rewrite git history<br/>(filter-repo / BFG)"]
    F --> G["Postmortem: how did it bypass<br/>pre-commit + CI?"]
```
*The incident runbook's real ordering constraint: history only gets rewritten after the credential is already dead — rewriting first and rotating later leaves a live, working secret sitting in every clone.*

**Shift-left placement — where each check lives and what it's worth:**

| Stage | Check | Blocking? | Catches | Bypassable? |
|---|---|---|---|---|
| Editor / IDE | Inline lint plugin (gitleaks IDE extension) | No — advisory | Typos before you even stage | Trivially (ignore the squiggle) |
| `pre-commit` hook | Local git hook, runs on `git commit` | Locally enforced | Anything before it leaves your machine | Yes — `git commit --no-verify`, or hook never installed on a fresh clone |
| `pre-push` hook | Local git hook, runs on `git push` | Locally enforced | Last chance before leaving the machine | Yes — same escape hatches |
| CI on PR (diff-scoped) | Server-side, runs on every PR | **Yes, should be a required check** | Everything that bypassed local hooks | No — can't push code without CI, if branch protection requires the check |
| CI on merge to main (full-history, scheduled) | Server-side, nightly/weekly | Advisory → tickets | Drift, anything merged before the program existed, hooks that were disabled | N/A, it's retrospective |
| Platform push protection (GitHub secret scanning) | Network-level, at `git push` | **Yes, rejects the push outright** | Known vendor patterns only, org/repo-wide, no opt-out for devs | No — enforced by GitHub itself, not your repo config |

The local hooks are cheap and fast but optional by construction — git will always let a developer skip a client-side hook. That's fine, *as long as* you don't rely on it as your only gate. The rule: **local hooks are a courtesy that saves round-trips; CI + platform-level protection are the actual control.** If your CI check isn't a required status check blocking merge, you don't have secret scanning — you have secret scanning theater.

## The workflow

1. **Pick your tool.** For this lesson: [gitleaks](https://github.com/gitleaks/gitleaks) — open source, single static binary, fast enough for a pre-commit hook, git-history-aware, TOML rule config, active pattern library, widely adopted so PR reviewers already recognize its output format. (detect-secrets is a solid alternative if your org prefers a Python-native baseline-file workflow; trufflehog is worth layering in specifically for live-verification on your scheduled full-history scan.)

2. **Write org-specific rules.** The default ruleset catches AWS/Stripe/Slack/GitHub/etc. It does *not* know your internal token format (e.g., `panelops_live_...` or a JWT signing secret shaped like a UUID). Add custom regex rules for anything your org issues.

3. **Install the pre-commit hook** so every developer gets the check for free on `git commit`, before anything leaves the laptop.

4. **Add a required CI check on every PR**, scoped to the diff (fast — seconds, not minutes) so it doesn't slow down the merge queue, and make it a blocking, required status check in branch protection.

5. **Run one full-history scan, once, on every existing repo before you turn this into policy.** This step is not optional and it is usually the most alarming ten minutes of the whole rollout — it's extremely common to find live secrets from years ago still sitting in history. Budget time for the incident response this will trigger.

6. **Schedule a recurring full-history scan** (weekly is reasonable) as a safety net for anything that slipped past local hooks and CI (e.g., merged via an admin override, or committed to a branch that predates the CI check).

7. **Route every real detection through remediation, not just a Slack ping** — a finding with no owner and no deadline is a finding that will still be open in six months. See the SLA table below.

8. **On any confirmed hit, follow the incident runbook** in the artifact below — rotate before you scrub, always.

## Produce the artifact

Two deliverables: a working scanning config (local + CI), and a one-page runbook for the day a secret actually lands in history.

### 1. `.gitleaks.toml` — pattern + entropy rules

```toml
title = "org gitleaks config"

# Start from the maintained default ruleset (AWS, GitHub, Slack, Stripe, private keys, etc.)
[extend]
useDefault = true

# --- Org-specific pattern rules ---

[[rules]]
id = "panelops-internal-api-key"
description = "PanelOps internal service-to-service API key"
regex = '''panelops_live_[a-zA-Z0-9]{32}'''
tags = ["key", "panelops"]

[[rules]]
id = "generic-jwt-signing-secret"
description = "JWT signing secret assigned to an env var named *_SECRET or *_SIGNING_KEY"
regex = '''(?i)(jwt|signing)[_-]?(secret|key)\s*[:=]\s*['"][a-zA-Z0-9+/=_-]{20,}['"]'''
tags = ["key", "jwt"]

# --- Entropy-based catch-all for unknown formats ---
[[rules]]
id = "generic-high-entropy-secret"
description = "High-entropy string assigned to a var name that looks credential-shaped"
regex = '''(?i)(api[_-]?key|secret|token|passwd|password)\s*[:=]\s*['"][a-zA-Z0-9+/=_-]{16,}['"]'''
entropy = 3.5
tags = ["key", "entropy"]

# --- Allowlist: known-safe fixtures, so real findings don't drown in noise ---
[allowlist]
description = "Test fixtures and generated docs"
paths = [
  '''(.*)?test/fixtures/(.*)''',
  '''(.*)?\.md$''',           # docs may show *example* keys like AKIAEXAMPLE...
]
regexTarget = "match"
regexes = [
  '''AKIAIOSFODNN7EXAMPLE''',  # AWS's own published example key
]
```

### 2. `.pre-commit-config.yaml` — local hook

```yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.4
    hooks:
      - id: gitleaks
        name: gitleaks (secret scan, staged diff)
        entry: gitleaks protect --staged --redact --config=.gitleaks.toml
        language: golang
```

Install once per clone (this is exactly the bypassable, courtesy layer from the table above — cheap, not sufficient alone):

```bash
pip install pre-commit
pre-commit install
```

### 3. CI gate — GitHub Actions, required check on every PR + scheduled full-history sweep

```yaml
# .github/workflows/secret-scan.yml
name: secret-scan

on:
  pull_request:                 # fast, diff-scoped, BLOCKING
  schedule:
    - cron: "0 6 * * 1"         # weekly full-history sweep, advisory -> tickets

permissions:
  contents: read

jobs:
  gitleaks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0        # full history required for accurate scanning

      - name: Run gitleaks (PR diff)
        if: github.event_name == 'pull_request'
        uses: gitleaks/gitleaks-action@v2
        env:
          GITLEAKS_CONFIG: .gitleaks.toml
        # gitleaks-action fails the job (non-zero exit) on any finding.
        # Mark this job as a REQUIRED status check in branch protection —
        # that's what actually makes it blocking, not this file alone.

      - name: Run gitleaks (full history, scheduled)
        if: github.event_name == 'schedule'
        run: |
          gitleaks detect --source . --config .gitleaks.toml \
            --report-format json --report-path gitleaks-report.json \
            --exit-code 0   # don't fail the cron job itself — file tickets instead

      - name: File tickets for scheduled findings
        if: github.event_name == 'schedule'
        run: ./scripts/gitleaks-report-to-tickets.sh gitleaks-report.json
```

**Branch protection requirement (do this or the workflow above is advisory, not blocking):** in repo settings → branches → protect `main` → require status check `secret-scan / gitleaks` to pass before merge, and disallow admin bypass. Also turn on GitHub's own **push protection** (Settings → Code security → Secret scanning → Push protection) as the platform-level backstop from the table above — it rejects the `git push` itself for known vendor formats, before your CI even runs.

### 4. One-page incident runbook — "a secret just got committed"

```
INCIDENT RUNBOOK: LEAKED SECRET IN GIT HISTORY
Trigger: gitleaks/trufflehog/GitHub push-protection finding, or a human report.
Owner: whoever gets paged; escalate to the credential's service owner within 15 min.

1. DETECT  (target: <15 min from alert to acknowledged)
   - Confirm it's a real, live secret, not a fixture/example/rotated-already key.
   - trufflehog can live-verify: `trufflehog git file://. --only-verified`
   - Identify: which system, which permissions/scope, which environment (prod/staging/test).

2. CONTAIN  (target: <30 min)
   - Do NOT force-push a history rewrite yet — that happens last, and only after rotation.
   - If the repo is public: this is now a public-disclosure incident. Loop in security lead.
   - If a CI run or deploy is in-flight using this credential, note it — don't kill blindly,
     understand blast radius first (step 5) before you break something in prod.

3. REVOKE  (target: <1 hr for P0, see SLA table)
   - Deactivate/delete the credential at its source of truth (IAM console, vendor dashboard,
     database user, etc.). "Deactivated" is not enough for some providers if the key can be
     reactivated — prefer hard delete/rotate where the platform supports it.

4. ROTATE  (same window as revoke)
   - Issue a new credential.
   - Update every consumer (env vars, secret manager, CI secrets, teammates' local .env)
     BEFORE the old one is fully killed, to avoid a self-inflicted outage.
   - Confirm the new credential works end-to-end before declaring done.

5. AUDIT BLAST RADIUS  (target: same day)
   - Check the credential's access/usage logs for the FULL exposure window (time of commit
     to time of revocation), not just "since we noticed."
   - Exposure window starts at commit time, not push time — assume local clone risk too.
   - Look for: unfamiliar IPs/user-agents, unexpected API calls, resource creation
     (new IAM users, new S3 buckets, mail-forwarding rules — classic attacker footholds),
     data exfiltration volume anomalies.
   - If repo was ever public (even briefly, even a private repo that was public for an hour):
     assume scraped by bots. Treat as compromised, not "probably fine."

6. REMEDIATE HISTORY  (best-effort cleanup, not the fix — do this AFTER 3+4)
   - `git filter-repo --path secrets.env --invert-paths` (or BFG) on the canonical remote.
   - Force-push, notify all collaborators to re-clone (not just re-pull) — old clones/forks
     still have the secret; rewriting the canonical repo does not reach them.
   - Purge any CI build caches or artifact stores that may have snapshotted the file.

7. POSTMORTEM  (within 5 business days)
   - How did it bypass pre-commit + CI? (No hook installed? --no-verify used? Predates the
     program? New commit type our rules don't cover?)
   - Add a rule/allowlist entry or close the gap in tooling.
   - No blame — the goal is a system that doesn't depend on nobody ever making this mistake.

SEVERITY / SLA TABLE
| Severity | Definition                                      | Revoke+Rotate SLA |
|----------|--------------------------------------------------|--------------------|
| P0       | Verified-live credential, prod scope, public repo | 1 hour             |
| P1       | Verified-live credential, prod scope, private repo| 4 hours            |
| P2       | Verified-live credential, non-prod/limited scope  | 1 business day     |
| P3       | Unverified/likely-expired/test-only fixture       | 3 business days    |
```

Together, the config files (items 1–3) are what stops the *next* leak. The runbook (item 4) is what you execute the day this lesson's premise fails anyway — because it will, eventually, for every org. Save both as `.gitleaks.toml`, `.pre-commit-config.yaml`, `.github/workflows/secret-scan.yml`, and `docs/incident-runbooks/leaked-secret.md` in the real repo.

## Pitfalls

1. **"We deleted the file in the next commit."** The blob is still in `.git/objects` and reachable via the earlier commit SHA or the reflog. Deleting the file fixes the *working tree*, not the *history*. This is the single most common mistake and the reason step 4 of the runbook (rotate) is non-negotiable and comes before step 6 (history rewrite).

2. **Rotating the secret but skipping the history scrub, and skipping the reason-why.** If you rotate but never figure out how the old one got in, the same gap in tooling produces the next leak. Postmortem isn't optional ceremony here.

3. **Force-pushing a history rewrite on a shared branch without warning collaborators.** Everyone who has an existing clone or fork still has the secret in their local `.git` history — rewriting the canonical remote doesn't reach them, and a silent force-push also breaks everyone else's `git pull` (diverged history), which turns one incident into a second, self-inflicted one.

4. **Disabling entropy detection because of false-positive fatigue.** Entropy rules will flag UUIDs, base64-encoded test fixtures, and lorem-ipsum hashes. The fix is an **allowlist for known-safe paths/patterns**, not turning off the only detector that catches secrets with no known vendor format (which is most of your *own* org's secrets).

5. **Scanning only application source, not config/infra files.** Real leaks routinely hide in `docker-compose.yml` (inline `environment:` values), Terraform state files, `.env.example` files someone "temporarily" filled with a real value, Postman/Insomnia collection exports, and Jupyter notebook cell *outputs* (which get committed even when the source cell looks clean). Point the scanner at the whole repo, not a source-code subfolder.

6. **No baseline/allowlist mechanism at all.** Without one, every legitimate test fixture (a dummy AWS key used only in unit tests) blocks CI forever, and the team's rational response is to disable the scanner entirely — the tool dies from friction, not from being wrong.

7. **A detection with no owner.** A Slack message that says "hey gitleaks found something in that PR" with no assigned owner and no SLA clock starts is a finding that quietly ages into next quarter. Route every real hit into a ticket with an owner and the SLA table above — this is remediation-workflow discipline, not just tooling (see L09 for the general triage-at-scale version of this).

8. **"It's a private repo, so it's fine."** Private-repo scope reduces exposure, it doesn't eliminate it — any laptop compromise, any CI runner with build-log exposure, any insider, any misconfigured `repo:` visibility toggle turned it public even briefly. Treat "private" as reduced likelihood, not zero risk, when scoping severity.

9. **Deactivating instead of truly revoking.** Some platforms let a "deactivated" API key be reactivated by anyone with console access, including an attacker who already compromised the account that owns it. Prefer hard delete/full rotation over toggles wherever the provider supports it.

10. **Coverage gaps: forks, vendored copies, and archived repos never get scanned.** A scheduled sweep that only targets `main` on actively maintained repos misses the fork someone made two years ago, or the archived repo nobody remembers exists. Secret-scanning coverage needs an inventory, not just a per-repo config — this is exactly the org-wide-program-design problem covered in L10.

## Terms used

- **Secret-scanning** — automated detection of credential-shaped strings (API keys, tokens, passwords, private keys) in source code, config, or git history, via pattern matching, entropy analysis, or both.
- **Pattern/signature detection** — regex matching against known vendor token formats (e.g., `AKIA...` for AWS). Low false-positive rate, but only catches known formats.
- **Entropy detection** — statistical flagging of high-randomness strings assigned to credential-shaped variable names, used to catch unknown/internal secret formats that don't match any published pattern.
- **Live verification** — actively testing whether a discovered candidate secret still authenticates against its real service, collapsing "is this a fixture or a live credential" from a human triage question into an automated one.
- **Blast radius (audit)** — the scope of what a compromised credential could have accessed or done during its exposure window; auditing it means checking access/usage logs for that entire window, not just "since discovery."
- **Shift-left (pipeline placement)** — running a check as early in the SDLC as feasible (editor → pre-commit → CI → platform) so the cost of a finding is paid before the code ever leaves the developer's machine, rather than after deployment.
- **Blocking vs. advisory gate** — whether a failed check prevents the action (merge/push) outright, or merely produces a ticket/notification for later follow-up. Local git hooks are inherently bypassable and thus advisory in practice; a required CI status check or platform push-protection is the actual blocking control.
- **History rewrite (BFG / `git filter-repo`)** — tooling that rewrites git history to remove a blob from every commit that references it, requiring a force-push to the canonical remote. Necessary cleanup, but does not reach existing clones/forks and is never a substitute for credential rotation.
- **Allowlist / baseline** — an explicit list of known-safe findings (test fixtures, documentation examples) that a scanner should not re-flag, distinct from ignoring or disabling a whole rule class.
- **Severity SLA** — a mapping from finding severity to a maximum allowed time-to-remediate (e.g., P0 verified-live prod credential in a public repo → 1 hour), used to make remediation-workflows-and-severity-slas measurable rather than aspirational.
- **Push protection** — a platform-level (e.g., GitHub) control that inspects content at `git push` time and rejects the push itself if it matches a known secret pattern, enforced outside of and in addition to repo-level CI configuration.

## Going deeper

- **[[secrets-management]]** — the sibling discipline to this lesson: how to *store and issue* secrets correctly (vaults, short-lived credentials, env injection at runtime) so there's less to leak in the first place. This lesson is about catching leaks of secrets; that guide is about reducing how many long-lived secrets exist to leak.
- **[[cicd-pipelines]]** and **[[github-actions]]** — the mechanics of wiring a required, blocking status check into branch protection, referenced directly in the CI artifact above.
- **[[incident-response]]** — the general incident-handling framework this lesson's runbook is a specialized instance of; useful if you need to escalate a leaked-secret incident into a formal org-wide incident process.
- **[[threat-modeling]]** — useful for reasoning about blast radius *before* an incident: what could this specific credential actually reach, and is that scope itself the thing to fix (least privilege) independent of the leak.
- **[[risk-management]]** — the severity/SLA framing in this lesson is a small instance of the general risk-tiering discipline covered there.
- **[[code-review]]** — human reviewers are a real, if unreliable, backstop; worth knowing what a reviewer should flag on sight (any string that looks like a credential, any `.env` file in a diff) versus what to leave to tooling.
- Sibling lesson **[L03 — Your Dependencies Are Your Attack Surface](./L03-dependencies-are-attack-surface.md)** — a different "supply chain" risk with the same shape: something enters your repo/build that you didn't author and can't fully see, and you need automated, continuous scanning rather than one-time manual review.
- Sibling lesson **[L08 — Wiring It Into the Pipeline](./L08-wiring-into-the-pipeline.md)** — goes deep on shift-left-pipeline-placement as a general problem across *all* scan types (SAST, SCA, secrets, DAST), not just this one.
- Sibling lesson **[L09 — Triage at Scale: Signal, Noise, and SLAs](./L09-triage-at-scale-signal-noise-slas.md)** — goes deep on remediation-workflows-and-severity-slas as a general problem: how do you route thousands of findings across many scanners without an owner-less backlog.
- Sibling lesson **[L10 — The Architect: Designing an Org-Wide Security Testing Program](./L10-architect-org-wide-security-program.md)** — covers the coverage-gap pitfall above (forks, archived repos, vendored copies) at the program-design level: building an inventory so "did we scan everything" has a real answer.
