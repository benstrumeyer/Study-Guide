# Interaction Design & Microinteractions — Making an Interface Feel Alive — Dictionary

Every term used across the ten-rung ladder, defined in plain English and ordered roughly alphabetically so you can look something up mid-lesson without losing your place.

---

- **Acceleration profile**: The shape of a motion's speed change over time — whether it starts fast and slows, starts slow and speeds up, or stays constant. Choosing the right profile is what makes motion feel physical rather than mechanical.

- **Acknowledgment**: The first, fastest layer of feedback — the interface's immediate signal that it registered your action before any result is available. A button darkening on tap is acknowledgment; the saved file appearing in the list is a result.

- **Actual performance**: The measurable, clock-time duration of an operation — how long a network request or computation genuinely takes. Distinct from perceived performance, which is how long the user feels it took.

- **Affordance**: The real capability an object or element has — what it can actually do. A slider affords sliding; a link affords navigation. The concept originates with psychologist James Gibson and was applied to design by Don Norman.

- **Anticipation**: One of the twelve principles of animation — a preparatory movement that signals what is about to happen, giving the viewer a moment to track the main action. A button slightly compressing before a panel expands uses anticipation.

- **Background (non-blocking) feedback**: Feedback for an operation that runs silently while the user continues working, surfacing only when it finishes or fails. A sync icon spinning in a toolbar corner while the user types is non-blocking; a full-screen modal is blocking.

- **Choreography**: The deliberate coordination of multiple elements moving at the same time — deciding which moves first, which follows, and how much they overlap. Good choreography makes a complex transition legible; poor choreography produces chaos.

- **Color-only feedback**: A state communicated exclusively through color, with no other redundant channel (label, icon, pattern, or text). Color-only feedback fails for users with color-vision deficiencies and violates accessible design principles.

- **Confirm-first action**: A pattern where the interface asks for explicit confirmation before executing a destructive or irreversible operation. Confirm-first is safe but slow; optimistic UI is the opposite tradeoff.

- **Continuous input**: Input that produces a stream of values as the interaction unfolds — dragging, pinching, rotating. The interface must update in real time to reflect the current value, not just when the gesture ends.

- **Convention (platform/product)**: A shared mental model — a pattern used consistently enough that users expect it without explanation. Conventions reduce learning cost; violating them forces users to re-learn.

- **Cursor change**: A visual cue in pointer-based interfaces where the cursor shape shifts to advertise what action is available — a hand for links, a resize arrow at an edge, a text beam over editable copy. One of the most reliable low-cost signifiers.

- **Dead click**: A user action that produces no perceptible response. Dead clicks break the feedback loop and immediately signal that something is wrong or that the interface didn't receive the input.

- **Dead interface**: An interface that feels unresponsive because acknowledgment, state changes, or motion are missing or too slow. Users confronted with a dead interface lose trust and resort to repeated clicking.

- **Decorative motion**: Animation added for aesthetic appeal rather than to communicate state, hierarchy, or causality. Decorative motion is the first thing to cut when auditing for restraint or accessibility.

- **Default behavior (shared components)**: The out-of-the-box interaction behavior a component exhibits when dropped into any context — the baseline every product instance inherits. Codifying good defaults in a shared component library is how an interaction system scales.

- **Delay-before-spinner**: A deliberate short pause (typically 100–300 ms) before showing a loading indicator. Flashing a spinner for a sub-200 ms operation feels glitchy; waiting briefly before showing it avoids the flash for fast responses.

- **Design token**: A named, platform-agnostic variable for a single design decision — a color, a spacing value, a duration. Tokens are the atoms that make a design system consistent and changeable from one place.

- **Determinate progress**: A progress indicator that shows how much of an operation is complete — a bar that fills, a percentage counter. Requires knowing total work ahead of time.

- **Direct manipulation**: An interaction style where users act on objects on screen as if they were physical — dragging, stretching, rotating — rather than issuing commands through menus or fields. The element under the finger responds immediately and continuously.

