# Accessibility: Respecting prefers-reduced-motion
> **Motion is a privilege, not a given**: build a reduced-motion branch so every user gets a functional, non-harmful experience.

**Tier:** Advanced  ·  **Lesson handle:** Add a reduced-motion branch to the rung-6 system using `gsap.matchMedia` so users who request reduced motion get an accessible, non-vestibular variant that updates live when the OS setting changes.

---

## Intuition

Imagine you hand someone a beautifully animated brochure, and it vibrates. Not gently — it shakes and spins and zooms in their hands while they try to read it. For most people, that is annoying. For someone with vestibular disorders, migraines, or motion sensitivity, it is genuinely nauseating — sometimes incapacitating for hours afterward.

That is not a metaphor. The CSS `prefers-reduced-motion` media query exists because real people reported real harm from motion on the web. Parallax effects, full-screen spinning loaders, and aggressive zoom transitions have sent people with vestibular disorders to bed. The media query is their way of telling the browser: "I asked my operating system to reduce motion. Please respect that."

The beginner mistake is to treat this as a checkbox: "toggle all animations off when the flag is set." The problem with that approach is that your UI stops communicating. Buttons give no feedback. Page transitions happen with no continuity cue. Form validation is silent. You have replaced a harmful experience with a confusing one.

The right mental model: **reduced motion is a different motion budget, not zero motion**. Your job is to design two experiences — one that uses the full palette, one that achieves the same communication goals with safer, minimal motion. Fades are almost always safe. Instant position changes are fine. What causes harm is large-scale spatial movement, spinning, and fast zooming. Cut those; keep the rest.

Think of it like a film score. A blockbuster gets a full orchestra. A quiet drama gets a piano. The same story is told in both cases — the instrumentation is just calibrated to context.

---

## What's actually happening

### The OS signal

Every major operating system exposes a "reduce motion" or "limit motion" setting in its accessibility panel. When a user enables it, the OS sets a flag that the browser exposes as:

```
(prefers-reduced-motion: reduce)
```

This is a CSS media query, exactly like `(max-width: 768px)`. You can read it in CSS with `@media (prefers-reduced-motion: reduce)` or in JavaScript with `window.matchMedia('(prefers-reduced-motion: reduce)')`.

The complementary value is `no-preference`, which means the user has not expressed a preference (or has explicitly chosen full motion). The spec intentionally avoids a "wants-more-motion" value — absence of preference is not a green light to go wild, just a signal that you have design latitude.

**Important:** the preference can change while the page is open. Users can toggle the setting live in system preferences, and the browser fires a `change` event on the `MediaQueryList` object. Any accessibility solution that only checks the preference at page load will silently break for users who toggle mid-session.

### What the query actually requests

The spec says the user has indicated they prefer "interfaces that remove or replace the types of motion-based animation that trigger discomfort for those with vestibular motion disorders." It is not a request to remove all animation. The W3C guidance identifies the specific types of motion to avoid:

- **Large spatial displacement** — elements that travel a significant distance across the viewport. A paragraph sliding in from 300px off-screen is a candidate. A subtle 4px lift on hover is not.
- **Spinning or rotation** — especially continuous or large-angle rotation.
- **Zooming in or out** — scaling that makes elements feel like they are rushing toward or away from the viewer, particularly at fast speeds or large scale factors.
- **Parallax** — foreground and background elements moving at different speeds relative to scroll. This is one of the most common triggers.
- **Flashing or flickering** — related but distinct; also covered by WCAG success criterion 2.3.1 (Three Flashes or Below Threshold).

Fades, color transitions, very small transforms, and instant layout changes are generally safe and should be preserved. Keeping a fade on a modal entry, for example, is good design — it orients the user to what appeared. Removing it entirely can be disorienting.

### Reading it in JavaScript

```js
const mql = window.matchMedia('(prefers-reduced-motion: reduce)');
console.log(mql.matches); // true if user has requested reduced motion

mql.addEventListener('change', (e) => {
  console.log('preference changed, now:', e.matches);
});
```

This is the raw browser API. GSAP wraps this pattern in `gsap.matchMedia`, which you used in rung 6 for responsive breakpoints. The same mechanism handles motion preferences — in fact, it is the preferred GSAP pattern for exactly this use case.

### How `gsap.matchMedia` works

`gsap.matchMedia` accepts a block of condition strings (standard CSS media query syntax) and callbacks that fire when each condition matches. When a condition no longer matches, GSAP automatically reverts all tweens and kills all ScrollTriggers that were created inside that callback. This is the cleanup-for-free behavior you learned in rung 6.

