# ScrollTrigger: Tying Motion to the Scrollbar
> **Scroll as timeline**: connect any GSAP animation to the scrollbar so motion lives where the reader is, not just when the page loads.

**Tier:** Intermediate  ·  **Lesson handle:** Build a section that pins while a timeline scrubs to the scroll position, with markers on during development, and correctly identify start/end relative to viewport and element.

---

## Intuition

Imagine a film projector where the reel advances not because of a motor, but because you push it forward by hand. You control exactly how far through the scene you are. Scroll fast and the film jumps. Scroll slow and it creeps. Stop scrolling and the film freezes mid-frame. That is a scrubbed ScrollTrigger.

The other mode is simpler: a tripwire. You walk across it, the alarm fires, and it does not matter whether you crossed it quickly or slowly. A toggleActions ScrollTrigger is a tripwire — scroll past a threshold and a pre-built animation plays, at its own speed, on its own clock.

Both modes are scroll-driven. But they answer different questions:

- **toggleActions**: "Did the reader reach this section?" — plays a looping hero animation, fades in a card, bounces an icon.
- **scrub**: "How far through this section is the reader?" — parallax depth, a progress bar that advances as you scroll, a product rotating as you scroll through its feature list.

ScrollTrigger is a plugin — it ships separately from the GSAP core and must be registered before you use it. Once registered, it intercepts the scroll event and maps a range of the document (defined by start and end) to animation progress (0 to 1). Everything else — pinning, callbacks, batching — is built on top of that mapping.

---

## What's actually happening

### Plugin registration

GSAP plugins extend the core without bloating it. They are not auto-imported; you must call `gsap.registerPlugin(ScrollTrigger)` once before any ScrollTrigger instance is created. Skipping this step produces a silent failure: the tween runs immediately on page load as if no scroll connection existed. Registration is idempotent — calling it multiple times is harmless.

```js
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);
```

If you are loading from a CDN rather than npm, both scripts must be present on the page before your code runs:

```html
<script src="https://cdn.jsdelivr.net/npm/gsap/dist/gsap.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap/dist/ScrollTrigger.min.js"></script>
```

### The trigger, start, and end model

Every ScrollTrigger describes a range of scroll distance. Three properties define that range:

- **`trigger`** — a DOM element (or selector string) that anchors the calculation. The trigger is the element whose position on the page defines where your animation region lives.
- **`start`** — a string describing when the trigger region begins, expressed as `"[trigger-edge] [viewport-edge]"`.
- **`end`** — the same format, describing when the region ends.

The string syntax is two space-separated words: first, a position on the trigger element; second, a position on the viewport. "top center" means "when the top edge of the trigger aligns with the center of the viewport." "bottom 80%" means "when the bottom of the trigger hits 80% down from the top of the viewport."

Valid keywords for either slot: `top`, `center`, `bottom`. You can also use pixel values (`"+=300"`) or percentages relative to the viewport (`"80%"`).

```js
ScrollTrigger.create({
  trigger: ".section",
  start: "top center",   // top of .section meets center of viewport
  end: "bottom center",  // bottom of .section meets center of viewport
});
```

Visualize it like two rulers sliding past each other. One ruler is the page; the other is the viewport window. `start` is the tick mark where the animation region opens; `end` is where it closes.

```mermaid
flowchart TD
  Q{"Should progress follow<br/>scroll position, or play<br/>at its own pace once triggered?"}
  Q -->|"own pace, once triggered"| TA["toggleActions<br/>(play / pause / resume / reverse<br/>at each threshold)"]
  Q -->|"progress = scroll position"| SC["scrub<br/>(playhead tracks the scrollbar)"]
  TA --> TAEX["hero reveal, card fade-in, icon bounce"]
  SC --> SCEX["parallax depth, progress bar, scroll-scrubbed rotation"]
```
*Choosing between `toggleActions` and `scrub` for a given ScrollTrigger — the two modes are mutually exclusive.*

