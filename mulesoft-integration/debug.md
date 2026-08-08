# Debugging Playbook: MuleSoft & API-Led Integration

> Failure taxonomy, a triage sequence, how to localise a fault in a multi-layer estate, the bugs that are genuinely hard, the false trails that waste a day, and when to stop.

**Tier:** All  ·  **Lesson handle:** Take the last integration failure you actually hit (or a plausible one from the flow you built in L03/L06) and run it through the triage sequence below end to end, writing down which question in the sequence actually located the fault. Most of the time it's earlier in the sequence than you expect.

---

## Intuition

Picture a package that goes missing between a warehouse and a customer's front door. It passed through a loading dock, a sorting facility, a regional hub, a delivery truck, and finally a porch. When the customer calls to say it never arrived, the worst way to investigate is to start interrogating the delivery driver about their state of mind that day. The better way is to ask, in order: which of the five checkpoints have a scan confirming the package passed through it? That's it. You don't debug the driver's judgment first. You find the last checkpoint with a confirmed scan and the first checkpoint without one, and the fault lives somewhere in between. Everything before the last good scan is proven innocent. Everything after the first missing scan is unproven, not guilty — the package might still turn up.

An integration failure in a Mule estate has exactly this shape, and it's worth internalizing before anything else in this playbook: a request crosses an Experience API, a Process API, a System API, a connector, and a backend system, and at every one of those boundaries there is (or should be) a checkpoint — a log line, a correlation ID, a response code — that tells you the request passed through alive. Debugging a Mule failure is not fundamentally different from tracing the package. It is boundary-walking. The engineers who are fast at this are not smarter at DataWeave; they are disciplined about finding the last good checkpoint before they touch a single line of transformation logic.

The corollary, and the thing that separates competent triage from thrashing: most of what looks like "a bug in my flow" is actually a bug in what the flow *received* — an upstream contract someone else changed, a downstream system that started timing out, a config value that's different in this environment than the one you tested in. The habit this playbook is trying to install is: prove where the request actually broke before you start reading DataWeave line by line, because DataWeave is very rarely where the real fault lives, and it is the first place people look because it's the last place they wrote code.

---

## What's actually happening

### A taxonomy: five failure shapes, not one

Every integration failure you'll hit sorts into one of five shapes. Naming the shape early changes where you look, so this is the first thing to establish, before touching logs.

**1. Contract mismatch.** The request or response doesn't match what the receiving side expects — a field renamed, a type changed from string to number, a required field now missing, an enum value the consumer doesn't recognize. This is the single most common integration failure and it is not a Mule bug at all; it's a coordination failure between two teams who each changed their side of a contract independently. Spec-first development (L05) exists specifically to make this class of failure loud and early — a contract published to Exchange, with consumers building against a mock, is supposed to surface a breaking change before it ships, not after. When it still gets through, it's because someone bypassed the spec, or the spec itself was ambiguous and both sides interpreted it differently.

**2. Transformation defect.** The DataWeave script itself is wrong — an off-by-one in an array index, a `map` that should have been a `pluck`, a date format string that doesn't match the actual incoming format, a null-unsafe selector chain. This is genuinely "your code is wrong," and it's the shape most people jump to first, which is exactly backwards — it should be checked *after* you've confirmed the input to the transform is what you think it is.

**3. Connectivity / infrastructure failure.** The downstream system is down, slow, unreachable, or rejecting the connection outright — DNS failure, TLS handshake failure, connection refused, connection pool exhausted, timeout. These show up as typed errors (`HTTP:CONNECTIVITY`, `HTTP:TIMEOUT`, `DB:CONNECTIVITY`) and are usually the easiest to diagnose precisely because Mule's typed error model names them so specifically — the hard part is usually not diagnosis, it's that you don't control the downstream system and can't fix it, only handle it gracefully (L07).

