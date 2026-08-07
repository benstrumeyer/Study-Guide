# What a Flag Is
> A feature flag is a runtime conditional that changes behavior without a new deploy.

**Tier:** 1/10 - What a Flag Is | **Lesson handle:** `what-a-flag-is`

## Intuition

Think about a light switch versus rewiring a house. If you want a lamp off, you don't call an electrician to cut the wire — you flip the switch. The wiring (the code, the deploy) is fixed in place; the switch (the flag) is what changes the observable behavior of the room right now, without touching the wiring at all.

A feature flag is that switch, but for software. Somewhere in your running application there's an `if` statement — or something that resolves to the moral equivalent of one — that asks a question at the moment a request is being handled: "is this thing on?" The answer to that question lives outside the code that asks it. Change the answer, and the next request that comes in behaves differently. No compiler runs, no artifact gets rebuilt, no pipeline pushes new bits to the server. The bits already there just start behaving differently because a value they read changed.

That's the whole idea at its smallest: **a stored, checkable value that a running program consults to decide what to do, where changing the value changes behavior without changing the code.**

Everything else in this guide — targeting, rollout percentages, kill switches, entitlements, experiments — is elaboration on top of this one primitive. Get this rung solid and the rest is just "who reads this switch, who's allowed to flip it, and how long does the switch stay wired in."

## What's actually happening

Concretely, a feature flag has two halves that live in different places and change at different speeds:

1. **The check** — a piece of code, compiled/deployed like anything else, that says "before doing X, ask whether flag `new-checkout-flow` is enabled for this request, and branch accordingly." This half moves at deploy speed. Writing the check, and eventually deleting it, both require a normal code change and a normal deploy.

2. **The value** — a piece of *configuration*, stored somewhere the running program can read at request time: a config file reloaded periodically, a row in a database, a response from a flag-service API, an environment variable, even a percentage baked into a hash function. This half moves at *runtime* speed. Changing it doesn't require a deploy at all — it requires writing to wherever that value lives, and the next evaluation picks it up.

The separation between those two halves is the entire point. The check is expensive to change (it's code); the value is cheap to change (it's configuration). By putting the "is this on" decision into the cheap half, you get a second, faster lever for changing production behavior that doesn't route through your build and deploy pipeline at all.

This is why "does it require a new deploy to change?" is the sharpest diagnostic question for whether something is a flag. If turning a capability on for a user requires writing new code and running it through CI/CD, it's not a flag yet — it's just an `if` statement with a hardcoded condition. It becomes a flag the moment the condition is pulled out into something a non-deploy action can change.

```mermaid
flowchart TD
    A["Request arrives: user wants checkout"] --> B{"Check flag: new-checkout-flow enabled for this user?"}
    B -->|"value: true"| C["Run new checkout code path"]
    B -->|"value: false"| D["Run old checkout code path"]
    E["Ops person flips the flag value"] -.->|"no deploy, no rebuild"| B
```
**Takeaway: the code path branches on a value that lives outside the code, so changing that value changes production behavior instantly.**

A few things worth being precise about, because they trip people up later in this guide:

- **The flag is not the feature.** The feature is the new checkout code. The flag is the switch controlling whether that code runs. You could delete the flag entirely and hardcode `true` — the feature still exists, but you've lost the ability to turn it off without a deploy.
- **"Runtime" doesn't mean "instant" in every implementation.** Some flag systems poll a config source every N seconds; some push updates over a long-lived connection; some require a process restart to pick up an environment variable change (which is a much weaker flag than one that's checked live, because it re-couples the change to a deploy-like action). The strength of a flag system is roughly proportional to how quickly and reliably a value change becomes an observed behavior change, with zero code redeployment.
- **A flag can be as simple as one boolean or as rich as a whole evaluation.** `is_beta_user = true/false` is a flag. So is a function that takes a user ID, their plan, their region, and a random seed, and returns which of three variants they see. Both are "a runtime conditional that changes behavior without a new deploy" — they just differ in how sophisticated the *value* side is. Later lessons build up that sophistication (targeting, percentages, kill switches); this lesson is about the shape underneath all of them.

> **Common misconception:** "A feature flag is just an environment variable." Environment variables *can* implement a flag, but most implementations of env vars require a process restart or redeploy to change, which reintroduces the exact dependency a flag exists to remove. The defining property of a flag is that the value can change while the process keeps running and immediately affects behavior — not the specific storage mechanism.

