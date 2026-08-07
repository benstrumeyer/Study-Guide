# Working Inside Someone Else's Rules

> The cutover isn't when you join a team — it's the first time your habits meet a control you can't route around, and you find out what they were actually made of.

**Tier:** Expert
**Lesson handle:** dev-tooling-hygiene/L09-working-inside-someone-elses-rules

## TL;DR

Somewhere down the line you'll join an org (or a project inside one) where direct prod SSH doesn't exist, standing
database credentials aren't issued, and an agent running unattended overnight is not a thing that happens. That's
not a harder version of solo work — it's a different game with a referee. If your habits were built on scoped
approvals and reversible steps, the org's guardrails just formalize what your fingers already do, and you look
competent by default. If your habits were built on bypass flags, direct prod access, and long-lived credentials
sitting in a `.env`, you now have to relearn your own workflow while a stranger is watching, under normal onboarding
pressure. Second skill this rung asks for: when a control is slow and you think it's wrong, arguing about it
productively instead of quietly working around it — because routing around a control doesn't just create risk, it
destroys the only evidence anyone had that the control was miscalibrated.

## Intuition

Think of it like learning to drive stick on an empty parking lot versus learning it in traffic. Both produce someone
who can operate the car. Only one of them produces someone who doesn't stall at the light with five cars behind
them. The parking lot doesn't punish bad habits — there's no traffic to reveal them. Solo dev work is the parking
lot: you can SSH into your own droplet as root, keep a DB credential in your shell profile, and let an agent
`rm -rf` a scratch directory at 2am, and nothing downstream ever notices, because there is no downstream. The org
is the traffic. It has other cars, a light that actually turns red, and people who get hurt if you stall. The
skill you're missing isn't "operate the car" — you already have that. It's "operate the car when the environment
enforces the rules you'd previously only been asked to follow."

## What's actually happening

Three affordances routinely disappear at the org boundary, and each one maps to a habit you can build for free
right now:

**1. Direct prod SSH stops existing.**
Solo, `ssh root@203.0.113.42` is just how you get onto the droplet. In an org with any maturity, prod access runs
through a bastion, a break-glass request, a time-boxed session, or a deploy pipeline that never gives you a shell
at all — you ship a change and observe its effect through logs and dashboards, not through `vim` on the box.

**2. Standing database credentials stop existing.**
Solo, a Postgres connection string with a real password lives in `.env` or your shell history because it's
convenient and nothing bad has happened yet. In an org, that credential is short-lived, scoped to a role, issued
per-session by a vault or an IAM-backed proxy, and rotates out from under you if you try to hold onto it.

**3. Unattended agent runs stop existing.**
Solo, `claude --dangerously-skip-permissions` overnight against your own droplet is a productivity trick — you wake
up to a finished refactor. In an org, an agent operating with standing write access to shared infrastructure,
unreviewed, while nobody's watching, is precisely the scenario every agent-governance policy exists to prevent (see
[`../../processes/mcp-agent-governance/_index.md`](../../processes/mcp-agent-governance/_index.md) for the
org-level version of this control).

None of these three are new rules invented to slow you down. They're the same argument L01 makes about your own
workflow — reversible beats fast-but-irreversible — applied at a scale where "irreversible" now includes other
people's data, other people's on-call pages, and other people's trust in the platform. The org didn't discover a
new kind of risk. It just has enough blast radius that the risk stopped being hypothetical.

```mermaid
flowchart LR
    subgraph Solo["Solo workflow"]
        A1["root SSH to droplet"] --> A2["long-lived DB creds in .env"] --> A3["agent runs bypassed overnight"]
    end
    subgraph Org["Org workflow"]
        B1["bastion / scoped deploy access"] --> B2["short-lived, role-scoped creds"] --> B3["agent runs reviewed / allowlisted"]
    end
    Solo -. "cutover: habits transfer or don't" .-> Org
```
*Same three affordances, formalized — the question is whether your habits already occupied that shape.*

