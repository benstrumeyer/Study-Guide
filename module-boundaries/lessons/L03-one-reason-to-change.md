# One Reason to Change

> The boundary that matters isn't the one that looks clean today — it's the one your commit history already drew for you.

**Tier:** Novice
**Lesson handle:** `module-boundaries/one-reason-to-change`

## TL;DR

- Single-responsibility is usually taught as a property of code you're looking at. Used operationally, it's a property of code you're *changing* — classify commits by why, not by what they touched.
- "Changes together" is a better boundary signal than "looks similar," because it's a claim about the future, and the future is what a boundary is for.
- Two things that look unrelated in a diff (a cache and a retry policy) can still be the same responsibility if every real change moves both. Two things that look identical in a diff can still be different responsibilities if they change for unrelated reasons.
- The tell for a *fictional* boundary is the coordinated edit: you touch file A, and you always, without exception, also open file B.
- The tell for a *missing* boundary is scroll fatigue with a twist: you don't mind scrolling past code that's doing one job, but you mind scrolling past a thousand lines of three unrelated jobs to find the ten that matter today.
- This technique needs history to work. A file with six commits has no pattern yet — applying it there manufactures a boundary that isn't real, it's a coincidence with a straight face.

## Intuition

Imagine two coworkers who sit at different desks but somehow always end up in the same meetings, editing the same document, blocked on the same decision. On paper they have different job titles. In practice, they're one role split across two chairs for reasons nobody remembers. You wouldn't figure that out by reading their job descriptions — you'd figure it out by watching their calendars for a month.

Files are the same. Reading a file tells you what it contains right now. It doesn't tell you what pulls on it. The commit log does — it's a transcript of every time someone had a reason to open this file, and the reason is more informative than the diff. Two functions that look nothing alike but always get edited in the same commit are the two coworkers who are secretly one role. Two functions that look identical but get edited by completely different people for completely different reasons are two roles that happen to be wearing the same clothes.

## What's actually happening

"Single responsibility" is famously hard to apply because "responsibility" is vague at the moment you're staring at a file wondering if it's too big. The Beyoncé formulation that's actually usable is: **a module should have one reason to change.** That's still abstract until you notice it's an empirical claim, not a design opinion — and empirical claims have evidence. The evidence is `git log`.

### The bucketing exercise

Take a file's commit history and, instead of reading diffs for *what* changed, read commit messages and diff context for *why*. Then bucket. A real example from your own service layer, `poseAnalysisService.ts`, makes the contrast concrete. Suppose its last dozen commits break down like this:

```
1. "cache pose results to disk to avoid re-running mediapipe"
2. "fix disk cache key collision when video re-imported"
3. "add exponential backoff when pose model call fails"
4. "retry backoff wasn't resetting between videos"
5. "bump disk cache TTL, users complained about staleness"
6. "backoff cap too aggressive on slow networks"
7. "cache eviction wasn't clearing partial writes"
8. "widen backoff jitter to avoid thundering herd on batch import"
```

Bucketed by *why*, this is two reasons: caching (1, 2, 5, 7) and retry/backoff (3, 4, 6, 8). By line count or by "does it touch the same file," it's one thing. By reason-to-change, it's two independent concerns that happen to cohabit — and if you separated them into `poseResultCache.ts` and `withBackoff.ts`, each commit above would touch exactly one file instead of one shared one.

Here's the twist, and it's the actual point of this lesson: **that does not automatically mean you should split them.** Go re-read those eight commits once more, this time asking not "what changed" but "did the *same underlying design decision* drive both halves." Commits 3, 4, 6, 8 are all instances of "how aggressively do we retry a flaky model call" — a policy question. Commits 1, 2, 5, 7 are all instances of "how long do we trust a cached result before recomputing" — a different policy question. These are two independently-tunable knobs. If your bucketing stopped at "eight commits, two topics, therefore two files," you'd be reasoning about topics, which is `L02`'s naming test, not this lesson's test. This lesson's test is stricter: do the two topics *move independently*? Nobody, across those eight commits, changed the cache eviction logic *because* they changed the backoff jitter. Every commit was purely one or purely the other. That's the actual signal that they're separable — not that they're topically distinct (they were always topically distinct, since the day the file was created), but that history recorded twelve months of them never once forcing a coordinated edit on each other.

Compare that to what `poseAnalysisService.ts` actually contains alongside the cache and the backoff: the disk-backed cache-aside pattern *wraps* the retrying model call. The reason those two things live in the same file in your real code isn't laziness — it's that the caller doesn't want to know about either. `getPoseForFrame(frameId)` should mean "give me the pose, retrying and caching as needed," and a caller reaching in to configure backoff without touching the cache key strategy would be reaching past the actual interface the module offers. That's a case where two things that *look* like different responsibilities by topic are one responsibility by contract: "reliably produce a cached pose result." The commit history test doesn't contradict this — it would show the same pattern of independent commits, because backoff tuning and cache tuning genuinely are independent axes of the same knob, both privately serving one public promise.

