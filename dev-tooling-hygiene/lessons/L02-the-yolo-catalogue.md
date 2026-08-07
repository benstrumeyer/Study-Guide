# The YOLO Catalogue

> Every skip-the-check flag turns a question your tools would otherwise ask you — "are you sure?" — into a
> standing "yes." Fingers memorize standing answers. This lesson lists the common ones, what they actually
> cost you, and a substitute that answers the same real question for the same number of keystrokes.

**Tier:** Novice
**Lesson handle:** dev-tooling-hygiene/L02-the-yolo-catalogue

## TL;DR

There's a family of affordances across your whole toolchain that all do the same thing: replace a narrow,
answerable question ("does this specific push clobber someone?" / "is this specific package what it claims
to be?") with a blanket "don't ask, just do it." They feel identical to use — same keystroke count, same
speed — but one is a scoped answer to a scoped question and the other is a standing override that fires on
everything, including the one case where the question mattered. This lesson walks the catalogue: agent
bypass flags, `git --force` / `--no-verify`, disabled TLS verification, reflexive `sudo`, `--yes` on
destructive CLIs, silenced type/lint errors, and curl-pipe-to-shell installs. For each: why it feels
reasonable, the specific failure it enables, and a substitute that costs the same effort right now.

## Intuition

Picture two ways to get through a security checkpoint every day. One: you show your badge each time: takes
two seconds, and if your badge is ever revoked or someone tailgates behind you, the checkpoint still does
its job. Two: you prop the door open with a wedge because typing the badge code is mildly annoying. Both get
you through equally fast. But the wedge doesn't know the difference between you and anyone else, and the day
someone finally notices the propped door, it's not a two-second fix — it's a full audit of who walked through
while it was open.

Skip flags are the wedge. They're not slower to avoid — `git push --force-with-lease` is the same number of
keystrokes as `git push --force`. The cost isn't paid in typing, it's paid in what the habit does to your
fingers: after the hundredth use, your hands produce `--force` or `--dangerously-skip-permissions` as a
reflex, not a decision, and reflexes fire in the one case where you needed the decision.

## What's actually happening

Every entry in this catalogue follows the same shape:

```mermaid
flowchart LR
    A["Narrow question:<br/>is THIS action safe?"] -->|scoped answer| B["Tool proceeds,<br/>only this case covered"]
    A -->|blanket override| C["Skip flag / disabled check"]
    C --> D["Tool proceeds,<br/>every future case covered too"]
    D --> E["The one case that<br/>needed the question<br/>gets none"]
```
*A scoped answer resolves one situation. A blanket override resolves every situation the same way, including the bad one.*

Below, each affordance: why it feels reasonable, what it actually enables, and the substitute.

### 1. Agent permission bypass (`--dangerously-skip-permissions` / bypass mode)

**Why it feels reasonable:** you're iterating fast in an agentic workflow, every prompt is "yes, obviously,"
and clicking through them feels like the tool doesn't trust you.

**What it enables:** the agent can write to protected paths, run any command, and act on anything it read
from a file or a webpage — including content designed to manipulate it — with nothing standing between
"the agent decided" and "it happened." Anthropic's own docs restrict this mode to isolated containers/VMs
without internet access, which is a strong signal about what it's actually for.

**Substitute:** `acceptEdits` mode for routine file work, or classifier-mediated Auto mode when eligible,
paired with a per-project `permissions.allow` list for the commands you actually run
(`Bash(pnpm run *)`, `Bash(git status)`, etc.) and explicit `ask` rules on the ones you want a beat before
(`Bash(git push *)`). Same speed once the allowlist is warm — you stop seeing prompts for the 20 commands
you run 200 times a day, and you still see them for the one command you run twice a year.

### 2. `git push --force`

**Why it feels reasonable:** you rebased, squashed, or amended, and the remote just needs to catch up to
what you know is right.

**What it enables:** if the remote ref moved since you last looked — someone else pushed, or a CI job
committed — `--force` overwrites it with no check, silently discarding those commits.

**Substitute:** `git push --force-with-lease`, which refuses if the remote moved since your last fetch. Same
command shape, one word longer. Honest caveat worth knowing: running `git fetch` immediately before the push
updates what "since your last fetch" means and can quietly defeat the protection — so the habit is
force-with-lease *without* a fetch sandwiched in front of it, not force-with-lease as a magic word.

### 3. `git commit --no-verify` / `git push --no-verify`

**Why it feels reasonable:** the hook is slow, or it's failing on something unrelated to your change, and
you just want this one commit through.

**What it enables:** whatever the hook checks — lint, secret scanning, type check — doesn't run, and nothing
records that it didn't. Do it enough times and you can't tell "hooks have been passing" from "hooks have been
skipped."

**Substitute:** fix the hook or scope it, don't disable the check. If it's genuinely one broken unrelated
check on one commit, that's a `--no-verify` you can defend after the fact — the difference between that and
a habit is whether you could say out loud, right now, *why* this one time.

### 4. Disabled TLS verification (`curl -k`, `NODE_TLS_REJECT_UNAUTHORIZED=0`, `verify=False`)

**Why it feels reasonable:** a self-signed cert or a local dev proxy is throwing a cert error and you just
want the request to go through so you can keep debugging.

**What it enables:** the whole point of TLS verification is confirming you're talking to the host you think
you're talking to. Turn it off and a request to your droplet and a request to something impersonating your
droplet look identical to the tool. This is the one entry in the catalogue where the failure mode isn't
"rare bad day," it's "silently always exploitable for as long as the flag is set," which is why it's worse
than it looks even when nothing bad happens for months.

**Substitute:** trust the specific cert (`curl --cacert path/to/cert.pem`), or fix the cert chain, or scope
the disable to a throwaway local-only script that never touches a real host. Never let it live in a shell
profile, an env var that's always set, or a script that also runs against anything real.

### 5. Reflexive `sudo`

**Why it feels reasonable:** half of everything wants root, and typing `sudo` in front of every command that
fails without it is faster than figuring out why it needed root in the first place.

**What it enables:** a typo'd command now runs with full system authority instead of failing harmlessly.
`sudo rm -rf ./cache/` and `sudo rm -rf / cache/` are one stray space apart, and only one of those is
recoverable without root.

**Substitute:** run as your normal user by default; reach for `sudo` for the one command that needs it, not
as a prefix you reapply to the whole session. If you're running the same privileged command repeatedly,
that's a `visudo` entry scoped to that one command, not a habit of prefixing everything.

### 6. `--yes` / `-y` on destructive CLIs

**Why it feels reasonable:** you're scripting something and don't want to babysit an interactive prompt, or
you've answered "yes" to this exact prompt fifty times already.

**What it enables:** the prompt was there because the tool's author decided this specific action deserved a
pause — a bulk delete, an irreversible migration, a package install that runs a postinstall script. `-y`
removes the pause for every future invocation of that command, including the one where the arguments are
wrong.

**Substitute:** `-y` is fine in a script that only ever runs against a fixed, reviewed set of inputs (CI, a
Makefile target you wrote and control). It's the interactive-and-reflexive use that's the problem — typing
`-y` by hand because the prompt is annoying you today. If you're doing that, the fix is reading the prompt
once, not suppressing it forever.

### 7. Silenced type/lint errors (`// @ts-ignore`, `# noqa`, `eslint-disable`, `!important` overrides)

**Why it feels reasonable:** the checker is wrong about this one line, or you'll come back and fix it
properly later, and right now it's blocking you from running anything.

**What it enables:** the suppression comment doesn't expire. "Later" rarely comes, and each one silently
narrows how much you can trust "the linter is clean" as a signal — eventually it stops meaning anything
because half the file is opted out.

**Substitute:** scope the suppression to the exact line with a comment saying why (`// @ts-ignore: upstream
type is wrong until vX, see issue #123`), not a directive-wide or file-wide disable. A suppression with a
reason attached is a decision you can revisit; a bare one is a permanent hole.

### 8. `curl | bash` (curl-pipe-to-shell installs)

**Why it feels reasonable:** it's the one-liner the project's README gives you, and typing it out is the
fastest way to get the tool installed.

**What it enables:** you're executing whatever that URL serves, right now, with your user's full authority,
sight unseen — and what it serves can change between when the README was written and when you run it, or
depend on a redirect you didn't check.

**Substitute:** download the script first (`curl -o install.sh <url>`), read it, then run it — or better,
pin to a released version and verify a checksum/signature if the project publishes one. Costs one extra
command the first time; costs nothing on repeat installs once you know the script is stable.

## The workflow (copy this)

A concrete decision sequence for any "there's a skip flag available" moment:

```bash
# 1. Name the specific question the check is asking.
#    e.g. "did the remote move since I looked?" not "is force scary?"

# 2. Look for the scoped version of the same yes.
git push --force-with-lease           # instead of --force
git commit --no-verify -m "..."        # only with a stated one-off reason, said out loud
curl --cacert ./local-ca.pem https://...   # instead of curl -k
sudo systemctl restart caddy           # instead of sudo -s / staying root

# 3. If no scoped version exists, do the manual step once instead of disabling the check.
```

## The cheap substitute

| Blanket override | What it actually skips | Scoped substitute | Extra cost |
|---|---|---|---|
| `--dangerously-skip-permissions` | every future prompt, in every session | `acceptEdits` + per-command `permissions.allow` entries | none once allowlist is warm |
| `git push --force` | remote-moved check | `git push --force-with-lease` (don't fetch first) | 0 keystrokes-ish |
| `git commit --no-verify` (as habit) | lint/secret/type checks, permanently | fix the hook, or use `--no-verify` once with a stated reason | time to fix, once |
| `curl -k` / TLS verify off | host identity check | `--cacert` with the specific cert, or fix the chain | one flag, once |
| reflexive `sudo` | the "does this need root?" question | `sudo` on the one command, or a scoped `visudo` entry | none |
| `-y` on destructive CLIs, used interactively | the specific prompt for the specific action | read the prompt once; `-y` is fine in a reviewed script | seconds |
| bare `eslint-disable` / `@ts-ignore` | the check, forever, silently | line-scoped suppression with a reason in the comment | a sentence |
| `curl \| bash` | seeing what you're about to execute | download, read, then run; pin a version if offered | one extra command, once |

## Produce the artifact

Two small artifacts that make several of these substitutes the *default* instead of something you have to
remember each time.

A project-level Claude Code allowlist (`.claude/settings.json`) covering the commands you actually run day
to day, so `acceptEdits` mode stops feeling slower than bypass:

```json
{
  "permissions": {
    "defaultMode": "acceptEdits",
    "allow": [
      "Bash(git status)",
      "Bash(git diff*)",
      "Bash(pnpm run *)",
      "Bash(pnpm test*)"
    ],
    "ask": [
      "Bash(git push *)",
      "Bash(rm -rf *)"
    ]
  }
}
```

A git alias that makes the safe force the *shorter* thing to type than the dangerous one, so the reflex
points the right way:

```bash
git config --global alias.pushf "push --force-with-lease"
# now `git pushf` is shorter than typing --force out by hand
```

## What this costs you

Honestly: almost nothing, most of the time. `--force-with-lease` over `--force` costs nothing. A warm
allowlist costs nothing after the first session of building it. Reading a curl'd install script before
running it costs maybe thirty seconds, once, and you likely won't reread it on the next `brew upgrade` of
the same tool.

The one place this guide will admit a real tradeoff: bypass-mode agent runs *are* materially faster when
you're doing rapid, disposable, low-stakes exploration — a scratch script in a repo with nothing valuable in
it, a container you'll throw away. That's a legitimate use of the wedge-in-the-door, on a door that doesn't
lead anywhere. The failure mode isn't using bypass mode once; it's using it as the *default* daily-driver
setting, so it's what your hands produce without thinking when you cd into a repo that does matter.

## Pitfalls

- Treating "I do this carefully" as a substitute for the scoped mechanism. Care doesn't scale across a bad
  day, a rushed afternoon, or session 400; a scoped allow-rule does.
- Fetching right before `git push --force-with-lease` — this quietly re-establishes "what the remote looks
  like" and can defeat the exact protection you were reaching for.
- Suppressing a lint/type error file-wide when the actual problem is one line — the blanket version is the
  same number of keystrokes as the scoped one, so there's no speed reason to reach for it.
- Assuming a flag named for convenience ("skip," "force," "yes," "no-verify") is scoped by nature. None of
  them are — the name describes the shortcut, not the blast radius.

## Common misconception

> "I only use `--force` / bypass mode / `sudo` when I know it's safe."
The problem was never the times you knew. It's that the flag doesn't know, and it fires exactly the same way
on the day you're wrong, tired, or the thing you're looking at is subtly not what you think it is. The scoped
substitute isn't there because you're careless — it's there because it does the safety check for you on the
one day your own judgment is the thing that's off.

> "Skip flags are how experienced engineers move fast."
Experienced engineers who move fast mostly aren't skipping checks — they're using tools whose checks are
cheap and specific enough that skipping never felt worth it in the first place. Speed came from good
defaults, not from disabled ones.

## Check yourself

<details><summary>What's the actual difference between <code>--force</code> and <code>--force-with-lease</code>, and what still defeats the latter?</summary>

`--force-with-lease` refuses to push if the remote ref moved since your last fetch; plain `--force` pushes
regardless. Running `git fetch` immediately before the push updates your view of the remote and can silently
defeat the protection, so the habit is force-with-lease without a fetch sandwiched in right before it.
</details>

<details><summary>Why is disabled TLS verification worse than most other entries in this catalogue, even though it "feels" like a minor debugging convenience?</summary>

Most skip flags create risk only on a rare bad day (a stray typo with sudo, a remote that happens to have
moved). Disabled TLS verification removes the host-identity check entirely, for every request, for as long
as it's set — so the exposure isn't a rare event, it's continuous and silent for however long the setting
lives, whether or not anything exploits it.
</details>

<details><summary>Is <code>-y</code> on a destructive CLI always a bad habit?</summary>

No — it's fine, even good, in a script you wrote that runs against a fixed, reviewed set of inputs (CI, a
Makefile target). The risky version is typing `-y` by hand, interactively, because the prompt is annoying —
that's the case where the flag removes a check on an action whose arguments haven't been double-checked.
</details>

<details><summary>What makes a scoped <code>@ts-ignore</code> different from a bare one, and why does that difference matter later?</summary>

A scoped suppression names the exact line and states why ("upstream type is wrong until vX, see issue
#123"), which makes it a decision you can revisit and eventually remove. A bare one is indistinguishable from
"I didn't understand this" and tends to become permanent — and enough of them make "the linter is clean" stop
meaning anything.
</details>

<details><summary>Why does this lesson call bypass-permissions mode legitimate for some disposable work, rather than telling you never to use it?</summary>

Because the risk it removes (an agent taking an unreviewed action) only matters when the action can touch
something you can't easily recover — a scratch script in a throwaway repo or container has no such blast
radius. The failure mode isn't the occasional legitimate use; it's letting it become the default reflex you
reach for in repos that do matter.
</details>

<details><summary>Why is a warm Claude Code allowlist not actually slower than bypass mode day to day?</summary>

Once the allow/ask rules cover the commands you actually run, routine work — status checks, test runs,
edits — proceeds without prompting, same as bypass. The only place you still see a prompt is on the commands
you scoped as worth a pause, which is exactly the point: the slowdown is concentrated on the few actions
where a beat is worth having, not spread across everything.
</details>

## Terms used

See [../dictionary.md](../dictionary.md) for: protected paths, classifier-mediated Auto mode, `permissions.allow`/`deny`/`ask`, reflog, push protection.

## Going deeper

- [L01-hygiene-is-an-economic-argument.md](./L01-hygiene-is-an-economic-argument.md) — the cutover-cost model this catalogue is built on.
- [L05-agentic-workflow-hygiene.md](./L05-agentic-workflow-hygiene.md) — the full permission-mode range and allowlisting mechanics in depth.
- [L06-reversibility-at-the-keyboard.md](./L06-reversibility-at-the-keyboard.md) — why reversible mistakes are cheap regardless of which flag caused them.
- [L04-credential-hygiene-at-the-keyboard.md](./L04-credential-hygiene-at-the-keyboard.md) — where the credentials these flags expose actually accumulate.
- [../git-workflow/_index.md](../../git-workflow/_index.md) — broader git practice beyond the force/no-verify pair covered here.
- [../secrets-management/_index.md](../../secrets-management/_index.md) — deeper treatment of secret scanning and credential handling.