- **Disabled state**: A state signaling that an element exists but is not currently actionable. Disabled elements are typically desaturated or low-contrast; they should not receive focus or keyboard interaction.

- **Discrete input**: Input that produces a single, committed value when the gesture ends — a tap, a click, pressing Enter. Contrast with continuous input.

- **Doubt-loop**: The anxious mental cycle a user enters when they are unsure whether their action registered — did it save? did it send? — because feedback was absent or unclear. Eliminating doubt-loops is the core purpose of acknowledgment.

- **Drag**: A continuous gesture where the user presses, holds, and moves a pointer or finger to reposition, resize, or rearrange an element. The element should follow the input in real time and snap or drop on release.

- **Drift**: The gradual, unplanned divergence of interaction behavior across different parts of a product — some buttons animate, some don't; some spinners appear immediately, some after a delay. Drift is the symptom of an absent or unenforced interaction system.

- **Duplicate-action guard**: A mechanism that prevents a user from triggering the same operation twice in quick succession — disabling a submit button after the first tap, or de-bouncing a network call. Guards against accidental double submissions.

- **Ease-in**: An easing curve that starts slow and accelerates toward the end. Appropriate for exits and elements leaving the screen — mirrors how a physical object builds speed as it moves away.

- **Ease-in-out**: An easing curve that starts slow, peaks in the middle, and slows again at the end. Produces smooth, balanced motion for elements traversing the screen rather than entering or exiting.

- **Ease-out**: An easing curve that starts fast and decelerates to rest. Appropriate for entrances and elements arriving on screen — mirrors how a physical object slows as it lands.

- **Easing**: The technique of varying a motion's speed over time rather than keeping it constant. Easing makes transitions feel physical and intentional instead of robotic.

- **Easing curve**: A graphical representation (typically a Bézier curve on a time-vs-value graph) that defines exactly how speed changes through a motion. The curve is the precise specification a developer implements.

- **Elevation**: The visual treatment — typically shadow depth and blur — that communicates a component's position in the z-axis stack. Consistent elevation signals which elements are overlaid on others and how far they float above the surface.

- **Empty state**: The state of a container or list when it holds no data yet. Empty states are high-leverage onboarding moments; a blank void is a design failure.

- **Error state**: A state communicating that something went wrong and action may be required. Error states must be specific, visible, and actionable — not just red borders.

- **Fallback (input)**: An alternative interaction method provided when the primary one is unavailable — a visible button for a gesture, a keyboard shortcut for a touch action. Fallbacks ensure no user is locked out.

- **False affordance**: A visual cue that implies an element can be acted upon when it cannot. Underlined non-link text is a false affordance; it triggers the learned expectation of a link but delivers nothing.

- **Feedback**: The interface's response to user actions — any perceptible change confirming the system received and acted on input. Without feedback the interface cannot be learned or trusted.

- **Focus state**: The state indicating which element currently holds keyboard focus, typically a visible ring or outline. Focus states are mandatory for keyboard and assistive-technology navigation and are frequently omitted by accident.

- **Follow-through**: One of the twelve principles of animation — the continuation of secondary elements slightly past the main action, then settling. A panel's content appearing a beat after the panel itself opens uses follow-through.

- **Gesture**: A physical movement a user makes on a touch or pointer device that maps to an interface action. Gestures replace explicit controls but require discoverability strategies because they are invisible by default.

- **Gesture conflict**: A situation where two interactions compete for the same gesture — for example, a horizontal swipe used both to navigate between tabs and to dismiss a card. Conflicts must be resolved through direction locks, thresholds, or redesign.

- **Gesture discoverability**: How easily a user learns that a gesture exists. Because gestures are invisible, discoverability relies on onboarding cues, affordance hints, and matching conventions users already know from the platform.

- **Happy path**: The flow through an interaction where everything succeeds as expected — no errors, no latency surprises, no edge cases. Designing only the happy path is the most common cause of fragile-feeling interfaces.