### toggleActions

When you are not scrubbing, `toggleActions` tells ScrollTrigger what to do at four discrete moments: entering forward, leaving forward (scrolling past the end), entering backward (scrolling back in), and leaving backward (scrolling back past the start).

```
toggleActions: "onEnter onLeave onEnterBack onLeaveBack"
```

Each slot accepts one of: `"play"`, `"pause"`, `"resume"`, `"reset"`, `"restart"`, `"complete"`, `"reverse"`, or `"none"`.

The default is `"play none none none"` — play once when you enter, do nothing else. Common alternatives:

```js
toggleActions: "play none none reverse"
// plays forward on enter, reverses when you scroll back past the start

toggleActions: "play pause resume none"
// plays on enter, pauses if you scroll past the end before it finishes,
// resumes if you come back to the region

toggleActions: "restart none none reset"
// restarts from the beginning every time you enter
```

### scrub

`scrub: true` replaces the four-action model with continuous mapping. The animation's progress is tied directly to how far the scroll position sits between `start` and `end`. Scroll to 50% through the region — the tween is at 50% completion.

`scrub: true` snaps immediately. `scrub: 0.5` adds a small lag — the playhead "catches up" to the scroll position over 0.5 seconds — which gives a smoother, more cinematic feel. Larger values create more lag.

```js
gsap.to(".panel", {
  x: 500,
  scrollTrigger: {
    trigger: ".panel",
    start: "top top",
    end: "+=800",        // 800px of scroll distance
    scrub: 1,            // 1-second lag
  }
});
```

When `scrub` is active, `toggleActions` is ignored. The two systems are mutually exclusive — scrub is the authority.

### Pinning

`pin: true` tells ScrollTrigger to freeze the trigger element (or a specified element via `pin: ".some-element"`) in place while the scroll region is active. The page continues to scroll — but the pinned element stays on screen. ScrollTrigger automatically adds padding to the page to compensate for the length of the pin so subsequent content does not jump.

Pinning is how you build "sticky feature sections" — a section that stays in the viewport while text or panels scroll past it, or while a scrubbed timeline plays out. It is one of the most-used ScrollTrigger features on marketing sites.

```js
ScrollTrigger.create({
  trigger: ".feature-section",
  start: "top top",
  end: "+=2000",    // the section stays pinned for 2000px of scroll
  pin: true,
  scrub: 1,
});
```

### markers

During development, `markers: true` draws colored lines directly on the page showing exactly where `start` and `end` are, both on the scroller (viewport edges) and on the document (trigger edges). This turns what would be hours of "why does it start too early?" debugging into a five-second visual diagnosis.

```js
scrollTrigger: {
  trigger: ".box",
  start: "top 80%",
  end: "bottom 20%",
  markers: true,   // remove before shipping
}
```

The markers label themselves — "scroller-start", "scroller-end", "start", "end" — so you can see at a glance which edge is which. Remove `markers` before production; leaving it in is a common source of embarrassing shipped bugs.

### Callbacks

ScrollTrigger fires callbacks at the same four moments as toggleActions:

```js
scrollTrigger: {
  trigger: ".section",
  onEnter: () => console.log("entered forward"),
  onLeave: () => console.log("left forward"),
  onEnterBack: () => console.log("entered backward"),
  onLeaveBack: () => console.log("left backward"),
  onUpdate: (self) => console.log("progress:", self.progress),
}
```

`onUpdate` fires continuously while the scroll position is inside the region — useful for driving non-GSAP side effects (updating a counter, sending analytics, driving a canvas draw). `self.progress` is a 0-to-1 value.

### ScrollTrigger.refresh()

ScrollTrigger calculates all positions at page load. If the DOM changes after load (images finish loading, accordions open, content lazy-loads), the cached positions become wrong. `ScrollTrigger.refresh()` recalculates everything. It is also called automatically on window resize, with a small debounce. You will revisit the full resize and lifecycle story in L06.

