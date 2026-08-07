# Premature Abstraction

> The second caller has to exist. Not "will probably exist" — exist, in the working tree, today.

**Tier:** Advanced
**Lesson handle:** L07 · Premature Abstraction

## TL;DR

- The rule of three has a strict form: you don't extract on the second occurrence, you extract when the *third* one shows up — and even then only if all three want the same thing for the same reason.
- DRY is about **knowledge**, not characters. Two functions with identical bodies are not duplication if they encode two different facts that happen to coincide today.
- A shared module with exactly one real consumer is worse than the duplicate it replaced — it's harder to delete, and it's an open invitation for the next feature to bend it with a flag.
- The tell that abstraction happened too early: the shared module's signature keeps growing — a boolean, then another boolean, then an `options` object, then a branch inside the body per caller.
- Ben got this right in his own service layer: `frameExtractionService` and `poseAnalysisService` share a *pattern* (cache-aside, check disk before recomputing) but not a shared base class or shared function. That restraint is the correct call, not an oversight.
- This lesson is the mirror image of [L06 — Extract for a Seam](./L06-extract-for-a-seam.md): that lesson tells you when pulling code out is justified; this one tells you when it's justified but the *grouping* is wrong, or not justified at all yet.
- The exception is real: auth, logging, error taxonomies, and wire formats are the small set of things where the retrofit cost is so brutal that designing the shared shape up front, before three callers exist, is the responsible move.
- The fix for a premature abstraction is not "make it more flexible." It's inlining the one-consumer helper back into its caller and watching both sides get simpler.

## Intuition

Picture two coworkers who both happen to drive a red Honda Civic to work. Someone notices the coincidence and decides they should carpool — same car, right? Six months later one of them has kids and needs to leave at 3pm, the other works late and needs to leave at 7pm, and now there's a shared calendar, a negotiated schedule, and a Slack channel just to manage the carpool. The cars were never the same car. They looked alike from the parking lot.

That's what happens when you extract a shared module from two functions that merely *look* alike. The resemblance is real — same shape, same length, maybe even the same variable names — but the two call sites are driving toward different destinations for different reasons. The abstraction doesn't remove work; it adds a coordination layer between two things that had no business being coordinated, and then it grows the equivalent of a shared calendar: a flag to handle caller A's case, another flag for caller B's, and eventually a piece of code that nobody can change without checking who else calls it.

Contrast that with actual carpooling: two people who live on the same block, work at the same office, on the same schedule. That's not a coincidence, it's a shared fact about their lives, and the coordination pays for itself immediately. The whole discipline of "don't abstract early" reduces to one question: is this a shared fact, or a shared shape?

## What's actually happening

### DRY is not about counting characters

"Don't Repeat Yourself" is usually taught as "don't write the same code twice," which is a bad paraphrase of what Andy Hunt and Dave Thomas actually meant: *every piece of knowledge must have a single, unambiguous, authoritative representation in the system.* The unit of duplication is a **fact**, not a **string of tokens**.

Two blocks of code can be byte-for-byte identical and still not be duplication in the DRY sense, if they represent two independent facts that currently have the same value. And two blocks of code can look nothing alike and still be duplication, if they're two hand-maintained encodings of the same rule (e.g., "a phase can't be marked before the previous phase is marked" expressed once as a validation check and once, redundantly, as a UI disabled-state calculation).

The practical test: **if the business reason for these two blocks changes, do they change together, or independently?** If the answer is "independently," they are not duplication — they are a coincidence, and merging them creates a module that has to serve two masters. Every future change has to ask "does this affect the other caller?" and eventually the honest answer becomes "yes, but only when `mode === 'strict'`," and now there's a boolean parameter threading a caller-specific behavior through a "shared" abstraction.

### The rule of three, precisely

The rule of three is often stated loosely as "wait until you've written something three times before extracting it." That's close, but the precise version matters:

1. **First occurrence**: write it inline. Don't even think about extraction.
2. **Second occurrence**: notice the similarity, but don't extract yet. Write it inline again, even if it feels repetitive. This is the step people skip, and it's the load-bearing one.
3. **Third occurrence**: now you have three real data points. Look at what's actually the same across all three and what's different. Extract *only* the part that's the same for the same reason in all three places.

