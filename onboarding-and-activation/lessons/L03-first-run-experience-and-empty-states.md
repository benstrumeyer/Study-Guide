# The First-Run Experience & Empty States
> Design the first session backward from the aha moment, and treat the empty workspace as your most-seen onboarding screen.

**Tier:** 3/10 - First-Run Experience & Empty States | **Lesson handle:** `first-run-experience-and-empty-states`

## Intuition

You already know your product's time-to-value target and its aha moment (Lesson 2). Now you have to build the specific sequence of screens a brand-new user walks through to get there. Most teams build this sequence forward: start at the signup form, add a welcome screen, add a tour, add some tooltips, and hope the user stumbles into value somewhere downstream. That's building a maze and calling it a map.

The better move is to build backward. Start from the aha moment you already defined, and work backward one screen at a time, asking "what is the minimum a user needs to see, know, or have done to get to the *next* screen toward that moment?" Delete everything that doesn't answer that question. What's left is your first-run experience.

Inside that backward-built sequence sits a screen most teams treat as a footnote but power users and dropout-analytics both agree is the real battlefield: the empty workspace. A new inbox with no messages. A new dashboard with no data. A new project with no tasks. Statistically, it is the single most-viewed screen for any user who doesn't make it to activation — because if they churn, this is the last thing they saw. Design it like it's the most important screen in the product, because for a large slice of your signups, it is.

## What's actually happening

**Backward design vs. forward design.** Forward design starts at signup and asks "what should we tell the user next?" — which naturally accumulates screens, because every stakeholder has one more thing they want surfaced (a tour of feature X, a "meet the team" screen, a pricing upsell). Backward design starts at the aha moment and asks "what is the shortest path here?" — which naturally *deletes* screens, because anything that doesn't shorten the path is by definition padding.

The practical technique: write down your aha moment as defined in Lesson 2 (a specific action, not a vague feeling). Then write the screen immediately before it. Then the screen before that. Keep going until you hit the signup form. Every screen in that chain must justify its existence by shortening or de-risking the path to the next one. If you can't say what a screen does for the path to the aha moment, it doesn't belong in the first run — it belongs in a help center article, a settings page, or the trash.

**Why the empty state matters disproportionately.** Consider two truths that are easy to know abstractly and easy to forget in practice:

1. Every single user who ever activates passes through an empty state first. It is universal — unlike a tour (skippable), a welcome email (maybe unread), or a checklist (ignorable), the empty workspace is the one surface literally nobody avoids.
2. A large share of users who *don't* activate stop precisely at the empty state, because it looks like nothing happened. They did the work of signing up, arrived at the product, and were shown... nothing. No confirmation they did it right, no sense of what to do next, no evidence the product does anything at all.

An empty state that just shows the "true" empty condition of the data — a blank list, a `0` counter, a gray rectangle with no items — is answering a question nobody asked ("what does this look like with no data in it?") instead of the question the user actually has ("what do I do now, and does this product work?").

**The three jobs of a good empty state.** A well-designed empty state does three things simultaneously:
- **Confirms**: "You're in the right place, and nothing is broken." (Removes the fear of a bug.)
- **Orients**: "Here is what this space is for, in concrete terms — not abstract marketing copy."
- **Directs**: "Here is the one next action to take, and a button that does it." Not five actions. One.

Contrast this with the common failure mode: an empty state that's just the loading skeleton with the loading removed, or worse, a wall of feature-explaining copy with no button at all. Both leave the user to figure out the next action themselves, which is exactly the job you were supposed to do for them.

**Backward design and empty-state design are the same discipline applied at two zoom levels.** Backward design asks "what's the shortest whole-session path to value?" Empty-state design asks the same question at the scale of a single screen: "what's the shortest path *from this specific blank canvas* to the next real action?" If you've done backward design correctly, the empty state usually already has an obvious answer, because you know exactly what the very next step toward the aha moment is supposed to be — that's the button you put in the empty state.

> **Common misconception:** "An empty state is just a UI nicety — a nice illustration and some friendly copy." In reality it is a conversion surface with a job to do (get the user to the next concrete action), and it should be evaluated the same way you'd evaluate a landing page: does it convert, not does it look nice. A beautifully illustrated empty state with no working call-to-action is a worse empty state than an ugly one with a button that works.

