# Parallel Change: The Expand-Migrate-Contract Shape
> The universal three-beat discipline for changing a live system: add the new shape, move everyone onto it, then remove the old — each beat its own deployable step.

**Tier:** 2/10 - Parallel Change | **Lesson handle:** `parallel-change-expand-contract`

## Intuition

You're renovating a bridge that never closes. You can't tear out the old deck and pour a new one in the same afternoon — cars are on it right now. So you build a second deck alongside the first, let traffic drift onto it lane by lane, and only once every car is on the new deck do you take a wrecking ball to the old one. Three separate projects, three separate dates, each one safe to stop after.

That's parallel change. The lesson before this one established that a live system can never change atomically — old and new code always coexist for some window. This lesson is the answer to "okay, so what do I actually do about it?" The answer is always the same shape, no matter what you're changing: schema, API, config, event contract, feature logic. You **expand** (add the new thing without touching the old), you **migrate** (move traffic, data, and callers onto the new thing while the old one still works), and you **contract** (delete the old thing, now that nothing depends on it). Three beats. Three deploys. Each one independently safe, independently reversible, independently boring.

The word "parallel" doesn't mean simultaneous — it means the old and new paths run side by side, in parallel, for a while. That overlap is not a bug you're rushing to close. It's the entire mechanism.

## What's actually happening

Every risky production change decomposes into two kinds of work that people instinctively bundle together and that parallel change insists on separating:

1. **Adding capability** — new column, new field, new endpoint, new topic. This is additive. Nothing that currently works can break, because nothing currently depends on the new thing yet.
2. **Removing capability** — dropping the old column, deleting the old endpoint, retiring the old topic. This is destructive. Something *might* still depend on it.

The trap is doing both in one deploy: "rename the column" sounds like one action, but it's secretly "add new, migrate everyone, remove old" compressed into a single migration file. Compress it and you've made an atomic-looking change to a system that cannot change atomically — the rolling deploy in Lesson 4 will always have a moment where some instances have run the migration and some haven't, and if the migration itself deletes the old column, the instances still running old code (which read that column) start throwing errors mid-deploy. Nobody chose that outcome; it fell out of treating a three-step process as one step.

Parallel change just names the three steps and forces them into separate deployable units:

```mermaid
flowchart LR
    A[Expand<br/>add new, additive only] --> B[Migrate<br/>move readers/writers/data to new]
    B --> C[Contract<br/>remove old, now unused]
    A -.->|deploy 1| A
    B -.->|deploy 2..N| B
    C -.->|final deploy| C
```
**Each phase is its own deploy — expand ships and bakes before migrate begins, migrate finishes before contract is even written.**

The critical property each phase must have: **at every point in time, the system works**, whether you're mid-expand, mid-migrate, or mid-contract. That's not a nice-to-have, it's the definition of the technique. If pausing between Expand and Migrate for a week would break something, you haven't actually expanded — you've just relabeled a breaking change and hidden the danger in the gap between two deploys instead of removing it.

Here's the state the *thing being changed* passes through, independent of which surface (schema, API, event) it lives on:

```mermaid
stateDiagram-v2
    [*] --> OldOnly: current state
    OldOnly --> Both: Expand (deploy new, additive)
    Both --> Both: Migrate (move readers/writers, backfill data)
    Both --> NewOnly: Contract (remove old)
    NewOnly --> [*]
    note right of Both
        Longest phase.
        Old and new both live,
        both correct, both used
        by *some* code path.
    end note
```
**The "Both" state is where you'll spend most of your calendar time — and it's supposed to be boring, not rushed.**

> **Common misconception:** "Parallel change means writing to two places at once, i.e. dual-write." Dual-write is *one specific technique* used during the Migrate phase for data — it's Lesson 7's whole topic. Parallel change is the outer three-beat shape that contains dual-write as one possible tool. You can do a parallel-change API deprecation with zero dual-writing (old and new endpoints just both work off the same underlying data). Don't conflate the umbrella term with one tactic under it.

### Why three beats and not two

You might ask: why not just "add new, then remove old" — two beats? Because "remove old" is unsafe until you've *verified* nothing uses it anymore, and that verification takes calendar time, not code time. The migrate beat is where that verification happens: you watch metrics, you check for stragglers (an old mobile client version, a batch job that still reads the old column, a partner integration hitting the deprecated field), and you don't contract until you're confident. Two beats collapses "add" and "verify-then-remove" together and reintroduces the same danger parallel change exists to avoid — pulling the rug out while someone's still standing on it.

### Why each beat is its own deploy, not one deploy with three steps

If you write one migration script that does add-column, backfill, drop-old-column in sequence and run it as a single deploy, you've reintroduced atomicity into a place where the surrounding system still can't be atomic. The rolling deploy of your *application code* (Lesson 4) takes minutes; the confidence-building period before it's safe to drop the old column might take days or weeks (mobile app store review, long-tail batch jobs, an analyst's saved SQL query). Separate deploys let the calendar time live between deploys instead of inside one script that's holding a lock or racing your own rollout.