**4. Environment / configuration drift.** The flow works in one environment and fails in another, with no code difference at all. A property file has a stale endpoint URL, a secret rotated in one environment and not another, a policy attached in production that isn't attached in sandbox, a different Mule runtime patch version behaving subtly differently. This shape is deceptive because the instinct is to re-read the code — but the code is identical across environments by construction; the *config* isn't.

**5. State / concurrency defect.** The failure is intermittent, depends on timing, load, or the order requests arrive in — a race between two Parallel For Each branches writing to the same variable scope, an idempotency key collision under concurrent retries, an object store entry expiring mid-flight, a Scatter-Gather route timing out under load in a way it never does in a single manual test. These are the hardest shape, covered in their own section below, because "hard to reproduce" is the defining trait and most of ordinary debugging technique assumes reproducibility.

Getting the shape right before you start is worth more than any individual technique below. A contract mismatch investigated as if it were a transformation defect wastes an afternoon reading DataWeave that was never wrong.

```mermaid
flowchart TD
  A["Failure observed"] --> B{"Reproducible on demand?"}
  B -->|No, intermittent| S["Suspect state/concurrency<br/>see hard-bugs section"]
  B -->|Yes| C{"Same input, different environment,<br/>different result?"}
  C -->|Yes| D["Suspect config/environment drift<br/>diff the properties, not the code"]
  C -->|No, fails everywhere| E{"Typed connectivity error?<br/>HTTP:CONNECTIVITY, DB:CONNECTIVITY, TIMEOUT"}
  E -->|Yes| F["Infrastructure failure<br/>downstream is down or unreachable"]
  E -->|No| G{"Does the payload shape at the<br/>failing boundary match the contract?"}
  G -->|No| H["Contract mismatch<br/>check the spec, not the DataWeave"]
  G -->|Yes, shape is right,<br/>values are wrong| I["Transformation defect<br/>now read the DataWeave"]
```

### Why the layers matter for localisation

L02's three-tier model (System, Process, Experience) is not just an architectural nicety — it is a debugging tool, because it gives you named boundaries to bisect across. A failure reported by a mobile client could originate in the Experience API's own reshaping logic, in the Process API's orchestration, in a System API's transformation, in the connector talking to the backend, or in the backend itself. Five candidate locations, and the fastest path to the real one is the same package-tracking logic from the intuition section: find the last layer where the request looked correct, and the first layer where it didn't. Everything in between is where the fault lives.

This is exactly why correlation IDs matter operationally, not just as a nice-to-have. If every layer logs the same correlation ID on entry and exit, you can pull every log line for one failing request across every layer and lay them out in order — which is the practical version of "find the last confirmed scan."

### Localisation and bisection, concretely

Bisection in a Mule estate looks different at different scales, but it's the same idea each time: cut the suspect region in half, determine which half contains the fault, repeat.

**Across layers.** If a request fails somewhere between the Experience API and the backend system, and you have correlation IDs and logging at each boundary, you don't need to guess — you read the logs at the midpoint (typically the Process API) and ask "did the request arrive here looking correct, and did the response leave here looking correct?" If both are fine at the midpoint, the fault is downstream of it (System API, connector, backend). If either is wrong at the midpoint, the fault is at or before it. Repeat within the half that's still suspect.

**Within a single flow.** The exact same idea applies inside one flow, using Loggers or breakpoints as your bisection points. Rather than reading every processor from the source down, add a Logger (or step through with a debugger) at the midpoint of the flow — after the third processor of six, say — and check whether `payload`/`attributes`/`vars` look correct there. If they do, the fault is in processors four through six. If they don't, it's in one through three. This is precisely the discipline L03 built with the "narrate payload/attributes/vars at every processor boundary" habit — that habit is what makes bisection cheap, because you already know what each compartment should hold at each point, rather than having to reconstruct it under pressure while something is on fire.