---

## The workflow (copy this)

1. **Register the plugin** — one call, at the top of your JS file, before any other GSAP code.

2. **Build your animation without ScrollTrigger first** — write the tween or timeline and verify it looks correct. Then add `scrollTrigger` to it. This isolates whether a visual bug is in the animation or in the trigger configuration.

3. **Turn on markers** — set `markers: true` immediately. Do not guess where the trigger fires; look at it.

4. **Tune start and end** — adjust the two-word strings while watching the markers move on the page. The markers make the feedback loop instant.

5. **Choose toggleActions or scrub** — ask the question: "Is this animation playing at its own pace, or is the scroll position the clock?" Pick one.

6. **Add pin if needed** — if the element should stay on screen while the scroll region is active, add `pin: true`. Check that the compensating padding did not push downstream content unexpectedly.

7. **Remove markers before committing** — search the codebase for `markers: true` before shipping.

8. **Call ScrollTrigger.refresh() after any dynamic DOM change** — if content loads asynchronously after the initial render, refresh positions.

---

## Produce the artifact

Build a "product feature" section that pins to the viewport while a three-panel timeline scrubs through the scroll. The reader scrolls through 2400px of distance while the section stays in place and three features animate in sequentially.

### HTML skeleton

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>ScrollTrigger Pinned Scrub</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      font-family: system-ui, sans-serif;
      background: #0a0a0f;
      color: #f0f0f5;
    }

    /* Spacer sections so there's content above and below */
    .spacer {
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 2rem;
      opacity: 0.4;
    }

    /* The section that will be pinned */
    .feature-section {
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
      background: #12121a;
      overflow: hidden;
    }

    .feature-section__track {
      display: flex;
      gap: 4rem;
      padding: 0 4rem;
    }

    /* Individual feature panels */
    .feature-panel {
      width: 300px;
      padding: 2rem;
      border-radius: 1rem;
      background: #1e1e2e;
      border: 1px solid #2a2a3e;
      opacity: 0;
      transform: translateY(60px);
    }

    .feature-panel__icon {
      font-size: 2.5rem;
      margin-bottom: 1rem;
    }

    .feature-panel__title {
      font-size: 1.25rem;
      font-weight: 600;
      margin-bottom: 0.5rem;
      color: #a78bfa;
    }

    .feature-panel__body {
      font-size: 0.9rem;
      line-height: 1.6;
      opacity: 0.7;
    }

    /* Progress indicator */
    .progress-bar {
      position: absolute;
      bottom: 2rem;
      left: 50%;
      transform: translateX(-50%);
      width: 200px;
      height: 4px;
      background: #2a2a3e;
      border-radius: 2px;
      overflow: hidden;
    }

    .progress-bar__fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #a78bfa, #60a5fa);
      border-radius: 2px;
    }
  </style>
</head>
<body>

  <div class="spacer">Scroll down to begin</div>

  <!-- This section will pin and scrub -->
  <section class="feature-section" id="features">
    <div class="feature-section__track">
      <div class="feature-panel" id="panel-1">
        <div class="feature-panel__icon">⚡</div>
        <h3 class="feature-panel__title">Blazing Fast</h3>
        <p class="feature-panel__body">
          Hardware-accelerated rendering keeps every frame buttery smooth,
          even on complex scenes with dozens of animated elements.
        </p>
      </div>

      <div class="feature-panel" id="panel-2">
        <div class="feature-panel__icon">🎛️</div>
        <h3 class="feature-panel__title">Fully Controllable</h3>
        <p class="feature-panel__body">
          Pause, seek, reverse, and time-scale any animation. Your timeline
          is a first-class object, not a fire-and-forget side effect.
        </p>
      </div>

      <div class="feature-panel" id="panel-3">
        <div class="feature-panel__icon">♿</div>
        <h3 class="feature-panel__title">Accessible by Default</h3>
        <p class="feature-panel__body">
          Built-in prefers-reduced-motion support means nobody is left
          behind. Motion is an enhancement, not a requirement.
        </p>
      </div>
    </div>

    <div class="progress-bar">
      <div class="progress-bar__fill" id="progress-fill"></div>
    </div>
  </section>

  <div class="spacer">You made it through the feature section</div>

  <!-- GSAP from CDN — swap for npm imports in a real project -->
  <script src="https://cdn.jsdelivr.net/npm/gsap/dist/gsap.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/gsap/dist/ScrollTrigger.min.js"></script>
  <script src="./main.js"></script>
