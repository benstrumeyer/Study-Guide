# Rubric — Module Boundaries

Ten levels. Each says what you can do unaided, what you cannot do yet, and one behavioural observable sharp enough that you can check it against your own last week of commits rather than against your self-image.

The upper half is deliberately not about making better splits. Anyone who reads carefully can improve their own boundaries. The levels that separate senior from staff are about *other people's* boundaries — reviewing them, reversing them, and building structure that holds when you are not in the room.

A note on placement before you read: your services layer and your screens layer sit at different levels, and that is normal. Place yourself by the weaker one, since that is where the next bug comes from.

---

### Level 1 — Splits on feel

**Can do unaided:** Recognise that a file has gotten too big. Move code into a new file without breaking imports.

**Cannot yet:** Say why one split is better than another. Every justification bottoms out in "cleaner" or "too long."

**Observable:** Reaches for a line count when asked why. If the answer to "why did you split this" is a number, you are here.

---

### Level 2 — Names the extracted thing

**Can do unaided:** Give an extracted module a name that predicts its contents. Notices when a name won't come and treats that as information rather than a naming problem to push through.

**Cannot yet:** Resist adding one more thing to a module whose name almost covers it.

**Observable:** Has abandoned a planned extraction because no honest name existed for it. Has zero new `utils.ts` files in the last three months.

---

### Level 3 — Uses change, not appearance

**Can do unaided:** Distinguish "these look alike" from "these change together." Reads a file's git history to find its change axes before deciding where to cut.

**Cannot yet:** Apply this to new code, where there is no history to read.

**Observable:** Has left two similar-looking functions un-merged, on purpose, and can say which different thing each encodes.

---

### Level 4 — Picks the right shape

**Can do unaided:** Decide hook / component / screen / service before writing code, from lifetime and render-dependency rather than from habit. Puts a 60Hz loop outside React without being told — the `PlaybackEngine.ts` decision, made deliberately.

**Cannot yet:** Notice mid-implementation that the shape chosen at the start became wrong, and change it rather than working around it.

**Observable:** Can point at a service in their codebase and explain, in one sentence, why it is not a hook — where the sentence is about lifetime or update frequency, not about convenience.

---

### Level 5 — Colocates, and knows when not to

**Can do unaided:** Organise a feature so its files sit together and its public surface is deliberate. Identify which code is genuinely shared infrastructure and leave it in a layer folder.

**Cannot yet:** Judge whether a tree-wide reorganisation is worth its transitional cost on a project with live branches. Tends to either reorganise everything or nothing.

**Observable:** Has a mixed tree on purpose — some feature folders, some legacy layer folders — and can articulate the migration rule ("new code goes here") rather than being embarrassed by the inconsistency.

---

### Level 6 — Extracts for testability

**Can do unaided:** Use "I cannot test this" as a boundary detector. Pull rules out of a component so they take their world as arguments. Reads a long mock list as a map of accidental coupling.

**Cannot yet:** Stop. Over-applies it, shattering cohesive UI into pure functions that pass individually and mean nothing together.

**Observable:** The last extraction was driven by a test they wanted to write, and the test was written first. Also: has declined to extract something *because* an integration test already covered it better.

---

### Level 7 — Refuses the premature abstraction

**Can do unaided:** Leave duplication in place when the two copies encode different knowledge. Recognise the boolean-parameter smell early. Delete a shared module that has one consumer.

**Cannot yet:** Reliably identify the minority of abstractions that must be built before the second caller — wire formats, auth, error taxonomies — and so occasionally under-abstracts the expensive-to-retrofit things.

**Observable:** Has *inlined* a shared helper back into its single caller in the last quarter. Subtraction is the tell; almost nobody does it.

---

### Level 8 — Dismantles a god component incrementally

**Can do unaided:** Map a large component's state clusters and effect groupings, find the real seams, and ship the split in independently reviewable steps — rules, then hooks, then presentation, then composition.

**Cannot yet:** Consistently tell a tangled 1,600-line file from a legitimately long one, and so sometimes splits a linear process that was better read in order.

**Observable:** Landed a large-file breakup as three or more small PRs, each shippable alone, with no branch open longer than a few days. A single 2,000-line "refactor" diff means you are below this line regardless of how good the result was.

---

### Level 9 — Reverses boundaries

**Can do unaided:** Read the erosion symptoms — pass-through props, five-argument hooks, circular imports, always-paired edits — as evidence that a split is in the wrong place. Merge two modules back without treating it as an admission of failure. Delete dead boundaries and unreachable code instead of leaving them because removal feels risky.

**Cannot yet:** Weigh the churn cost against the structural gain on code other people are actively building habits on. Still slightly biased toward correcting things that are merely inelegant.

**Observable:** Has deleted a boundary they themselves created, and described it in the PR as new information rather than as an apology. Also: their repo has no unreachable screens sitting in it.

---

### Level 10 — Makes structure carry the decision

**Can do unaided:** Design a module layout that teaches the next person where things go without a conversation. Choose which conventions get lint enforcement and which get a sentence of prose. Review someone else's boundary decision by asking what change it would make hard, and always name the alternative they would accept.

**Cannot yet:** Nothing at this level is unaided — the constraint is other people. The remaining skill is knowing how much buy-in a structural change needs before it will actually hold.

**Observable:** Someone who did not write the codebase put a new feature in the right folder without asking. That is the whole test, and it is not gameable — either the structure communicated or it did not.

---

Next: [concepts.md](./concepts.md) for the rung-by-rung framing, or start at [Rung 1](./lessons/L01-cost-of-a-boundary.md).