**Across environments.** When a flow behaves differently in two environments with identical code, bisect the *configuration surface*, not the code: diff the property files, diff the attached API Manager policies, diff the runtime version and connector versions, diff any secrets that might have rotated in one environment and not the other. Don't re-read the flow XML looking for a difference that structurally cannot exist if the artifact deployed is the same one.

**Across a change history.** If a flow that worked yesterday fails today and nobody remembers touching it, the artifact is your friend: what actually changed. A new dependency version, a scaffolded flow re-generated from an updated contract, a policy someone attached in API Manager without telling the team, a downstream system that shipped its own change. Bisecting a change history means finding the actual diff before theorizing about the mechanism — "what changed" is a factual question with a factual answer, and it's usually faster to answer than "why is this broken" asked cold.

```mermaid
sequenceDiagram
  participant Mob as Mobile client
  participant EA as Experience API
  participant PA as Process API
  participant SA as System API
  participant BE as Backend

  Mob->>EA: request, correlationId=abc123
  EA->>PA: forwarded, correlationId=abc123
  PA->>SA: forwarded, correlationId=abc123
  SA->>BE: query
  BE-->>SA: unexpected shape or error
  Note over SA: log correlationId=abc123<br/>at this boundary shows a bad response
  SA-->>PA: propagated error or bad payload
  PA-->>EA: propagated
  EA-->>Mob: 500 or wrong data

  Note over Mob,BE: With correlationId=abc123 logged at every<br/>boundary, you read entry/exit at each hop<br/>and find the first hop where it went wrong<br/>rather than guessing which layer to open first.
```

### The triage sequence

This is the order to ask questions in, before you open a single flow. It's deliberately front-loaded with cheap checks, because the majority of integration failures are caught by the first two or three questions.

1. **What is the exact error, verbatim, and what type is it?** Mule 4's typed errors (`HTTP:CONNECTIVITY`, `DB:QUERY_EXECUTION`, `APIKIT:BAD_REQUEST`, and so on) are informative by design — the type tells you which of the five taxonomy shapes you're likely dealing with before you've read a single processor. A connectivity-typed error is not a transformation bug; don't go looking for one.
2. **Did this ever work, or is it new?** If it's new, the change history bisection applies — something changed, find what. If it's never worked, you're not debugging a regression, you're debugging a design or a first-time contract mismatch.
3. **Is it environment-specific?** Reproduce (or check logs for) the same request in another environment. If it only fails in one, you're in configuration-drift territory, not code territory, and you should stop reading the flow and start diffing properties and policies.
4. **Is it reproducible on demand, or intermittent?** This is the fork that determines whether ordinary step-through debugging will even work. Intermittent failures need the different approach covered below, not more careful reading of the same flow.
5. **At which layer did the payload last look correct?** This is the boundary-walk from the previous section. Answer it with logs and correlation IDs before opening any single flow's internals.
6. **Within that flow, at which processor did payload/attributes/vars last look correct?** This is the in-flow bisection. Only once you're here should you be reading DataWeave scripts line by line.
7. **Is the thing you're now looking at actually wrong, or is it correctly reflecting bad input?** Before rewriting a transform, confirm its input matches what you assumed. A huge fraction of "the DataWeave is wrong" turns out to be "the DataWeave is right and the payload arriving at it isn't what I thought."

### The genuinely hard bugs

Most integration failures fall to the sequence above inside a few minutes. A specific minority don't, and it's worth knowing what they look like going in, because recognizing "oh, this is one of *those*" early saves hours of re-running the same reproduction attempt.

**Intermittent concurrency faults.** A Parallel For Each writing to a variable that isn't actually per-item-isolated the way you assumed, a Scatter-Gather route that only times out under real concurrent load (never under a solo manual test), an idempotency key scheme that collides only when two retries land close enough together to race a check-then-act. The defining trait is that reproduction on your desk, one request at a time, tells you nothing — the fault requires the timing conditions of real concurrent traffic. The only honest approach is to stop trying to reproduce it interactively and instead add fine-grained logging (with correlation IDs and timestamps precise enough to see ordering) *before* the failure happens again in production or load test, then read the logs from an actual occurrence rather than trying to force one.