</body>
</html>
```

### JavaScript — main.js

```js
// Step 1: Register the plugin. Always first.
gsap.registerPlugin(ScrollTrigger);

// Step 2: Build the timeline WITHOUT scrollTrigger to verify the motion.
// Three panels animate in with a 0.2-second stagger, from 60px below,
// fading from opacity 0 to 1.
const featureTimeline = gsap.timeline({ paused: true });

featureTimeline
  .to("#panel-1", {
    opacity: 1,
    y: 0,
    duration: 1,
    ease: "power2.out",
  })
  .to("#panel-2", {
    opacity: 1,
    y: 0,
    duration: 1,
    ease: "power2.out",
  }, "-=0.6")            // overlap with panel-1 by 0.6s — position parameter from L03
  .to("#panel-3", {
    opacity: 1,
    y: 0,
    duration: 1,
    ease: "power2.out",
  }, "-=0.6");

// Step 3: Wire it to ScrollTrigger.
// The section pins to the top of the viewport.
// The scroll region spans 2400px — enough room to scrub through
// all three panels.
ScrollTrigger.create({
  trigger: "#features",           // anchor: the feature section itself
  start: "top top",               // when top of section hits top of viewport
  end: "+=2400",                  // 2400px of scroll distance
  pin: true,                      // keep #features in place while scrolling
  scrub: 1,                       // tie timeline progress to scroll (1s lag)
  animation: featureTimeline,     // the timeline to drive
  markers: true,                  // REMOVE BEFORE SHIPPING

  // Drive the progress bar as a side effect
  onUpdate: (self) => {
    document.getElementById("progress-fill").style.width =
      (self.progress * 100) + "%";
  },
});
```

### What to observe

After opening this in a browser:

1. Scroll down from the top spacer. Watch the ScrollTrigger markers appear: two green lines (the viewport top/bottom where your start fires) and two red/orange lines (on the document, where the trigger element edges are).
2. When the top of `#features` meets the top of the viewport, the section freezes in place. Your scroll thumb keeps moving but the section does not scroll away.
3. As you scroll through the 2400px window, the three panels fade and rise in sequence. The progress bar fills left to right.
4. Scroll back up: the animation reverses because scrub works in both directions.
5. When you scroll past the end marker, the section unpins and the "You made it through" spacer comes into view.

Try these experiments before moving on:

- Change `start: "top top"` to `start: "top center"` and note how the markers shift and when the pin engages.
- Change `scrub: 1` to `scrub: true` — notice the motion feels more mechanical, snapping immediately rather than catching up.
- Remove `pin: true` — the section scrolls away while the animation tries to play in the empty space it left. This is the classic mistake; see Pitfalls below.
- Change `end: "+=2400"` to `end: "+=800"` — now the panels rush through in a very short scroll distance, then the section unpins quickly.

---

## Pitfalls

### Forgetting to register the plugin

**Symptom:** The animation plays immediately on page load, completely ignoring scroll position. No errors in the console.

**Cause:** Without `gsap.registerPlugin(ScrollTrigger)`, the `scrollTrigger` key in your vars object is silently ignored. GSAP does not know what ScrollTrigger is.

