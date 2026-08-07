# GitHub Actions — CI/CD: Debugging at Staff Level

> How CI/CD pipelines actually fail, the order you look at things in the first fifteen minutes, and when a staff engineer stops root-causing a red pipeline and stabilizes it instead.

Debugging GitHub Actions is unlike debugging application code in one decisive way: the crime scene is destroyed the moment the job ends. The ephemeral VM that ran your job — the [runner model](./concepts.md) that makes runs clean and parallel — is torn down and gone, taking its filesystem, its env, and its state with it. You are almost always doing forensics on what a now-vanished machine chose to print. That single fact shapes everything below: you cannot re-inspect the scene, so you must be disciplined about reading what evidence survived and ruthless about instrumenting *before* the next run so more evidence survives it.

## How this layer fails

The failure modes here are specific to a system that is declarative on the outside, imperative on the inside, and distributed across machines you don't control.

- **The silent step.** A `run` step executes a command that fails in a way the shell doesn't propagate — a piped command whose failure is masked, a script that exits 0 despite an error, a background process that dies unnoticed. The step goes green; the pipeline lies. This is the most dangerous class because nothing turns red.

- **Context and expression bugs.** An `${{ }}` expression evaluates to empty or the wrong value: a `needs.<job>.outputs.<x>` that references an output the upstream job never actually wrote, an `if:` that gates on a ref that isn't shaped the way you assumed, a context field that's null on this event type. The workflow runs; it just runs *wrong*, quietly.

- **The permissions/token wall.** A step fails with an auth or 403 error not because the credential is wrong but because the `GITHUB_TOKEN` was downscoped (or never scoped up) for what the step needs — or because a fork PR correctly received a read-only token and no secrets, exactly as [concepts §6](./concepts.md) describes. It looks like a broken credential; it's a policy doing its job.

- **The environment-delta bug.** Works on your laptop, works in a local runner, dies on the hosted image — because the preinstalled tool is a different version, a path differs, a dependency the image used to include no longer does, or the shell is different on Windows runners. The code didn't change; the ground under it did.

- **Cache poisoning and staleness.** A cache key that's too coarse restores a stale dependency tree, or too fine so it never hits and every run rebuilds from cold. Worse: a cache key that collides across contexts serves one job's bytes to another. The build "passes" on corrupted inputs, or is mysteriously slow forever.

- **Cross-job state assumptions.** A job assumes a file, an install, or an env var from another job — forgetting that jobs run on *separate, share-nothing machines* and only artifacts and declared outputs cross the boundary. The `needs` edge sequences them; it does not share their disks.

- **Flaky / order-dependent runs.** The pipeline is green four times and red the fifth: a race between parallel jobs touching a shared external resource, a test suite with hidden inter-test coupling, a network call to a flaky dependency, a `schedule` trigger firing later than assumed. Intermittence is the tell.

- **The trigger mismatch.** "The workflow didn't run" — but it did, on a different event, or it was filtered out by `paths:`/`branches:`, or it ran on the fork's context instead of the base repo's. The absence is real; the cause is a filter, not a bug.

## The triage sequence

The first fifteen minutes are about *narrowing*, not fixing. Do these in order, and understand *why* the order holds.

**First: read the run header, not the logs.** What event triggered this, on what ref, at what SHA? A shocking fraction of "it's broken" is "it ran on the wrong thing" — a `pull_request` from a fork with a read-only token, a push to a branch your filter excludes, a stale SHA. You confirm you're even debugging the run you think you are. If the header contradicts your assumption, you may already be done.

**Second: read the job tree structurally.** Which jobs are green, red, and *skipped*? A red `deploy` beneath a red `test` is one failure and one correctly-behaving gate — do not open two investigations. Find the *first* job that actually failed on its own merits; everything downstream of it is noise until it's fixed. This is where you cut the problem from "the pipeline is broken" down to "this one job failed."

**Third: open only the failed step's log — and check whether it's loud enough to explain itself.** Within the guilty job, one step is red (or one step is green but lying). Read *that* step. If the log names the cause, you're into fixing. If the log is too quiet — the silent-step case — you don't stare harder; you *re-run that single job with step debug logging on* to make the runner and the actions tell you what they resolved. The order matters because debug logging is expensive and noisy; you earn it by first proving the normal log can't explain the failure.