**Failures that only appear under real load or real data volume.** A connector that streams correctly for a thousand rows and falls over on five million, a For Each that's fine on a small collection and pathologically slow on a large one, a timeout that never fires against a fast test backend but fires constantly against the slower real one. These aren't logic bugs at all — the logic is correct — they're capacity and streaming design bugs (L06's point about size changing the design), and they will never reproduce in a small manual test no matter how many times you run it. The fix is to test at a volume that resembles production, not to keep debugging at a scale where the problem doesn't exist.

**Silent swallowing via the wrong error handler.** `on-error-continue` marks the owning scope as having succeeded (L07) — which means a genuinely failed operation can produce a 200-level response with no error anywhere in the logs you'd normally check, because nothing errored *from Mule's point of view*. This is uniquely hard to debug because the standard first move — "check the error logs" — turns up nothing, since there was no unhandled error. The tell is usually indirect: a downstream side effect that should have happened didn't (a record that should exist doesn't, a payment that should have posted didn't), with no corresponding error anywhere. Finding this requires deliberately auditing every `on-error-continue` in the failing path and asking, for each one, "is it plausible this fired and nobody noticed," rather than trusting that a clean log means nothing went wrong.

**Contract drift that both sides believe is correct.** Two teams each read an ambiguous or under-specified part of a contract and each implemented a defensible interpretation that doesn't match the other's. Neither side's code is "wrong" relative to what they read; the spec itself was the fault, and until you go looking at the actual published spec (not either team's implementation) and find the ambiguity, you can spend a long time each insisting the other side's system must be misbehaving.

**Anything involving a policy attached outside the codebase.** API Manager policies (L08) are configuration on the API *instance*, not in the deployable artifact — which means a behavior change (rate limiting kicking in, CORS suddenly blocking a caller, a JWT validation policy rejecting tokens that used to pass) can appear with literally zero corresponding change in any repository. If nothing in git changed and the behavior changed anyway, check what changed in API Manager before assuming the artifact itself regressed.

### False trails — things that look like the fault and usually aren't

**Assuming the DataWeave is wrong first.** As above: check the transform's actual input before rewriting its logic. A correct transform fed the wrong input produces wrong output every time, and rewriting the transform won't fix it.

**Blaming the connector's timeout setting.** A `HTTP:TIMEOUT` error very often means the downstream system is genuinely slow or down, not that your timeout value is misconfigured. Raising a timeout to make an error go away frequently just delays the same failure and hides a real capacity or availability problem behind a longer wait.

**Reading flow XML for an environment-specific bug.** If the same artifact is deployed to two environments and behaves differently, the flow XML is, by construction, identical in both. Time spent re-reading it for a difference that can't exist there is time not spent diffing the actual property files, secrets, and attached policies, which is where an environment-specific difference has to live.

