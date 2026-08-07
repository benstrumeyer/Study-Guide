# Seed Data, Templates & Sample Content
> A blank workspace can't demonstrate value — pre-fill it, but know when you're teaching and when you're lying.

**Tier:** 5/10 - Seed Data, Templates & Samples | **Lesson handle:** `seed-data-templates-and-samples`

## Intuition

Open a brand-new spreadsheet. It's a white grid. It doesn't tell you what a spreadsheet is *for* — it just sits there, waiting for you to already know. Now open a spreadsheet that already has a budget template in it: categories down the left, months across the top, a formula quietly summing a column. You didn't have to imagine what "using this product" looks like. You're looking at it.

That's the whole idea behind this lesson. The previous lesson (L03) established that the empty workspace is your most-seen onboarding surface, and that an empty state is a design failure waiting to happen if you don't treat it as one. Seed data, templates, and sample content are the *specific technique* for fixing it: instead of showing the user nothing and asking them to imagine the finished product, you show them a finished-*looking* product and let them react to it — edit it, delete it, replace it, learn from it.

The catch is that "pre-fill the product" is not free. Fake data that looks real can mislead a user into thinking the product already did work it didn't do. Real data that isn't there yet (because the user hasn't imported anything) leaves you back at the blank canvas. This lesson is about navigating that tradeoff deliberately instead of by accident.

## What's actually happening

There are three distinct techniques that get lumped under "seed data," and conflating them is the first mistake. They solve overlapping but different problems:

**Seed data** is content the system generates or inserts on the user's behalf, scoped to *their* new account — a demo project, a sample dashboard, a "Getting Started" board with cards already on it. It lives in their real workspace, mixed in with (and often in the way of) content they'll create themselves.

**Templates** are pre-built starting structures the user *chooses* to apply — a "Marketing Calendar" template, a "Sprint Board" template, an "Invoice" template. The user opts in, and the template becomes their real content the moment they accept it. Templates solve the blank-canvas problem without the fakeness problem, because what gets placed in the workspace is immediately *theirs*.

**Sample content** is explicitly-labeled demo material that is not meant to be used as the user's real content — a "Sample Project (delete me)" folder, a tour dataset, dummy rows clearly marked as placeholders. Sample content's entire value proposition depends on the user knowing it's fake.

The failure mode that connects all three: users mistake fake for real, or real for fake, and both directions cost you. A user who thinks their seeded "Q3 Report" is a report they made is confused when they can't find their actual work. A user who assumes a template's sample rows are throwaway junk deletes something that was actually a working configuration (a formula, a default automation) and breaks the product for themselves.

The second thing actually happening here is a psychological one: completion and continuation are easier than creation. Most people find it much easier to *edit something that exists* than to *originate something from nothing*. This is why "type into an empty box" onboarding underperforms "here's a draft, change what you don't like" onboarding — you've converted a generation task into a recognition-and-editing task, which is cognitively cheaper and gets people moving faster.

```mermaid
flowchart TD
    A[New user lands in workspace] --> B{Is the product\nusable with zero\nuser-created content?}
    B -- No, needs structure to click around --> C[Seed data:\nauto-generated demo content\nin their real workspace]
    B -- Yes, but blank start\nis intimidating --> D[Templates:\nopt-in starting structures\nthat become real content]
    B -- Just needs a guided tour\nof what's possible --> E[Sample content:\nclearly-labeled demo,\nnot meant to be kept]
    C --> F{Did you label it\nas seed/demo?}
    F -- No --> G[Risk: user thinks it's\ntheir own past work]
    F -- Yes --> H[User can tell fake\nfrom real, deletes safely]
```
**Caption: the technique you pick depends on whether the product needs structure, a starting point, or a tour — and unlabeled seed data is a trap regardless of which one you picked.**

## The workflow (copy this)

1. **Identify the specific blank-canvas moment.** Not "onboarding is confusing" — name the exact screen: the empty inbox, the empty dashboard, the empty pipeline board. You're fixing one screen at a time, not vibes.
2. **Ask what that screen is supposed to teach.** Every empty state is a missed teaching opportunity. What should the user understand after seeing this screen filled in — the data model? The workflow? The end result they're working toward? Write that down before you write any seed content, or you'll seed content that looks nice but teaches nothing.
3. **Pick the technique that matches the goal**, using the decision tree above:
   - If the goal is "show what a working instance of this looks like" → seed data or sample content.
   - If the goal is "give them a fast, useful starting point they'll actually keep" → templates.
   - If the goal is "orient them without touching their real workspace at all" → sample content, clearly walled off (a demo mode, a separate sandbox project).
4. **Make the fake unmistakably fake, or the real immediately real.** There is no acceptable middle state. Label seed/sample content in the UI (a badge, a distinct name like "Sample Project," a banner) or design it so it's obviously not the user's own history (dates, sender names, content that couldn't be theirs).
5. **Make the fake content actually load-bearing.** A sample project that just sits there teaches less than one the user can safely interact with — check a box, drag a card, complete a task — and see the product respond. Passive samples are a diagram. Interactive samples are a demo.
6. **Give an obvious, one-step exit.** "Delete sample project," "Start fresh," "Clear demo data" — a single visible action, not a support-article workaround. If clearing the fake content is hard to find, you've turned a teaching aid into clutter they resent.
7. **Decide what happens when real content arrives.** Does the seed data auto-clear the first time the user creates their own real item? Does it persist until manually deleted? Pick one and be consistent — silently deleting a user's edits to "sample" content because you assumed it was disposable is a trust-breaking bug.
8. **Instrument it.** Track whether users who saw seed data/templates activate at a different rate than those who started blank (see L09 for how to define that metric properly). If you can't measure whether the seeding helped, you're guessing.

## Produce the artifact

Write a **one-page Seed Content Decision Doc** for one specific empty state in your product. Use this template:

```
Empty state: [exact screen/surface name]
What should the user understand after this screen is filled in? [1 sentence]

Technique chosen: [seed data / template / sample content]
Why this one and not the others: [1-2 sentences]

Fake-vs-real labeling: [how will the user unambiguously tell this is not
their own real content, if it isn't?]

Interactivity: [what can the user actually DO with this seeded content —
not just look at it?]

Exit path: [the exact one-step action that clears/replaces it]

Lifecycle rule: [does it auto-clear on first real user action, or persist
until manually removed? state which.]

Success metric: [what will you compare — e.g. activation rate for users
who saw this vs. a blank control — to know if this worked?]
```

Fill it in for your own product's worst empty state. If you don't have a product handy, fill it in for a hypothetical project-management tool's empty "My Tasks" view — this forces you to actually choose a technique instead of describing the concept in the abstract.

## Pitfalls

- **Seeding fake data that looks exactly like real user output, unlabeled.** The classic version: a new CRM account ships with a demo contact named "Alex Johnson" with a normal-looking email and a real-seeming deal history. A new user skims it, assumes it's some import artifact or a colleague's test entry, and doesn't realize it's demo content until they've built around it or been confused by it in a meeting.
- **Making sample content so disposable it teaches nothing.** A gray placeholder card labeled "Sample Task" that can't be clicked, dragged, or completed shows the *shape* of the product but not the *feel* of it. If it isn't interactive, it's closer to a screenshot than a first-run experience.
- **No exit path, or a buried one.** Users who can't find "delete sample data" either live with clutter forever or churn quietly, assuming the product is stuck in a permanently half-demo state.
- **Treating templates as free.** A template still needs someone to design it, and a bad template (over-engineered, jargon-heavy, built for a persona that isn't your typical user) does more harm than a blank canvas, because now the user has to *undo* your bad assumptions instead of just making their own.
- **Reusing the same seed data forever without checking if it still matches the product.** Products change. A seed dashboard built for a feature set from two years ago silently miseducates every new user about what the product currently does.
- **Auto-clearing seed content the moment the user touches anything, including the seed content itself.** If a user edits the sample project because they didn't realize it was disposable, and your "auto-clear on first real action" logic doesn't understand the difference between "created something new" and "edited the sample," you can destroy their edit and confirm their suspicion that the product doesn't respect their input.

> **Common misconception:** "Seed data and templates are basically the same feature — just pre-built content, ship it and move on." They solve different problems and carry different risk profiles. A template is opt-in and becomes real content instantly, so the fake/real confusion mostly doesn't apply. Seed data is often *not* opt-in — it's just there when the user arrives — which is exactly why labeling and an exit path are non-negotiable for seed data in a way they simply aren't for templates.

## Terms used

- **Seed data** — content auto-generated or inserted into a user's own workspace at signup to demonstrate the product, without the user explicitly choosing it.
- **Template** — a pre-built starting structure the user opts into, which becomes their real content the moment it's applied.
- **Sample content** — content explicitly labeled as demo/non-real, meant to be viewed or explored but not kept as the user's actual work.
- **Blank canvas problem** — the general failure mode where an empty workspace fails to communicate what the product does or how to start, forcing the user to imagine value before they can experience it (see L03).
- **Fake-vs-real ambiguity** — the specific risk that a user cannot tell whether content in front of them is their own real work or product-inserted demo material.

## Going deeper

- Look at how project-management and design tools (e.g. Notion, Figma) handle first-run templates — notice how heavily they invest in a template *gallery* as an onboarding surface in its own right, not just a fallback for the blank page.
- Compare a CRM or analytics dashboard's "demo mode" (walled-off sample data, clearly separate from your real account) against a seeded "starter project" living inside your real workspace — these represent the sample-content and seed-data ends of the spectrum, and noticing which each product chose (and why) sharpens the decision tree above.
- Revisit L03's empty-state framing after this lesson: seed data/templates/samples are the concrete toolkit for the general principle L03 established. If you haven't internalized L03, this lesson's techniques will feel like decoration rather than a fix.

## Check yourself

<details>
<summary>Q1: A new user's dashboard ships with a chart already full of realistic-looking numbers, with no label distinguishing it from real data. What's the risk, and what's the fix?</summary>

Nothing tells the user this is fake, so they may believe the product already analyzed their real data, or become confused later when they can't find the "activity" behind those numbers. Fix: label it clearly (a "Sample Data" badge or banner) and provide a one-step way to clear it, per the workflow's labeling and exit-path steps.
</details>

<details>
<summary>Q2: Why are templates generally lower-risk than seed data, even though both "pre-fill" the product?</summary>

Templates are opt-in — the user chooses to apply one, and once applied it's immediately their real content, so there's no fake-vs-real ambiguity to manage. Seed data is often present without an explicit choice, sitting inside the user's real workspace looking like it could be their own history, which is why it needs labeling and a lifecycle rule that seed data doesn't strictly require.
</details>

<details>
<summary>Q3: A team makes their sample content completely non-interactive (view-only, grayed out) to avoid the risk of users editing it by mistake. What did they trade away?</summary>

They removed the fake-vs-real confusion risk but also removed the teaching value — a static sample only shows the *shape* of the product, not what it feels like to use it. Interactive samples (drag, complete, click) teach the actual workflow; view-only samples are closer to a screenshot embedded in the product.
</details>

<details>
<summary>Q4: What question should you answer before picking seed data vs. template vs. sample content for a given empty state?</summary>

What is this specific screen supposed to teach the user — the data model, the workflow, or the eventual result — decided *before* choosing a technique. The technique is chosen to match that teaching goal, not picked first and then justified.
</details>

<details>
<summary>Q5: Why is "auto-clear seed data on the user's first real action" a pitfall as well as a reasonable-sounding lifecycle rule?</summary>

If the logic can't distinguish "user created something new" from "user edited the seed content itself" (because they didn't realize it was fake), it can silently destroy the user's edit — turning a teaching aid into a trust-breaking bug. The lifecycle rule needs to be chosen deliberately and applied precisely, not assumed to be safe by default.
</details>

## TL;DR

- Three distinct techniques get lumped together: **seed data** (auto-inserted into real workspace), **templates** (opt-in, becomes real content instantly), **sample content** (explicitly labeled demo, not meant to be kept).
- Editing/reacting is cognitively cheaper than creating from nothing — that's why pre-filled beats blank for most first-run screens.
- Fake content that looks real, or real content mistaken for fake, both cost trust — there is no acceptable ambiguous middle.
- Every seed/sample surface needs: a clear label, real interactivity (not just decoration), a one-step exit, and an explicit lifecycle rule for what happens when real content arrives.
- Pick the technique based on what the specific empty screen is supposed to *teach* the user — decide that before you decide the technique.
- Templates carry less fake-vs-real risk than seed data because they're opt-in and become real content immediately.
- Stale seed data silently miseducates users about a product that has since changed — treat it as a maintained artifact, not a one-time build.
- Instrument whether seeded/templated first-runs actually move activation, don't assume they do.