```mermaid
flowchart TD
    A[Start: aha moment<br/>defined in Lesson 2] --> B[Screen N-1: what must be true<br/>immediately before the aha moment?]
    B --> C[Screen N-2: what must be true<br/>immediately before that?]
    C --> D[...continue backward...]
    D --> E[Signup / entry point]
    E -.forward walk-through.-> F[First screen after signup:<br/>almost always an empty state]
    F --> G{Does this screen<br/>confirm + orient + direct?}
    G -->|No| H[Redesign: add one clear<br/>next-action button]
    G -->|Yes| I[Ship as first-run sequence]
```
**Design the session backward from the aha moment; when you walk it forward, the empty state is usually the first real test of that design.**

## The workflow (copy this)

1. **Pull your aha-moment definition.** You should already have this from Lesson 2 — a specific, observable user action (not a feeling). If you don't have it yet, stop and go define it before doing this lesson's work; everything below depends on it.
2. **Build the backward chain.** On a whiteboard or doc, write the aha moment on the right. Moving leftward, write each screen/state that must exist immediately before it, asking at each step: "what does the user need to have seen, entered, or clicked to get here?" Stop when you reach the signup/entry point.
3. **Audit every screen in the chain with one question.** For each screen: "if I deleted this screen entirely, would the user still be able to reach the aha moment?" If yes, cut it or move it to later (settings, help docs, an email) — it's not first-run material.
4. **Identify the empty state(s) in the chain.** Nearly every product has at least one — the first view of the main workspace/dashboard/project before the user has created or imported anything. Mark each one explicitly; these get special design treatment.
5. **For each empty state, design the three jobs separately.** Write one line of copy that confirms ("you're set up correctly"), one line that orients ("this is where your X will live"), and one primary button that directs ("Create your first X" / "Import from Y"). Resist adding a second or third call-to-action — if there are multiple valid next actions, pick the one most users should take and demote the rest to secondary text links.
6. **Walk the whole chain forward as a first-time user would**, ideally with someone who has genuinely never used the product. Time it. Note every point of hesitation — a hesitation is a sign a screen didn't clearly answer "what do I do now."
7. **Cut, don't add, in response to hesitation.** The instinct when a tester hesitates is to add an explanatory tooltip. The better fix is usually to remove the ambiguous choice that caused the hesitation in the first place.

## Produce the artifact

Produce a **first-run screen map**: a single document (or whiteboard-turned-doc) with the following:

- The aha moment stated as one sentence, at the top.
- A backward-built numbered list of every screen/state between signup and the aha moment, right-to-left order preserved but written top-to-bottom for readability (screen N-1 first, screen N-2 second, ..., signup last).
- For each screen: a one-line justification ("without this, the user can't reach the next screen because ___").
- Each empty state flagged explicitly, with its three lines filled in: Confirms / Orients / Directs (one sentence and one button label each).
- A total screen count. If it's more than 4-5 screens between signup and aha moment, that's a flag to revisit — not a hard rule, but worth a second look given how much drop-off compounds per screen.

This artifact becomes the spec your design and engineering team builds against, and the checklist you re-run any time someone proposes adding "just one more screen" to onboarding.

## Pitfalls

