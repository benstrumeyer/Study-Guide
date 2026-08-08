# L10 — The Interaction System and Motion Language

> **The score is what makes fifty musicians one orchestra**: an interaction system composes feedback, states, motion, latency handling, and restraint into one coherent language that scales across a whole product, many engineers, and every platform it runs on.

**Tier:** Master  ·  **Lesson handle:** A compact interaction-system spec — motion-token set, two or three canonical interaction patterns, written principles for when motion is and isn't used — plus a one-flow audit of an existing surface against the full ladder.

---

## Intuition

Imagine a professional orchestra on opening night. The first violins enter with a warm pianissimo swell. The cellos answer two beats later with the same melody, a shade darker. The oboe picks up the thread and carries it forward. Each section is doing something different, but the audience experiences one piece of music. The score is what makes that possible. Every musician reads the same tempo markings, the same dynamic instructions, the same structural signposts. The score is not just notation — it is a shared agreement about intent.

Now imagine the same fifty musicians playing without a score. Each one, being skilled and well-meaning, plays something beautiful on their own terms. The first violinist has a lovely rubato feel. The percussionist prefers a driving, metronomic tempo. The oboist was trained in a different tradition and phrases everything slightly differently. The result is not music. It is noise made of individually competent parts.

Product interfaces at scale work exactly the same way. A single screen designed by one person can have beautiful, purposeful microinteractions — every hover state considered, every async action with an honest progress indicator, every transition carrying real information. But that same product, built across ten engineers and twelve months, accumulates drift. The settings page animates list items in at 300ms ease-in-out. The dashboard reveals cards at 200ms linear. The modal entrance is 400ms ease-out. The inline save uses a spinner. The profile save uses a toast. The account deletion uses neither — it just disappears. Each engineer made a reasonable local choice. The sum of reasonable local choices is an interface that feels arbitrary, cheap, and untrustworthy, even if no single screen is obviously broken.

The interaction system is the score. It does not replace craft — the musicians still have to play. But it encodes the decisions about tempo, dynamics, and structure so that the whole product breathes as one organism rather than as a collection of independent opinions.

This is the architect rung. The skill here is not designing a single interaction. It is designing the system within which all future interactions are designed — and making the right behavior the default so that the next engineer who ships a new screen gets feedback, states, motion, and latency handling correct without having to be careful.

---

## What's actually happening

### The enemy at scale is drift

Drift is what happens when every engineer makes their own motion decisions. It is not malice, incompetence, or laziness. It is the entirely predictable consequence of a system with no shared agreements. The fifth engineer to build an async action on your platform has never seen how the first four engineers built theirs. She reads no documentation because there is none. She ships something sensible by her own lights: a spinner that appears immediately, a silent failure on error, no rollback. The user, who has now used the product through four async actions that each behaved slightly differently, experiences this as "the app feels inconsistent" — a feeling they cannot name but absolutely feel.

Drift compounds. Once you have six different durations in use across the product, the seventh engineer picks a number that seems about right and adds a seventh. Once you have three different loading strategies, the eighth engineer invents a hybrid. After two years, an audit of a mature product will typically uncover a dozen different durations, five different loading patterns, three different error-display strategies, and motion on screens that has no pattern relationship to motion on neighboring screens. The product feels like a city where every building was designed by a different architect who had never seen the others.

The interaction system attacks drift at its source: decisions made in isolation. A well-structured system means decisions are made once, encoded into shared components, and propagated automatically. The new engineer picks up the component and gets the right behavior. Drift becomes structurally much harder to introduce.

### Motion tokens: the vocabulary of movement

Design tokens are names for raw values in design systems — `color.brand.primary` instead of `#1A73E8`, `space.4` instead of `16px`. The name carries meaning; the value can change without breaking the intent. Motion tokens apply the same idea to the vocabulary of movement.

A motion-token set is a small, named table of durations and easing curves, each assigned a specific role in the product's interaction language. The set is intentionally small — four to six entries covers almost everything. The naming is by role, not by value, because role is what engineers and designers need to communicate.

**Duration tokens** name the rhythm of the interface:

- `duration.instant` — used for state changes that must feel immediate: hover states, focus rings, checkbox ticks. Around 80–100ms. At this speed, the change reads as instantaneous but the eye still catches a softening that prevents harshness.
- `duration.quick` — the fastest meaningful transition: button presses, toggle switches, inline validations. Around 120–150ms.
- `duration.standard` — the default for entrances and exits of components: modals opening, drawers sliding in, toasts appearing. Around 200–250ms.
- `duration.deliberate` — for transitions that carry significant semantic weight: navigating between major views, onboarding steps, celebrating a completed action. Around 350–400ms. Use sparingly.
- `duration.slow` — skeleton-screen fades, large layout shifts that need to feel managed rather than jarring. Around 500ms. Very selective.

**Easing tokens** name the quality of movement:

- `ease.standard` — ease-out (fast start, slow finish). The default for entrances: elements arrive confidently and settle naturally. Named `standard` because it is what motion should default to in the absence of other intent.
- `ease.exit` — ease-in (slow start, fast finish). Exits. Elements leave quickly once they start; lingering exits feel lazy and draw unnecessary attention to something the user is done with.
- `ease.emphasized` — a custom curve with a stronger initial acceleration and a more pronounced settle. Use for transitions that need to feel weighty or celebratory. Not a substitute for `ease.standard` everywhere.
- `ease.symmetric` — ease-in-out. For elements that move across the screen (sliding drawers, tooltips repositioning) rather than appearing or disappearing — symmetric because the start and end both matter.
- `ease.linear` — reserved for opacity changes on reduced-motion variants and for progress bars where consistent perceived speed across the bar's length matters. Almost never appropriate for spatial motion.

```ts
export const motionTokens = {
  duration: { instant: 100, quick: 150, standard: 220, deliberate: 380, slow: 500 },
  easing: {
    standard:  'cubic-bezier(0.0, 0.0, 0.2, 1)',
    exit:      'cubic-bezier(0.4, 0.0, 1, 1)',
    symmetric: 'cubic-bezier(0.4, 0.0, 0.2, 1)',
  },
} as const;

// usage in a component — role, not raw value
button.style.transition =
  `transform ${motionTokens.duration.quick}ms ${motionTokens.easing.standard}`;
```
*The token object is the artifact — a component that imports `motionTokens.duration.quick` cannot silently drift to `160ms`.*

The power of naming is enforcement. An engineer who knows to reach for `duration.standard` does not have to decide whether to use 200ms or 220ms or 250ms. The value is abstracted behind a role. When the design team audits the product and discovers that `standard` transitions feel slightly too slow on mobile, they change the token value once and every component that uses it updates simultaneously.

### Interaction patterns: canonical behavior for recurring moments

Motion tokens handle vocabulary. Interaction patterns handle grammar — the repeated sentence structures of the interface. A pattern is the one true behavior for a recurring interaction moment, encoded in a shared component so that the correct behavior is the default.

The three patterns that cover the majority of a typical product's interaction surface:

**The async action pattern** (synthesizes rungs 6 and 7)

Every time a user triggers an action that requires a server round-trip — submitting a form, saving a record, deleting an item, sending a message — the interface faces the same sequence of decisions: how do you respond immediately, what do you show while waiting, what do you show on success, what do you show on failure, and what do you do if the user leaves or tries again? These decisions are not screen-specific. They are product-level decisions that should be made once and encoded into a component.

A well-specified async action pattern answers each question:

- Trigger: the button depresses with `duration.quick` + `ease.standard` to acknowledge the press (rung 1's core principle — immediate feedback regardless of what happens next).
- Optimism: if the action is idempotent and low-risk, apply the result immediately (rung 7). The item moves to "saved" state without waiting for the server.
- Progress feedback: if the action is not optimistic, transition the trigger into a loading state after `duration.instant` (no delay, because the action is foregrounded — see rung 6's rules for delay-before-spinner). The loading indicator is inline, not a global spinner, so the rest of the UI remains usable.
- Success: the loading state resolves to a success state for `duration.deliberate`, then relaxes to the new default state. A toast is shown only if the result is not visible in the UI — if the saved record is right there on screen updating, a toast is redundant noise.
- Failure: the optimistic update rolls back with `ease.exit` + `duration.standard`. The error state appears on the trigger element, not as a global modal, because the scope of the failure is local. The input state is preserved (rung 7's intent preservation). A retry affordance is offered.
- Duplicate-action guard: once the action is in flight, the trigger is disabled — not hidden, disabled, with a visible reason — so the user cannot double-submit.

Every engineer who reaches for the async action component gets all of this for free.

**The list reveal pattern**

Lists appear everywhere, and the temptation to animate them is high. Without a canonical pattern, each list invents its own approach: one staggers from top with 50ms between items, another fades all items simultaneously, a third slides from the left, a fourth pops in with a spring. The result is a product where the eye can never develop an expectation.

A canonical list reveal pattern specifies: initial load reveals items with a stagger of `duration.instant` between each item, fading in with `ease.standard` + `duration.quick`. The stagger is short enough that for lists of fewer than ten items, the entire reveal completes in under 400ms — well within the window where the animation adds polish without adding wait. For lists longer than ten items, no stagger — items appear simultaneously, because staggering fifty items takes seconds and communicates nothing. On reduced-motion variants, the stagger is removed and items appear without animation. Dynamically added items (an item added to a list while it is visible) fade in alone, without triggering the full stagger pattern, because the stagger is an initial-load signal and re-triggering it for a single addition would be jarring.

**The toggle pattern**

Toggles are everywhere: dark mode switches, notification preferences, feature flags, visibility controls. The toggle pattern specifies: the thumb slides with `duration.quick` + `ease.symmetric` (it is crossing space, not appearing or disappearing). The background color transitions with `duration.instant` — it trails the thumb very slightly and feels responsive without racing ahead. The disabled state dims the entire control to 40% opacity with a `not-allowed` cursor, never just grays out the thumb. The loading state (when the toggle triggers an async action) shows a small spinner inside the thumb itself, keeps the thumb in the optimistic new position, and rolls back with the thumb reversing direction if the server rejects the change.

### The principles layer: when motion is and isn't used

Tokens establish vocabulary. Patterns establish grammar. Principles establish when to speak at all.

The hardest-won lesson from rung 9 — that restraint is a design virtue, not a production compromise — has to be encoded into the system itself. A system that has motion tokens and patterns but no principles about when they apply will produce a product where everything moves, because moving things is now easy and free. Easy is not the same as right.

Written principles answer the question: "I have a motion toolkit — when do I use it and when do I not?"

A minimal principles set:

- **Motion must communicate.** Before adding a transition, name what it communicates: sequence, causality, spatial relationship, state change, magnitude, or feedback. If you cannot name it, the motion is decorative and should be cut.
- **Motion at rest is zero.** An idle screen has no animation. Ambient animation — subtle pulsing, drifting backgrounds, looping effects — trains the eye to ignore motion, which defeats the entire purpose of using motion to communicate.
- **Feedback first, then polish.** A transition only exists if the state it transitions between is already correct and visible. Never use animation to paper over a missing state.
- **The reduced-motion variant is first-class.** When building any animated component, the reduced-motion variant is designed alongside the default, not as an afterthought. The reduced-motion variant must communicate everything the animated variant communicates, using opacity and instant transitions rather than spatial motion.
- **Platform feel over literal copy.** The interaction system defines the motion language, not the literal implementation. On a platform that uses spring physics natively, the tokens are expressed as spring parameters, not as CSS cubic-bezier values. The feeling is consistent; the implementation respects the platform.

These principles are not guidelines that engineers consult when they feel like it. They are the governing document against which any new animated component is reviewed before it ships.

### Cross-platform: one language, many dialects

A mature product typically runs on web, iOS, and Android — sometimes also on desktop. The temptation is to define one set of pixel-identical animations and mandate them across all platforms. This is wrong in a specific and instructive way.

iOS users have internalized the physics of their platform — the spring-based bounciness of list reveals, the momentum of scroll, the characteristic ease of modal presentations. When an app violates those physics, users feel it as an uncanny wrongness they often cannot articulate: "it just feels like a web app." The same is true on Android, which has its own motion language in Material You's spring system. Desktop has its own conventions around hover states, focus rings, and window transitions.

The interaction system defines role, not implementation. `duration.standard` on web might be `200ms cubic-bezier(0.0, 0.0, 0.2, 1)`. On iOS it is expressed as the characteristic UIViewPropertyAnimator spring parameters that produce the same felt snappiness. The semantic is identical — this is a standard component entrance — but the physical expression honors the platform's native vocabulary.

The principle is: one motion language, expressed in each platform's native dialect. The product feels coherent because the roles are consistent. It feels native because the physics are local.

### Making the right behavior the default

The entire architecture of an interaction system points toward one outcome: correct behavior without requiring a careful engineer.

This is the callback to rungs 1 and 2. The most common source of dead interfaces is not incompetence — it is the absence of defaults. If an engineer reaches for a button component and that component does not have a hover state, a focus ring, a pressed state, a loading state, a disabled state, and a success state, she will ship some of those and miss others, because she is solving a product problem and state completeness is not her top concern. If the button component ships with all of those states built in — correctly, consistently, accessible, with the right motion tokens applied — then the only way to ship a broken button is to actively override the defaults.

This is the leverage point of the system. Not documentation. Not guidelines. Not code reviews. Components. Every canonical interaction pattern should be a shared component with the right behavior baked in. The engineer who uses it cannot accidentally ship a silent failure because the component does not have a silent-failure mode. The engineer who uses it cannot accidentally use the wrong easing because the component applies tokens, not raw values.

Shared components are the enforcement mechanism. Everything else — tokens, principles, documentation — is in service of building those components correctly.

### The audit skill

A well-specified system is only valuable if the existing product is measured against it. The audit skill is the ability to walk through a live product and name where it falls short, mapped to specific rungs of the ladder.

An interaction audit has a specific shape. You walk a flow — say, signing up for an account — and at each moment you ask a battery of questions drawn from every rung:

- Rung 1: Does every action have an immediate response? Is there any moment where I click and nothing happens?
- Rung 2: What states does this control have? Are all the states designed? Are any missing? Can I find the loading state, the error state, the disabled state?
- Rung 3: Does every element that invites interaction signal that it is interactive? Are there any Norman doors — things that look static but are clickable, or look clickable but are not?
- Rung 4: Can I decompose this microinteraction into trigger, rules, feedback, and loops? Is each part explicit?
- Rung 5: What duration and easing is in use? Does the easing match the semantic — ease-out for entrances, ease-in for exits? Are durations consistent across this flow?
- Rung 6: How does the product handle latency? Is the wait matched to the right feedback mechanism — instant acknowledgment, spinner, skeleton, or progress bar? Is there any moment where I wait in silence?
- Rung 7: Is the product honest? Are optimistic updates safe and rollback-graceful? Does failure preserve my input?
- Rung 8: Where direct manipulation is used, does it feel physical? Is there momentum, rubber-banding, or snapping? Are gestures discoverable and interruptible?
- Rung 9: Is there motion that communicates nothing? Does motion respect `prefers-reduced-motion`? Is any feedback encoded only in color or only in motion?
- Rung 10: Is this consistent with the rest of the product? Do the durations match the token set? Does this async action follow the canonical pattern?

The output of an audit is not a list of "things that feel bad." It is a structured list of specific violations, each named by rung, each with a proposed remediation. This makes the audit defensible, actionable, and impossible to dismiss as subjective taste.

### Defending the system to stakeholders

At some point, the interaction system will face a stakeholder challenge. "Does this really matter?" "We have bigger priorities." "Just make it work and we'll polish later." The engineer's instinct is to defend with taste — "it just feels so much better" — and that defense fails almost every time, because taste is not a business argument.

The system should be defended in the language of outcomes:

- **Trust:** When an async action fails silently, the user cannot tell whether the product saved their work. When rollback is clear and honest, users report higher confidence in the product's reliability. Reliability is a trust proxy, and trust affects retention.
- **Speed:** Perceived performance is real performance in user behavior. A product that handles latency with skeletons and optimistic updates feels faster than one with accurate but poorly-managed loading states, even when the server response times are identical. Users who perceive speed use the product more.
- **Attention:** Decorative motion trains users to ignore motion. Motion that is used purposefully and restrained preserves the system's ability to direct attention when it needs to. The first time a product shows an important error state with motion, the user sees it — if and only if motion elsewhere is not constant noise.
- **Accessibility:** A product that fails `prefers-reduced-motion`, or encodes feedback only in color, is unusable for a meaningful segment of users. This is a legal exposure in regulated markets and a straightforward user harm everywhere else.
- **Consistency:** Engineering cost goes down, not up, once a pattern is encoded in a shared component. The first async action component is expensive to build correctly. The fiftieth one is free — it is just using the component.

These are the arguments. Taste does not appear in any of them.

### Governance: keeping the system alive

A system that is built once and never touched ossifies. The product evolves; the system must evolve with it. This does not require heavy process — it requires clear ownership and a lightweight review loop.

One person or a small working group owns the interaction system. They are the ones who can change a token's value, add a new canonical pattern, or update a principle. Changes to the system are reviewed against the principles — does this new pattern follow the stated rules? — and the output of that review is either a new component, a token update, or a principles addition.

New surfaces are audited against the system before they ship. The audit is not a gate that adds time; it is a checklist that takes less time than retrofitting after the fact.

Crucially, the system is public to the engineering and design team. Not locked in a Figma file or a private document. Linked from the engineering handbook, from the component library, from the design system. Findable. The system does not need to be beautiful. It needs to be findable and clear.

---

## The workflow (copy this)

**Goal:** Define the motion tokens, canonical patterns, and principles for a real product; encode the patterns; audit one existing flow.

1. **Inventory the current state.** Before designing anything, audit one complete user flow in the existing product using the rung-by-rung battery above. Document what you find: which rungs are violated, how many different durations are in use, whether patterns are consistent across async actions. This is your baseline.

2. **Define motion tokens.** Produce a table with six or fewer entries. For each: name (role-based), duration value, easing value, and a one-sentence description of when it is used. Test the set by walking through the rung-1 battery of interactions in your product and confirming every case maps to one of the tokens.

3. **Write the async action pattern.** Specify the exact sequence of states and transitions for a foregrounded async action: press acknowledgment → loading state → success → success resolution → (on failure) rollback → error state → retry. For each transition, name the token used. Answer: Is this action optimistic? What are the rollback conditions? What does failure preserve?

4. **Write one more canonical pattern** for a recurring moment specific to your product: a list reveal, a toggle, a drag-and-reorder, a form submission, a file upload. Same format: sequence of states, tokens applied, rollback/error behavior.

5. **Write the principles.** Five to seven statements, each answering a specific question: When should motion be used? When should it not? How is reduced-motion handled? How does cross-platform expression work? What review does a new animated component require?

6. **Encode in components.** The two patterns become shared components. Correct token usage is inside the component, not a guideline. States are built in. Reduced-motion variants are built in.

7. **Re-audit the flow from step 1.** Walk it again with the new spec in hand. For each prior violation: is it addressed by the system? If not, is it a gap in the spec or a migration task? Produce a gap list with priorities.

8. **Write the governance note.** One paragraph: who owns it, how it changes, where it lives.

---

## Produce the artifact

The compact interaction-system spec.

```markdown
# [Product Name] Interaction System — v1.0

## Motion Tokens

### Duration
| Token              | Value   | Role                                           |
|--------------------|---------|------------------------------------------------|
| duration.instant   | 100ms   | Hover, focus ring, checkbox tick               |
| duration.quick     | 150ms   | Button press, toggle, inline validation        |
| duration.standard  | 220ms   | Component entrance/exit (modal, drawer, toast) |
| duration.deliberate| 380ms   | Major view transitions, celebratory moments    |
| duration.slow      | 500ms   | Skeleton fade, large layout shifts             |

### Easing
| Token            | Curve                         | Role                                              |
|------------------|-------------------------------|---------------------------------------------------|
| ease.standard    | cubic-bezier(0.0, 0.0, 0.2, 1)| Entrances — fast start, natural settle            |
| ease.exit        | cubic-bezier(0.4, 0.0, 1, 1)  | Exits — departs quickly                           |
| ease.symmetric   | cubic-bezier(0.4, 0.0, 0.2, 1)| Cross-screen motion (drawers, sliding content)    |
| ease.emphasized  | cubic-bezier(0.2, 0.0, 0, 1)  | Weighty or celebratory transitions                |
| ease.linear      | cubic-bezier(0.0, 0.0, 1, 1)  | Progress bars, reduced-motion opacity fades only  |

---

## Canonical Patterns

### Pattern 1: Async Action (foregrounded)

Trigger → Press: `duration.quick` + `ease.standard` on button depression.

Optimism: Apply if the action is idempotent and low-risk. Move to result state immediately. Mark
as pending with a subtle visual indicator (not a spinner — the UI is already showing the result).

Non-optimistic loading: After `duration.instant`, transition the trigger to loading state. Inline
spinner inside the trigger. Surrounding UI remains interactive.

Success (optimistic): Resolve pending marker with `duration.quick`. Toast only if result is
not visible on-screen.

Success (non-optimistic): Loading → success state, hold for `duration.deliberate`, resolve to
new default state. Toast if result is not visible.

Failure (optimistic): Roll back to prior state with reverse animation, `duration.standard` +
`ease.exit`. Show error on trigger. Preserve all user input. Offer retry.

Failure (non-optimistic): Loading → error state. Error is scoped to trigger, not global.
Preserve input. Offer retry.

Duplicate-action guard: Trigger is disabled (not hidden) while action is in flight.

Reduced motion: State changes are instant. Error and success states use color + text, no motion.

---

### Pattern 2: List Reveal

Initial load (≤10 items): Items fade in with `duration.quick` + `ease.standard`, staggered by
`duration.instant` between each. Full reveal completes in under 400ms.

Initial load (>10 items): All items appear simultaneously, `duration.quick` + `ease.standard`. No
stagger — staggering long lists adds wait without adding meaning.

Dynamic insertion (single item): Item fades in, `duration.standard` + `ease.standard`. No stagger.
Surrounding items shift with `duration.standard` + `ease.symmetric`.

Deletion: Item fades out, `duration.quick` + `ease.exit`. Space collapses, `duration.standard` +
`ease.symmetric`.

Reduced motion: All items appear instantly. No stagger. No fade. Space shift is instant.

---

## Principles

1. **Motion must communicate.** Name what a transition communicates (sequence, causality, state
   change, magnitude, spatial relationship) before adding it. Unnamed = decorative = cut.

2. **Motion at rest is zero.** No ambient or looping animation on idle screens. Idle motion
   trains the eye to ignore motion.

3. **Feedback first.** A transition only exists over a state that is already correct and visible.
   Animation does not substitute for a missing state.

4. **Reduced-motion is first-class.** Every animated component has a reduced-motion variant
   designed at the same time as the default. The variant communicates everything the default
   does, without spatial motion.

5. **Platform feel over literal copy.** Tokens define role. Implementation honors platform
   physics (spring parameters on iOS, Material motion on Android). The feeling is consistent;
   the implementation is local.

6. **Scope to the interaction.** Animation is scoped to the element or component that changed.
   Global takeovers (full-screen transitions for small state changes) are reserved for
   navigation between major surfaces only.

---

## One-Flow Audit: [Flow Name]

| Step | Rung | Finding | Severity | Remediation |
|------|------|---------|----------|-------------|
| [Step description] | [Rung N] | [What is wrong] | High/Med/Low | [What the system prescribes] |
| ... | ... | ... | ... | ... |

---

## Governance

Owner: [Name / team]. Changes to tokens or principles require review against the principles
document before merging. New canonical patterns require a working component, not just a spec.
System is linked from [engineering handbook location] and [component library location].
Reviewed at [cadence] or when a pattern violation is found in audit.
```

---

## Pitfalls

**Pitfall 1: Tokens nobody uses because they're not in the components**

The tell: The motion-token table exists in a doc. Engineers know it exists. But the actual components use hardcoded values — `200ms ease-in-out` inline in CSS, `0.3` in a React state. The token names are aspirational, not operational.

Fix: Tokens are only real when they are applied in components. The first deliverable after defining the token set is updating every shared component to use them. Until that is done, the tokens are documentation, not a system.

**Pitfall 2: A system that mandates motion everywhere**

The tell: The spec has motion tokens and patterns for every interaction, but no principles section on when motion is not used. The result: every interaction is animated, ambient motion appears on idle screens, and the product is exhausting to use. Every engineering review of a new component asks "what's the animation?" rather than "should this animate at all?"

Fix: The principles section is not optional. The first or second principle must name when motion is absent: idle screens have no animation, state changes below a threshold of user significance have no animation, reduced-motion variants are zero-motion. The system's job is to make restraint as easy as expression.

**Pitfall 3: Copying one platform's feel onto another**

The tell: The web product looks great. The iOS app launches, and the modal presentations have a CSS-style ease-out that feels subtly wrong — technically smooth, but not quite native. Users describe the iOS app as "a bit webby." Engineers ported the animation values from CSS directly into UIKit.

Fix: The system defines tokens by role, not by implementation. The implementation guide explicitly states that on iOS, `ease.standard` is expressed in native spring parameters, not translated CSS values. The goal is matching the felt quality, not copying the numeric value.

**Pitfall 4: A beautiful doc with no enforcement**

The tell: The interaction system spec is a polished Notion document with illustrations. It is presented at an all-hands. Engineers admire it. Six months later, new surfaces are shipped that don't follow it, because reading a doc is optional and using a component is not.

Fix: Documentation without component enforcement is an aspiration. Every canonical pattern must be a component. The component is the enforcement. The doc explains the reasoning. If you must prioritize, ship the component before the doc.

**Pitfall 5: Defending with taste instead of outcomes**

The tell: A stakeholder pushes back on the interaction system work: "This seems like polish for its own sake. We have real features to ship." The designer's response is "it just feels so much better" and "users definitely notice." The stakeholder is not persuaded. The work gets cut.

Fix: Prepare the outcome-language defense before you need it. The interaction system work is justified in terms of: trust (silent failures erode confidence), perceived speed (latency handling affects retention), engineering cost reduction (one component costs less than fifty ad-hoc implementations), and accessibility (prefers-reduced-motion compliance has legal and ethical standing). Taste does not appear in the argument.

**Pitfall 6: Never auditing existing surfaces so drift continues under the new system**

The tell: The interaction system is defined and the new components are built. Future screens are consistent and correct. But the existing eighty screens remain unaudited and unupdated. The product now has a clean new section and a drifted legacy section, and users feel the seam.

Fix: The audit is not a one-time launch activity. It is a recurring practice. New releases include an audit of any surface touched in that release against the system. Legacy surfaces are triaged and prioritized for migration — not all at once, but systematically. The governance process includes tracking audit debt.

---

## Terms used

- **Interaction system** — A product-level specification encoding motion tokens, canonical interaction patterns, and governing principles that make consistent, correct interaction behavior the default across engineers and surfaces.
- **Motion token** — A named pairing of a duration value and an easing curve, assigned a specific role in the interaction language, expressed as a design token so the name can be used in components independently of the underlying value.
- **Interaction pattern** — A specified, reusable definition of the full sequence of states and transitions for a recurring interaction moment (async action, list reveal, toggle), encoded in a shared component.
- **Design token** — A named, role-based reference to a raw design value (color, spacing, duration, easing) that decouples the semantic intent from the implementation value and allows centralized updates.
- **Drift** — The gradual divergence of interaction behavior across a product as individual engineers make independent local decisions in the absence of shared patterns or tokens.
- **Motion language** — The complete vocabulary and grammar of movement in a product: the tokens, the patterns, and the principles governing when and how motion is used.
- **Default behavior (shared components)** — The principle that correct interaction behavior — states, feedback, motion, accessibility — is built into shared components so that engineers get it automatically rather than by careful individual effort.
- **Interaction audit** — A structured walk of a product flow using a rung-by-rung battery of questions, producing a list of specific violations with remediations, not a subjective quality judgment.
- **Drift (token)** — See Drift above.
- **Feedback** — An immediate, perceptible response from the interface to a user action, signaling that the system has registered the input.
- **Optimistic UI** — A pattern that applies the expected result of an async action immediately, before server confirmation, with graceful rollback if the server rejects the action.
- **Optimistic update** — The specific state change applied under an optimistic UI strategy.
- **Rollback** — The reversal of an optimistic update when the server rejects the action, communicated honestly to the user with input preserved.
- **Reduced-motion variant** — A version of an animated component that communicates the same information without spatial motion, activated by the `prefers-reduced-motion` media query.
- **prefers-reduced-motion** — A browser and OS media query that signals the user has requested minimal non-essential motion, typically due to vestibular sensitivity or personal preference.
- **Easing curve** — A mathematical function describing how a transition's rate of change varies over time; determines whether a transition feels snappy, smooth, lazy, or physical.
- **Duration** — The elapsed time of a transition, measured in milliseconds; a primary determinant of whether motion feels instant, quick, standard, or deliberate.
- **Choreography** — The compositional arrangement of multiple transitions to communicate sequence and relationship; which element moves first, which follows, and why.
- **Stagger** — A choreographic technique where elements in a group animate in sequence with a short, consistent offset between each, used to communicate list structure on initial load.
- **Skeleton screen** — A loading state that renders the structural outline of incoming content as placeholder shapes, giving the eye a layout to orient to before real data arrives.
- **Toast** — A brief, auto-dismissing notification surfaced at the edge of the screen, appropriate for results that are not visible in the main content area.
- **Latency** — The delay between a user action and the system's visible response, measured in milliseconds.
- **Perceived performance** — The user's subjective experience of speed, which can differ from actual performance metrics based on how loading states and transitions are managed.
- **Toggle** — A binary control that switches between two states (on/off), typically implemented as a sliding thumb component.
- **Duplicate-action guard** — A mechanism that disables a trigger after it is activated to prevent the user from submitting the same action multiple times while it is in flight.
- **Intent preservation** — The design behavior of retaining user input after a failed action so the user can retry without re-entering information.
- **Decorative motion** — Animation that serves no communicative purpose; present for aesthetic reasons rather than to convey state, sequence, causality, or feedback.
- **Meaningful motion** — Animation that communicates something the user needs to know: that a state changed, that an element has moved in space, that an action succeeded or failed.
- **Restraint** — The deliberate discipline of using motion only where it earns its place by communicating something; the absence of animation is the default, not the exception.
- **Vestibular discomfort** — Physical disorientation or nausea triggered in some users by certain screen motion patterns, particularly parallax, large-scale rotation, or rapid spatial transitions.
- **Redundant channel** — A design principle requiring that important information (feedback, state, error) is communicated through at least two independent channels (e.g., color and text, or motion and label), so no single channel's absence makes the UI inaccessible.
- **Progressive disclosure** — A pattern that reveals complexity incrementally, showing only the information or controls needed at each step rather than presenting everything at once.

---

## Going deeper

**Read:**

- Review the concepts.md ladder for this guide from rung 1 through 10 as a single read. At rung 10 it should feel like a compressed history of every decision the system is resolving — the spec you just wrote is the answer to the questions each earlier rung posed.
- Read your product's existing component library documentation (if any) and note: which components have state completeness (all states specified), which have motion defined, which have reduced-motion variants. The delta between that inventory and what the system prescribes is your migration backlog.

**Practice:**

- Take the one-flow audit template from the artifact section and walk a complete user flow in a product you know well — ideally one you have not built, because unfamiliarity surfaces assumptions. Fill every row. When you find a violation, name the rung, not just the symptom.
- Take a single existing async action in a product you have access to the code for. Replace the ad-hoc implementation with the canonical async action pattern specified in your system spec. Measure: how many lines of state management and animation code were removed? How many edge cases (silent failure, double-submit, missing loading state) were automatically covered by the pattern?
- Write the reduced-motion variant for both canonical patterns in your spec. Verify that every piece of information the animated variant communicates is still communicated in the static variant through text, color, or changed state — no information lives only in motion.

**Bridge to capstone synthesis:**

Rung 10 is a capstone, not a doorway. There is no rung 11 to bridge to. The synthesis it completes is this: every earlier rung named a single dimension of interaction design — feedback, states, affordance, microinteraction anatomy, motion principles, latency, honesty, direct manipulation, restraint. Rung 10 names the dimension in which all of those operate simultaneously and coherently: the product as a whole.

The master skill is not designing one more interaction well. It is designing the conditions under which all interactions — including the ones you have not built yet, by engineers you have not yet met — are good by default. The score does not play the music. The musicians play the music. The score is what makes it one piece.

Interaction design at this level becomes a property of the system, not a property of individual screens. That is the full ladder.
