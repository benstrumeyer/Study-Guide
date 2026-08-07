# Dev Tooling Hygiene — Dictionary

Terms for the daily tooling habits of one engineer at the keyboard: what runs on your machine, with what
authority, and what that trains into your fingers. For the economic argument these terms serve, see
[the lessons](./lessons/L01-hygiene-is-an-economic-argument.md) — start with
[L01](./lessons/L01-hygiene-is-an-economic-argument.md) if a term here feels disconnected from a "why."

This is not the reviewing-AI-output guide (that's [hardening-ai-generated-code](../hardening-ai-generated-code/_index.md)),
not org-level agent governance (that's [mcp-agent-governance](../processes/mcp-agent-governance/_index.md)), and not
the human path into production (that's [production-access-discipline](../production-access-discipline/_index.md)).
This is the keyboard-level layer underneath all three.

---

## Habits & hygiene concepts

### Blast radius
The set of things a given action, credential, or compromised machine could destroy or expose, independent of how
likely that outcome feels in the moment. It's FOR reframing "is this safe" (a feelings question) into "what's the
worst this can reach" (a scope question). People get wrong: judging blast radius by intent ("I'm just testing")
instead of by what the tool is actually authorized to touch.

### Bypass-dependent workflow
A dev workflow that only moves at full speed when a skip-permission flag (agent bypass, `--force`, `--no-verify`,
disabled TLS checks) is active — remove the flag and the workflow stalls because no scoped substitute was ever
built. It's FOR naming the failure mode this whole guide defends against: the habit that collapses on cutover. The
mistake is treating the *slowdown* as the cost — the real cost is the workflow never learning to run without the
flag at all.

### Cutover cost
The one-time tax paid when a bypass-shaped habit meets an environment that doesn't allow the bypass — a new job, a
compliance audit, a shared production system. It's FOR the guide's central economic claim: scoped habits transfer
for free, bypass habits get rebuilt under deadline pressure at the worst possible time. See
[L01](./lessons/L01-hygiene-is-an-economic-argument.md) and [L09](./lessons/L09-working-inside-someone-elses-rules.md).
Get wrong: assuming the cutover is far off enough not to matter — it arrives the day someone else has to trust your
process, which can be sooner than a new job.

### Definition of done (personal)
A concrete, evidence-based bar an engineer holds themselves to before calling something finished — not "should
work" but "I ran it and read the specific output I claimed to check." FOR making verification a reflex instead of a
step you remember only under review. See [L07](./lessons/L07-the-verification-habit.md). Mistake: satisfying the
first clause of a claim (build passed) and silently dropping the second (I hit the endpoint) — a definition of done
is only as strong as its least-checked clause.

### Habit compounding
The idea that small daily tooling choices accumulate into either a transferable skill set or a load-bearing crutch,
and which one happens is invisible day to day. FOR explaining why this guide cares about mundane repeated actions
(which flag you reach for) rather than one-off decisions. Mistake: judging a single instance of a bypass ("just
this once") in isolation instead of as a rep that trains the reflex.

### Irreversibility axis
The one property of an action worth spending ceremony on — can this be undone cheaply, or not — as opposed to how
careful or risky the action *feels*. FOR sorting where hygiene effort actually belongs: a git commit on a branch is
reversible and cheap to skip carefully around; a `DROP TABLE` against prod is not, regardless of how routine it
feels once you've done it ten times. Get wrong: spending ceremony on scary-looking-but-reversible actions while
skating past boring-looking-but-irreversible ones.

### Non-moralizing hygiene
The framing this whole guide insists on: habits are recommended because they're cheap now and expensive later, not
because skipping them is careless or lazy. FOR keeping fast solo work legitimate while still making a case for
specific habits. Mistake: reading any hygiene guide as an implicit judgment on current speed — speed is the point,
not the problem; unrecoverable speed is.

### Scoped approval
Granting a tool or process permission to do a specific, named thing (this command, this path, this credential) as
opposed to granting blanket trust and hoping nothing goes wrong. FOR being the substitute this guide keeps
returning to whenever it argues against a bypass — same keystrokes today, transfers cleanly tomorrow. See
[allowlisting](#allowlisting).

---

## Local environment & machine trust

### Agent transcript
The saved record of everything an agentic tool read, wrote, and ran during a session — increasingly treated as a
sensitive-data location in its own right, since it can contain file contents, command output, and credentials the
agent happened to encounter. FOR knowing that "the agent read it" is not neutral — it's now sitting in a log
somewhere. Get wrong: assuming transcripts are ephemeral scratch space with no retention implications.

### Blast-radius-null design
Structuring a local machine so that nothing it can do is unrecoverable — no standing prod creds, no direct prod
write path, backups it can't reach. FOR the target state [L03](./lessons/L03-your-machine-is-an-environment.md)
argues for: not "secure the laptop" (open-ended) but "make the laptop's worst day survivable" (checkable). Mistake:
treating this as an all-or-nothing security posture instead of a short list of specific things to not have locally.

### Cloudflare tunnel
A outbound-only connection from a local machine or droplet to Cloudflare's edge that exposes a service to the
internet without opening an inbound port. FOR Ben's real setup — it's genuinely useful, but it means "my laptop's
network reach" extends further than the local Wi-Fi, which changes what "local machine compromised" can mean. Get
wrong: assuming a tunnel is only as reachable as the network it's typed into.

### Daemon (background process)
Software running continuously in the background of a dev machine, independent of any terminal window — file
watchers, sync clients, local servers, agent supervisors. FOR remembering the machine's actual attack surface is
everything currently running, not just what's in the active shell. Mistake: auditing "what I'm doing right now"
while ignoring the five things quietly running from last week.

### Dev container (isolation sense)
A containerized workspace (Docker-backed, e.g. via a `.devcontainer/devcontainer.json`) that scopes what a process —
human-driven or agent-driven — can see and touch, distinct from its use for reproducibility (see
[Reproducibility](#reproducibility)). FOR being one of the concrete places Anthropic's own docs recommend running a
bypass-permission agent session, precisely because the blast radius is contained. Get wrong: conflating "I use dev
containers for consistent tooling" with "I use dev containers to contain an unattended agent" — same tool, different
job.

### Distinct terminal profile
A separate shell profile/session (different env vars, different loaded credentials) used to keep, e.g., droplet-admin
work visually and functionally apart from everyday project work. FOR a cheap move from
[L03](./lessons/L03-your-machine-is-an-environment.md): making it hard to fat-finger a production command into the
wrong window because the wrong window doesn't have the creds loaded at all. Mistake: relying on remembering which
window is which instead of making the window incapable of the mistake.

### Droplet
A DigitalOcean virtual machine — in Ben's setup, an always-on host running services outside the laptop. FOR being
the recurring concrete example this guide uses for "a real environment with real blast radius," since it holds
running services and (potentially) credentials distinct from the laptop. See [SSH direct-to-prod](#ssh-direct-to-prod).

### Environment (as applied to a laptop)
Any place code runs with installed software, live processes, network reach, and accumulated credentials — a
category that includes a personal laptop, not just servers and CI. FOR the reframe
[L03](./lessons/L03-your-machine-is-an-environment.md) is built on: a laptop is an environment with zero change
control and zero monitoring, which is a fact about it, not an opinion. Mistake: treating "environment" as a word
that only applies to things with a hostname.

### Local network reach
What a machine can actually talk to — not bounded by "this laptop is on my home Wi-Fi" once Tailscale, tunnels, or
SSH keys are in the picture. FOR correcting the intuitive-but-wrong assumption that a personal laptop's blast radius
stops at the local subnet. Get wrong: sizing risk by physical location of the device rather than by what it's
network-connected to.

### Tailscale
A mesh VPN (WireGuard-based) that puts machines on a private overlay network reachable from anywhere, used in Ben's
setup to reach the droplet and other devices directly. FOR illustrating that "my laptop" and "my droplet" are, from
a reachability standpoint, effectively one network — a compromised laptop can often reach the droplet as if local.
Mistake: assuming VPN membership is symmetric-risk-free just because it's convenient.

---

## Credentials on a dev machine

### Allowlisting
Explicitly naming what's allowed (a command pattern, a file path, a domain) rather than disabling the check that
would otherwise block everything. FOR being the mechanism this whole guide prefers over "turn the check off" — see
[permissions.allow](#permissionsallow-permissionsdeny-permissionsask). Mistake: treating allowlisting as more
friction than a blanket bypass — in practice a well-built allowlist covers the 20 commands you actually run and
never prompts for them again.

### Browser session store
The place a browser keeps logged-in session cookies and tokens for every site you've authenticated to, sitting on
disk as a plain local file. FOR being one of the quieter credential-accumulation spots — nobody thinks of "my
browser profile" as a secrets store, but it functions as one. Get wrong: scanning `.env` files diligently while a
browser profile with live session cookies sits unreviewed.

### CI log echo
The failure mode where a CI job prints an environment variable to its logs — intentionally via a debug line, or
accidentally via a tool that dumps its full env on error. FOR knowing that "it's just in CI, not on my machine" is
not actually a boundary once logs are retained and readable. Mistake: assuming secrets are safe by virtue of living
in env vars rather than files — env vars still print.

### Cloud CLI config directory
Local directories (e.g., an AWS or GCP CLI's config folder) where cloud provider credentials get cached after
`login`/`configure` commands, often with long-lived tokens. FOR recognizing that "I authenticated once months ago"
means a live credential has been sitting on disk since. Get wrong: treating CLI login as a one-time convenience
with no ongoing custody obligation.

### Credential possession (minimizing)
The habit of arranging things so that you simply do not hold a long-lived production credential on your machine at
all, rather than holding one carefully. FOR being one of the two carrying habits in
[L04](./lessons/L04-credential-hygiene-at-the-keyboard.md): the safest secret is the one you never had to protect
because it didn't exist yet when you needed it (see [on-demand credential](#on-demand-credential-just-in-time)).
Mistake: optimizing for "store it more carefully" when the cheaper move is "don't store it at all."

### Default-to-non-production
Configuring new projects so the *default*, no-extra-thought credential in reach is a non-production one — dev
database, sandbox API key — so an accidental commit or a wrong-window mistake lands somewhere boring. FOR being the
other carrying habit from [L04](./lessons/L04-credential-hygiene-at-the-keyboard.md): the goal is making the common
accident harmless, not eliminating all possible accidents. Mistake: securing the production credential heavily while
leaving it as the path-of-least-resistance default that gets reached for out of habit.

### `.env` file (accidental commit)
A local file holding environment variables, including secrets, that's meant to stay untracked but gets committed
because a `.gitignore` entry was missing or a `git add -A` swept it in. FOR being the single most common way a
personal-repo secret ends up in git history. Mistake: relying on remembering to exclude it manually instead of
having it excluded by default in every new project's ignore file.

### Editor/IDE state
Workspace settings, recently-opened-file lists, and extension caches an editor persists locally — occasionally
including pasted snippets, connection strings typed into a debug config, or credentials saved to "remember" a
database connection. FOR being an overlooked accumulation point precisely because it doesn't look like a secrets
store. Get wrong: assuming only files you intentionally saved can hold sensitive content.

### Gitleaks
An open-source secret scanner commonly run as a pre-commit hook, a CI step, or a full git-history scan; fast, and
good at catching the common commit-time accident. FOR the first, cheapest layer of the scanning norm covered in
[L04](./lessons/L04-credential-hygiene-at-the-keyboard.md). Mistake: treating a single scanner as full coverage —
see [layered scanning](#layered-scanning).

### GitHub push protection
Platform-native scanning that can block a `git push` outright when it contains a recognized secret pattern, before
the secret ever lands in the remote history. FOR being a useful backstop layer, though its availability across all
repo tiers vs. GitHub Advanced Security tiers wasn't independently confirmed here — treat exact default-on status
as something to check for your account rather than assume.

### GitGuardian / Spectral
SaaS-layer secret-scanning services often used for org-wide or scheduled deeper coverage, layered on top of
local/pre-commit tools. FOR being the "someone is watching continuously" layer in a mature setup, distinct from the
fast local check. Mistake: adopting a SaaS scanner as a replacement for local scanning rather than as an addition —
the local one is what stops the commit before it happens.

### Layered scanning
The pattern of running more than one secret-detection tool at different points — fast local scan pre-commit, deeper
verified scan on a schedule, platform push-protection as backstop — rather than relying on a single check. FOR
being the honest current norm per [L04](./lessons/L04-credential-hygiene-at-the-keyboard.md), scaled down
sensibly for solo repos (a local Gitleaks hook alone is a reasonable solo-project floor; the SaaS layer is a
team-scale addition). Get wrong: assuming one good tool is equivalent to layered coverage.

### On-demand credential (just-in-time)
A credential issued for a short window, tied to a specific action, rather than a standing key that sits on disk
indefinitely. FOR being the shape [L10](./lessons/L10-setting-the-standard.md) argues should out-compete a `.env`
file on convenience, not just on safety — if the easy path issues a scoped 15-minute token faster than typing a
stored password, nobody reaches for the stored password. Mistake: assuming on-demand credentials are inherently
slower than standing ones — a well-built one is often faster.

### Shell history file
The persisted record (`.bash_history`, `.zsh_history`, PowerShell's history file) of every command a shell has run,
which can capture secrets typed inline (`export TOKEN=...`, a curl with an API key in the URL). FOR being an
accumulation point that's easy to forget because it's not a file you ever open on purpose. Mistake: assuming a
command's secret exposure ends when the terminal closes.

### TruffleHog
An open-source secret scanner notable for verifier modules that make a live call to confirm whether a found
credential is actually still active, cutting down false-positive noise from expired or rotated secrets. FOR being
the "deeper confidence" layer named in [L04](./lessons/L04-credential-hygiene-at-the-keyboard.md), typically run on
a schedule rather than on every commit. Get wrong: running it as the only scanner and skipping the fast local one —
verification calls are slower, not meant for pre-commit.

---

## Agentic workflow & permissions

### `acceptEdits` (Edit automatically mode)
A Claude Code permission mode that auto-approves file edits and common in-working-directory filesystem commands
(`mkdir`, `mv`, `rm`, etc.) but still prompts for everything else, including any write to a
[protected path](#protected-path). FOR the middle rung between manual approval and full autonomy — genuinely
useful, not a bypass. Mistake: assuming "auto-accept edits" means "auto-accept everything" — it doesn't touch
protected paths or non-filesystem commands.

### `allow` / `deny` / `ask` rules
Named `permissions.allow`, `permissions.deny`, and `permissions.ask` arrays in a Claude Code `settings.json`,
supporting exact match and wildcard patterns (e.g. `Bash(npm run *)`, `Edit(src/**)`) to scope exactly what an
agent may do without a check. FOR the concrete allowlisting mechanism this guide keeps pointing to instead of a
bypass flag. Rule to know: `deny` always beats `allow`, and these apply in every permission mode including bypass —
allow rules just become moot there since everything's already approved.

### Auto mode
A Claude Code permission mode (`"auto"`) where actions run without prompting, but a separate classifier model
reviews each one first and blocks anything that escalates scope, targets unrecognized infra, or looks
prompt-injected from content Claude read. FOR being the actual 2026 answer to "I want speed without bypass" — a
named, documented middle ground, not the same thing as `bypassPermissions`. Falls back to prompting after repeated
blocks in a session. Get wrong: treating any always-runs-without-asking mode as "the yolo mode" — auto mode has a
live safety layer bypass mode doesn't.

### Bypass permissions (`bypassPermissions` / `--dangerously-skip-permissions`)
The Claude Code mode that skips nearly all permission checks, including protected-path writes. Its two invocation
forms are documented as literally equivalent. Anthropic's own docs say to only run it in an isolated container or
VM without internet access — not as a daily driver on a normal machine. FOR being the concrete "modern yolo" this
guide's source teaching is about. Even here, an explicit `rm -rf /`-style circuit breaker and org-required MCP
approvals still fire. Mistake: reaching for this because Auto mode isn't available in your context, without
checking whether a narrower allowlist would cover the actual friction.

### Classifier-mediated permission
A permission check performed by a second model reviewing a proposed action for scope escalation or injected intent,
rather than a static rule table. FOR describing the mechanism behind [Auto mode](#auto-mode) precisely, since it's
qualitatively different from either a hardcoded allowlist or no check at all. Get wrong: assuming a classifier check
is equivalent in strength to a human reviewing every action — it's a real safety net, not a substitute for judgment
on irreversible operations.

### `dontAsk` mode
A Claude Code permission mode built for locked-down CI: auto-denies anything not covered by an explicit allow rule,
the built-in read-only set, or a pre-approved hook. Never appears in the normal mode-cycling shortcut; set
explicitly. FOR knowing there's a mode designed for "run unattended but fail closed" distinct from bypass's "run
unattended and fail open." Mistake: conflating this with bypass mode — behaviorally they're near-opposites on what
happens to an unrecognized action.

### Isolated worktree (agent review context)
A separate git worktree checked out purely to review what an agent actually did — running its result, not just
reading its diff. FOR the review habit [L05](./lessons/L05-agentic-workflow-hygiene.md) pushes: a diff shows
intended changes, but running the agent's actual output in an isolated tree catches side effects a diff review
misses. See [git worktree](../git-workflow/_index.md) for the general mechanism.

### Manual mode
The Claude Code baseline permission mode (`"default"`): reads happen freely, everything else prompts. FOR being the
actual default a fresh session starts in, and the reference point every other mode is a deliberate loosening of.
Mistake: thinking of "manual" as the unusual, cautious choice — it's the starting state, not an add-on.

### Plan mode
A Claude Code permission mode for read-only investigation: Claude can explore and reason but writes/edits are
blocked until you approve a plan, at which point you choose how execution proceeds. FOR separating "let it think and
propose" from "let it act." Caveat: in sessions where bypass is available, plan mode's blocks are enforced by
instruction, not by a hard technical wall — worth knowing if plan mode is your only guardrail in such a session.

### Protected path
A fixed set of sensitive directories and files (`.git`, `.claude`, `.vscode`, `.husky`, shell rc files, `.npmrc`,
`.mcp.json`, and similar) that cannot be auto-approved for writes in any mode except bypass — and critically, that
`permissions.allow` rules cannot override, because the protected-path check runs before allow-rule evaluation. FOR
understanding why an allowlist alone doesn't fully open a workflow up — some things stay gated no matter what you
allow, which is itself evidence of where the real risk is judged to live.

### Sandbox (Claude Code)
A separate isolation layer from permission modes: a sandboxed Bash tool (macOS via Seatbelt, Linux/WSL2 via
bubblewrap+socat) that by default only allows writes inside the working directory and session temp dir, and
requires explicit domain allowlisting for network access. FOR being a distinct axis from "does this prompt me" —
sandboxing is "can this reach outside its box regardless." Get wrong: treating permission mode and sandboxing as the
same control — a sandboxed command can still be auto-approved, and an unsandboxed one can still prompt every time.

### `--sandbox` escape hatch
A specific per-command retry path where a sandbox-incompatible command can be re-run outside the sandbox
(`dangerouslyDisableSandbox: true`), which then goes through the normal permission/classifier flow rather than
skipping checks outright — and can be fully disabled at the project level via strict sandbox mode. FOR knowing that
"couldn't run in the sandbox" isn't automatically "ran with no oversight" — it drops back to whatever permission
mode is active. Mistake: assuming the escape hatch is itself a bypass — it isn't, it's a re-routing.

### WSL2 (as a sandbox requirement)
The Windows Subsystem for Linux, required on Windows for Claude Code's native sandboxing (bubblewrap-based)
since Windows has no native equivalent. FOR being the concrete, current answer to "how do I get sandboxing on
Windows" — relevant directly to Ben's OS. Mistake: assuming sandboxing "just works" cross-platform the way
permission modes do — the isolation layer has an OS-specific dependency.

---

## Version control safety

### `--force` (plain)
A git flag that overwrites a remote branch's history unconditionally, with no check on whether the remote moved
since you last looked. FOR being the version of force-push with zero safety net — contrast with
[`--force-with-lease`](#--force-with-lease). Mistake: reaching for plain `--force` out of habit when the
scoped version costs the same keystrokes and catches the one failure mode that actually bites teams.

### `--force-with-lease`
A git flag that refuses to force-push if the remote ref has moved since your last fetch, protecting against
silently clobbering someone else's push. FOR being the scoped substitute for plain `--force` at identical speed —
see [L02](./lessons/L02-the-yolo-catalogue.md). Honest caveat: running `git fetch` immediately before the push
updates your view of "what the remote looks like," which can silently defeat the protection — the lease is only as
good as when you last checked.

### `git clean -fd`
Deletes untracked files and directories from the working tree with no recovery path — not reflog-recoverable since
the files were never committed. FOR being one of the operations Claude Code's auto mode blocks by default, which is
itself a useful signal for which git operations engineers most reliably regret. See
[L06](./lessons/L06-reversibility-at-the-keyboard.md).

### `git reset --hard`
Discards uncommitted changes and moves the branch pointer, losing working-tree edits that were never committed (and
therefore aren't in the reflog). FOR being another of the operations Claude Code's auto mode blocks by default for
the same reason humans regret it — irreversible loss of work that was never checkpointed.

### `--no-verify`
A git flag that skips pre-commit and pre-push hooks for a single commit or push. FOR being a legitimate, current
escape hatch — sometimes a hook is wrong and skipping it once is correct — but one that converts "this hook always
runs" into "this hook runs unless I remember it's inconvenient," which is exactly the reflex-training pattern this
guide flags. See [L02](./lessons/L02-the-yolo-catalogue.md).

### Reflog
Git's local log of where branch tips and HEAD have pointed over time, letting you recover a commit after a bad
reset or force-push as long as it's still within the reflog's expiry window (roughly 90 days for reachable commits,
30 for unreachable ones). FOR being the practical safety net behind "just commit, you can always get back to this" —
but it's local-machine-only and useless after a fresh clone or on a machine that never had the commit. See
[L06](./lessons/L06-reversibility-at-the-keyboard.md).

### Worktree (recovery/experiment use)
A second working directory attached to the same git repository, letting you check out another branch or run an
experiment without disturbing your primary working tree. FOR being a cheap reversibility move — "try this in a
worktree" costs nothing to abandon, unlike committing an experiment directly on your main branch and needing to
untangle it later. Cross-reference: [git-workflow](../git-workflow/_index.md) covers the general worktree mechanics
this guide assumes.

---

## Reversibility & recovery

### Branching (even solo)
Making a branch for work-in-progress even on a project with no other collaborators, so the main branch stays a
known-good state you can always return to. FOR being one of the cheapest reversibility habits there is — the cost
is one command, the benefit is a fallback that costs nothing until you need it. See
[L06](./lessons/L06-reversibility-at-the-keyboard.md).

### Commit early (as a recovery mechanism)
Committing work-in-progress frequently enough that the reflog and history actually have something recent to recover
to, rather than working for hours uncommitted. FOR making the reflog's protection real — an uncommitted change has
no reflog entry to fall back on. Mistake: treating "commit early" as a style preference rather than the thing that
makes recovery possible at all.

### Dry run
Executing a command in a mode that reports what it *would* do without doing it, used to sanity-check a destructive
or bulk operation before the real invocation. FOR being a nearly-free reversibility move: a dry run costs a second
command, a wrong bulk operation costs an afternoon. Mistake: skipping the dry run specifically on the operations
that feel "routine by now" — familiarity is exactly when the check gets skipped and exactly when a typo slips
through unnoticed.

### `LIMIT` before trusting a predicate
Adding a `LIMIT` clause to a query while validating a `WHERE` condition, so an overly broad predicate returns a
handful of rows to eyeball instead of the whole table. FOR being a concrete version of "check before you commit to
scope" specific to database work — pairs with the SELECT-before-DELETE habit below.

### `SELECT` before `DELETE`
Running a `SELECT` with the exact same `WHERE` clause you're about to use in a `DELETE` (or `UPDATE`), reading the
row count and a few sample rows, and only then converting it to the destructive statement. FOR being the single
most concrete habit in this guide — "be careful with deletes" is not actionable, running the equivalent `SELECT`
first is. See [L06](./lessons/L06-reversibility-at-the-keyboard.md).

---

## Verification & definition of done

### Confident summary (AI-generated)
A fluent, plausible-sounding description of what happened, produced by an agent, that is not distinguishable on its
face from a summary backed by actual verification. FOR being the specific new failure mode
[L07](./lessons/L07-the-verification-habit.md) is built around — the danger isn't that agents lie, it's that a
correct-sounding claim and a verified claim read identically until you check. Mistake: trusting fluency as a proxy
for accuracy.

### Evidence you could show someone else
The bar the verification habit sets: not "I believe it works" but "here is the specific output that shows it
works," concrete enough to hand to another engineer. FOR turning "definition of done" from a vague standard into a
checkable one. Get wrong: internal confidence ("I'm pretty sure") standing in for an artifact (a passing test
output, a logged response body) that a teammate could independently look at.

### "It should work"
The phrase that precedes most incidents — a claim based on reasoning about the code rather than on having run it
and observed the result. FOR being the specific red-flag phrase [L07](./lessons/L07-the-verification-habit.md) uses
to name the failure it's defending against. Mistake: treating "should" claims as equivalent to "did" claims because
the reasoning behind them felt solid.

### Specific box checked
The discipline of verifying the exact claim made, not a nearby one — "the build passed *and* I hit the endpoint
*and* saw the field in the response," not just the first clause. FOR catching the common shortcut where a multi-part
claim gets partially verified and reported as fully verified. Get wrong: stopping verification at the first
passing check when the actual claim had two or three parts.

---

## Reproducibility

### `.devcontainer/devcontainer.json`
The Microsoft-authored spec file defining a containerized dev environment — tooling, extensions, base image —
consumed natively by VS Code and GitHub Codespaces. FOR being the reproducibility-flavored use of dev containers
(distinct from the isolation use, see [Dev container](#dev-container-isolation-sense)): the point here is "everyone
gets the identical toolchain," not "the agent is contained." Norm: this is the default choice when a team is
already on VS Code/Codespaces.

### asdf
A CLI tool-version manager predating mise, using per-project version files to pin language/tool versions. FOR
being named alongside mise as the lightweight end of the reproducibility spectrum — good for simple, mostly
single-language stacks, not full OS-level isolation. See [Reproducibility](#reproducibility-2026-approaches)
overview.

### Devbox
A wrapper around Nix that exposes a simpler CLI (`devbox init`) for teams who want Nix's reproducibility guarantees
without learning the Nix language directly. FOR sitting between mise-style lightweight version pinning and raw Nix
flakes on the effort/depth spectrum. No single winner is claimed among the four current approaches — this is a
fit-to-context choice.

### Lockfile (committed)
A generated file (e.g. a pnpm lockfile) pinning the exact resolved version of every dependency, committed to the
repo rather than left to float. FOR being the cheapest, most universal reproducibility habit in this whole
dictionary — near-zero cost, and the direct fix for "works on my machine" caused by two machines resolving different
transitive versions. See [pnpm](../pnpm/_index.md).

### mise
A tool-version manager (successor-ish to asdf in current use) that pins language/tool versions per project via a
config file, without providing full OS-level isolation. FOR being the lean end of the reproducibility spectrum —
right-sized for a simple, mostly single-language stack rather than a polyglot or libc-sensitive one.

### Nix flakes
A reproducibility approach that pins dependencies down to the libc level via the Nix package manager's flake
format — the deepest guarantee of the four current approaches, at the cost of a steep learning curve. FOR being the
right tool when byte-for-byte reproducibility genuinely matters (e.g. numerically sensitive builds), not a default
recommendation for a typical web project.

### Pinned tool version
Specifying an exact version of a CLI or runtime (not "latest," not "whatever's on this machine") so a script or
build behaves identically regardless of who or what ran it last. FOR being the direct fix to the "year-old global
CLI" flavor of works-on-my-machine bugs. Mistake: pinning the project's dependencies carefully while leaving the
tool that installs them unpinned.

### README bootstrap section
A plain setup section in a repo's README listing the exact commands to get from clone to running — no tool beyond
markdown required. FOR the guide's honest floor: for a solo project, a good bootstrap README is often genuinely
enough, and reaching for Nix or devcontainers before you need them is its own kind of overhead. See
[L08](./lessons/L08-reproducibility-and-the-shared-baseline.md).

### "Works on my machine"
The classic complaint that actually describes an undocumented dependency: a specific node version, a globally
installed CLI, an env var that only exists in one shell profile. FOR reframing a joke into a diagnosis — the fix is
never "be more careful," it's "make the dependency explicit and committed." See
[L08](./lessons/L08-reproducibility-and-the-shared-baseline.md).

---

## Team norms & policy

### Break-glass path
A documented, logged way to bypass a normal control in a genuine emergency — distinct from *quietly* routing around
a control because it's inconvenient. FOR [L10](./lessons/L10-setting-the-standard.md)'s point that break-glass paths
should exist and be visible, not be pretended away, because pretending they don't exist just pushes the same need
underground without the logging. Mistake: treating "we have no exceptions" as safer than "we have one documented,
logged exception path" — the undocumented version still happens, just invisibly.

### Control people route around
Any policy or gate that's technically in place but that engineers have learned to work past because the safe path
is slower than the unsafe one. FOR [L10](./lessons/L10-setting-the-standard.md)'s central warning: a routed-around
control is worse than no control, because it manufactures the appearance of safety while behavior quietly drifts
underground where no one can see it. Get wrong: measuring control effectiveness by "is it configured" rather than
"do people actually use the intended path."

### Load-bearing vs. preference (control)
The distinction between a rule that exists because a real failure mode requires it, and a rule that exists because
someone prefers it that way — and the discipline of telling your team explicitly which is which. FOR
[L10](./lessons/L10-setting-the-standard.md)'s guidance that unlabeled rules get treated as equally negotiable, so
the ones that actually matter get eroded along with the ones that don't.

### Productive disagreement (with a control)
Arguing against a specific guardrail by naming the risk it protects, proposing a cheaper way to address that same
risk, and accepting the answer if it's still "no" — as opposed to silently working around the control instead. FOR
[L09](./lessons/L09-working-inside-someone-elses-rules.md)'s second half: disagreeing openly preserves both trust
and the evidence needed to actually fix a miscalibrated control later; routing around it quietly destroys both.

### Ranking battles by irreversibility
Prioritizing which controls to fight for or enforce strictly based on how unrecoverable the failure mode is, not on
how visible or annoying the control feels. FOR [L10](./lessons/L10-setting-the-standard.md)'s guidance on not
becoming "process police" over everything equally — spend enforcement energy where an actual mistake can't be
undone.

### Safe path as fast path
The design goal for team-wide tooling standards: the compliant way to do something should be the *quickest* way,
not merely the approved way, so nobody has to choose between speed and safety. FOR
[L10](./lessons/L10-setting-the-standard.md)'s core design principle — an on-demand credential that's faster to
grab than typing a stored password wins by default; a slower-but-safer path has to be actively chosen against
convenience, which means it eventually won't be.

### Standing database credential
A long-lived, always-valid credential to a production database kept somewhere reachable at will, as opposed to one
issued on demand for a bounded task. FOR being the concrete example named directly in this guide's source teaching
("if your creds to prod db is sitting on your machine, red flag") — not because a static credential is inherently
evil, but because its mere existence is a standing blast-radius liability regardless of how carefully it's used.

### SSH direct-to-prod
Connecting to a production server's shell directly over SSH as the normal way to make a change or investigate an
issue, rather than through a scoped, logged access path. FOR being the other concrete example from this guide's
source teaching, and the subject the cutover moment in
[L09](./lessons/L09-working-inside-someone-elses-rules.md) is built around — it's fine on a solo droplet you own
outright; the habit becomes the liability the day you join a team where that path doesn't exist. See
[production-access-discipline](../production-access-discipline/_index.md) for the human-process side of this.

---

## Related guides

- [hardening-ai-generated-code](../hardening-ai-generated-code/_index.md) — reviewing what an agent wrote, not how it was allowed to write it.
- [mcp-agent-governance](../processes/mcp-agent-governance/_index.md) — governing agents at an org level, not a single keyboard.
- [production-access-discipline](../production-access-discipline/_index.md) — the human path into production once the direct-SSH habit is retired.
- [secrets-management](../secrets-management/_index.md) — the systems side of credential handling; this guide covers where they accumulate on your machine.
- [git-workflow](../git-workflow/_index.md) — the general worktree, branch, and history mechanics this guide assumes.
- [environments](../environments/_index.md) — environment concepts beyond "my laptop is one too."
- [occupational-hazards](../occupational-hazards/_index.md) — the rule catalogue this guide's habits feed into.
