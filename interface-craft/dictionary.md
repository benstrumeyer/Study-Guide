# Interface Craft — Motion, Micro-interactions & the Details That Make Software Feel Right: Dictionary

Plain-English definitions for the terms used across this ladder — the vocabulary of easing curves, spring physics, and the CSS/Motion mechanics that turn code into feel.

**@keyframes** — CSS mechanism for a self-running animation defined as a timeline of states; used for motion that plays on its own, like a pulse or spinner, as opposed to motion triggered by a state change.

**AnimatePresence** — A Motion component that keeps an element in the tree just long enough to animate its exit, solving React's underlying inability to animate a component as it unmounts.

**choreography** — The overall design of how multiple motions relate in time and space; the discipline that separates a crafted micro-interaction from an assembled one.

**compositor** — The final stage of the browser's rendering pipeline, where pre-painted layers are stacked, often on the GPU. Animating transform/opacity stays entirely on the compositor and skips the expensive layout and paint stages.

**contained gesture** — A gesture whose effect stays legible and reversible, so the user always feels where they are and can back out — a core principle of trustworthy direct manipulation.

**cubic-bezier()** — A CSS easing function defined by four numbers that shape an animation's acceleration curve. Learning to read those numbers lets you author custom curves and predict how they'll feel.

**damping** — The spring parameter for friction/resistance. Low damping overshoots and bounces before settling; high damping glides straight in with no oscillation.

**duration** — How long an animation takes. It's the easy half of a motion decision — easing is the expressive half — and most UI motion is shorter than beginners expect.

**ease-in** — An easing shape that starts slow and accelerates toward the end; generally reserved for elements exiting the screen.

**ease-in-out** — An easing shape that starts slow, speeds up, then slows again before stopping; suited to motion that starts and ends in place, like a toggle or a menu opening and closing.

**ease-out** — An easing shape that starts fast and decelerates to a stop; generally used for elements entering the screen, since it feels quick and welcoming.

**easing** — The velocity curve of an animation: how it distributes its time between start and end (slow-then-fast, fast-then-slow, or both). This is where most of the felt quality of motion lives, independent of duration.

**FLIP** — First, Last, Invert, Play: the technique behind automatic layout animation. The browser records an element's starting position, lets it jump to its new position, then animates backward from an inverted transform so the jump reads as a smooth move.

**gesture-following** — Motion that tracks the user's finger or cursor 1:1 during a gesture (direct manipulation), making the interface feel physically connected to the user rather than merely reactive to it.

**inferring intent** — Designing motion that reads more than the raw event — using a drag's direction and velocity to predict what the user means and leaning the interface that way before the gesture finishes.

**interface craft** — The design-engineer's hands-on discipline of making software feel right through motion, micro-interactions, and obsessive detail. It is implementation-grounded and taste-driven, distinct from abstract design theory (see interaction-design, its theory companion).

**interruptibility** — The ability of an animation to redirect gracefully from its current position and velocity when re-triggered mid-flight, instead of snapping to a new start or restarting from scratch.

**jank** — Visible stutter caused by dropped frames, usually because an animation forces the browser to redo layout or paint work within its roughly 16ms per-frame budget instead of staying on the compositor.

**keyframes** — See @keyframes.

**layout animation** — Motion's automatic animation of an element's position or size change (implemented via the FLIP technique) whenever its layout shifts for any reason, without the developer manually computing start/end coordinates.

**linear** — Constant-velocity easing with no acceleration or deceleration. It reads as dead and robotic for UI because nothing physical moves at constant speed; reserved for continuous loops like spinners.

**mass** — The spring parameter for how heavy the animated object feels. More mass makes the motion more sluggish; less mass makes it feel light and quick to respond.

**motion language** — The documented set of principles and tokens defining what a product's motion should feel like and when to use which preset — what makes a hundred separate animations feel like they came from one mind.

**Motion (library)** — The production React animation library formerly called Framer Motion, now published as the npm package `motion` and imported from `motion/react`. Provides variants, AnimatePresence, layout animation, and gesture/drag handling. Verify exact API signatures against current Motion docs, as the API is version-sensitive.

**motion tokens** — A small named vocabulary of durations, easings, and spring presets (e.g. a "fast" token, a "bouncy" spring) that every component in a product draws from, so motion stays consistent without relying on memory.

**opacity** — A CSS property that, like transform, animates cheaply on the compositor. One of the two default-safe properties (alongside transform) that great, jank-free motion is built from.

**orchestration** — Coordinating the timing of multiple animating elements so they move as a considered sequence rather than a simultaneous, mechanical pop.

**prefers-reduced-motion** — A CSS/system-level media query signaling that a user wants reduced movement, typically for motion sickness or distraction reasons. Honored by removing large sweeping movement while usually keeping feedback and state-change animation intact, rather than killing motion entirely.

**shared-layout animation** — A layout animation that makes an element appear to morph smoothly from one place or shape in the UI to another, as in the iOS Dynamic Island expanding or a card growing into a detail view.

**spring** — Physics-based motion that pulls an element toward its target the way a real spring would, defined by stiffness, damping, and mass rather than a fixed duration. It settles when the physics say so, and absorbs interruptions gracefully because it's a continuous simulation, not a scripted timeline.

**stagger** — Offsetting the start time of each element's animation in a group by a few tens of milliseconds, so the group enters as an elegant cascade instead of appearing all at once.

**stiffness** — The spring parameter for how strongly the element is pulled toward its target. Higher stiffness produces faster, snappier motion; lower stiffness produces a gentler pull.

**taste** — A trained sensitivity to what feels right, built by looking hard at excellent work. Not innate — the perceptual foundation every other craft decision in this guide rests on.

**transform** — A CSS property (translate, scale, rotate) that can be animated entirely on the compositor without triggering layout or paint. One of the two GPU-friendly properties, alongside opacity, that great UI motion is built from.

**transition** — CSS mechanism that animates a property automatically when it changes due to a state change (e.g. hover to active). The state-driven counterpart to @keyframes' self-running animation.

**tween** — Duration-based animation that scripts a fixed journey from A to B along an easing curve. Precise and repeatable, but restarts jarringly if interrupted mid-flight, unlike a spring.

**variants** — Named animation states in Motion that let a parent element choreograph its children by name, so a whole group (like a menu and its items) can animate as one coordinated gesture.

**velocity handoff** — The polish move where a dragged element's finger/cursor velocity is handed to a spring the instant the user releases, so there's no discontinuity between "you're moving it" and "it's settling."

**will-change** — A CSS hint telling the browser that an element is about to animate, so it can prepare a compositor layer in advance. Powerful but not free — applied narrowly to elements about to move and removed once the animation finishes.