**Fix:** Call `gsap.registerPlugin(ScrollTrigger)` once, at the top of your entry file, before any other GSAP code. If you are using a bundler with tree-shaking, import ScrollTrigger explicitly — it will not be included automatically just because it is installed.

---

### Using scrub and toggleActions together

**Symptom:** You set both `scrub: 1` and `toggleActions: "play none none reverse"`. The toggleActions appear to have no effect.

**Cause:** These two systems are mutually exclusive. When `scrub` is active, ScrollTrigger is the playhead driver. toggleActions would tell the animation to "play" — but play means nothing when the progress is already being overridden by scroll position.

**Fix:** Choose one. If you want the animation to play at its own pace when triggered, use `toggleActions` and do not set `scrub`. If you want the scroll position to drive progress, use `scrub` and remove `toggleActions`.

---

### Pinning without enough end distance

**Symptom:** The section pins, but the animation barely has time to play before the pin releases and the section scrolls away.

**Cause:** The `end` value (or the distance between `start` and `end`) is too short. If your timeline is 2 seconds and the scroll region is only 400px, a fast scroller blows through all three panels in an instant.

**Fix:** Use `end: "+=<large number>"` to give the reader enough scroll room to experience the animation at a comfortable pace. A rough heuristic: budget around 600–900px of scroll distance per second of animation you want the reader to "feel." Adjust by watching real users.

---

### Leaving markers in production

**Symptom:** QA or a client screenshots the page and the colored marker lines are visible.

**Cause:** `markers: true` was left in the code.

**Fix:** Treat markers like `console.log` — useful locally, always removed before a commit. Search your codebase for `markers: true` before shipping. Some teams add a lint rule that flags it.

---

### start/end strings backwards or relative to the wrong element

**Symptom:** The animation fires at the wrong scroll position — either too early (before the element is in view) or too late (after you have scrolled well past it).

**Cause:** The two-word syntax is `"[trigger-edge] [viewport-edge]"`. Reversing them — writing `"center top"` when you meant `"top center"` — means "when the center of the trigger hits the top of the viewport," which is a completely different scroll position.

**Fix:** Read the string out loud. "top center" = "top of the trigger, center of the viewport." Then check the markers — they show you exactly which positions you described. Adjust the words until the markers land where you expect.

---

### Animating layout properties instead of transforms in a scrubbed animation

**Symptom:** The scrubbed animation feels janky or stutters, especially on mid-range devices.

**Cause:** Scrubbing calls `gsap.set()` on every scroll event. If you are animating `left`, `top`, `width`, or `height`, each update triggers a layout recalculation. At 60 events per second this causes continuous reflow.

**Fix:** Animate `x`, `y`, `scaleX`, `scaleY`, and `opacity` — properties that map to CSS transforms and compositor layers. GSAP translates `x` to `translateX` automatically. L07 covers this in depth; start building the habit now.

---

### Content jumping when a pin engages or releases

**Symptom:** When the section pins, the content below it jumps up by the section's height. Or when it unpins, content below jumps down.

**Cause:** ScrollTrigger adds compensating padding to push content down when an element is taken out of flow for pinning. If your layout has `overflow: hidden` on a parent, or if you are using a custom scroller, the padding may not apply correctly.

**Fix:** Check that no ancestor of the pinned element has `overflow: hidden`. If you are using a custom smooth-scroll library (Lenis, Locomotive, etc.), you must configure ScrollTrigger to use that library as the scroller — see the ScrollTrigger documentation for the `scroller` option. L06 covers this integration pattern.

---

### Not calling ScrollTrigger.refresh() after dynamic content loads

**Symptom:** Everything looks correct on a fast connection, but on a slow connection (or with lazy-loaded images) the trigger fires at the wrong position.

**Cause:** ScrollTrigger calculates page positions at initialization. If images load after that calculation, the page gets taller and all cached positions are stale.