So the exercise isn't "count commits per file," it's:

1. Read the last ~20 commits touching the file.
2. Write one clause per commit: the reason, not the diff (`"loosen retry backoff"`, not `"changed line 340"`).
3. Group identical or closely-related clauses.
4. For each pair of groups, ask: did any single commit span both groups? A commit that reworks retry logic *and* changes what gets cached, in one changeset, for one reason, is evidence the groups are coupled at the reason level, not just adjacent in the file.
5. If groups never co-occur in a single commit's *reason*, they're candidates for separation — but only after you also check whether they're two knobs on one public contract (see above) or genuinely two contracts.

### The coordinated-edit tell (fictional boundary)

The inverse pattern is just as diagnostic and appears at the *file-pair* level instead of the intra-file level. Run `git log --follow -p` on two files you already split apart — say a hook and the type file it imports from — and look for how often a commit touches both. If the answer is "almost always," you have paid the cost of a boundary (an import edge, a name to keep synced, a second file to open) and received none of the benefit (independent evolution), because the two files never actually evolve independently. This is the state `L01` warns is possible: a split that is pure overhead. The fix there isn't a redesign, it's often just: merge them back, because the boundary was never load-bearing. `L09` covers this failure mode from the "boundaries erode" angle; this lesson gives you the diagnostic you'd use to catch it early, while it's still cheap to undo.

### The missing-boundary tell (scroll fatigue with a reason attached)

Everyone has scrolled a long file and felt friction. The naive read of that friction is "this file is too long, split it." The useful read is narrower: **the friction is a symptom only when what you're scrolling past has a different reason to change than what you came for.** `VideoCoachScreen.tsx` is 1,678 lines; if you run this same commit-bucketing exercise against it, you won't find "camera setup" and "camera teardown" as separate reasons — those are one reason (camera lifecycle) told in two halves, and that's fine, that's cohesion, not a smell. What you will find, doing the actual exercise, is commits about phase-marking logic (when is the user allowed to mark a rep, what state does that require), commits about playback controls (scrubbing, speed, frame stepping), and commits about camera lifecycle (permissions, orientation, teardown on unmount) — three groups that essentially never co-occur in a single commit, because a bug in playback scrubbing has nothing to do with camera permissions, and a change to phase-marking rules has nothing to do with playback speed. That's the pattern this lesson is built to catch: not "long file," but "three reasons to change, sharing one address."

You already know how to act on that finding for two of the three groups — `usePhaseMarking.ts` and `useContextCollection.ts` exist in your codebase today, at 133 and 132 lines, because at some point you extracted exactly this kind of independently-moving concern into its own hook. The screen itself hasn't caught up on the camera-lifecycle and playback groups yet. That's not a contradiction; it's the same judgment applied inconsistently across one file instead of missing entirely. `L08` is the lesson for actually doing that extraction on a file this size; this lesson is how you'd justify, with evidence instead of a length threshold, which three pieces to cut along.

### Why "changes together" beats "looks similar"

`L02` teaches you to name a candidate module before cutting it, and a vague name is a smell. This lesson teaches you a different, complementary smell test: two pieces of code can have great, precise, unrelated-sounding names and still belong together, and two pieces of code can have suspiciously matching names and still not belong together. Naming is a snapshot; it tells you what the code *is* right now, described honestly. Commit history is a projection; it tells you what the code has *done* over time, which is your best available evidence for what it will keep doing. A boundary decision is inherently a bet about the future — "these two things will need to change independently" — and a projection beats a snapshot for predicting a trajectory. That's the entire argument for preferring "changes together" over "looks similar" when the two disagree.

```mermaid
flowchart TD
    subgraph Reality["What history actually shows"]
        C1["commit: cache TTL bug"] --> G1[Cache group]
        C2["commit: cache key collision"] --> G1
        C3["commit: backoff too aggressive"] --> G2[Backoff group]
        C4["commit: backoff jitter"] --> G2
        C5["commit: eviction on partial write"] --> G1
    end
    G1 -. "never co-occurs with" .-> G2
    G1 --> D1["Two reasons to change →\ncandidate split"]
    G2 --> D1
```
*Bucketing commits by reason, not by file — groups that never co-occur are the candidate seam.*

## The workflow (copy this)