**Assuming attributes and payload are interchangeable while diagnosing.** A very common false trail during triage itself (not just during original authoring, per L03's Pitfall 2) is looking for a piece of data in the payload when it's actually metadata that lives in attributes, or vice versa — and concluding "the data is missing" when it's actually sitting one compartment over.

**Chasing a Choice router's conditions when the router never had a matching branch to begin with.** If a Choice has no `otherwise` and none of its `when` conditions match, some configurations raise a routing error rather than silently doing nothing — but the instinct under pressure is often to re-read every condition's DataWeave expression for a subtle bug, when the actual issue is that the input simply doesn't satisfy any branch as designed, and the fix is either a missing `otherwise` or a genuinely new case nobody anticipated, not a broken expression.

**Suspecting the platform when the actual fault is a stale local mental model of the platform's version.** MuleSoft's tooling and product surface changed meaningfully within the last couple of years (the IDE landscape, the Flex→Omni Gateway rename, CloudHub 2.0's constraints relative to 1.0). A behavior that looks like "this used to work and now it's broken" is sometimes actually "the documentation or tutorial I'm recalling described an older product generation," not a real regression. Before assuming a genuine bug, it's worth confirming you're reasoning about the version of the platform actually in front of you.

### When to stop debugging

Debugging has a point of diminishing returns, and recognizing it is a skill in its own right, not a concession.

**Stop and escalate the taxonomy shape, not the specific bug, when the fault is outside your boundary.** If triage has localized the fault to a downstream backend system, a third-party API, or infrastructure you don't operate, further time spent inside your own flow is wasted — the correct action is reporting exactly what you found (which boundary, what the request/response looked like there, the typed error if any) to whoever owns that system, not continuing to poke at your side of a contract that was never broken.

**Stop chasing an intermittent fault interactively once you've confirmed it's a concurrency shape.** Repeatedly running the same manual reproduction and getting a clean result each time is not evidence the bug is gone; for a genuinely timing-dependent fault it's expected. Switch modes: add logging that will capture the next real occurrence, and wait for real traffic or a real load test to produce one, rather than burning hours on solo reproduction attempts that were never going to trigger the race.

**Stop when the fix under consideration is a workaround for a symptom you haven't actually explained.** Raising a timeout, adding a retry around a call that already has a retry, or wrapping something in `on-error-continue` to make an alarm go quiet are all real techniques with real uses — but reaching for them *because the actual mechanism is still a mystery* is the sign to stop and go back to the triage sequence rather than ship a change whose only justification is "the symptom went away."

**Stop and write down what you know when a session is genuinely inconclusive.** If the triage sequence has been run fully — error type identified, environment checked, reproducibility checked, layer localized as far as logs allow — and the fault still isn't pinned down, the productive move is recording exactly what's been ruled out and what's still open (which is also the raw material for a correlation-ID-driven capture the next time it happens), rather than continuing to guess. A well-documented dead end saves the next person, including future you, from re-running the same ruled-out theories.

---

## The workflow (copy this)

A concrete run of the triage sequence against a stand-in failure, so the abstract steps above have a worked example.

### Step 1 — Capture the exact error and its type

Suppose a Process API call into a System API is failing intermittently with a mix of `HTTP:TIMEOUT` and, occasionally, a payload that looks truncated. Write down the literal error type and message before doing anything else. `HTTP:TIMEOUT` already tells you this is shape 3 (connectivity/infrastructure) at least some of the time — don't start by reading the Process API's DataWeave.

### Step 2 — Check whether it's new or environment-specific

Confirm: did this System API call work reliably last week? Does the same request against the same backend fail in every environment, or only in one (say, production, under real load, but never in sandbox with a single test request)? If it's production-only under load, that's already a strong signal pointing toward the "only appears under real load" hard-bug category, not a logic defect.

### Step 3 — Check reproducibility

Try the exact same request by hand a handful of times. If it succeeds every time in isolation but fails under concurrent production traffic, you've confirmed this is a load/concurrency-flavored fault, not something step-through debugging on your desk will surface.

### Step 4 — Walk the layer boundary with correlation IDs

Pull the logs for several failing correlation IDs across Experience, Process, and System API boundaries. Confirm exactly where the timeout is occurring — is the System API timing out waiting on the backend, or is the Process API timing out waiting on the System API (which itself succeeded, just slowly)? This distinguishes "the backend is genuinely slow under load" from "an intermediate timeout is set too aggressively for a backend that's actually fine, just not instant."

### Step 5 — Decide the fix based on the confirmed shape, not the first guess

If the backend genuinely can't keep up under real concurrent load, the fix is a capacity or design conversation (batching, caching, a queue to smooth the load), not a bigger `Until Successful` retry count, which would just apply more concurrent load to an already-overloaded backend. If instead an intermediate timeout is simply set shorter than the backend's real (but fine) response time under load, the fix is adjusting that timeout to a realistic value — which is a legitimate, narrow fix precisely because you've confirmed the mechanism first.

### Step 6 — Write down what was ruled out

Before closing the investigation, note explicitly: it is not a transformation defect (payload shape was correct at every boundary before the timeout), it is not a contract mismatch, it is not environment drift (reproduces the same way whenever load is high enough, in any environment). This record is what makes the next similar-looking failure fast to triage instead of starting from zero.

---

## Produce the artifact

Take a real (or realistic) failure from your own flow, and write it up in exactly this shape — a short document, not a formal template, but hitting every one of these points:

- **The verbatim error and its type**, or a precise description of the observed wrong behavior if no exception was raised.
- **Which of the five taxonomy shapes** it turned out to be, and — this is the important part — which shape you *first guessed* it was, if different, and what specifically corrected the guess.
- **The boundary walk**: which layer last looked correct, which layer first looked wrong, and what evidence (log lines, correlation ID, response body) established that.
- **The false trail, if any**, that you started down before the real cause emerged, named honestly.
- **The actual fix**, and one sentence on why it addresses the confirmed mechanism rather than just making the symptom go away.

Keep a running file of these. A handful of them, over time, becomes a personal (or team) pattern library that makes the triage sequence faster every time, because "oh, this looks like that timeout-under-load one from before" is a real speedup once you've built the muscle.

---

## Pitfalls

### Pitfall 1 — Opening the Transform Message component first

**Symptom:** The instinct, the moment something's wrong, is to open the DataWeave script and start reading it line by line.

**Why:** DataWeave is where you spend the most keystrokes writing a flow, so it feels like the most likely place for a bug to be — but it's frequently correct code operating on input that doesn't match what the author assumed, which is a different fault (contract mismatch or upstream defect) wearing a DataWeave costume.

**Fix:** Confirm the transform's actual input first — log or inspect `payload`/`attributes`/`vars` immediately before the transform runs — before touching the script itself.

---

### Pitfall 2 — Treating an intermittent bug like a reproducible one

**Symptom:** Running the same manual test over and over, getting inconsistent results, and concluding either "it's fixed" (after one clean run) or continuing to tweak the flow hoping the next run will fail differently and reveal something.

**Why:** Concurrency and load-dependent faults are, by definition, not reliably triggered by a single manual request. Treating them as if they were wastes time and produces false confidence from clean runs that mean nothing.

**Fix:** Once reproducibility has been checked and found to be inconsistent, switch to instrumentation-and-wait: add correlation-ID-tagged logging fine enough to reconstruct ordering, then analyze the next real occurrence instead of chasing more manual reproductions.

---

### Pitfall 3 — Debugging code when the actual difference is configuration

**Symptom:** A flow works in one environment and fails in another with identical deployed code, and time gets spent re-reading the flow for a difference that structurally can't be there.

**Why:** If the artifact is the same, the code is the same. Anything environment-specific has to live in property files, secrets, or API Manager policy attachments — not in the flow definition.

**Fix:** Diff the configuration surface (properties, secrets, attached policies, runtime/connector versions) before re-reading a single line of flow logic.

---

### Pitfall 4 — Assuming a clean error log means nothing went wrong

**Symptom:** A downstream effect that should have happened silently didn't, but there's no corresponding error anywhere in the logs, and the investigation stalls because "there's no error to chase."

**Why:** `on-error-continue` marks its owning scope as successful by design (L07) — a real failure inside that scope produces no unhandled error and can look, from a log-scanning point of view, identical to success.

**Fix:** When a downstream effect is missing with no error trail, audit every `on-error-continue` in the candidate path explicitly, rather than trusting an absence of errors as an absence of failure.

---

### Pitfall 5 — Escalating without having localized the boundary

**Symptom:** Reporting "the integration is broken" to an owning team (or to a downstream vendor) without being able to say which boundary the request last looked correct at.

**Why:** Without the boundary walk, the other team has to redo your triage from scratch, and a report that just says "it's broken" often bounces back and forth between teams each assuming the fault is on the other side.

**Fix:** Do the boundary walk with correlation IDs before escalating, and hand off the specific boundary and evidence, not just the symptom.

---

### Pitfall 6 — Fixing the symptom via retry, timeout, or `on-error-continue` before the mechanism is understood

**Symptom:** Adding a retry, lengthening a timeout, or wrapping a failing scope in `on-error-continue` to quiet an alarm, applied as the first response to a failure rather than after the mechanism is confirmed.

**Why:** Each of these is a legitimate tool for a specific, understood failure mode — but applied blind, a retry can amplify load on an already-struggling backend, a longer timeout can hide a real capacity problem, and `on-error-continue` can convert a loud failure into a silent one (see Pitfall 4) without fixing anything.

**Fix:** Confirm the taxonomy shape and the actual mechanism first (the triage sequence), then choose the tool that matches the confirmed cause — not the tool that makes the immediate symptom stop being visible.

---

## Terms used

**failure taxonomy**
The five failure shapes an integration bug sorts into: contract mismatch, transformation defect, connectivity/infrastructure failure, environment/configuration drift, and state/concurrency defect. Naming the shape early determines where to look.

**boundary walk**
Tracing a request across the Experience/Process/System layer boundaries (using correlation IDs and per-layer logs) to find the last layer where the payload looked correct and the first layer where it didn't — the primary localisation technique in a multi-layer estate.

**bisection**
Cutting the suspect region of a fault in half and determining which half still contains it, repeated until the fault is isolated to one point — applied across layers, within a single flow's processors, across environment configuration, or across a change history.

**correlation ID**
A value attached to a request at its entry point and carried through every downstream call and log line, used to reconstruct the full path of one request across layers during triage.

**typed error**
Mule 4's error classification (`HTTP:CONNECTIVITY`, `DB:QUERY_EXECUTION`, `APIKIT:BAD_REQUEST`, and similar), which indicates the failure shape before any code is read — a connectivity-typed error is not evidence of a transformation bug.

**intermittent fault**
A failure that does not reproduce reliably on a single manual request, typically because it depends on concurrency, timing, or real load — requires instrumentation-and-wait rather than repeated manual reproduction.

**false trail**
A plausible-looking but incorrect diagnosis that consumes investigation time before the real cause is found — named explicitly in this playbook's Pitfalls and False trails sections so they can be recognized and skipped faster next time.

**silent swallowing**
A failure that produces no unhandled error and thus no obvious log entry, most often because an `on-error-continue` handler (L07) marked a genuinely failed scope as successful.

---

## Going deeper

### What to study next

This playbook assumes the vocabulary and mechanics built across the rest of the ladder — the Mule event and its compartments (L03), DataWeave as the thing you check *after* confirming its input (L04), the typed error model and the propagate/continue distinction that produces silent swallowing (L07), and the layer model that makes boundary-walking possible at all (L02). If any triage step above felt unfamiliar rather than just unpracticed, that's the lesson to revisit, not this playbook.

### A concrete exercise before moving on

Deliberately reproduce one failure from each of the five taxonomy shapes in a throwaway flow: break a contract between two flows, write a genuinely wrong DataWeave expression, point a connector at an address that doesn't exist, hard-code a config value that differs between two profiles you switch between, and build a small race between two Parallel For Each branches writing to the same variable. Run the triage sequence against each one, timing yourself, and notice which shape took the longest to correctly identify — that's the shape worth deliberately practicing next.

### Where this playbook doesn't reach

Debugging a single application's internals is only part of the picture. Once a fault is confirmed to sit at the platform level rather than inside any one flow — a policy misbehaving across every API it's attached to, a deployment target's own constraints causing failures no flow-level fix can address — that's the territory L09 (deploy and operate) and L10 (architecture judgment) cover, and this playbook's job is done once it's told you that's where you are.