- **Designing the empty state last, as an afterthought.** Teams routinely spend weeks on the "populated" version of a screen and then bolt on an empty state in the final week because QA noticed the blank state looked bad. By then it's a cosmetic patch, not a conversion surface with a clear directive action.
- **Multiple competing calls-to-action in one empty state.** "Import a file, or connect an integration, or create one manually, or invite a teammate to do it for you" is four choices where zero decisions get made. Pick the one path most users should take; put the rest behind a secondary link or a settings page.
- **Confusing "showing what's possible" with "confirming and directing."** A feature tour that lists everything the product can do is not an empty state design — it's marketing copy standing where a next-action button should be. The user doesn't want a menu; they want to know the one thing to click.
- **Adding screens to the first run for stakeholder reasons, not user reasons.** "Legal wants a terms screen here," "Marketing wants a survey here," "Sales wants an upsell modal here" — each individually reasonable, collectively a maze. Every stakeholder ask should pass the same backward-chain test: does this shorten the path to value, or just serve someone else's goal?
- **Testing the first run only with your own team.** Anyone who has used the product before cannot experience the empty state the way a first-timer does — they already know what should go there. Test with genuinely fresh eyes, or at minimum, someone from a different part of the org who's never touched this specific product.
- **Building a beautiful illustration instead of a working button.** Illustration and friendly copy help, but they are garnish. If forced to choose between a gorgeous empty state with no clear action and a plain one with an obvious, working "Create your first X" button, ship the plain one.
- **Treating first-run design as a one-time project.** The backward chain should be revisited whenever the aha moment definition changes (see Lesson 2's caveat about that definition drifting as the product matures), or whenever a new feature gets added to the primary workspace and creates a new de facto empty state nobody designed on purpose.

## Terms used

- **Backward design**: Building the first-run sequence by starting at the aha moment and working backward toward signup, keeping only screens that shorten or de-risk that specific path.
- **Empty state**: The view of a workspace, list, or dashboard before the user has added any content — the most-viewed screen among users who drop off before activating.
- **Confirms / Orients / Directs**: The three jobs a well-designed empty state performs at once — reassure the user nothing is broken, explain what this space is for, and point to one clear next action.
- **First-run screen map**: The artifact from this lesson — the ordered, justified list of every screen between signup and the aha moment, with empty states flagged and designed.
- **Screen count**: The number of distinct screens/states in the first-run chain; a rough proxy for how much friction and drop-off risk the sequence carries.

## Going deeper

- Samuel Hulick's "useronboard.com" teardown series (archived widely) is the classic public resource for critiquing real first-run flows screen-by-screen — useful for training your eye on what counts as a justified vs. padding screen.
- Look at how products you personally use handle their empty states the next time you sign up for something new (a trial, a free tier) — note whether the empty state confirms/orients/directs, or just shows you nothing.
- Revisit Lesson 2's caveat about the "aha moment" being a hypothesis, not a fact, until validated by data (Lesson 9 covers turning it into a measured activation metric) — the backward chain you build here is only as good as that upstream definition.

## Check yourself

- Q1. What's the difference between building a first-run flow "forward" versus "backward," and why does backward design tend to produce fewer screens?
- Q2. Name the three jobs a well-designed empty state should perform, and describe a real or imagined empty state that fails at each one individually.
- Q3. A stakeholder asks you to add a screen to the first-run flow. What single question do you ask to decide whether it belongs there?
- Q4. Why is the empty state described as "the most-viewed screen for users who don't activate," even though it's a screen with no content on it?
- Q5. What's wrong with an empty state that offers four different possible next actions with equal visual weight?

<details>
<summary>Answers</summary>

1. Forward design starts at signup and keeps adding screens that seem useful to tell the user; it accumulates because every stakeholder has something to add. Backward design starts at the defined aha moment and works backward, keeping only screens that are necessary to reach the next step toward that moment — anything that doesn't pass that test gets cut, so the chain naturally stays short.
2. Confirms ("you're in the right place, nothing's broken"), Orients ("here's what this space is for"), Directs ("here's the one next action"). A failure at Confirms: a stark blank screen with no context, making the user wonder if something broke. A failure at Orients: a button with no explanation of what it does or why. A failure at Directs: a screen full of explanatory copy about the product's features with no actual button to take the next step.
3. "If this screen were deleted, could the user still reach the aha moment?" If yes, it doesn't belong in the first-run sequence — move it to settings, docs, or a later email.
4. Because every user who churns before activating necessarily passes through it and stops there — it's structurally the last screen a large share of non-activated users ever see, even though it displays no data.
5. It turns the screen from a decision-eliminator into a decision-generator — the user now has to figure out which of four paths is "right" for them, which reintroduces the exact hesitation a good empty state is supposed to remove. One primary action with the rest demoted to secondary links performs far better.

</details>

## TL;DR

- Build the first-run sequence backward from the aha moment (Lesson 2), not forward from signup — backward design naturally cuts screens; forward design naturally accumulates them.
- Every screen in the chain must justify itself: "would the user still reach the aha moment if this were deleted?" If yes, cut it.
- The empty workspace is the most-viewed screen among users who never activate — treat it as a conversion surface, not a cosmetic afterthought.
- A good empty state does three jobs at once: Confirms (nothing's broken), Orients (here's what this is for), Directs (here's the one next action).
- One clear call-to-action beats several equally-weighted options — competing CTAs reintroduce the hesitation you're trying to remove.
- Test the whole first-run chain, empty states included, with genuinely first-time users — no one who already knows the product can evaluate it honestly.
- Produce a first-run screen map as the artifact: ordered screens, one-line justification each, empty states flagged with their Confirms/Orients/Directs lines filled in.
- Fewer screens is usually better, but the real test is whether each screen is justified — not an arbitrary count target.