The reason step 2 matters: with two data points you cannot tell a real pattern from a coincidence — you're fitting a line to two points, and any two points fit a line perfectly. With three, if the third one *doesn't* fit the shape you guessed from the first two, you've just learned something real about the boundary, for free, before you built anything around the wrong guess.

Critically, "the third occurrence" means **the third caller exists in the codebase you are looking at**, not "I can imagine a third caller." A hypothetical future caller is not a data point. It's a guess wearing a data point's clothes, and guesses about future requirements are wrong more often than engineers like to admit.

### The single-consumer shared module — worse than duplication

Suppose you have one function, `formatPhaseTimestamp`, used only in `PhaseMarkingList.tsx`. Someone reads it, thinks "this should probably be a shared util since timestamps come up everywhere," and moves it to `utils/formatters.ts`. Nothing else calls it. What did that buy?

- **Nothing was DRY'd** — there was one call site before, there's one call site after.
- **A new import-graph edge was created** for zero benefit (see [L01 — A Boundary Is Not Free](./L01-cost-of-a-boundary.md)).
- **It's now harder to change.** Before: change the function, look at the one file that uses it, done. After: change the function in `formatters.ts`, and even though you *know* only one thing uses it today, you now have to actually check — because the whole point of putting it in a shared file was to invite other callers, and if a second one showed up while you weren't looking, your "safe" change just became a silent regression somewhere else.
- **It's harder to delete.** A function sitting next to its one caller gets deleted the day the caller does — you can see the whole story in one file. A function in `formatters.ts` next to eleven other formatters has to be independently proven dead, which nobody does, so it doesn't get deleted. It just sits there, technically "reusable," reused by nobody, forever.

This is the core claim of this lesson: **a shared module with one real consumer is strictly worse than the same code living next to its caller.** It has all the coordination cost of a shared abstraction and none of the benefit, because there's nothing to coordinate yet.

### The growth pattern that gives it away

Premature abstraction rarely announces itself at extraction time — it announces itself two or three commits later, in the shape of the diff. Watch for this sequence on a "shared" module:

```ts
// commit 1: extraction, looks clean
export function retryWithBackoff<T>(fn: () => Promise<T>): Promise<T> {
  // ...
}
```

```ts
// commit 4: first real divergence between the two callers
export function retryWithBackoff<T>(
  fn: () => Promise<T>,
  options?: { maxAttempts?: number }
): Promise<T> {
  // ...
}
```

```ts
// commit 9: the module now knows about its callers by name, sort of
export function retryWithBackoff<T>(
  fn: () => Promise<T>,
  options?: {
    maxAttempts?: number;
    isFatal?: (err: unknown) => boolean; // poseAnalysisService needs this, frameExtractionService doesn't
    onRetry?: (attempt: number) => void; // frameExtractionService needs this, poseAnalysisService doesn't
  }
): Promise<T> {
  // ...
}
```

Nobody wrote commit 9 on purpose. Each commit was a locally reasonable response to "I need this shared thing to also do X for my caller." But the accumulated shape is a function that has memorized the needs of two specific call sites through an `options` object, which is strictly worse than two ten-line functions that each say plainly what they do. The options object is the tell. If you find yourself adding a parameter to a "shared" utility to accommodate exactly one of its two callers, that parameter is a seam telling you the abstraction should split back apart.

### What Ben got right: pattern-sharing without code-sharing

`frameExtractionService` and `poseAnalysisService` (in `SnowboardingExplained/backend/mobile/src/services/`) are the positive example here, and it's worth being precise about what he did and didn't do.

Both services follow the same *shape*: check an in-memory cache, fall through to a disk check, and only do the expensive work (frame extraction; pose inference) if neither cache has the answer. `poseAnalysisService` additionally wraps its expensive step in retry-with-backoff, because inference calls a model that can transiently fail; `frameExtractionService` doesn't need that, because reading a video frame either works or the file is actually missing, and retrying a missing file is pointless.

The pattern — cache-aside — is real. It shows up twice. By the rule of three, that's exactly the point where extraction is tempting and exactly the point where it should still be resisted, because there is no third instance and the two instances differ in a way that matters (the retry logic). If he'd built `abstract class CacheAsideService<T>` with a `shouldRetry` hook, he'd have bought:

- A base class neither service could be understood without reading.
- A place for the *next* difference (maybe TTL, maybe invalidation strategy) to become a constructor flag instead of an honest branch in the service that needs it.
- Two call sites tied together by an interface neither of them chose, for a total savings of maybe fifteen lines of boilerplate.

What he wrote instead: two files, each expressing its own cache-aside logic in its own terms. `poseAnalysisService`'s retry logic lives where the thing that needs retrying lives. Nobody reading `frameExtractionService` has to know retry logic exists in the codebase at all. That's not missed reuse — that's DRY correctly applied, because the "duplication" here is a repeated *pattern*, not a repeated *fact*. The fact ("how do we retry a flaky model call") lives in exactly one place. The pattern ("check cache, then disk, then compute") is allowed to be written twice because writing it twice costs less than the coordination of writing it once.

```mermaid
flowchart LR
    subgraph "Base-class version (not built)"
        Base["CacheAsideService&lt;T&gt;<br/>shouldRetry hook, TTL flag,<br/>onMiss callback..."]
        Base --> FE1["frameExtractionService<br/>extends Base"]
        Base --> PA1["poseAnalysisService<br/>extends Base"]
    end
    subgraph "What actually exists"
        FE2["frameExtractionService<br/>owns its own cache-aside logic"]
        PA2["poseAnalysisService<br/>owns its own cache-aside logic<br/>+ backoff retry"]
    end
```
*Two services sharing a pattern without sharing a base class — the coordination point on the left doesn't exist on the right.*

## The workflow (copy this)

1. **Count real occurrences, not imagined ones.** If you're extracting on the second occurrence, stop. Write the second one inline, even though it feels wasteful. You're buying information, not writing throwaway code.
2. **When a third occurrence shows up, write down the fact each occurrence encodes**, in one sentence, not the code shape. "This retries a flaky network call" is a fact. "This is a for-loop with a try/catch" is a shape.
3. **Compare the three sentences.** If all three are the same fact, extract exactly that fact — the smallest function or type that captures it, nothing extra pulled along for convenience.
4. **If even one of the three sentences is different, do not extract a shared module.** Extract at most a shared *pattern* description (a comment, a lesson, a convention) and leave the code in three places. Convention costs nothing to maintain; a bad abstraction costs a working session every time someone has to reason about which caller a change affects.
5. **After extracting, name the module for the fact, not the shape** (this is [L02 — Naming Is the Test](./L02-naming-is-the-test.md) applied here specifically). `retryModelInference` is a fact-name. `retryWithBackoff` is a shape-name and is the first sign the module will end up serving unrelated callers, because a shape-name doesn't object when an unrelated caller with an unrelated fact shows up wanting the same shape.
6. **Set a tripwire at extraction time**: write down, in the module or its adjacent test, what would justify adding a parameter versus what would justify a caller inlining its own copy instead. Future-you (or a teammate) making the next change should not have to re-derive this from scratch.
7. **When a shared module gets its second config flag for a single caller's benefit, stop and re-litigate.** That's the commit-9 pattern from above, and it's the reliable early-warning sign, more reliable than line count or time elapsed.

## When this is wrong

Some things genuinely deserve design before three callers exist, because the cost of retrofitting later is not "annoying," it's "load-bearing systems have to be rewritten under the callers that already depend on the wrong shape." The rule of three assumes retrofitting is cheap. When it isn't, invert the rule.

**Authentication and authorization.** If you build a login flow assuming one client, then a second client shows up needing token refresh, you don't get to write it twice and see what's common — the two clients need to agree on the *same* token format and the *same* revocation semantics, because a user's session is one fact shared across every consumer, not a coincidence. Two independently-evolved auth implementations aren't duplication you can politely leave alone; they're two sources of truth about who's logged in, and that's a security bug waiting for a merge.

**Logging and observability.** If every service logs in its own shape, the third caller doesn't teach you anything about the "right" log format — it teaches you that you now have three formats to reconcile in your aggregator, permanently, because logs from before the fix don't retroactively acquire the new shape. The retrofit cost isn't "edit three files," it's "every dashboard, alert, and on-call runbook built against the old shape is now wrong."

