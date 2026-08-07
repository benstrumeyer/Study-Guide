# Checklists, and Rollback as a Button

> Turn the thing you'd frantically improvise at 2am into four documents you wrote on a calm afternoon — and prove the rollback one actually works before you need it.

**Tier:** Advanced
**Lesson handle:** L08-checklists-and-rollback

## TL;DR

You're going to write `./checklists.md` — four copy-paste checklists (pre-deploy, deploy, post-deploy, rollback) — and then you're going to *use* the rollback one for real, against production, on purpose, on a day when nothing is on fire. You'll time it. The rule that makes the whole thing worth doing: the rollback trigger — the specific observable condition that means "stop, roll back" — gets written down **before** you deploy, not decided in the moment while you're staring at a spike in errors and your judgment is compromised by adrenaline. This rung is about converting rollback from a hoped-for capability into a rehearsed, timed, button-press action.

## Intuition

Every engineer has a version of this story: something goes wrong in production, and the fifteen minutes it takes to remember the right command, find the right version ID, and get the syntax right is fifteen minutes longer than it needed to be, because the ONE moment you're worst equipped to write a careful procedure is the moment you're already in the incident.

A checklist is a pre-committed decision. It's you, calm, writing instructions for a future you who will not be calm. The pre-deploy checklist is calm-you making sure rushed-you doesn't skip a step. The rollback checklist is calm-you making sure panicked-you doesn't have to improvise Wrangler syntax while a Slack channel fills up with "is prod down?"

And the deploy pipeline you built in L07 already gave you the raw material for this: immutable versions, a promotion step, and — new in this lesson — a rollback mechanism that Cloudflare ships as a literal, instant, single command. The only thing standing between you and a good rollback checklist is writing it down and rehearsing it once while nothing is wrong.

## What's actually happening

Two Wrangler surfaces do the heavy lifting here, and they answer two different questions.

**"What is currently serving?"** — `wrangler deployments list` and `wrangler deployments status`. `deployments list` shows the 10 most recent deployments for a Worker; `deployments status` shows the current production traffic split (useful once you've done any gradual rollout — it tells you, right now, which version(s) are actually receiving traffic and in what proportion). Both are read-only, safe to run anytime, and are exactly what you check first in any incident before you touch anything.

**"Make this version serve, right now, all of it."** — `wrangler rollback [<VERSION_ID>]`. This is the one to understand precisely, because it is not the same tool as gradual deployment and confusing the two under stress is exactly the kind of mistake a checklist prevents:

- `wrangler rollback` with no argument flips 100% of traffic to the **previous** version.
- `wrangler rollback <VERSION_ID>` flips 100% of traffic to that **specific** version.
- Either way, the flip is **immediate** — not a gradual ramp, not a canary, all routes and domains switch to serving that version right now.
- It takes a `--message` flag, which you should always use, because six months from now "why did we roll back on a Tuesday" deserves a better answer than silence.

Contrast that with `wrangler versions deploy --percentage <0-100>`, which is a **gradual** traffic split across recent versions — the tool you'd reach for to ease a new version in, not the tool you reach for to get out of a burning building. One lesson learned in a bad moment is worse than one learned now: rollback = instant full flip; `versions deploy --percentage` = gradual split. Don't let a checklist conflate them.

One honest gap: whether gradual deployments (`versions deploy --percentage`) are available on Cloudflare's free tier isn't something the current grounding confirms one way or the other — it reads as plausibly available but I don't have a citation for it. If your rollback or deploy checklist leans on gradual percentage splits, check the current Workers pricing/docs page yourself before you build a process around it. `wrangler rollback` itself carries no such caveat in what's verified here — treat it as the reliable, confirmed mechanism your checklist is built on.

The checklists themselves aren't a new technical concept — they're the four moments in a deploy's lifecycle (before, during, after, and "get me out") turned into literal, copy-paste command sequences with a verification step after each command. The discipline is: no step without a way to confirm it worked, and no deploy without already knowing the rollback target.

```mermaid
flowchart LR
    A[Pre-deploy checklist] --> B[Deploy checklist]
    B --> C[Post-deploy checklist]
    C -->|signal is bad| D[Rollback checklist]
    C -->|signal is good| E[Done, ship the next one]
    D --> F["wrangler rollback VERSION_ID<br/>(instant, 100%, all routes)"]
    style D fill:#5b2a2a,stroke:#e06c75,color:#fff
    style F fill:#5b2a2a,stroke:#e06c75,color:#fff
```
*Four checklists, one exit ramp — and the exit ramp is a single Wrangler command you've already rehearsed.*

## Build it (do this now)

You already have two deployed environments from L02, separate storage from L04, separate secrets from L06, and (if you did L07) a CI pipeline promoting immutable versions. This rung produces a document, then makes you use one section of it against production for real.

**1. Establish your baseline — what's currently serving.**

```bash
wrangler deployments list --name my-worker-production
wrangler deployments status --name my-worker-production
```

Read the output. Note the current version ID that's serving 100% of traffic. This is your "known good" — write it down somewhere outside the checklist too (a note, a ticket, wherever you'd look for it at 2am).