```js
const mm = gsap.matchMedia();

mm.add(
  {
    reducedMotion: '(prefers-reduced-motion: reduce)',
    fullMotion:    '(prefers-reduced-motion: no-preference)',
  },
  (context) => {
    const { reducedMotion, fullMotion } = context.conditions;

    if (fullMotion) {
      // full animation suite
    }
    if (reducedMotion) {
      // safe, attenuated variant
    }

    return () => {
      // optional cleanup (GSAP already handles tween/ST teardown)
    };
  }
);
```

Because this is a real `matchMedia` listener under the hood, when the user changes their OS setting mid-session, GSAP tears down the currently-active branch and re-runs the callback with the new conditions. Live updates are built in at zero extra cost.

### The vestibular threat model

Vestibular disorders affect a meaningful fraction of the population — estimates from medical literature put vestibular dysfunction at roughly one in three adults at some point in their lives, with a subset experiencing chronic sensitivity. Designers often don't see it because affected users leave rather than complain.

The inner ear's vestibular system cross-references visual motion with physical motion. When large on-screen motion does not correspond to physical movement (because you are sitting still looking at a screen), the mismatch can trigger dizziness, nausea, and migraines. The effect is especially pronounced with:

- Rapid full-screen transitions (slide or zoom) between routes in single-page apps.
- Sticky parallax where different layers move at different rates.
- Continuous looping animation (spinning loaders, rotating backgrounds).
- Large objects accelerating toward or away from the viewer (scale tweens from near-zero to full size on large elements).

Your reduced-motion branch should eliminate all of these categories. The replacement strategy for each:

| Full-motion pattern | Reduced-motion replacement |
|---|---|
| Slide-in hero (translateX 300px) | Fade in (opacity 0 → 1) |
| Scroll-scrubbed parallax | No parallax; elements scroll naturally |
| Continuous spinning loader | Static icon or opacity pulse |
| Route zoom transition | Instant show/hide or fast crossfade |
| Staggered fly-in list | Staggered fade-in (same rhythm, no movement) |
| Scale-up modal | Opacity fade-in; scale stays at 1 |

---

## The workflow (copy this)

**Success criteria:** the rung-6 scroll system has a `gsap.matchMedia` block where `(prefers-reduced-motion: reduce)` delivers a safe, attenuated experience; toggling the OS setting live reflows the experience without a page reload; all ScrollTrigger parallax is disabled in the reduced branch; a baseline fade still runs so users get orientation cues.

1. **Audit your existing animations for vestibular risk.** Go through every tween and ScrollTrigger in your rung-6 system. Flag anything with large `x`/`y` displacement, `scale`, `rotation`, or `scrub`-driven parallax. These need a reduced-motion alternative, not just disabling.

2. **Wrap your animation initialization in `gsap.matchMedia`.** Move your full-motion setup code into the `fullMotion` condition block. Do not change any of it yet.

   ```js
   const mm = gsap.matchMedia();

   mm.add(
     {
       reducedMotion: '(prefers-reduced-motion: reduce)',
       fullMotion:    '(prefers-reduced-motion: no-preference)',
     },
     (context) => {
       const { reducedMotion, fullMotion } = context.conditions;

       if (fullMotion) {
         initFullMotionAnimations();
       }
       if (reducedMotion) {
         initReducedMotionAnimations();
       }
     }
   );
   ```

3. **Write `initReducedMotionAnimations`.** For each flagged animation:
   - Replace spatial movement with a fade. Keep the same duration and easing so rhythm is preserved.
   - Remove all `scrub`-based ScrollTriggers. Replace with `toggleActions` that trigger a simple fade, or remove the ScrollTrigger entirely and let content appear at its natural scroll position.
   - Replace spinning/rotation with a static state.
   - Replace scale animations with opacity-only transitions.
   - Any stagger that was doing fly-ins now does fade-ins with the same stagger timing.

4. **Preserve interactive feedback.** Hover states, button presses, and focus indicators should still animate — just without spatial movement. A subtle background color shift or opacity change on hover is safe and important for usability. Do not make the reduced-motion experience feel dead.

5. **Test the live toggle.** Open browser devtools. In Chrome: open the Rendering panel (More tools → Rendering) and find the "Emulate CSS media feature prefers-reduced-motion" dropdown. Toggle between `no-preference` and `reduce` while the page is live. Verify your `gsap.matchMedia` branches swap without a page reload and without leaving orphaned tweens or stale ScrollTriggers.

6. **Test at the OS level.** Devtools emulation is good for fast iteration, but also test with the actual OS setting. On macOS: System Settings → Accessibility → Display → Reduce Motion. On Windows: Settings → Ease of Access → Display → Show animations in Windows. On iOS: Settings → Accessibility → Motion → Reduce Motion. Toggle it and return to your page; verify the correct branch is running.