**Error taxonomies.** A shared "what kind of error is this and what should the caller do about it" vocabulary (retryable vs. fatal, user-facing vs. internal) is exactly the kind of shared fact that benefits from being decided once, deliberately, before you have three ad-hoc `catch` blocks each inventing their own categorization that a fourth caller now has to reconcile by reading all three.

**Wire formats / API contracts.** If two clients are going to talk to the same backend, the shape of the request and response is a single fact by definition — there is no "wait for the third client" option, because the first two already have to agree, or you're not building one API, you're building two APIs that happen to share a URL.

The distinguishing feature of all four: in the rule-of-three case (services, hooks, UI logic), each caller can be independently correct with its own local copy, and merging them is optional. In these four cases, independent local copies are *not* independently correct — they're independently wrong in ways that only surface when the copies interact (a session token one system considers valid and another doesn't; a log line nobody's alerting rule matches; an error one layer treats as retryable and another treats as fatal). If divergence between "duplicates" is a correctness bug rather than a maintenance inconvenience, design it up front. If divergence is merely inconvenient, wait for the third caller.

## Produce the artifact

Find a shared module in your own code with exactly one real caller — most codebases accrete a few of these under `utils/`, `helpers/`, or `shared/`. Ben's audit surfaced `videoMetadataService`, which is six pure functions with no instance state wrapped in a singleton class; that one is really an L01 case (unnecessary class ceremony, not a premature merge), but the exercise below applies whenever you find a module built for reuse that reuse never arrived for.