The discipline is: **structure before content.** You always know *which* job and *which* step before you read a single line of output, because reading logs without knowing where the failure lives is how an hour disappears.

## Localizing the fault

The whole game is cutting the search space in half. In this domain the cuts are specific.

- **Bisect the job graph, not the code.** The DAG *is* a decision tree. If the failure is downstream, walk *up* the `needs` edges: is the upstream job's output actually populated? Print `needs.<job>.outputs.<x>` in the first step of the failing job. Half the time the "downstream bug" is an upstream job that emitted an empty string, and you've halved the search in one step.

- **Bisect step-by-step within the job.** Because steps share the runner's filesystem, you can insert a diagnostic step between any two real steps that prints the exact state — files present, env vars set, the value about to be consumed. This is the runner-equivalent of a breakpoint: you're asking "was the world correct *here*, before the step that failed?" Move the probe until the last-good and first-bad steps bracket the fault.

- **Bisect the environment with an interactive session.** For the works-locally-fails-on-runner class, the split is your-machine versus the-hosted-image. Don't try to reproduce locally — local already works. Get inside the live runner (an interactive session, or temporary steps that dump tool versions, paths, and the working directory) and diff the two environments until the one differing variable falls out.

- **Bisect time with re-runs.** Is it deterministic? Re-run the failed job. Green on retry with zero changes means flake — now you're hunting a race or an external dependency, a completely different investigation than a hard failure. One re-run cleanly splits "real bug" from "intermittent," and that split changes every subsequent move.

- **Bisect history with the workflow file's own commits.** Workflow files are versioned like any code. If the pipeline broke and no app code should have affected it, diff the workflow file across recent commits — a changed action version, a tightened `permissions` block, an edited `if:`. Git bisect over the workflow file itself often names the culprit line.

## The hard bugs

**The green lie (silent-step false success).** A step exits 0 while the thing it was supposed to do failed — a piped command whose real failure is hidden behind a successful final stage, a script missing strict error handling. It's a nightmare because *nothing is red*; you discover it downstream or in production. **How you corner it:** distrust green on any step doing real work. Make your `run` steps fail loudly — strict shell error handling so a mid-pipe failure actually propagates — and assert on outcomes, not just exit codes (the artifact exists, the row count is right). You corner the green lie by refusing to let a step's exit code be the only witness.

**The fork-PR permissions trap.** A workflow works on internal pushes and fails only on pull requests from forks, because fork PRs correctly get a read-only token and no secrets. Someone "fixes" it by reaching for `pull_request_target` — and now, as [concepts §9](./concepts.md) warns, they've handed a write-scoped token to code an attacker controls. **How you corner it:** recognize the *pattern* — "only fails on fork PRs" is a policy signal, not a bug. The fix is to redesign the trust boundary (do untrusted work with the read-only token; do privileged work in a separate, gated context), never to widen the token on untrusted input. See the [supply-chain-security guide](../supply-chain-security/_index.md).

**The heisenbug cache.** A cache key that collides or is too coarse serves stale or wrong bytes, so the build passes on inputs that don't match the source — and it reproduces only when the cache happens to be warm with the poisoned entry. **How you corner it:** make the failure deterministic by taking the cache out of the equation — run with the cache disabled or a busted key and see if the failure vanishes. If green-with-cache and red-without (or vice versa) diverge, the cache is your bug. Then fix the key to be a true function of its inputs (a hash of the lockfile, scoped so it can't collide across contexts), because a cache key is a *correctness* claim, not just a speed one.