The part that actually costs you isn't learning the new tool (Vault, a bastion client, an approval queue). It's
unlearning the reflex. If your fingers type `ssh root@` without thinking, or `--dangerously-skip-permissions` is
muscle memory before you've even read what the agent is about to do, the org's controls don't feel like a new step
in your workflow — they feel like your workflow being taken away. That reads, to you and to observers, as
friction and hesitation in week one, exactly when you're trying to look competent.

## The workflow (copy this)

When a control blocks something you'd normally just do, run this sequence before you route around it or silently
comply out of politeness:

1. **Name the risk you think the control protects against**, out loud or in writing, before you argue anything.
   "This exists so nobody can exfiltrate customer PII through a personal laptop" is a different conversation than
   "this exists to slow me down." If you can't name the risk, you're not ready to argue the control yet — ask what
   it's for first.
2. **Check whether your actual need matches the risk the control targets.** Often it doesn't — you don't need
   standing prod access, you need to read one log line. You don't need the DB password, you need to confirm one
   row updated. Most friction is a scope mismatch, not a genuine access requirement.
3. **Propose the cheaper alternative that addresses the same risk.** Not "let me have the access" — "can I get a
   read replica connection," "can I get a time-boxed session that auto-expires in an hour," "can support pull the
   one log line I need." You're not negotiating away the control, you're offering it an easier job.
4. **Accept "no" as an answer, not a personal defeat.** If the answer is no, the control stands and you work
   within it. This is the step people skip — a "no" from a control owner who has more context than you feels like
   an obstacle, but it's usually information you don't have yet (a past incident, a compliance requirement, a
   scar).
5. **If you still think it's wrong, escalate through the control's owner, not around it.** Bring the same risk
   framing to whoever owns the policy. Maybe you're right and it changes. Maybe you're missing context and you
   learn something. Either way the control gets tested by argument, which is the only way a miscalibrated control
   ever gets fixed.

What you never do is step five's evil twin: quietly finding a workaround because arguing felt slower than just
getting it done. That move looks like it saves time. It spends two things you can't easily get back — see
"What this costs you" below.

## The cheap substitute

For each affordance that disappears at the org boundary, here's the version that costs almost nothing to practice
now, solo, before anyone's enforcing it:

**Instead of direct root SSH to prod** — practice routing changes through the same path you'll use at deploy time:
a script, a `git push` that triggers a deploy, a documented runbook step — rather than an ad hoc shell session. On
the droplet, this can be as simple as "the only way I update the panelops service is via the deploy script, never
by hand-editing files over SSH," even though nothing stops you from doing it by hand. The habit is treating SSH as
diagnostic-only, not as the mechanism of change. See
[`../../production-access-discipline/_index.md`](../../production-access-discipline/_index.md) for the fuller
human-side treatment of this path.

**Instead of a standing DB password in `.env`** — practice a credential that expires. This doesn't require
enterprise tooling solo: a `.pgpass`-style scoped local file you regenerate per session, a Tailscale-gated
connection that only reaches the DB while your machine is on the tailnet, or simply not keeping a production
connection string anywhere that outlives the terminal session that needed it. The muscle you're building is
"credentials are things I fetch when needed," not "credentials are things I store." L04 covers the fuller
inventory of where these accumulate.

**Instead of unattended bypass agent runs against real infrastructure** — practice scoping the agent's blast
radius to match what you'd be comfortable an org auditing. Run it inside a devcontainer or VM when it needs to move
fast and unsupervised, and reach for an allowlist (`permissions.allow` rules, content-scoped `ask` rules on the
commands you actually care about) when it's touching something with a real address. This is the direct subject of
L05 — the habit that transfers here is "I already know what my agent is and isn't allowed to touch without me,"
which is precisely what an org's agent policy is going to ask you to declare explicitly.

