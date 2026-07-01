# Code Is Read More Than Written

> **The core mental move**: the audience for your code is the next human who has to understand it — usually you, six months from now, with none of today's context. Optimize for their reading, not your typing.

**Tier:** Beginner  ·  **Lesson handle:** Take a function you wrote recently that you'd call "clear," reread it cold (or hand it to someone unfamiliar), and rewrite it to cut how much the reader must hold in their head — rename for intent, move definitions next to use, delete comments that only restate the code. Write two sentences on what got easier and why.

---

## Intuition

Think about the last time you opened a piece of code you wrote a year ago. You probably didn't recognize it. You had to reconstruct, from scratch, what it did and why — reading variable names like a detective reads clues, scrolling to find where a value came from, holding three half-understood things in your head while you tried to grasp a fourth.

That experience is the normal experience of working with code. Code is written once but read constantly: when it's reviewed, when it breaks, when someone new joins, and every single time it's changed. Studies of where developer time goes land in the same place common sense does — the large majority of it is spent *understanding* existing code, not typing new code.

This flips the optimization target. The instinct of a new programmer is to optimize for writing: fewer keystrokes, clever one-liners, terse names. The instinct of an experienced one is to optimize for reading, even when it costs more keystrokes, because reading is where the time and the bugs actually are. A slightly longer name that you never have to decode is cheaper than a short one you decode a hundred times.

The whole of this lesson is one move: when you write a line, imagine the person who will read it with no context, and reduce the work you're handing them.

---

## What's Actually Happening

### Reading is reconstruction

When someone reads your code, they are rebuilding a mental model of what it does. Every name they have to decode, every value they have to trace back to its origin, every implicit assumption they have to infer, is a unit of effort. The total effort is roughly the number of things they must hold in working memory at once — and human working memory is small, famously around a handful of items. Code that requires holding seven interdependent things in your head to understand one line is code that nobody can safely change.

### Names are the densest documentation

A name is read every time the thing is used, which makes it the highest-leverage text in your codebase. `d` tells the reader nothing. `days` tells them a unit. `daysUntilExpiry` tells them the meaning, the unit, and the intent — and it does so at every use site, for free, forever. This is why renaming is the single most common and most valuable refactor. A good name is documentation that can't drift out of date, because it *is* the code.

The corollary: a comment that only restates what the code says is a liability, not an asset. `i++ // increment i` adds nothing and can lie after a future edit. Comments earn their place when they explain *why* — the reason a non-obvious choice was made — not *what*, which the code already states.

### Locality: keep related things close

Understanding is easier when the things you need to understand together are near each other. A variable declared fifty lines before its use forces the reader to hold it in memory across all fifty lines. A helper function defined right where it's used keeps the reader's eyes from jumping around the file. "Locality of behavior" — the idea that you should be able to understand a unit by reading it top to bottom without chasing references across the codebase — is a major reason some code feels effortless and other code feels like detective work.

### The cost of cleverness

Clever code — a dense chain of ternaries, an array method pipeline doing five things, a bitwise trick — feels good to write because it demonstrates fluency. But cleverness front-loads satisfaction onto the author and back-loads cost onto every reader. The reader has to unpack the cleverness to verify it's correct. Unless the clever form is genuinely clearer (sometimes it is — a well-named pipeline can beat an imperative loop), prefer the boring form that states its intent plainly.

---

## The Workflow (copy this)

When you finish a piece of code, before you call it done, run this pass:

**Step 1: Reread it as a stranger.** Pretend you've never seen it. Where do your eyes have to jump? What do you have to scroll to find? Each jump is a cost you're imposing on every future reader.

**Step 2: Fix the names.** For every variable, function, and parameter, ask: does this name state intent and unit? Replace mechanical names (`data`, `temp`, `arr`, `result2`) with names that say what the value *means* in this domain.

**Step 3: Shorten the distance.** Move each declaration as close to its first use as you can. Extract a confusing inline expression into a well-named intermediate variable. Pull a chunk into a named helper if naming it explains it.

**Step 4: Audit the comments.** Delete comments that restate the code. Keep — or add — comments that explain *why*: a non-obvious constraint, a workaround for a known bug, a deliberate tradeoff.