7. **Check focus and ARIA.** After reduced-motion animations, elements that are revealed must still be focusable in the correct order. Verify with keyboard-only navigation that no element is trapped in a hidden state or left with `visibility: hidden` or `pointer-events: none` from a tween that was cut short. If you use `autoAlpha` (GSAP's combined `opacity`/`visibility` helper), confirm fully-visible elements end at `autoAlpha: 1`.

8. **Run a real-world vestibular check.** Close your eyes, describe your animations out loud to someone who cannot see the screen. If any description includes the word "flying," "spinning," "rushing," or "sweeping across," that animation needs a reduced-motion alternative regardless of size.

---

## Produce the artifact

Below is a complete, self-contained implementation you can drop into the rung-6 scaffold. It assumes a page with hero text, a staggered card list, and a parallax background — the typical rung-6 system. Adapt selectors to match your markup.

```html
<!-- markup assumed -->
<section class="hero">
  <h1 class="hero__title">Your headline here</h1>
  <p class="hero__sub">Supporting text</p>
</section>

<section class="cards">
  <div class="card">One</div>
  <div class="card">Two</div>
  <div class="card">Three</div>
  <div class="card">Four</div>
</section>

<div class="parallax-bg"></div>
```

```js
import gsap from 'gsap';
import ScrollTrigger from 'gsap/ScrollTrigger';

gsap.registerPlugin(ScrollTrigger);

// ─── shared setup ─────────────────────────────────────────────────────────────
// Set initial hidden state before either branch runs.
// We use autoAlpha (opacity + visibility) so elements don't occupy tab order
// while invisible, but are fully reachable once revealed.
gsap.set('.hero__title, .hero__sub, .card', { autoAlpha: 0 });

// ─── motion branches ──────────────────────────────────────────────────────────
const mm = gsap.matchMedia();

mm.add(
  {
    reducedMotion: '(prefers-reduced-motion: reduce)',
    fullMotion:    '(prefers-reduced-motion: no-preference)',
  },
  (context) => {
    const { reducedMotion, fullMotion } = context.conditions;

    // ── FULL MOTION ──────────────────────────────────────────────────────────
    if (fullMotion) {
      // Hero: title slides up from below and fades in
      gsap.from('.hero__title', {
        y: 60,
        autoAlpha: 0,
        duration: 1,
        ease: 'power3.out',
      });
      gsap.from('.hero__sub', {
        y: 40,
        autoAlpha: 0,
        duration: 0.8,
        ease: 'power3.out',
        delay: 0.2,
      });

      // Cards: staggered fly-in from below on scroll
      gsap.from('.card', {
        y: 80,
        autoAlpha: 0,
        duration: 0.7,
        ease: 'power2.out',
        stagger: 0.12,
        scrollTrigger: {
          trigger: '.cards',
          start: 'top 75%',
          toggleActions: 'play none none none',
        },
      });

      // Parallax background: scrub-driven vertical shift
      gsap.to('.parallax-bg', {
        y: '30%',
        ease: 'none',
        scrollTrigger: {
          trigger: '.parallax-bg',
          start: 'top bottom',
          end: 'bottom top',
          scrub: true,
        },
      });
    }

    // ── REDUCED MOTION ───────────────────────────────────────────────────────
    if (reducedMotion) {
      // Hero: fades in only — no spatial movement
      gsap.to('.hero__title', {
        autoAlpha: 1,
        duration: 0.5,
        ease: 'power1.out',
      });
      gsap.to('.hero__sub', {
        autoAlpha: 1,
        duration: 0.5,
        ease: 'power1.out',
        delay: 0.15,
      });

      // Cards: staggered fade-in — same rhythm, zero movement
      gsap.to('.card', {
        autoAlpha: 1,
        duration: 0.4,
        stagger: 0.1,
        ease: 'power1.out',
        scrollTrigger: {
          trigger: '.cards',
          start: 'top 75%',
          toggleActions: 'play none none none',
          // No scrub — scrub-based motion is a vestibular risk
        },
      });

      // Parallax background: no parallax. Leave it in natural scroll flow.
      // Ensure it is visible (it may have been styled off-screen for the
      // parallax effect; reset it here).
      gsap.set('.parallax-bg', { y: 0, clearProps: 'y' });
    }

    // GSAP automatically reverts all tweens and kills all ScrollTriggers
    // created in this callback when the condition changes. No manual cleanup
    // needed for the animation layer. Add any non-GSAP cleanup in the return:
    return () => {
      // e.g., remove non-GSAP event listeners added inside this block
    };
  }
);

// ─── safe interactive motion (outside matchMedia — always runs) ───────────────
// Hover feedback is safe regardless of preference: it is user-initiated,
// small in scale, and directly coupled to physical input.
// Use CSS for this in most cases; GSAP quickTo is fine for complex hover rigs.
document.querySelectorAll('.card').forEach((card) => {
  const liftTo = gsap.quickTo(card, 'y', { duration: 0.2, ease: 'power2.out' });

  card.addEventListener('mouseenter', () => {
    // Tiny lift is safe; it is not a vestibular trigger
    // But still respect preference for even this:
    const prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
    liftTo(prefersReduced ? 0 : -4);
  });
  card.addEventListener('mouseleave', () => liftTo(0));
});
```

### What this demonstrates

- `gsap.matchMedia` with named conditions — `reducedMotion` and `fullMotion` — so the logic reads as intent rather than boolean flags.
- The full-motion branch uses large `y` displacement and scrub-driven parallax (both vestibular risks).
- The reduced-motion branch uses only `autoAlpha` fades with the same stagger rhythm — same communication, zero spatial movement.
- The parallax `scrub` ScrollTrigger is absent from the reduced branch entirely.
- Interactive hover still exists in the reduced branch but is clamped to zero movement.
- Initial state is set once with `gsap.set` before the `matchMedia` block, so neither branch has to worry about elements flashing visible.

---

## Pitfalls

### Pitfall 1: Checking the preference once at load and never again

```js
// BAD — misses live OS toggle
if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
  // reduced setup
} else {
  // full setup
}
```

**Fix:** use `gsap.matchMedia`. It wraps a live `MediaQueryList` listener. When the OS setting changes, GSAP tears down the stale branch and activates the new one automatically.

### Pitfall 2: Removing all animation in the reduced branch

```js
// BAD — UI goes silent; users lose all feedback
if (reducedMotion) {
  // ... nothing
}
```

**Fix:** design a minimal variant. Fade-in reveals still orient the user. Stagger timing still communicates list structure. Color and opacity changes on interaction still confirm input received. Removing everything makes the page feel broken.

### Pitfall 3: Leaving elements hidden after an animation that got cut

If you set `autoAlpha: 0` as the initial state and then the user switches to reduced-motion mid-page-load, the full-motion tween that was going to reveal the element gets killed — but the element stays invisible.

**Fix:** in your reduced-motion branch, always explicitly animate to `autoAlpha: 1` (or the target visible state), even if the duration is short. Do not assume anything is already visible.

### Pitfall 4: Putting hover effects inside `matchMedia` when they should be always-on

If you put your hover `quickTo` inside the `matchMedia` callback, it gets torn down every time the preference changes. Users who toggle back to full motion lose their hover rig until the next scroll event re-fires.

**Fix:** hover effects that are safe in both modes (very small transforms, color changes) go outside `matchMedia`. Inside the hover handler, read `.matchMedia(...).matches` inline to clamp the magnitude.

### Pitfall 5: Paralaxing with CSS `transform` outside GSAP's awareness

Some teams run parallax through vanilla CSS `@keyframes` or `transform` set by scroll event listeners outside GSAP. These are invisible to `gsap.matchMedia` teardown.

**Fix:** centralize all motion inside `gsap.matchMedia` callbacks, or add your own `change` listener to the `MediaQueryList` and manually kill/restart non-GSAP motion.

### Pitfall 6: Scrub-driven animations in the reduced branch

```js
// BAD in reduced branch
scrollTrigger: {
  scrub: true, // continuous motion coupled to scroll is a vestibular risk
}
```

Even with a small `y` value, a `scrub: true` animation moves every time the user scrolls — which is exactly the uncoupled visual motion that triggers vestibular symptoms. Replace with `toggleActions` (one-shot at entry) or remove the ScrollTrigger entirely.

**Fix:** in the reduced branch, `scrub` is banned. Use `toggleActions: 'play none none none'` or no ScrollTrigger at all.

### Pitfall 7: Forgetting `clearProps` on properties that were reset

When the full-motion branch runs first and sets `y: '30%'` on the parallax background, then the user switches to reduced-motion, GSAP reverts the tween — but the element may have its inline `transform` partially applied or cleared differently depending on timing. Using `gsap.set('.parallax-bg', { y: 0, clearProps: 'y' })` in the reduced branch ensures the property is cleanly reset.

### Pitfall 8: Assuming `no-preference` means "wants maximum motion"

`no-preference` means the user has not expressed a preference — not that they want aggressive animation. Users on mobile data, in bright sunlight, with attention difficulties, or simply with aesthetic taste may not have enabled OS reduce-motion but still experience fatigue from excessive animation. Use `no-preference` as design latitude, not a mandate for spectacle.

### Pitfall 9: Trapping keyboard focus inside an animated overlay

If a modal or drawer animates open, keyboard focus must move to the opened element — and tab order must not escape to behind-the-modal content. This is a WCAG requirement independent of motion preferences. Common GSAP mistake: `autoAlpha: 0` hides elements visually and removes them from tab order (because `visibility: hidden` is set), which is correct — but if your reveal tween is delayed or staggered, focus may try to enter the element before GSAP has set `visibility: visible`. Fix by setting `autoAlpha: 1` immediately in the reduced branch (short or zero duration), and managing focus programmatically with `element.focus()` in the tween's `onComplete`.

---

## Terms used

**`prefers-reduced-motion`**
A CSS media feature that reflects the user's operating-system preference for reduced interface motion. Its values are `reduce` (user has requested less motion) and `no-preference` (user has expressed no preference).

**vestibular disorder**
A class of inner-ear and neurological conditions that affect balance and spatial orientation. Visual motion that does not correspond to physical movement can provoke dizziness, nausea, and migraines in affected individuals.

**`gsap.matchMedia()`**
A GSAP utility that registers animation setup callbacks against CSS media query conditions. When a condition becomes active, the callback runs; when it becomes inactive, GSAP automatically reverts all tweens and kills all ScrollTriggers created inside that callback.

**conditions object**
The first argument to `mm.add()` when using the named-condition form — a plain object mapping human-readable names to CSS media query strings. GSAP resolves these and passes a `context.conditions` object with boolean values into the callback.

**`autoAlpha`**
A GSAP-specific pseudo-property that combines `opacity` and `visibility`. When `autoAlpha` reaches `0`, GSAP sets `visibility: hidden` (removing the element from tab order and screen reader flow). When it rises above `0`, `visibility` is restored to `visible`. This is the preferred way to reveal/hide elements in accessible animations.

**`clearProps`**
A GSAP utility (used in `gsap.set` or as a tween property) that removes inline styles set by GSAP, restoring the element to its CSS-defined state. Critical when switching branches to avoid stale transform values.

**`toggleActions`**
A ScrollTrigger property that fires a named animation action (play, pause, resume, reverse, restart, reset, complete, none) when the scroll position crosses each of the four trigger checkpoints (onEnter, onLeave, onEnterBack, onLeaveBack). Unlike `scrub`, it fires discrete one-shot actions rather than continuously mapping animation progress to scroll position.

**scrub**
A ScrollTrigger mode that directly couples animation progress to scroll position, creating a continuous visual motion response to scrolling. A vestibular risk in the reduced-motion context; replaced with `toggleActions` in the reduced branch.

**`MediaQueryList`**
The browser API object returned by `window.matchMedia()`. It exposes `.matches` (current state) and a `change` event that fires when the matched state changes. `gsap.matchMedia` is built on top of this API.

**WCAG (Web Content Accessibility Guidelines)**
The international standard for web accessibility, published by the W3C. Relevant here: success criterion 2.3.3 (Animation from Interactions) in WCAG 2.1 Level AAA, which states that motion animation triggered by interaction can be disabled unless it is essential to the functionality.

---

## Going deeper

**Verify current WCAG criterion numbers and levels in the official W3C documentation** — the spec evolves and success criteria can move between levels. As of this writing, animation from interactions is covered at AAA, but browser vendors and accessibility advocates have argued for promoting it; check the current spec before citing compliance in production work.

**Study the intersection of ARIA live regions and animation.** When content updates dynamically (a counter incrementing, a notification appearing), you often want both a visual tween and an ARIA `aria-live` region announcement. Coordinating the two — so the screen reader announces after the animation completes, not while the element is invisible — requires careful use of `onComplete` callbacks and `aria-atomic`.

**Explore the `forced-colors` media query** as the next accessibility frontier in CSS. It is analogous to `prefers-reduced-motion` for users who run high-contrast or system-color modes (common in low vision and photosensitivity contexts). GSAP color animations should be audited against forced-colors mode just as spatial animations are audited against reduced-motion.

**The bridge to rung 9:** now that your animation system is scoped, cleanly torn down, and accessible, you are ready to extend it with the specialized plugin layer. Rung 9 introduces Flip (layout-state animation), MotionPath (curved trajectory), and Draggable — each a plugin that slots into the same GSAP core model you have been building on, and each carrying licensing considerations worth verifying against current GSAP documentation before shipping.
