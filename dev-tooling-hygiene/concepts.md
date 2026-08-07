# Concepts — Dev Tooling Hygiene

Speed is not the problem. Moving fast on solo projects is a real skill and this guide will never
ask you to give it up. The argument here is economic, not moral: a small number of tooling habits
are **free to build now and expensive to retrofit later**. The expense is not paid while you are
prototyping — it is paid at the *cutover*, the day your habits meet someone else's policy. A staff
engineer put it plainly: *"if your entire dev workflow is 'yolo' dependent, it will be very painful
to cut over."* Every reflex you build on `--dangerously-skip-permissions`, on plain `--force`, on a
prod credential sitting in a `.env` two directories from your editor, is a reflex you will have to
unlearn under deadline pressure inside an org that will not let you keep it. Building the habit now
costs minutes. Unlearning it later costs weeks, and it costs them at the worst possible time —
during onboarding, during an audit, during an incident.

The second half of the argument is that the list is short. This is not "adopt every control ever
invented." It is roughly: don't build reflexes on bypass flags, don't hold credentials you don't
need, keep your undo path intact, and verify before you claim. Nearly everything else is contextual —
a solo prototype genuinely is not a bank, and treating it like one is its own waste. This guide is
explicit at every rung about which habits are universal and which are situational, so you can spend
your hygiene budget where it actually returns.

**Companion guides.** This one is about *the daily tooling habits of one engineer at the keyboard* —
what runs on your machine, with what authority, and what that trains into your fingers. For
reviewing code an AI already wrote, see [hardening AI-generated code](../hardening-ai-generated-code/_index.md).
For governing agents at org scale, see [processes](../processes/_index.md). For the rule catalogue
itself, [occupational hazards](../occupational-hazards/_index.md); for branch and history mechanics,
[git workflow](../git-workflow/_index.md); for secret storage and rotation,
[secrets management](../secrets-management/_index.md); for the sanctioned human path into production,
[production access discipline](../production-access-discipline/_index.md); for the shape of
environments themselves, [environments](../environments/_index.md).

---

## Rung 1 — [Beginner] Hygiene Is an Economic Argument, Not a Moral One

**Cluster:** Framing and cost model
**Handle:** Write down the three fastest things you currently do that a real org would forbid. Don't change them yet — just name them.

The useful mental model is *cutover cost*. Every workflow habit has a price tag that is invisible
while you work alone and becomes visible the moment a policy, a teammate, or a scale threshold
arrives. A habit built on a bypass flag has a high cutover cost because the flag is the load-bearing
part: remove it and your entire loop stalls, because you never built the allowlist, never learned
which prompts were the meaningful ones, never developed a sense for which actions deserve a
second's thought. A habit built on scoped approvals has near-zero cutover cost — the org's policy
just replaces your policy and nothing about your day changes. Same speed today, wildly different
price later. That asymmetry is the whole guide.

The other half of the frame is *recoverability*, which is orthogonal to speed. Fast and reversible
is excellent and you should do more of it. Fast and irreversible is the only category worth
worrying about: a dropped production table, a force-pushed branch nobody else had, a leaked key
already scraped by a bot. Sort your actions on that axis rather than on how careful they feel. Most
of what you do on the droplet is recoverable in minutes. A handful of things are not, and those are
the only ones that need ceremony. Honest caveat: this rung is universal framing but not universal
practice — the *specific* controls that follow are worth different amounts to a solo prototype than
to a regulated shop, and this guide will keep saying so.

## Rung 2 — [Novice] The YOLO Catalogue

**Cluster:** Affordances and substitutes
**Handle:** Pick the one skip-the-check flag you type most often and find its scoped substitute this week.

There is a family resemblance across every "just skip the check" affordance: skip-permission modes
on AI coding agents, `git push --force`, `git commit --no-verify`, disabling TLS verification to get
past a cert error, reflexive `sudo`, `--yes`/`--force` on destructive CLIs, `// @ts-ignore` and
disabled lint rules to ship, and `curl … | sh` installs. Each one is reasonable in the moment,
because each one removes friction that is genuinely in your way *right now*. That's why they're
sticky. The problem is that they are all the same shape — they convert a specific, narrow question
("may this one thing happen?") into a blanket answer ("everything, yes"), and the blanket answer is
what your fingers memorize.

The productive move is not abstinence, it's substitution. Almost every item in the catalogue has a
scoped equivalent that costs the same keystrokes: `--force-with-lease` instead of `--force` (with
the honest caveat that a `git fetch` immediately beforehand quietly defeats its protection); a
per-command allowlist entry instead of a global permission bypass; a pinned checksum or a package
manager instead of piping a URL into a shell; fixing the one type error rather than turning the
check off; `sudo` on the one command rather than a `sudo -i` session you forget you're in. The
substitute is not slower — it just answers a narrower question. That narrowness is the entire
transferable asset.