## The workflow (copy this)

This is the generic recipe. Later lessons specialize it for schema (5-6), dual-write (7), flags (8), and APIs/events (9). Here it is in its pure form, applicable to any surface.

1. **Name the end state.** Write down, in one sentence, what "done" looks like — e.g., "the `full_name` column replaces `first_name`/`last_name`, and nothing reads or writes the old columns." If you can't state the end state precisely, you don't have a parallel change yet, you have a vague intention.
2. **Expand: add the new shape, additively, and ship it alone.**
   - New column/field/endpoint/topic exists.
   - Nothing reads from it yet in a way that matters if it's momentarily empty or stale.
   - Old code paths are completely untouched — this deploy should be a no-op from the old code's point of view.
   - Ship it. Let it bake. Nothing downstream should notice.
3. **Migrate: move producers and consumers onto the new shape, in dependency order, while the old shape keeps working.**
   - Writers move first (start writing the new shape) so the new shape has fresh data before anyone reads it.
   - Backfill existing data into the new shape (Lesson 6) so history isn't blank.
   - Readers move next, one deployable group at a time, each shift independently verifiable.
   - The old shape is *not touched* during this phase — it's still fully functional, because something is probably still reading it (including the writers, until they too finish moving).
   - This phase can be one deploy or a dozen, spread over however long verification demands.
4. **Verify nothing depends on the old shape anymore.** Check logs, metrics, access counts on the old column/endpoint/topic. Look specifically for the stragglers: cron jobs, cached clients, admin tools, other teams' services, un-upgradeable mobile clients (Lesson 9 goes deep on this one). This step has no fixed duration — it ends when evidence says so, not when a calendar date says so.
5. **Contract: remove the old shape, as its own deploy.**
   - Delete the old column/endpoint/topic, or stop writing/serving it.
   - This deploy should also be boring — by now nothing depends on it, so removing it changes nothing observable.
   - If it's not boring, verification in step 4 was incomplete — stop and go back, don't push through.
6. **Close the loop.** Update docs, remove feature flags used for the migration, delete now-dead code paths (dual-write branches, compatibility shims).

The engineering discipline this workflow imposes: **at no point does step N+1 require step N to have just happened**. You can stop after Expand and leave the system in that state for a month with zero risk. You can stop mid-Migrate and leave the system in "some readers moved, some not" for as long as you need. Only Contract has a precondition (verification complete), and that precondition is about evidence, not elapsed time.

## Produce the artifact

**The scenario:** you're renaming a `username` column to `handle` on a `users` table, read and written by three services (API, batch-importer, admin-tool), with zero downtime and zero window where a request can 500.

Write out your own three-beat plan for this rename, in this exact skeleton, before reading the next lesson:

```
END STATE: <one sentence>

EXPAND (deploy #1):
  - schema change:      <what gets added, additively>
  - code change:         <what code ships, and what it does NOT yet do>
  - verification before moving on: <what you check>

MIGRATE (deploy #2..N):
  - writer cutover order: <which service moves first and why>
  - backfill plan:        <batch size / throttle — just name that it exists, Lesson 6 covers mechanics>
  - reader cutover order: <which service moves first and why>
  - verification before moving on: <what you check>

CONTRACT (deploy #N+1):
  - what gets removed:    <old column, old code path>
  - precondition:         <what evidence says it's safe>
```

Don't fill in backfill batch sizes or dual-write mechanics yet — you don't have those tools until Lessons 6 and 7. The point of this artifact is the *shape*: can you correctly sequence expand → migrate → contract for a rename, and can you say what "safe to proceed" looks like at each boundary? Lesson 10 revisits this exact rename as the capstone and will ask you to fill in every detail this version leaves blank.

## Pitfalls

- **Collapsing Expand and Contract into one migration.** The single most common failure: "add column, backfill, drop old column" written as one script. It reintroduces atomicity exactly where the system can't support it. Split it into separate deploys, full stop.
- **Migrating readers before writers.** If you point a reader at the new shape before any writer has populated it, the reader sees empty/stale data and either breaks or silently serves garbage. Writers always move first in Migrate.
- **Treating "Migrate" as a single deploy.** For anything with more than one consumer, Migrate is usually several deploys spread over time — one per service, one per client version, sometimes one per customer segment. Trying to migrate every consumer in one shot forfeits the incremental-verification benefit that's the entire point of the phase.
- **Skipping the verification step before Contract.** "It's been two weeks, probably fine" is not verification. Check actual access logs/metrics on the old shape. The straggler that breaks you is always the one nobody thought to check — an old mobile build, an analyst's dashboard query, a partner's webhook consumer.
- **Forgetting that Expand itself must be non-breaking.** Adding a NOT NULL column without a default, or an API field that's suddenly required, isn't additive — it's a breaking change wearing an "expand" costume. Expand only counts if old code is completely unaffected by its presence. Lesson 3 gives you the precise rules for what counts as additive-safe.
- **No named end state.** Without step 1's one-sentence end state, teams migrate "most of the way" and stop, leaving permanent dual-support cruft (old column kept "just in case," forever). Parallel change is meant to terminate in Contract, not linger in Migrate indefinitely.