1. **Pick the file** you suspect has a boundary problem — too big, too tangled, or you're just not sure a split someone already made is earning its cost.
2. **Pull real history**, not the file as it exists today: `git log --follow -p -- path/to/VideoCoachScreen.tsx` (`--follow` survives renames; `-p` gives you the diff context, which you need because commit messages alone are often too terse to bucket accurately).
3. **Read the last 15-20 commits.** Fewer than that and you're pattern-matching on noise (see "When this is wrong" below). For each one, write a single clause capturing *why*, inferred from the message plus a skim of the diff — not *what lines moved*.
4. **Group the clauses.** You're looking for natural clusters — three to five is typical for a screen-sized file. Don't force a predetermined number of groups; if everything really is one reason, that's a valid outcome and it means the file is fine as-is.
5. **Check for cross-group commits.** For each pair of groups, did any single commit's *reason* span both? If a commit's stated purpose required touching both groups' code, that's evidence of coupling at the reason level — treat that pair as one group, not two, no matter how different they look on the page.
6. **For groups that never cross, sketch the seam** — literally write the interface the extracted piece would need: what does it take as input, what does it hand back, does it need anything from React (see `L04`'s two questions: does it render, does it outlive the component). If you can't write that interface in a sentence or two, you haven't found a seam yet, you've found a topic — go back to `L02`.
7. **Weigh the split against `L01`'s costs** before executing it. History gives you strong evidence *that* two things are independent; it doesn't waive the fact that a split still costs an import edge, a name to maintain, and a decision about what's public. Independent-by-history is necessary, not sufficient.

## When this is wrong

This technique needs a track record to read, and a young file doesn't have one. A component with six commits — three of them from initial scaffolding, one from a typo fix, two from a design tweak — has no discoverable "reason" pattern, because six data points from the first two weeks of a file's life mostly reflect "someone was still figuring out what this file is," not a stable shape. Bucketing six commits and finding "two groups" is very likely to be an artifact of small numbers, not a real seam — you'll have invented a boundary from noise and then defended it with a chart that looks like evidence.

The failure mode compounds if you let it become a habit: history-driven splitting, applied too early or too eagerly, invents seams because *any* sufficiently small sample of commits looks bucketable if you want it to. The fix isn't "never use history," it's "know the minimum sample size that makes the exercise honest." Fifteen to twenty commits, spread over enough time that the file has stopped being actively designed and started being actively *used*, is a reasonable floor. Below that, prefer `L02`'s naming test and `L04`'s shape questions — they don't need a history at all, because they reason from the code's current job, not its past.

There's a second, subtler version of this same failure: retrofitting history onto a narrative you already believe. If you've decided `VideoCoachScreen.tsx` needs to split into three pieces before you look at the log, you will find three groups in the commits, because human pattern-matching is very good at finding three groups in anything. Treat the bucketing exercise as falsification, not confirmation — actively look for a cross-group commit that would collapse your hypothesized split, the way you looked for the cache/backoff coupling above and didn't find it. If you don't look for the disconfirming commit, the exercise isn't evidence, it's a formality wearing evidence's clothes.

## Produce the artifact

Run the exercise for real, on your own history, right now:

```bash
git log --follow -p --oneline -20 -- SnowboardingExplained/backend/mobile/src/screens/VideoCoachScreen.tsx
```

Read it and produce a short table — this is the artifact, three minutes of work, not a proposal to act on yet:

| Commit (short) | Reason (your words) | Bucket |
|---|---|---|
| `a1b2c3d` | fixed camera not releasing on unmount | camera lifecycle |
| `e4f5g6h` | added minimum hold time before phase can be marked | phase marking |
| `i7j8k9l` | scrub bar jumped on fast drag | playback |
| ... | ... | ... |

Then answer one question in a sentence: *did any commit above require touching two buckets in one changeset?* If your answer is "no, not once in twenty commits," you have real evidence — not a hunch — for exactly which three pieces `L08` should pull out of that screen, and in what order (pull the bucket with the most commits and the fewest cross-references first; it's both the highest-value and the lowest-risk extraction).

## Pitfalls

- **Bucketing by file touched instead of by reason.** "These two commits both touched `VideoCoachScreen.tsx`" is not a bucket, it's the starting fact. The bucket is *why* each commit touched it.
- **Using commit messages alone when they're bad commit messages.** `"fix bug"` tells you nothing; you have to open the diff. Don't let sparse history data produce false confidence — a vague message is a reason to look harder, not to guess.
- **Treating "different files touched in one commit" as automatically bad.** A commit that touches a screen and its extracted hook together, because the hook's contract changed and the screen had to update its call site, is normal and healthy. The tell is a commit that touches two files because the *logic itself* is entangled, not because one is a thin, expected consumer of the other's interface.
- **Confusing "changes at the same time" with "changes for the same reason."** Two files both edited in a big refactor commit that touched half the codebase isn't evidence they're coupled — it's evidence someone did a mechanical rename. Read for causal reason, not temporal coincidence.
- **Stopping at "found two groups" without sketching the interface.** Finding two reason-groups tells you a split might be justified; it doesn't tell you the split is cheap or clean. Do step 6 before you commit to the extraction.

## Common misconception

> "If a file has commits about several different topics, it's doing several different things and must be split."

Not necessarily. `poseAnalysisService.ts`'s cache-aside and backoff-retry commits look like different topics and *are* independently tunable — but they serve one public contract (`getPoseForFrame`), and a caller shouldn't need to know either implementation detail exists. Topic diversity inside a file is not automatically a violation of "one reason to change" if the file's one reason is "provide this one dependable operation," and the internal topics are just the knobs that operation needs. The test isn't "how many topics," it's "do any commits treat these topics as one decision" — check for the cross-group commit, not just the group count.

> "If a file has very few commits touching it, it must be a well-designed, stable module."

Also not necessarily — it might just be new, or unused. Four of your screens are unreachable from `App.tsx`; their commit histories would look extremely quiet, and quiet-because-dead reads identically to quiet-because-well-designed until you check whether anything actually calls the file. History tells you how a module has been *used*, not whether it *should* be. `L09` has more on modules that outlived their callers.

## Check yourself

<details><summary>You bucket a file's last 20 commits and get exactly one group. What does that tell you, and what should you NOT conclude from it?</summary>

It tells you the file has had one reason to change over its recent history — decent evidence it's cohesive and doesn't need splitting on these grounds. It does *not* tell you the file is short, well-named, or free of other problems (see `L02`, `L04`) — "one reason to change" is one axis of health, not the whole rubric.
</details>

<details><summary>Two functions in the same file have nothing in common by name or type signature, but every one of the last 12 commits that touched either one touched both. What do you do?</summary>

Treat them as one responsibility regardless of surface appearance, and don't split them on the basis of "they look unrelated" — that's the naming/looks test from `L02`, and this lesson's evidence (co-occurring commits) outranks it here. If you're tempted to split anyway for readability, that's a legitimate but separate argument, and you should make it explicitly rather than dressing it up as a responsibility violation.
</details>

<details><summary>A teammate proposes splitting a 4-month-old file into three modules based on a commit-history bucketing exercise with 8 total commits. What's your pushback?</summary>

Eight commits is below the floor where this technique produces signal rather than noise — ask for either more history (wait, or look further back if the file predates a rename) or switch to `L02`'s naming test and `L04`'s shape questions, which don't require a track record.
</details>

<details><summary>Why does this lesson prefer "changes together" over "looks similar" as a boundary signal, in one sentence?</summary>

Because a boundary is a bet about the future, and change-history is a projection of the future while surface similarity is only a snapshot of the present.
</details>

<details><summary>You find that `frameExtractionService` and `poseAnalysisService` share the same cache-aside *pattern* structurally, but their commit histories never show a single commit touching both files for one stated reason. Does the shared pattern argue for merging them?</summary>

No — shared pattern without shared reason-to-change is exactly the situation `L07` (Premature Abstraction) warns about: extracting a common base class here would create a module serving two independently-evolving masters. The commit-history test and the premature-abstraction test agree here, which is itself useful confirmation: two different lenses landing on the same answer.
</details>

## Terms used

See [../dictionary.md](../dictionary.md) for definitions of: responsibility, seam, coupling, cohesion, coordinated edit.

## Going deeper

- [L01-cost-of-a-boundary.md](./L01-cost-of-a-boundary.md) — why a split isn't free even when history says it's justified.
- [L02-naming-is-the-test.md](./L02-naming-is-the-test.md) — the complementary present-tense test: can you name the seam.
- [L04-four-shapes.md](./L04-four-shapes.md) — once you've found a seam, what shape does the extracted piece take.
- [L07-premature-abstraction.md](./L07-premature-abstraction.md) — the mirror-image mistake: merging on shared pattern without shared reason.
- [L08-god-component.md](./L08-god-component.md) — applying this exercise at screen-component scale, with a worked graph of `VideoCoachScreen.tsx`.
- [L09-boundaries-under-change.md](./L09-boundaries-under-change.md) — what it looks like when a once-real boundary stops being one, and how to notice.
- [../../refactoring/_index.md](../../refactoring/_index.md) — general technique for restructuring code once you've decided where the seams are.
- [../../reading-codebases/_index.md](../../reading-codebases/_index.md) — more on using version history as a primary source when studying unfamiliar code.