## Rung 3 — [Novice] Your Machine Is an Environment

**Cluster:** Local trust boundary
**Handle:** List what on your laptop can reach the droplet or a production datastore right now — SSH keys, tunnel configs, Tailscale ACLs, saved DB clients.

Developers instinctively treat "local" as outside the system — a scratchpad, not an environment.
But your laptop has installed software, running daemons, network reach, and credentials, which is
exactly the definition of an environment; it's just one with no change control and no monitoring.
With Tailscale and Cloudflare tunnels in the picture, local reach isn't even bounded by what's on
your network — a machine in a coffee shop can hold a stable, authenticated path to a droplet. That
is a fine setup. It just means the honest question is not "is my laptop secure" but "what is the
blast radius of this machine being wrong" — wrong meaning compromised, or just you typing the right
command in the wrong terminal tab.

The organizing principle is that **your local box should be able to destroy nothing that matters**.
That's achievable without slowing anything down: prod database access that requires a deliberate act
rather than an already-open client; a distinct shell prompt or terminal profile for anything touching
the droplet; separate SSH keys so revoking one doesn't mean re-keying everything; backups that live
somewhere your laptop cannot delete. Contextual honesty: for a hobby droplet running your own
projects, "blast radius" means a weekend of rebuilding, and that may be a perfectly acceptable price.
The habit worth keeping regardless is *knowing* the radius, because the answer stops being cheap the
moment anyone else's data is behind that tunnel.

## Rung 4 — [Intermediate] Credential Hygiene at the Keyboard

**Cluster:** Secrets on a developer machine
**Handle:** Grep your shell history for anything that looks like a token, then decide whether history should be recording those commands at all.

Credentials on a dev machine leak from a predictable set of places, and none of them is "the
password manager." They accumulate in `.env` files that got committed once and stayed in history;
in `.bash_history` / `.zsh_history` where a one-off `curl -H "Authorization: …"` lives forever; in
cloud CLI config directories like `~/.aws` and `~/.config/gcloud`; in editor and IDE workspace
settings; in browser session stores; in CI logs that echoed an env var; and increasingly in agent
context — a transcript where you pasted a key so the model could debug an auth failure. Anthropic's
own tooling now treats reading those exact locations as a sensitive-data category, which is decent
independent evidence that this is a live risk surface and not a stale checklist item.

Two habits do most of the work. First, **default to non-production scoping**: the credential sitting
in your project's `.env` should be a dev/staging one, so that the accident case is boring. Second,
**make the production credential something you cannot casually possess** — issued on demand, short
lived, fetched from a manager at the moment of use rather than persisted where a wildcard glob or an
agent's file read can find it. On the detection side, mature setups run layers rather than a single
tool: something fast locally at commit time (Gitleaks is the common choice), something deeper or
verification-capable on a schedule (TruffleHog can make live calls to check whether a found
credential is still active), and platform push-protection as a backstop. Contextual: a solo repo
with no remote needs approximately none of this; the moment there's a remote, a pre-commit scanner is
minutes of setup against an unbounded downside. Depth on storage and rotation lives in
[secrets management](../secrets-management/_index.md).

## Rung 5 — [Intermediate] Agentic Workflow Hygiene

**Cluster:** Running AI agents safely
**Handle:** Look up which permission mode you're actually defaulting to, and move one habitual approval into an explicit allowlist rule instead.

This is the rung that matters most for how you actually work. The dated framing is that agent
permissions are binary — prompt for everything, or skip everything. That's no longer true. Claude
Code exposes six modes, and the interesting fact is that the middle of the range got much better:
alongside manual (read-only baseline, everything else prompts), edit-automatically (auto-approves
edits and common filesystem commands inside your working directory, still prompts for protected
paths), plan (read-only investigation until you approve), and the locked-down CI-oriented mode that
auto-denies anything not explicitly allowed, there is now **Auto mode** — everything runs without
prompting, but a separate classifier model reviews each action first and blocks scope escalation,
unrecognized infrastructure, and actions that look driven by hostile content the model just read.
That is a genuinely different thing from bypass, and it is the documented answer to "I want fewer
prompts." Bypass (`--dangerously-skip-permissions`, equivalently `--permission-mode bypassPermissions`)
skips essentially everything including writes to protected paths, and the docs are unambiguous that
it belongs in an isolated container or VM, not on your daily driver.