The common thread: none of these substitutes are slower in a way you'd notice day to day. A scoped credential you
fetch takes one extra command. A deploy script you already wrote takes the same one command as SSH did. An
allowlisted agent run costs you five minutes once, up front, to write the allowlist. What they buy you is that when
an org hands you the equivalent formal version — a vault client, a bastion, an agent policy — you already know the
shape of what to do with it.

## Produce the artifact

Write down, for your own droplet setup, the three-line version of "what I'd have to show someone" for each
affordance — not to enforce it on yourself today, but so you know exactly what gap exists between your solo setup
and an org-shaped one:

```markdown
# Cutover readiness — panelops droplet

## Prod access
Today: `ssh root@203.0.113.42`, no bastion, no time-box.
Org-shaped version: deploy via script/CI, SSH reserved for read-only diagnosis.
Gap: none of my changes currently go through a script-only path. <- this is the honest one.

## DB credentials
Today: connection string in `.env` on my laptop, no expiry.
Org-shaped version: fetched per-session, expires, scoped to one role.
Gap: I have never rotated this credential since I created it.

## Agent runs
Today: `--dangerously-skip-permissions` against the droplet when I want speed overnight.
Org-shaped version: allowlisted commands, or bypass confined to a container with no path to prod.
Gap: my current allowlist is empty — bypass is doing all the work.
```

This is a five-minute artifact, not a project. The point isn't to close every gap today — some of them (the DB
credential rotation, in particular) are genuinely not worth solo effort right now. The point is that you can name
the gap in one sentence per line instead of discovering it during onboarding week when someone asks "how do you
usually access prod?" and the honest answer makes you flinch.

## What this costs you

Being honest about the tradeoff: every substitute above trades a small amount of solo convenience for readiness
you don't get to cash in until the org boundary actually arrives. If that boundary never arrives — you stay solo,
or you always land at small shops with no formal controls — some of this investment doesn't pay off. That's a real
possibility, not a scare tactic, and it's fine to weigh it that way.

Where it isn't worth it: a genuinely disposable prototype, a droplet you're going to tear down next week, a DB with
nothing in it but seed data. Scoped credentials and deploy scripts for a project with a two-day lifespan are
ceremony with no return — L01's "reversible vs irreversible" test still applies, and a throwaway box is reversible
by construction.

Where it is worth it: anything that's actually your production posture — panelops, the droplet other services
depend on, the DB with real user data even if the "users" are just you and a handful of testers. That's the stuff
that either transfers into an org context for free, or has to be relearned exactly when relearning is most
expensive: in front of new colleagues, on a deadline, while also learning everyone's names.

## Pitfalls

- **Treating the control as the enemy.** The person who owns the bastion or the credential vault isn't slowing you
  down for sport — they're carrying an incident scar you don't have yet. Ask what happened before you assume
  what's wrong is the process.
- **Silently complying while resenting it.** Complying without ever raising the risk-mismatch conversation means a
  genuinely bad control never gets fixed, and you never build the muscle of arguing productively — you just get
  quietly slower and unhappier.
- **Silently routing around it.** The opposite failure, and the more expensive one — see the misconception below.
- **Confusing "I don't have access" with "I can't get my work done."** Almost always there's a scoped version of
  the access that does the job. Ask for that before concluding the control is blocking you.
- **Bringing the argument to the wrong person.** Relitigating a policy with the teammate enforcing it, instead of
  the person who owns it, wastes both your time and reads as pushing on the wrong lever.

## Common misconception

> "If I can get around the control and get the work done faster, that's proof the control was miscalibrated —
> I'm just being efficient."