**The parallel-job race.** Two matrix cells or two independent jobs touch the same external resource — a shared test database, a deploy target, a rate-limited API — and clobber each other, so the pipeline fails only when the timing lines up. **How you corner it:** the tell is intermittence that correlates with parallelism. Serialize the suspects (a concurrency group, or make each job's external resource unique per-cell) and watch the flake disappear. Then decide whether the real fix is isolation (each job gets its own resource) or a concurrency gate — sharing mutable external state across parallel jobs is the anti-pattern underneath.

**The clock-and-schedule drift.** A `schedule`/cron workflow is assumed to fire at an exact minute and doesn't — GitHub explicitly treats scheduled runs as approximate, as [concepts §2](./concepts.md) notes — or a job's logic assumes a wall-clock alignment that the runner's actual start time violates. **How you corner it:** stop trusting the schedule to be punctual. If timing matters, make the job read and log the *actual* time it started and reason from that, not from the cron expression. Anything that must happen at a precise instant does not belong on `schedule` alone.

## False trails

These symptoms reliably point people at the wrong cause. Recognizing them saves the hour.

- **"The credential must be wrong."** Auth/403 failures in Actions are *far* more often a `permissions` scope or a fork-PR token policy than an actually-invalid secret. Check what the token was *allowed* to do before you rotate a single credential.

- **"The action is broken."** When a third-party action suddenly behaves differently, the action didn't break — a mutable tag moved under you, or an input you pass now resolves differently. Check the resolved version and inputs (this is exactly what step debug logging shows) before you file a bug against someone else's repo.

- **"The runner is slow / GitHub is having an outage."** Occasionally true, usually not. A run that got slower is far more often a cold cache, a newly-added job on the critical path, or redundant work that a path filter should have skipped. Blaming the platform is the comfortable answer that stops you from reading your own critical path.

- **"It's flaky, just re-run it."** A re-run passing does not mean the bug is gone — it means the bug is *intermittent*, which is a real bug with a real cause (a race, an order dependency, a flaky external call). "Re-run until green" is how a race gets normalized into a permanent tax. The green retry is a clue, not a fix.

- **"The YAML is fine, I checked it."** Reading YAML by eye validates *form*, not *meaning*. It can be perfectly valid and still gate on the wrong ref or consume an output that's never written. Valid is not correct; run `actionlint` for form and *trace the values* for meaning.

## When to stop debugging

A red pipeline that blocks every deploy, or a broken pipeline actively shipping bad builds, is an incident — and the staff move is to separate *stabilize* from *root-cause*. You stop digging and stabilize when:

- **The pipeline is blocking the whole team.** A broken required check that no one can merge past is bleeding the org by the minute. Get people unblocked first — revert the workflow change to the last-known-good commit, or temporarily route around the broken check — *then* diagnose on your own time. Root-causing a bug while forty people wait is a false economy.

- **A bad pipeline is deploying bad builds.** Stop the line immediately: disable the deploy workflow or pause the environment so nothing else ships on the broken path. A pipeline that deploys is a loaded weapon; you make it safe before you investigate why it misfired.

- **You've spent your time-box without narrowing.** If fifteen focused minutes haven't cut "the pipeline is broken" down to a specific job and step, the failure is telling you your instrumentation is inadequate — and the fix is to *revert to green and add instrumentation*, not to keep staring. Stabilize, then make the next run louder.

**How you preserve evidence while stabilizing.** The ephemeral runner already deleted the crime scene, so evidence discipline here means *capturing before you revert.* Before you roll back the workflow change, save the failing run: download its full logs with the `gh` CLI, screenshot or link the failed job tree, and note the SHA and event from the run header. If you re-run with debug logging to capture more, do that *before* the revert removes the trigger. The revert makes the pipeline green; the saved run is what you actually debug afterward, calmly, off the critical path. A staff engineer never has to choose between stopping the bleeding and understanding the wound — they stop the bleeding *and* pocket the evidence on the way out.

The judgment underneath all of this: a green pipeline that you've stabilized by reverting is a *known* state you can build from. A red pipeline you're heroically debugging live, with the team blocked and the evidence evaporating, is an unknown state that's costing the org the whole time. Choose the known state first. Debugging is a luxury you buy with stability, not the other way around.

## See also

- [./tools.md](./tools.md) — the instruments this playbook puts in sequence
- [./concepts.md](./concepts.md) — the concepts ladder these failures map onto
- [../cicd-pipelines/_index.md](../cicd-pipelines/_index.md) — the broader pipeline design context
- [../incident-response/_index.md](../incident-response/_index.md) — stabilize-first judgment when a red pipeline becomes an incident
- [../supply-chain-security/_index.md](../supply-chain-security/_index.md) — the trust-boundary and token-scope failures, in depth