Underneath the modes are the mechanisms that actually transfer to any org: **allowlisting instead of
disabling**. `permissions.allow` / `.deny` / `.ask` rules in `.claude/settings.json` or
`~/.claude/settings.json` take patterns like `Bash(pnpm run *)` or `Edit(src/**)`, deny always beats
allow, and a content-scoped `ask` rule can force a prompt on something like a push even when the rest
of the session runs unattended. Two design details are worth internalizing because they reveal the
threat model: protected paths (`.git`, `.claude`, shell rc files, `.npmrc`, `.mcp.json`, and friends)
can't be auto-approved by allow rules at all — the check runs first — and `defaultMode: "auto"` is
ignored if it appears in a *project* settings file, specifically so a repo can't grant itself more
authority than you gave it. There's also a separate sandboxing layer (`/sandbox`; Seatbelt on macOS,
bubblewrap on Linux/WSL2 — note native Windows isn't supported, so on your box that means running
under WSL2), with filesystem writes confined to the working directory and network access requiring
explicit domain allowlisting. Same conceptual tiers exist across the tool landscape — an ask-first
baseline, a classifier-or-policy-gated middle, and an unattended mode every vendor warns to contain —
though the exact flags differ and are worth checking in first-party docs rather than blog posts.
And review *actions*, not just diffs: git worktrees give each agent run an isolated tree, which makes
"what did it actually touch" a cheap question to answer. See
[hardening AI-generated code](../hardening-ai-generated-code/_index.md) for what to do with the
output once you have it.

```mermaid
flowchart LR
  A[Agent proposes action] --> B{Deny rule?}
  B -- yes --> X[Blocked]
  B -- no --> C{Protected path write?}
  C -- yes --> P[Prompt / bypass-only]
  C -- no --> D{Allow rule matches?}
  D -- yes --> R[Runs]
  D -- no --> E{Mode}
  E -- manual --> P
  E -- auto --> F[Classifier review] --> R
  E -- bypass --> R
```
*The order of checks is the threat model: deny and protected paths win before mode ever matters.*

## Rung 6 — [Intermediate] Reversibility at the Keyboard

**Cluster:** Cheap mistakes
**Handle:** Adopt one dry-run-first pattern — run the `SELECT` with the identical `WHERE` clause, confirm the row count, then convert it to the `DELETE`.

Reversibility is the habit that buys the most speed, which is why it's the easiest sell. If every
mistake costs thirty seconds, you can afford to make more of them, faster. The local moves are
small: work on a branch even solo so `main` stays a known-good point; commit early and often so the
reflog has something to recover *to*; use worktrees so an experiment doesn't contaminate your working
tree; reach for `--dry-run` / `--check` / `-n` before the real invocation; put a `LIMIT` on a query
before you trust the `WHERE`. Notably, the same list shows up as blocked-by-default in Claude Code's
auto mode — `git reset --hard`, `git checkout -- .`, `git clean -fd`, `git stash drop`, force-push,
amending a pushed commit — which is a useful signal about which operations engineers most reliably
regret.

The reflog deserves an honest caveat rather than a blanket "git never loses anything." It recovers
commits after a bad reset or force-push *while they're still in the local reflog* — roughly 90 days
for reachable objects, 30 for unreachable — and it is local-machine-only, so it does nothing for work
you never had locally, and nothing after a fresh clone. Treat it as a real safety net with a real
expiry, not as a reason to skip the branch. Universal habit: build the undo reflex before you need
it, because the moment you need it is the moment you're panicking and typing fast. More in
[git workflow](../git-workflow/_index.md).

## Rung 7 — [Advanced] The Verification Habit

**Cluster:** Evidence before assertion
**Handle:** Define your personal "done" in one sentence, and make it include an output you actually looked at.

"It should work" is the phrase that precedes most incidents, and it's a phrase AI-assisted workflows
produce at industrial volume — an agent's confident summary reads exactly like a verified result.
The habit is boringly mechanical: run the thing, read the output, and check the specific box you
believe you checked. Not "the build passed" but "the build passed *and* I hit the endpoint and saw
the new field." Not "the migration ran" but "the migration ran and the row count matches what the
dry run predicted." The gap between those two sentences is where nearly every "but it worked
locally" story lives.

What makes this a *hygiene* item rather than a testing item is that it's about your personal
definition of done, not the team's CI gates. A useful formulation: I do not say a thing is done
until I have seen evidence I could show someone else. That standard is cheap while you're already in
the terminal and expensive to reconstruct an hour later, which is the same economic shape as the rest
of the guide. It also transfers perfectly — every org you'll ever join wants this, none of them will
have to teach it to you, and it's the single habit most likely to make you visibly trustworthy in
your first month. Testing depth lives in [testing strategy](../testing-strategy/_index.md).