Routing around a control doesn't prove it was wrong. It destroys the only evidence anyone had for evaluating it
either way. A control that's tested by argument and found wanting gets fixed — someone with the authority to
change it saw the mismatch and acted on it. A control that's quietly bypassed looks, from the outside, exactly like
a control that's working: no incidents, no complaints, everything green. The org keeps enforcing a rule that one
person has secretly opted out of, nobody learns it needs fixing, and the next person who hits the same friction
has no idea a workaround even exists — or worse, finds the workaround you left behind and inherits the risk you
took on without ever agreeing to it. The efficient move and the trust-destroying move are the same move here.
Arguing and losing costs you a conversation. Routing around and getting caught costs you the thing that makes
"give this person more access" a decision anyone wants to make.

## Check yourself

<details><summary>You SSH into your droplet to fix something broken in prod. What's the org-shaped version of what you just did?</summary>

Diagnose over SSH if you must, but ship the fix through the same deploy path you'd use for any other change — not
by hand-editing the file you found broken. If the org has a bastion or time-boxed access model, the diagnostic SSH
itself is also scoped and logged, not a standing root session.
</details>

<details><summary>A new team's vault issues you a DB credential that expires in one hour. Your task will take three. What's the move — request a longer-lived credential, or something else?</summary>

Request a fresh short-lived credential again when the first expires, or ask whether the task can be split so each
session's access matches its actual need. Asking for a longer-lived credential to avoid the minor friction of
re-issuing is exactly the reflex this lesson is about — it optimizes your five minutes against a risk model you
didn't design and don't fully see.
</details>

<details><summary>You think a required approval step for a routine deploy is pure ceremony — it always gets rubber-stamped. What's the productive move?</summary>

Say so to whoever owns the approval policy, with the specific pattern you've observed ("last twelve deploys of this
type were all auto-approved within a minute — is this gate still catching anything?"), and propose a cheaper
version (auto-approve for that deploy class under a size/risk threshold). Don't just start skipping the step
yourself because you've privately concluded it's theater.
</details>

<details><summary>Your agent needs to touch a shared staging database as part of an overnight run. What replaces "just run it with bypass permissions and check in the morning"?</summary>

Scope the run to an allowlist that covers exactly the commands it needs against that database, or confine it to
its own isolated copy/branch of the data so an error there can't reach anything shared. The overnight-unattended
part is fine — the standing-bypass-against-shared-infrastructure part is what an org's agent policy exists to stop.
</details>

<details><summary>You quietly find a way around a slow approval process, ship your change, and it works fine. What did that actually cost, even though nothing broke?</summary>

It cost the control owner the chance to learn the process was too slow for cases like yours, and it cost you the
trust that comes from being someone who raises friction instead of dissolving it unilaterally. The next person who
hits the same wall has no idea you found a way through, and the process stays exactly as slow as it was.
</details>

## Terms used

See [`../dictionary.md`](../dictionary.md) for: bastion, break-glass access, scoped credential, allowlist,
blast radius.

## Going deeper

- [`../../production-access-discipline/_index.md`](../../production-access-discipline/_index.md) — the human path
  to prod this lesson assumes: what a bastion, break-glass request, or deploy-only access model actually looks like
  day to day.
- [`../../processes/mcp-agent-governance/_index.md`](../../processes/mcp-agent-governance/_index.md) — the
  org-level version of the agent-run control this lesson covers from the individual side.
- [`./L01-hygiene-is-an-economic-argument.md`](./L01-hygiene-is-an-economic-argument.md) — the cutover-cost model
  this whole guide is built on, applied here at the org boundary specifically.
- [`./L05-agentic-workflow-hygiene.md`](./L05-agentic-workflow-hygiene.md) — the allowlist mechanism that's the
  cheap substitute for bypass, referenced above.
- [`./L06-reversibility-at-the-keyboard.md`](./L06-reversibility-at-the-keyboard.md) — why the org's controls are
  mostly just reversibility enforced by policy instead of by habit.
- [`../../working-in-engineering-teams/concepts.md`](../../working-in-engineering-teams/concepts.md) — the broader
  skill of disagreeing productively with a team, of which arguing a control is one instance.