**Step 5: Reduce working-memory load.** Count the things a reader must track to understand the hardest line. If it's more than a handful, restructure: name an intermediate result, split the function, or invert a condition to reduce nesting.

---

## Produce the Artifact

The artifact is a **before/after rewrite with a rationale**. Here is a worked example.

**Before:**

```js
function p(u, l) {
  let r = [];
  for (let i = 0; i < u.length; i++) {
    if (u[i].a && (Date.now() - u[i].t) / 86400000 < l) {
      r.push(u[i]);
    }
  }
  return r;
}
```

To understand the `if`, a reader must hold: what `u[i].a` means, what `u[i].t` is, that `86400000` is milliseconds-per-day, that the subtraction is an age, and what `l` bounds. Five things, none named.

**After:**

```js
function activeUsersWithinDays(users, maxAgeDays) {
  const millisPerDay = 86_400_000;
  return users.filter((user) => {
    const accountAgeDays = (Date.now() - user.createdAt) / millisPerDay;
    return user.isActive && accountAgeDays < maxAgeDays;
  });
}
```

**Rationale (the two sentences):** Every value the reader needs is now named in domain terms (`accountAgeDays`, `isActive`, `maxAgeDays`), so the boolean reads as a sentence rather than a puzzle. The magic number got a name and the loop became a `filter`, so the reader sees "keep the ones that match" instead of reconstructing what the accumulation does.

Notice the "after" is *longer*. That's fine — it's optimized for the reading that happens a hundred times, not the typing that happened once.

---

## Pitfalls

### Pitfall 1: Optimizing for fewer keystrokes

Short names and clever one-liners feel efficient but shift cost onto readers. The fix: measure efficiency by total time-to-understand across the code's life, not by how fast you typed it.

### Pitfall 2: Comments that restate the code

`// loop over users` above a loop over users is noise that can later lie. The fix: delete the *what* comments; keep and write *why* comments.

### Pitfall 3: Premature abstraction in the name of clarity

Extracting every two lines into a helper can *hurt* readability by scattering the logic. The fix: extract when the name explains something the inline code doesn't; otherwise keep it local.

### Pitfall 4: Inconsistent vocabulary

Calling the same concept `user`, `account`, and `member` in three places forces the reader to wonder whether they're the same thing. The fix: pick one term per concept and use it everywhere.

### Pitfall 5: Deep nesting

Every level of nesting adds a condition the reader must keep on the stack. The fix: use early returns / guard clauses to handle edge cases up front and keep the main path flat.

---

## Terms Used

- **Readability** — the property that minimizes the effort a human spends understanding code; judged by the reader, not the writer.
- **Intent-revealing name** — a name stating what a value means and its unit, not its type or mechanics.
- **Locality of behavior** — keeping things you must understand together physically close, so reading is top-to-bottom rather than a scavenger hunt.
- **Working memory load** — the count of distinct facts a reader must hold at once to follow the code; the thing readability reduces.
- **Guard clause** — an early return that handles an edge case up front, keeping the main logic unnested.
- **Magic number** — an unexplained literal (`86400000`) whose meaning a reader must infer; fixed by naming it.

---

## Going Deeper

**What to read next:**

- *Clean Code* by Robert Martin, the chapters on Naming and Functions — dated in places, but the core discipline of naming and small functions is foundational. Read it critically, not as scripture.
- *A Philosophy of Software Design* by John Ousterhout — a shorter, sharper book; its treatment of "deep vs shallow modules" and comments is excellent and pairs directly with Rungs 2 and 5.
- Search "locality of behavior" (Carson Gross) for a modern counterpoint to strict separation-of-concerns dogma.

**Practice:**

For one week, every time you open a file to change something, fix one name before you make your change. You'll build the habit of reading critically and leave the codebase slightly clearer with each visit (the "campsite rule").

**Bridge to Rung 2:**

Good names hide complexity behind a clear surface — which is exactly what an *abstraction* does at a larger scale. The next rung zooms out from naming a value to naming a whole capability, and asks the harder question: when you hide a mechanism behind a name, what happens when the mechanism leaks back through?