**Fix:** Call `ScrollTrigger.refresh()` after dynamic content settles. For images, a reliable pattern is listening for all images to load before initializing ScrollTrigger, or calling refresh inside an image `onload` handler. L06 covers the full refresh lifecycle.

---

## Terms used

**Plugin registration** — `gsap.registerPlugin(ScrollTrigger)`, the one-time call that makes GSAP aware of a plugin before use. Without it, plugin-specific vars keys are silently ignored.

**trigger** — the DOM element whose position anchors the scroll region's start and end calculations.

**start / end** — two-word strings of the form `"[trigger-edge] [viewport-edge]"` that define the open and close boundaries of the scroll region. Example: `"top center"` means "top of the trigger meets center of the viewport."

**toggleActions** — a space-separated string of four action keywords describing what to do when the scroll position crosses the start or end boundary in either direction. Format: `"onEnter onLeave onEnterBack onLeaveBack"`.

**scrub** — a boolean or number that ties the animation's playhead directly to scroll progress within the region. `scrub: true` snaps immediately; `scrub: N` adds N seconds of lag for a catch-up effect.

**pin** — a ScrollTrigger option that freezes the trigger element (or another specified element) in the viewport while the scroll region is active. ScrollTrigger automatically compensates for the removed flow space by adding padding.

**markers** — a development-only option (`markers: true`) that draws labeled lines on the page showing the exact scroll positions where start and end fire. Invaluable for debugging; must be removed before production.

**onEnter / onLeave / onEnterBack / onLeaveBack** — callback functions fired when the scroll position crosses the start or end of the region in either direction.

**onUpdate** — a callback fired continuously while scroll position is inside the region, receiving the ScrollTrigger instance as an argument. `self.progress` is a 0-to-1 value representing how far through the region the scroll position is.

**ScrollTrigger.refresh()** — recalculates all ScrollTrigger positions. Call after any DOM change that affects page height (dynamic content, images loading, accordions opening).

**compensating padding** — layout space ScrollTrigger automatically adds to the page when pinning an element, ensuring downstream content does not jump up to fill the pinned element's gap.

**scrubbed animation** — an animation whose progress is driven by scroll position rather than time. The playhead is at exactly the percentage of scroll distance through the trigger region.

**play-on-enter animation** — an animation that plays at its own pace (driven by GSAP's internal clock) when a scroll threshold is crossed, using toggleActions rather than scrub.

---

## Going deeper

You have built one scroll-driven section that works on your machine, at your screen size, with your browser. The next lesson — L06: Responsive, Resilient ScrollTrigger Systems — tears that apart in a productive way. A single ScrollTrigger breaks in predictable ways: resize the window and positions are stale, load the page on a phone and the animation fires too early, navigate away in a React app and event listeners accumulate. L06 gives you the three tools that fix all of these at once: `matchMedia` for scoping animations to breakpoints, the full `refresh` lifecycle for keeping positions accurate, and `gsap.context` for teardown so your animations do not outlive the components that created them. Everything you built here will still work; L06 just makes it work everywhere and for everyone.

Before moving on, study:

- The ScrollTrigger documentation's "demos" section — the GSAP team maintains a large library of working examples that cover every combination of pin, scrub, and callback. Reading code that works is faster than debugging code that does not.
- The "start/end string" reference page in the GSAP docs — it shows a visual diagram of every edge keyword and how they map to the page and viewport. Bookmark it; you will return to it every time you build a new trigger.
- The GSAP forums' "ScrollTrigger FAQ" thread — it is long, but the first ten questions cover 80% of issues every intermediate user hits. The compensating-padding jump and the custom-scroller integration are both answered there with working CodePen links.

Verify current plugin licensing status before using ScrollTrigger in a commercial project. At the time of writing, ScrollTrigger is free for most uses, but bonus plugins (SplitText, MorphSVG, etc.) require a Club GreenSock membership or a commercial license. The GSAP licensing page is authoritative; the landscape changes and training data goes stale.