- **Hidden affordance**: A real capability an element has that is completely unadvertised — discoverable only by accident or documentation. Swipe-to-delete on a list row is hidden until a signifier (a hint animation, an onboarding tooltip) reveals it.

- **Hover state**: The visual change an element shows when a pointer is positioned over it without pressing. Hover states signal interactivity on pointer devices; they do not exist on touch-only surfaces.

- **Idempotency (interaction layer)**: The property of an action that can be safely triggered more than once without changing the outcome beyond the first call. An idempotent submit means a retry after a failed network request will not create a duplicate record.

- **Indeterminate progress**: A progress indicator that shows activity without quantifying how much remains — a spinning ring or animated bar. Used when total work is unknown.

- **Intent preservation (retry)**: Saving what the user was trying to do at the moment of failure so it can be retried without requiring them to re-enter their input. A queued outbox in an email client is intent preservation.

- **Interaction audit**: A systematic review of every interactive element in a product to check that states, motion, feedback, and accessibility are consistent and complete. Audits expose drift before it compounds.

- **Interaction pattern**: A reusable solution to a recurring interaction problem — a pattern for form validation feedback, a pattern for pull-to-refresh, a pattern for optimistic list updates. Patterns become the vocabulary of an interaction system.

- **Interaction system**: The complete, coherent set of rules, tokens, patterns, and defaults that govern how a product responds to user input across every surface. An interaction system makes good behavior automatic rather than case-by-case.

- **Latency**: The delay between a user action and the interface's response. Latency up to ~100 ms feels instantaneous; beyond ~1 second users need visible feedback that something is happening.

- **Linear easing**: Motion that proceeds at a constant speed with no acceleration or deceleration. Linear easing looks mechanical and artificial for most UI transitions because nothing in the physical world moves this way.

- **Loading state**: A state communicating that an element or page is waiting for data or processing to complete. The appropriate loading treatment — spinner, skeleton, progress bar — depends on duration and predictability.

- **Long loop**: In microinteraction anatomy, a loop that governs what happens after multiple or repeated cycles of a microinteraction — for example, what changes after a user has toggled an item off three times in a row. Long loops handle escalation and fatigue.

- **Loops and modes**: The fourth component of microinteraction anatomy. Loops define how long an interaction runs and what happens when it repeats; modes alter the rules of the interaction based on accumulated history or user settings.

- **Manual trigger**: A microinteraction initiated by a direct user action — tapping a button, submitting a form. Contrast with a system trigger, which fires automatically.

- **Meaningful motion**: Animation that carries information — communicating what changed, how elements relate spatially, or what the system is doing. Meaningful motion earns its performance cost; decorative motion does not.

- **Microinteraction**: A contained, single-purpose moment of interaction — a like button animating, a form field showing inline validation, a toggle switching state. Microinteractions are the granular units from which the overall feel of an interface is built.

- **Mode**: A condition in which the rules of an interface change — edit mode, selection mode, drawing mode. Modes are powerful but dangerous; users frequently forget they are in one.

- **Momentum (inertia)**: The continued motion of a scrollable or draggable element after the user releases, decelerating gradually as if friction were slowing it. Momentum makes touch scrolling feel physical and controllable.

- **Motion as communication**: The principle that animation in a UI should always serve a communicative purpose — showing origin, destination, hierarchy, or causality — rather than existing purely for decoration.

- **Motion language**: The shared vocabulary of motion across a product: which easing curves mean what, which durations apply to which sizes of change, which elements animate in which way. A consistent motion language makes transitions feel designed rather than random.

- **Motion token**: A named design token for a motion value — a duration (e.g., `duration-fast: 150ms`) or an easing curve (e.g., `easing-entrance: cubic-bezier(0, 0, 0.2, 1)`). Motion tokens are the mechanism for enforcing a consistent motion language.

- **Motion-only feedback**: A state communicated solely through animation, with no label, icon, or color change. Motion-only feedback fails for users with vestibular sensitivities and for those who have reduced motion enabled.