1. Search for a shared module in `src/services/`, `src/utils/`, or similar, and check its actual import count. If it's imported from exactly one file:
2. Read the one caller and the shared module side by side. Ask: is there a second real caller anywhere in the codebase, or was this built in anticipation of one?
3. If there's no second caller, inline it: move the function's body into the caller, delete the shared file, remove the now-dead import.
4. Read the caller again after inlining. It should be easier to follow, not harder — you've removed a jump to another file for a function that only ever meant one thing to one reader. If inlining made the caller *worse* (longer, harder to follow, mixing two levels of abstraction), that's information too: it may mean the extraction was actually justified by [L06's](./L06-extract-for-a-seam.md) testability argument even without a second caller, in which case keep it split but now you know *why*, on purpose, instead of by default.
5. Write one sentence in the commit message: "inlined X, only had one caller, no coordination cost to pay for." That sentence is the artifact — it's what makes the next person's version of this same call trust that it was a deliberate check, not an oversight.

## Pitfalls

- **Treating "I might need this later" as the third occurrence.** It isn't. It's zero occurrences with a story attached. Build for the callers you have.
- **Extracting the shape instead of the fact.** Two functions that both happen to be "loop, transform, filter" are not duplication just because the control flow rhymes — check whether they're transforming the same *kind* of data for the same *reason*.
- **Adding a parameter instead of asking whether the abstraction should exist.** The first `options` flag on a two-caller shared function is the moment to stop and re-derive, not the moment to add a JSDoc comment explaining what the flag does.
- **Confusing "delete the duplication" with "delete the ability to change one without the other."** Sometimes two things looking the same today is a coincidence you *want* to preserve the freedom to break, and merging removes that freedom silently.
- **Applying this lesson to the exception list.** Don't use "wait for the third caller" as an excuse to skip designing an error taxonomy or auth flow because "we only have two consumers so far" — re-read the "When this is wrong" section; those are shared-fact domains from caller one.
- **Mistaking restraint for laziness in code review.** If a PR author didn't extract a shared function from two similar-looking blocks, don't reflexively comment "DRY this up" — ask first whether the two blocks encode the same fact. Sometimes the right code review comment is "good, don't merge these."

## Common misconception

> "DRY means never write similar-looking code twice."

DRY means never let the same *fact* have two independently-maintained representations. Similar-looking code with different facts behind it is not a DRY violation — it's two different things that happen to rhyme, and the day they stop rhyming is the day a forced merge would have cost you a debugging session to un-tangle.

> "If I extract now, I can always inline it back later if it turns out to be wrong."

True, and this lesson is partly a permission slip to do exactly that — inlining is cheap and not a failure (see [L09 — Boundaries Under Change](./L09-boundaries-under-change.md)). But "I can undo it" is not the same as "there's no cost while it stands." Every day a one-consumer shared module exists, it's a slightly-too-easy place for a second, unrelated caller to attach itself, at which point what should have been "obviously wrong, inline it" quietly becomes "well, now two things depend on it," and the window for cheap undo closes.

## Check yourself

<details><summary>You find a shared `formatCurrency` used by two components. Component A formats prices in dollars for a checkout screen; component B formats a point balance that happens to also render with a `$` prefix as a UI joke ("$500 in points"). Should these share a function?</summary>

No — these are two different facts (real currency formatting with locale/rounding rules that matter for money, versus a cosmetic prefix on a game-score number) that currently produce visually similar output. If the points system later needs to support negative balances, or the currency formatter needs to add proper locale handling, the "shared" function will need to branch by caller. Split them now, before the first divergent requirement forces an options flag.

</details>

<details><summary>Your team has one `fetch`-based API client. A second feature needs to call a different backend with a different auth header. Is this the "wait for the third caller" case or the "design it up front" case?</summary>

Design-it-up-front, if by "API client" you mean the wire-format/auth handling — that's the wire-format and auth exception, because the shape of "how do we authenticate a request" is a shared fact your whole app needs to agree on, not a coincidence between two callers. It's rule-of-three if you mean something narrower, like "a helper that formats query params" — that's a shape-level convenience with no correctness stake, and can wait for a real third caller before being generalized.

</details>

<details><summary>A shared `useAsyncState` hook is used by two screens. One of them just added a third argument, `suppressErrorToast?: boolean`, because the second screen shows its own custom error UI. What should you do?</summary>

Treat this as the commit-9 warning sign. Look at what `suppressErrorToast` is actually doing: the second screen doesn't want the shared hook's opinion about error presentation at all. That's a sign the hook is doing two jobs (managing async state, *and* deciding how to show errors) for two callers that only agree on the first job. Split: keep a minimal `useAsyncState` that just tracks status/data/error, and let each screen decide its own error UI from the `error` value it returns.

</details>

<details><summary>Why is a single-consumer shared module described as "worse" than duplication, rather than just "no better"?</summary>

Because it isn't neutral — it actively costs more than the alternative. It adds an import-graph edge and a jump-to-file tax for zero benefit (no second caller to justify it), it discourages deletion because "shared" utilities don't get audited for aliveness the way inline code does, and it stands as an open invitation for an unrelated second caller to attach to it, at which point an actually-wrong merge becomes real. Plain duplication has none of these costs — it's just two files that happen to look similar, freely editable and freely deletable independently.

</details>

<details><summary>`frameExtractionService` and `poseAnalysisService` share a cache-aside pattern. Under what future circumstance would extracting a shared base class become the right call?</summary>

When a third service shows up needing the same check-memory-then-disk-then-compute shape *for the same reason* — say, a thumbnail-generation service — and, critically, when the differences between all three (retry or not, TTL or not) can be expressed as a small, stable set of parameters rather than an ever-growing options object. Even then, extract only after confirming the third caller doesn't immediately need a fourth divergent behavior; if it does, you're still one occurrence short of knowing the abstraction's real shape.

</details>

## Terms used

See [../dictionary.md](../dictionary.md) for: rule of three, cache-aside, DRY, coincidental duplication, wire format.

## Going deeper

- [L06 — Extract for a Seam](./L06-extract-for-a-seam.md) — the mirror case: when pulling code apart is justified even with only one caller, because a test is a second caller.
- [L08 — The God Component](./L08-god-component.md) — the opposite failure mode: not extracting when you should have, rather than extracting when you shouldn't have.
- [L09 — Boundaries Under Change](./L09-boundaries-under-change.md) — what to do once a premature abstraction has already grown callers and inlining is no longer a five-minute fix.
- [../../api-design-beyond-rest/_index.md](../../api-design-beyond-rest/_index.md) — wire-format-as-shared-fact, worked in full for API contracts specifically.
- [../../data-modeling/_index.md](../../data-modeling/_index.md) — the same "is this the same fact or a coincidence" question, applied to schemas instead of functions.
- [../../refactoring/_index.md](../../refactoring/_index.md) — the mechanics of inlining a function back into its caller safely.