> **Common misconception:** "If it's configurable, it's a flag." A config value that's set once at deploy time and never touched again in production (say, a database connection string) is configuration, not a flag. What makes something a flag is that it's *expected to be flipped* during the life of a running process to deliberately change behavior — it's an operational lever, not a static setting.

## The workflow (copy this)

This is the minimal, repeatable shape for introducing any flag, independent of which flag *type* it ends up being (that's Lesson 4) or which system stores it (that's Lesson 10). At this rung, the goal is just: wire a boolean switch correctly.

1. **Name the flag with intent, not implementation.** `new-checkout-flow`, not `checkout_v2_enabled_flag_bool`. The name should describe the behavior being toggled, because it will show up in logs, dashboards, and code review for as long as the flag lives.
2. **Write the check at the narrowest point that controls the behavior.** Put the `if` as close as possible to the actual divergent behavior, not scattered across five files. One check, one clear branch.
3. **Store the value somewhere the running process can read without redeploying.** A flag-service SDK call, a config row, a cached-and-refreshed file — anything that isn't "baked into the binary at build time."
4. **Pick a default that fails safe.** If the flag store is unreachable, what does the check return? For a brand-new feature, default to *off* — the old, known-good path — so an outage in your flag system doesn't accidentally turn on unfinished code for everyone.
5. **Deploy the code with the flag off.** This is the "deploy vs. release" split from Lesson 2 — get the dormant code into production first, decoupled from turning it on.
6. **Flip the value, watch, flip back if needed.** This is the whole reason you built the switch: change behavior without touching the wiring.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Repo as Code repo / CI-CD
    participant Prod as Production process
    participant Store as Flag value store
    Dev->>Repo: Add if-check reading flag "new-checkout-flow"
    Repo->>Prod: Deploy (flag defaults to off)
    Note over Prod: Old checkout path runs for everyone
    Dev->>Store: Set new-checkout-flow = true
    Store-->>Prod: Next read picks up new value
    Note over Prod: New checkout path now runs
    Dev->>Store: Set new-checkout-flow = false (if something's wrong)
    Store-->>Prod: Next read picks up new value
    Note over Prod: Back to old path, no redeploy either direction
```
**Takeaway: the deploy happens once; the value can be flipped back and forth afterward with no code movement at all.**

## Produce the artifact

Build the smallest possible real flag so the mechanics stop being abstract. Pick any small piece of behavior in a toy app or script you have handy — a greeting message, a color, a log level, anything.

**Artifact: a one-flag toggle, end to end.**

1. Write a function or endpoint with two visibly different behaviors (e.g., `greet()` returns `"Hello"` vs `"Hey there!"`).
2. Introduce a value that lives *outside* your function — a plain text file, a JSON file, or an environment variable read fresh on each call (not cached once at startup) — call it `flags.json` with `{"friendly_greeting": false}`.
3. Write the check: `if read_flag("friendly_greeting"): return "Hey there!" else: return "Hello"`.
4. Run your program once with the file/value set to `false`, observe the output.
5. Without restarting or redeploying anything, edit the value to `true`.
6. Call the function again in the same running process (or same server instance) and confirm the output changed — *without* having touched the function's code.

If step 6 required you to restart the process, you haven't built a flag yet — you've built a config file that's read once at startup, which is a very different (and weaker) thing. The test of a real flag is: **can the value change while the process keeps running, and does the next read observe the new value?** Push on that until it's true.

## Pitfalls

- **Reading the value once and caching it forever.** If your process reads the flag at startup and holds it in a variable for its whole lifetime, you've turned a flag into a deploy-time setting wearing a flag's name. Real flags are re-read (polled, pushed, or looked up per-request) frequently enough that "flip it" actually means something during the life of the running process.
- **No safe default when the flag store is unreachable.** If your flag-check code throws an exception or hangs when the config source is down, you've made your flag system a new single point of failure for a feature that used to just work. Decide the fail-safe value explicitly, and make it the conservative one (usually "off" / "old behavior").
- **Putting business logic inside the flag check itself.** The check should be a simple read-and-branch. If you find yourself writing "if flag is on AND user.plan == 'enterprise' AND request.region != 'EU'," you're smuggling entitlement and targeting logic into a boolean flag — that's a sign you need the richer machinery from Lessons 5 and 7, not more nesting in this one check.
- **Confusing "the flag exists" with "the feature is releasable."** A flag being wired up correctly says nothing about whether the code behind it is correct, tested, or ready. The flag decouples *deploy* from *release* — it doesn't make the underlying code magically safe to release.
- **Naming the flag after the ticket number instead of the behavior.** `PROJ-4821` tells a reader nothing six months from now. `new-checkout-flow` does. This matters enormously once you get to Lesson 9 (flag debt) — undecipherable names are one of the biggest reasons stale flags never get cleaned up.

## Terms used

- **Flag check** — the code (an `if` or equivalent) that reads a flag's value and branches behavior accordingly. Deployed like normal code.
- **Flag value** — the stored setting the check reads (on/off, or richer data). Changeable without a deploy.
- **Flag store** — wherever the value lives at runtime: a config file, a database row, a flag-service API, an environment variable, etc.
- **Fail-safe default** — the value a flag check should return if the flag store can't be reached; conventionally the conservative/old-behavior value.
- **Deploy** — putting new code onto production infrastructure. (Full treatment in Lesson 2.)
- **Release** — making new behavior observable to users. (Full treatment in Lesson 2 — this is the concept a flag exists to separate from deploy.)

## Going deeper

- Try breaking your own artifact from the "Produce the artifact" section: make the flag store temporarily unreachable (rename the file, kill the env var) and see what your check does. Does it crash? Does it silently pick a default? This is the fail-safe-default pitfall made concrete, and it's worth feeling it fail once on purpose.
- Look at any flag check in a real codebase you have access to (search for `feature_flag`, `is_enabled`, `flag(`, or similar). Ask: where does the value actually live? How fast would a change to that value actually propagate to a running process — seconds, minutes, only on restart? That latency is a real operational property of the system, and it's rarely written down anywhere.
- Notice that nothing in this lesson said *who* is allowed to flip the value, *why* they'd flip it, or *how long* the flag should exist. Those questions — ownership, targeting, lifecycle — are exactly what the rest of this guide adds on top of the bare mechanism you just built.

## Check yourself

1. What are the two halves of a feature flag, and why does it matter that they change at different speeds?
2. Why doesn't an environment variable that's only read once at process startup count as a real feature flag?
3. If your flag store goes down, what should your flag check return, and why?
4. Explain, in one sentence, why "the flag is not the feature" matters.
5. What's the sharpest single question you can ask to tell whether something is a flag versus a hardcoded `if` statement?

<details>
<summary>Answers</summary>

1. The **check** (code, deployed at deploy speed) and the **value** (configuration, changeable at runtime speed). It matters because putting the on/off decision in the cheap-to-change half gives you a way to alter production behavior without going through a build/deploy pipeline.
2. Because if the value is only read once at startup, changing it doesn't affect the already-running process — you'd have to restart (effectively redeploy-adjacent) to see the change, which defeats the "no new deploy" property that defines a flag.
3. It should return a safe, conservative default — typically the old/known-good behavior ("off") — so that an outage in the flag system doesn't accidentally expose unfinished or untested code to everyone.
4. The flag only controls *whether* the feature's code runs; it says nothing about whether that code is correct or ready — you can hardcode the flag to `true` and the feature still exists, or wire it perfectly and still ship a buggy feature.
5. "Can this be changed without a new deploy?" — if changing the behavior requires new code through CI/CD, it's not a flag yet.

</details>

## TL;DR

- A feature flag = a runtime conditional (the **check**, deployed as code) that reads an external **value** (config, changeable without a deploy) to decide behavior.
- The whole point is decoupling *changing behavior* from *deploying code* — that's a faster, separate lever.
- "Does changing it require a new deploy?" is the sharpest test for whether something is a real flag.
- A value cached once at process startup is not a real flag — it needs to be re-readable while the process keeps running.
- Always pick a fail-safe default for when the flag store is unreachable — conservative/old-behavior, not a crash.
- The flag is not the feature: it controls whether code runs, not whether that code is correct.
- Keep the check simple (read-and-branch); don't smuggle targeting or entitlement logic into it — that's later lessons' job.
- Name flags after the behavior they control, not the ticket that created them.