**2. Draft the four checklists as one file, `checklists.md`, at the guide root** (not inside `lessons/` — it's a first-class artifact per the format note in this guide's anatomy). Use this structure as your starting template — copy it in, then edit it to match your actual project's Worker names, commands, and health-check URL:

```markdown
# Deploy Checklists — [project name]

## Pre-Deploy Checklist
- [ ] All tests green locally / in CI
- [ ] Artifact identified: version ID or commit SHA that is about to become production
      (`wrangler versions list --name my-worker-production` if using versions upload)
- [ ] Rollback target recorded: the version ID currently serving production, BEFORE this deploy
      (`wrangler deployments status --name my-worker-production`)
- [ ] Rollback trigger written down: the specific condition that means "stop, roll back"
      (see Rollback Checklist header — do not skip this, this is the whole point)
- [ ] Someone who can run the rollback command is awake and reachable

## Deploy Checklist
1. [ ] Run: `wrangler deploy --env production` (or `wrangler versions deploy --version-id <ID> 100`)
       Verify: command exits 0, prints the new deployment URL/version ID
2. [ ] Run: `wrangler deployments status --name my-worker-production`
       Verify: the new version ID shows as serving the expected percentage
3. [ ] Hit the health-check endpoint directly: `curl -sS https://<production-url>/health`
       Verify: expected status code / body

## Post-Deploy Checklist
- [ ] Health check hit again, 2-5 minutes after deploy (not just immediately after)
      Verify: still healthy — catches slow-onset failures, not just instant ones
- [ ] Logs tailed for a few minutes: `wrangler tail my-worker-production --status error`
      Verify: no new error class that wasn't present before deploy
- [ ] THE SIGNAL: [fill in — the one specific thing that, if true, means "this deploy is good."
      e.g. "error rate in tail stays at pre-deploy baseline for 5 minutes" or
      "the /health endpoint returns {"version": "<new-version-id>"}"]
- [ ] Rollback target and trigger from Pre-Deploy checklist are still valid / archived somewhere findable

## Rollback Checklist — THE TRIGGER (write this BEFORE every deploy, not during an incident)
Trigger for THIS deploy: _______________________________________________
(e.g. "error rate > X in wrangler tail", "health check fails twice in a row",
"a specific person says roll back")

If trigger fires:
1. [ ] Run: `wrangler rollback --message "rolling back <deploy date/version>: <reason>"`
       (omit VERSION_ID to go to the immediately-previous version, or specify one explicitly
       if you need to skip further back — check `wrangler deployments list` first if so)
       Verify: command output confirms the flip; note the wall-clock time it completed
2. [ ] Run: `wrangler deployments status --name my-worker-production`
       Verify: the rolled-back version now shows 100% of traffic