## Terms used

- **Expand** — the phase where new capability (column, field, endpoint, topic) is added additively, without touching or depending on anything existing.
- **Migrate** — the phase where producers and consumers are moved, one at a time, from the old shape to the new one, while the old shape continues to function.
- **Contract** — the phase where the old, now-unused shape is removed.
- **Additive-safe** — a change that cannot break any code path that doesn't yet know about it. Formal rules in Lesson 3.
- **Coexistence window** — the span of time (spanning Expand through Migrate) during which old and new both exist and both must work. See Lesson 1.
- **Straggler** — a consumer that hasn't migrated yet and is easy to overlook: an old client version, a batch job, a cached integration.
- **Dependency order** — the sequence in which producers and consumers must move so that no one ever reads a shape before it has valid data (writers before readers) or writes to a shape a downstream reader can't yet handle.

## Going deeper

Parallel change under other names, if you want to cross-reference: "expand/contract" is the term used in the trunk-based-development and database-refactoring communities; the same idea appears in API design as "additive evolution" or "tolerant reader + versioned deprecation"; in the Rails/ActiveRecord ecosystem it shows up as the *strong_migrations* style guidance around multi-step column changes; in distributed-systems literature it overlaps with "rolling upgrade compatibility" (N-1/N/N+1 version coexistence). All of these are the same three-beat shape applied to a specific surface — which is exactly what Lessons 5 through 9 do for schema, backfills, dual-write, flags, and APIs/events respectively. Lesson 10 puts every surface's parallel change into motion at once for a single rename.

## Check yourself

1. Why is "add column, backfill, drop old column" as a single migration dangerous, even though each individual step sounds additive or safe on its own?
2. In the Migrate phase, why must writers move to the new shape before readers do?
3. What makes the Contract deploy "boring" if the preceding phases were done correctly — and what does it mean if Contract turns out *not* to be boring?
4. Is dual-write the same thing as parallel change? If not, where does it fit?
5. You've shipped Expand for an API field rename and it's been live for three days with the field unused. Is it safe to start Migrate? What would make you say no?

<details><summary>Answers</summary>

1. Because bundling them into one deploy makes the change atomic-looking, but the surrounding system (rolling deploy, old code still running) isn't atomic. If drop-old-column executes while some instances are still running old code that reads that column, those instances break mid-rollout. Splitting into separate deploys puts calendar time between "safe to add" and "safe to remove," time you need for verification.
2. Because if a reader is pointed at the new shape before any writer has populated it, it reads empty or stale data — either it errors out or, worse, silently serves wrong data. The new shape must have valid data before anything is allowed to depend on it for reads.
3. It's boring because, by the time you reach Contract, nothing depends on the old shape anymore — removing it changes nothing observable. If Contract is *not* boring (something breaks), it means the verification step before Contract was incomplete — some straggler was still relying on the old shape and wasn't caught. That's a sign to roll back and re-verify, not to push through.
4. No. Dual-write is a specific technique — writing to both the old and new shape simultaneously during Migrate, usually for data — covered in Lesson 7. Parallel change is the umbrella three-beat structure (Expand/Migrate/Contract) that Migrate-phase techniques like dual-write live inside. You can do parallel change without ever dual-writing (e.g., a pure API endpoint addition/deprecation).
5. Being live and unused for three days by itself isn't the safety criterion — Expand being additive-safe (nothing broke because nothing depends on the field yet) is what makes it safe to have shipped, and that's already validated the moment nothing complained. What decides "start Migrate now" is whether you've sequenced who moves first (writers before readers, dependency order) and have a verification plan for each step — not elapsed time. Elapsed time alone answers nothing.

</details>

## TL;DR

- Live systems can't change atomically (Lesson 1) — parallel change is the universal answer: **Expand → Migrate → Contract**, as three separate deploys.
- **Expand**: add the new shape additively; old code is completely unaffected. Ship it alone, let it bake.
- **Migrate**: move writers first, then readers, in dependency order, while the old shape keeps working the whole time. This is usually many deploys, not one, and takes the most calendar time.
- **Contract**: remove the old shape, only after verification shows nothing depends on it. This deploy should be boring — if it isn't, verification was incomplete.
- The system must work at every point along the way, including if you pause indefinitely between phases — that's the property that defines the technique, not a side benefit.
- Dual-write, backfills, feature flags, and API versioning (Lessons 6-9) are all *tools used inside* the Migrate phase — not synonyms for parallel change itself.
- Biggest failure mode: collapsing Expand and Contract into one migration script, which quietly reintroduces the atomicity the whole technique exists to avoid.