## Rung 8 — [Advanced] Reproducibility and the Shared Baseline

**Cluster:** Environment as an artifact
**Handle:** Pick one active repo and make a fresh clone runnable from a single documented command — then actually try it.

"Works on my machine" is a hygiene failure wearing a joke's clothing. The underlying issue is that
your environment is an *undocumented dependency* of your code: a node version, a global CLI you
installed a year ago, an env var living only in your shell profile. Solo, this is invisible until
you rebuild your machine or your droplet drifts from your laptop. The cheap first moves are
lockfiles that are actually committed (pnpm makes this easy and you're already there), pinned
tool versions, and tooling config — linter, formatter, editor settings, agent settings — living in
the repo rather than in your user profile, so the repo carries its own rules.

Beyond that there's a real spread of approaches and no consensus winner as of 2026, so choose by
stack rather than by fashion: **mise**/asdf-style version managers for simple single-language
projects; **devcontainers** when the team already lives in VS Code or Codespaces and wants
container-backed parity; **Nix flakes** when you need reproducibility down to libc and can absorb the
learning curve; **Devbox** as a gentler wrapper over Nix. Contextual honesty: for a one-person side
project, a committed lockfile plus a three-line README bootstrap section captures most of the value,
and reaching for Nix is over-engineering. The universal part is much smaller — a fresh clone should
build without tribal knowledge. See [environments](../environments/_index.md) and
[docker](../docker/_index.md).

## Rung 9 — [Expert] Working Inside Someone Else's Rules

**Cluster:** The cutover
**Handle:** For each habit in your daily loop, write "transfers" or "doesn't" — that list is your onboarding risk register.

This is the rung the whole guide has been paying forward to. Joining an org with real policy means
some things you do daily simply stop being available: no direct SSH to prod, no standing database
credential, no unattended agent runs on a machine with network reach, mandatory review before merge.
If your loop was built on scoped approvals and reversible steps, this changes almost nothing — the
org's guardrails slot into the place your own habits already occupied. If it was built on bypass,
you spend your first month rebuilding your workflow while also trying to look competent, which is
the expensive scenario the source teaching is warning about.

The second skill here is disagreeing productively with a control you think is wrong — and some will
be wrong, or at least badly calibrated. The move is to argue the risk the control is protecting
against, propose the alternative that addresses the same risk more cheaply, and accept the answer if
it's no. What you don't do is route around it quietly, because the person who routes around a
control is the person nobody can trust with the next one, and because routing around it destroys the
evidence that the control was miscalibrated in the first place. Being the person who *raises* the
risk — "this deploy path lets me do X unreviewed, is that intended?" — is disproportionately
career-valuable and costs one message. More on the sanctioned paths in
[production access discipline](../production-access-discipline/_index.md), and on the arguing part
in [engineering communication](../engineering-communication/_index.md).

## Rung 10 — [Master] Setting the Standard

**Cluster:** Norms for other people
**Handle:** Take one control you'd want a team to follow and make the compliant path *faster* than the non-compliant one.

At this rung you're deciding what other engineers' fingers memorize, and the governing rule is that
**a control people route around is worse than no control at all** — it produces false confidence at
the top of the org while the actual behavior drifts underground. So the design goal is never
"enforce more," it's "make the safe path the fast path." A prod credential that takes twenty seconds
to fetch on demand beats a policy forbidding standing credentials, because the first one wins on
convenience and the second one loses to a `.env` file. An allowlist that covers the eighty percent
of commands people actually run beats a blanket approval requirement that trains everyone to click
yes without reading. Defaults do more work than rules: the settings file that ships in the repo
template, the devcontainer that's already there, the pre-commit hook installed by the bootstrap
script.

The failure mode at this rung is becoming the process police — accumulating controls faster than
they earn their keep, and spending your credibility on the small ones. Pick the battles by
irreversibility: fight hard for the things that can't be undone (production data, credential
exposure, destroyed history) and stay relaxed about the rest, including things that look untidy but
are recoverable. Be explicit with your team about which is which, because "everything matters
equally" is functionally the same message as "nothing does." And leave the escape hatches visible
and logged rather than forbidden — people will need them, and a documented break-glass path is the
difference between a known exception and a shadow workflow. See
[staff-level thinking](../staff-level-thinking/_index.md) and
[working in engineering teams](../working-in-engineering-teams/concepts.md).