3. [ ] Hit the health-check endpoint: confirm it responds as expected on the old version
4. [ ] Tail logs again: confirm the error signal that triggered rollback has stopped
5. [ ] Post in whatever channel matters: "rolled back to <version>, reason: <trigger>, at <time>"
```

**3. Fill in the blanks with your real values** — real Worker names, a real health-check path, and critically, a real Rollback Trigger for your next actual deploy. Don't leave "the signal" or "trigger" as a placeholder; a checklist with a blank where the decision goes isn't a checklist, it's a template.

**4. Rehearse the rollback, for real, on a calm afternoon.** Pick a moment nothing is wrong. Deploy a trivial, harmless change to production (a comment, a log line, a version bump) so you have a fresh "previous version" to roll back to. Then:

```bash
wrangler rollback --message "rehearsal: timing the rollback path, no real incident"
```

Time it, start to finish, using the Rollback Checklist steps above. Write the wall-clock duration into `checklists.md` itself, e.g. "Rehearsed 2026-08-05: trigger-to-confirmed-rollback = 90 seconds." That number is now a fact about your system, not an assumption.

## Prove it

The property you're proving here is narrower than "isolation" — it's **"rollback works and I know how long it takes."** That's provable directly, unlike some of the earlier chain properties which required inference:

- Run `wrangler deployments status --name my-worker-production` before the rehearsal — confirm which version is serving.
- Run the rollback command from the checklist, verbatim, not from memory.
- Run `wrangler deployments status --name my-worker-production` again — confirm the version flipped and is now at 100%.
- Hit the health-check URL and confirm it responds.
- The proof artifact is the timestamp pair: trigger-decision-time and rollback-confirmed-time. That's the number you write down. An untimed rollback path is a belief; a timed one is a capability.

Where you can't fully prove something from outside: you can't prove a checklist will hold up under real 2am stress by rehearsing it on a calm afternoon — human factors under duress are different from human factors when relaxed. Next-best evidence: rehearse it more than once, ideally with a stopwatch and no advance notice to yourself of the exact moment, and treat the first real incident as a chance to update the checklist afterward, not proof it was already perfect.

## Produce the artifact

`./checklists.md` at the guide root, containing:
1. Pre-deploy checklist (filled in, not templated)
2. Deploy checklist (with your actual commands)
3. Post-deploy checklist (with your actual health-check URL and "the signal" spelled out)
4. Rollback checklist (with a real trigger, and the rehearsal timestamp/duration recorded at the bottom)

This file is the actual deliverable of this rung, more than any code. Keep it in the repo alongside the Worker, and treat "the checklist is stale" (wrong Worker name, wrong URL, no rehearsal date) as a defect worth fixing the next time you touch deploy config.

## Pitfalls

- **Writing the rollback trigger during the incident.** This defeats the entire purpose of the exercise. If you catch yourself deciding "should we roll back?" for the first time while staring at a dashboard, the checklist wasn't done — it was decoration.
- **Confusing `wrangler rollback` with `wrangler versions deploy --percentage`.** One is instant and total; the other is gradual and partial. Reaching for the gradual tool during an active incident when you meant the instant one costs you exactly the minutes you don't have.
- **Never actually running the rollback command until the day you need it.** A command you've read about but never typed has a nonzero chance of a typo, a missing flag, or an auth issue you didn't know about — discover that on a calm Tuesday, not during an incident.
- **Treating "the signal" in post-deploy as vague ("check if it looks okay").** If it's not specific enough that a different person on your team could look at the same output and reach the same verdict, it isn't a signal yet.
- **Letting the checklist go stale.** Worker names change, health-check paths change, people who were "awake and reachable" change teams. A checklist last updated eight months ago is closer to folklore than to a procedure.
- **Forgetting `--message` on the rollback.** Cheap to add, and it's the only breadcrumb future-you has for "why did production change on this date."

## Common misconception

> "Rollback is just redeploying the old code, so it's basically the same operation as a normal deploy, just backwards."

Not the same operation. A normal deploy in your L07 pipeline goes through tests, an approval gate, and (ideally) a promoted immutable version — deliberately slow, on purpose, because untested changes are the risk it's guarding against. `wrangler rollback` is deliberately the opposite: no gate, no build step, just "make this exact already-known-good version serve everything, right now." Good rollback design treats speed as the entire point and treats "did we re-verify this build" as irrelevant, because the version being restored already went through verification once, on its way to being production in the first place.

> "If I've never had an incident, I don't need a rollback checklist yet."

The checklist isn't insurance against a hypothetical; it's what makes the mechanism trustworthy at all. An unrehearsed `wrangler rollback` might still work — but "might still work" is exactly the sentence a checklist exists to eliminate.

## Check yourself

<details>
<summary>1. What's the difference between `wrangler rollback` and `wrangler versions deploy --percentage`, and why does confusing them matter during an incident?</summary>

`wrangler rollback` immediately flips 100% of traffic to a specified (or the previous) version — instant, total, across all routes and domains. `wrangler versions deploy --percentage` gradually splits traffic across recent versions — partial, ramping. During an incident you want the former; reaching for the latter by mistake leaves some fraction of users still hitting the broken version while you figure out why traffic didn't fully move.
</details>

<details>
<summary>2. Why must the rollback trigger be written down before the deploy starts, rather than decided during the incident?</summary>

Because judgment under stress (adrenaline, a filling Slack channel, unclear signal) is worse than judgment on a calm afternoon. Writing the trigger in advance is a pre-committed decision by a clear-headed version of you, removing the need for the panicked version of you to invent a threshold on the spot.
</details>

<details>
<summary>3. What two Wrangler commands tell you what is currently serving production, and what's the difference between them?</summary>

`wrangler deployments list` shows the 10 most recent deployments (history). `wrangler deployments status` shows the current production traffic split (what's serving right now, and in what proportions if you've done a gradual rollout). List is history; status is the live state.
</details>

<details>
<summary>4. Why does this lesson insist you actually run a rollback against production on a calm afternoon, rather than just writing the checklist?</summary>

A written-but-never-executed procedure can still be wrong — a missing flag, a naming mismatch, an auth gap you didn't know about. Running it for real is the only way to convert "I believe this works" into "I watched this work and I know how long it took." That timed number is the actual proof this rung produces.
</details>

<details>
<summary>5. Why is "gradual deployments might not be free-tier" flagged as unverified rather than stated as fact, and what should you do about it?</summary>

The grounding used to write this guide found gradual deployments plausible on the free tier but had no explicit confirming citation from Cloudflare's pricing page. Rather than assert it, the honest move is to check the current Workers pricing/docs page yourself before designing a checklist step that depends on `--percentage` being available to you.
</details>

<details>
<summary>6. What's the actual deliverable of this lesson, and where does it live?</summary>

`./checklists.md` at the guide root (not inside `lessons/`) — four filled-in checklists (pre-deploy, deploy, post-deploy, rollback), with a real rollback trigger and a recorded rehearsal timestamp/duration, not a generic template.
</details>

## Terms used

See [../dictionary.md](../dictionary.md) for: version, deployment, rollback, gradual deployment, traffic split, health check, rollback trigger.

## Going deeper

- [../../zero-downtime-operations/_index.md](../../zero-downtime-operations/_index.md) — the theory companion to this rung: why rollback speed and health-check design matter for uptime, beyond just this lab's two Workers.
- [../../incident-response/_index.md](../../incident-response/_index.md) — what happens around a rollback in a real incident: who's paged, who decides, how the trigger you wrote here fits into a bigger response process.
- [../../release-management/_index.md](../../release-management/_index.md) — where checklists like these fit into a broader release process across more than one Worker or one lab.
- Sibling lesson: [./L07-the-deploy-pipeline.md](./L07-the-deploy-pipeline.md) — the immutable-version pipeline this rung's rollback command depends on.
- Sibling lesson: [./L09-prove-it.md](./L09-prove-it.md) — next rung: turning your isolation inventory into an adversarial, evidence-backed attestation.