- **Norman door**: A door whose design communicates the wrong action — a flat plate on a door that pulls, or a handle on one that pushes. The term, coined after Don Norman, is the canonical example of a false affordance at architectural scale.

- **Optimistic UI**: A pattern where the interface immediately reflects the expected outcome of a user action without waiting for server confirmation. The UI "assumes success" and rolls back only if the server reports failure.

- **Optimistic update**: The specific state change an optimistic UI applies before server confirmation — adding a new item to a list, marking a message sent, showing a like count incremented.

- **Parallax**: A scrolling effect where elements at different depths move at different speeds, creating an illusion of three-dimensional depth. Parallax is almost always decorative and is a common vestibular trigger.

- **Perceived affordance**: What a user believes an element can do based on its appearance, regardless of its actual capability. Perceived affordance may be accurate (a realistic button looks pressable) or mistaken (a box with text that looks like a button but isn't one).

- **Perceived performance**: How fast an operation feels to the user, which can differ substantially from its actual duration. Good loading feedback, skeleton screens, and instant acknowledgment all improve perceived performance without changing the clock time.

- **Pinch**: A two-finger gesture where fingers move toward or away from each other, typically used to zoom in or out. Pinch is a continuous gesture; the element should scale in real time with finger distance.

- **Pressed (active) state**: The visual state an element shows at the moment of being activated — the instant a button is held down or a tap registers. Pressed states provide the tactile-substitute acknowledgment that the action fired.

- **prefers-reduced-motion**: A CSS media query and OS-level user preference that signals the user has requested less motion — typically due to vestibular sensitivity, epilepsy risk, or personal preference. Honoring it is a functional accessibility requirement, not a stylistic choice.

- **Progressive disclosure**: A pattern that surfaces information or controls only when the user needs them, hiding complexity until it is relevant. It keeps interfaces clean while preserving depth for advanced use.

- **Pull-to-refresh**: A touch gesture — dragging a list downward past its top boundary — that triggers a data refresh. A classic example of a hidden affordance that became a platform convention through widespread adoption.

- **Reconciliation**: The process of resolving the difference between an optimistic UI state (what the UI shows) and the authoritative server state (what actually happened). When they match, nothing changes; when they differ, a rollback occurs.

- **Reduced-motion variant**: The version of an animation or transition designed for users who have requested reduced motion — typically a simple opacity fade, an instant cut, or no animation at all, preserving the state change without the movement.

- **Redundant channel**: Communicating the same information through more than one perceptible channel simultaneously — color and label, icon and text, motion and sound. Redundant channels ensure feedback reaches users regardless of ability or context.

- **Restraint**: The design discipline of including only the motion, feedback, and detail that serves the user — and removing everything that serves only aesthetics or developer enthusiasm. Restraint is the master skill that prevents interaction design from becoming noise.

- **Result**: The second layer of feedback — the meaningful outcome that follows acknowledgment, such as the saved record appearing or the error message rendering. Results confirm that the system not only received the action but completed it.

- **Rollback**: The process of reverting an optimistic UI update when the server reports that the action failed. A well-designed rollback reverts the state, explains what went wrong, and preserves the user's intent for retry.

- **rubber-banding**: The elastic resistance and snap-back a scrollable element shows when pushed past its boundary — the list stretches slightly, then springs back. Rubber-banding signals the boundary exists and communicates that no more content lies beyond it.

- **Rules (microinteraction)**: The second component of microinteraction anatomy — the logic that determines what happens after a trigger fires. Rules encode all the conditions: what changes, what is prevented, what is allowed.

- **Selected state**: The state indicating that an element has been chosen and is part of an active selection — a checkbox checked, a chip highlighted in a filter row, a row in a table highlighted. Selected states must be visually distinct from hover and focus.

- **Sequencing**: Deciding the order in which multiple elements animate — which leads, which follows, and whether any overlap. Sequencing is a subset of choreography focused on the timeline rather than the spatial coordination.

- **Shared-element transition**: A transition in which an element appears to physically travel from one screen to the next — a thumbnail expanding into a full image, a card growing into a detail view. Shared-element transitions communicate spatial continuity.

- **Silent failure**: An error that occurs without any visible feedback to the user — the form submit fails, the data is lost, but the UI shows nothing. Silent failures destroy trust and are one of the most damaging interaction defects.

- **Signifier**: A perceptible cue that communicates what action is available — an underline, a shadow, a label, a chevron. Signifiers are what the user sees; affordances are what the element can actually do.

- **Skeleton screen**: A low-fidelity placeholder that mirrors the layout of the content about to appear, shown while data loads. Skeletons reduce perceived load time by giving the eye a structure to anticipate rather than a blank void.

- **Snapping**: The behavior where a dragged or scrolled element locks to a defined position when released near it — a carousel snapping to full-card boundaries, a panel snapping open or closed. Snapping enforces valid states and feels satisfying when tuned correctly.

- **Spring (motion)**: A physics-based easing model where motion is governed by simulated spring stiffness, mass, and damping rather than a fixed duration. Springs produce naturally overshooting, settling motion that feels alive.

- **Staging**: One of the twelve principles of animation — presenting one idea at a time and directing the viewer's attention clearly. In UI, staging means not animating everything at once.

- **Stagger**: A choreography technique where elements in a group animate sequentially with a small delay between each, rather than all at once. Stagger makes large groups of elements readable as they appear.

- **State machine (UI)**: A formal model of a component's possible states and the transitions between them. Modeling UI as a state machine surfaces missing states and prevents impossible combinations before they become bugs.

- **Success state**: A state communicating that an action completed successfully — a green checkmark after a form submit, a toast confirming a file saved. Success states close the feedback loop.

- **Swipe**: A fast, directional continuous gesture — typically horizontal or vertical — that maps to navigation, dismissal, or reveal actions. Swipe is a platform convention in mobile but remains a hidden affordance until signaled.

- **System trigger**: A microinteraction fired automatically by the system without direct user initiation — a notification arriving, a sync completing, an error state becoming active.

- **Time-perception thresholds**: The rough benchmarks at which users perceive delays differently: ~100 ms feels instantaneous, ~1 second is the limit of uninterrupted flow, ~10 seconds is the limit of sustained attention. These thresholds inform which loading feedback pattern to apply.

- **Toast**: A transient, non-blocking notification that surfaces briefly to confirm an action or report a background result, then dismisses itself. Toasts are appropriate for low-urgency results; they fail for errors that require action.

- **Toggle**: A control that switches between exactly two mutually exclusive states — on/off, enabled/disabled. The visual design of a toggle must make the current state unambiguous without relying on motion alone.

- **Touch target**: The interactive area of a UI element as registered by the input system — which may be larger than the visible element. Minimum touch target sizes (commonly 44×44 pt on mobile) exist to reduce mis-taps.

- **Transition (state)**: The movement from one UI state to another — from loading to loaded, from default to error. A state transition can be instant (a cut) or animated (a fade, a slide); the choice should match the weight and meaning of the change.

- **Trigger**: The first component of microinteraction anatomy — the event that starts the interaction. Triggers are either manual (user-initiated) or system-initiated.

- **Twelve principles of animation**: A set of animation guidelines originally articulated by Disney animators that describe how motion can feel physically believable and emotionally expressive. Relevant principles for UI include anticipation, follow-through, staging, and ease in/out.

- **Vestibular discomfort**: Physical symptoms — dizziness, nausea, disorientation — triggered in some users by certain motion patterns on screen, particularly parallax, large-scale translations, and rapid zooming. Motion that causes vestibular discomfort is a health issue, not merely a preference.

- **Vestibular trigger**: A specific motion characteristic known to provoke vestibular discomfort: large objects moving across most of the screen, elements moving in directions that conflict, zoom or rotation effects, or auto-playing motion the user cannot stop.
