# AT ecosystem & Dialog primitive

> The web is used by people with motor, visual, and cognitive differences through a wide family of assistive technologies — not just screen readers — and a `<Dialog>` primitive that is accessible by construction is the clearest proof that you understand all of them.

## Intuition

Most engineers have heard of screen readers. But accessibility is really about one universal question: **"Can every user operate every interactive thing?"** Different users answer that with completely different tools:

- Someone with severe motor impairment uses **switch control** — a single physical button (or sip-and-puff tube) that scans through focusable elements one at a time. They cannot move a pointer at all.
- Someone with a repetitive strain injury uses **voice control** (Dragon NaturallySpeaking, macOS Voice Control) — they speak the name or number of what they want to click. If an element has no accessible name, it's invisible to voice.
- Someone with low vision uses **magnification software** (ZoomText, OS 10x zoom) — they see a small viewport window over a magnified view. If your UI hides focus rings or moves content around, they lose their place constantly.
- Screen readers synthesise the **accessibility tree** as speech or braille output — role, name, state, live regions.

All four groups depend on exactly the same underlying infrastructure: the **accessibility tree** the browser computes from your DOM and ARIA. Get the tree right and all four tools work. The `<Dialog>` primitive is where all the requirements converge.

## What's actually happening

The browser maintains two parallel trees: the DOM and the **accessibility tree** (AX tree). The AX tree is what AT queries — it contains roles (`dialog`, `button`, `combobox`…), computed accessible names, and state (`aria-expanded`, `aria-checked`, etc.).

A correctly built dialog must satisfy **six structural requirements**:

1. **`role="dialog"` + `aria-modal="true"`** — tells AT this is a modal surface. AT implementations use `aria-modal` to hide the content behind the dialog from the virtual cursor, preventing the screen reader or voice control from "leaking out" through the backdrop.
2. **`aria-labelledby`** — points to the heading inside the dialog. The AT announces the dialog's title when it opens, so the user immediately knows what they are in.
3. **`aria-describedby`** — points to supplemental description text. Read by screen readers on focus, and also available to voice control as context.
4. **Focus trap (Tab / Shift+Tab)** — keyboard and switch users navigate with Tab. Without a trap, Tab leaves the dialog and lands on the blurred content behind the backdrop — which is invisible to sighted users but fully reachable by AT. The trap must cycle (last → first and first → last).
5. **Escape closes** — the universal dismiss gesture. Both keyboard users and switch users who've set up an Escape action expect this. Omitting it strands users inside the dialog.
6. **Return focus on close** — when the dialog closes, focus must go back to the element that opened it. If focus drops to `<body>`, keyboard and switch users have to navigate from the top of the page to find their place.

**Switch control** works by the OS or AT scanning through focusable elements in DOM order at a timed interval (or on demand). The user presses their switch when their desired element is highlighted. This means: (a) *everything* that needs to be reachable must be `focusable`; (b) `tabindex="-1"` correctly removes items from scan order; and (c) focus trap behaviour must work identically — the scanner must not escape the dialog.

**Voice control** assigns numbers to all elements that have a computable accessible name. An element without a name (e.g., an icon-only button with no `aria-label`) gets no number and cannot be targeted by voice. This is why `aria-label="Close dialog"` on the × button is load-bearing, not optional.

## Walkthrough

The demo has two panels: an **AT mode selector** on the left and the **demo stage** on the right.

### AT mode selector

Choose one of four modes to simulate the constraints of that user:

- **Mouse / Touch** — baseline. Click "Open Dialog" to open the dialog. Nothing special is visualised; this establishes the baseline to compare against.
- **Keyboard navigation** — Tab through the page. Press Enter on "Open Dialog". Inside the dialog Tab cycles between the close button, Secondary, and Confirm. Press Shift+Tab to go backwards. Every Tab wrap is logged. Press Escape to close.
- **Switch control** — Press `Space` to advance the scan position (simulating the AT scanner moving to the next focusable element). The currently-scanned element lights up in amber. Press `Enter` to activate it. The AT event log shows each scan advance so you can count the steps needed to reach each target. Notice that inside the dialog the scan cannot escape — the focus trap catches it.
- **Voice control** — Every interactive element on screen shows a blue numbered badge (or a red `!` badge if the element has no accessible name). You would speak "click 1" to activate the trigger button, or "click X" for elements inside the dialog. The close button shows a number because it has `aria-label="Close dialog"` — if you removed that label the badge would become `!` and voice control could not target it.

### The Dialog primitive

Clicking "Open Dialog" (or activating it via keyboard/switch/voice) opens the dialog overlay. Inside the dialog you'll see:

- A checklist of all six a11y requirements, each with the exact ARIA attribute or behaviour that satisfies it.
- A close (×) button, a Secondary button, and a Confirm button — enough targets to exercise Tab cycling.

Every close path — clicking ×, clicking Secondary, clicking Confirm, pressing Escape, clicking the backdrop — returns focus to the trigger button. This is logged in the AT event log at the bottom.

### AT event log

Every semantically meaningful event is logged: dialog open/close, focus-trap wraps, scan position changes. This surfaces what AT users experience even when nothing visually dramatic happens.

## Tools

- **React (`useState`, `useEffect`, `useRef`, `useCallback`)** — drives the dialog's open/close state, focus management lifecycle, and event handler registration. Use `useRef` to hold the pre-dialog focus target for restoration; use `useEffect` to fire focus imperatively after the DOM paints.
- **`framer-motion` (`AnimatePresence`, `motion.div`)** — animates dialog entrance and exit. Note: animations must respect `prefers-reduced-motion`; in production add `useReducedMotion()` and skip or shorten animations.
- **ARIA attributes (`role`, `aria-modal`, `aria-labelledby`, `aria-describedby`, `aria-label`)** — the accessibility tree contract. These are not visual; they are the API your AT consumes.
- **`document.querySelector` / `focusable` selector pattern** — the standard technique for finding all tabbable children inside a focus trap. In production use a library like `focus-trap-react` or `@radix-ui/react-dialog` which implement this correctly across edge cases (hidden elements, `inert`, shadow DOM).
- **Chrome DevTools → Accessibility panel** (Elements tab → Accessibility sub-panel) — inspect the AX tree for any element. Verify the computed name, role, and state. Use this whenever you are unsure whether ARIA is wired correctly.
- **axe DevTools browser extension** — automated WCAG 2.1 AA audit in one click. Catches missing labels, invalid ARIA, insufficient contrast, and focus-order problems. Run it on every new component before shipping.
- **macOS VoiceOver (`⌘F5`)** — navigate with VO+arrow keys; open a dialog and verify the title is announced, that VO+Tab stays trapped inside, and that Escape closes and restores focus. The quickest screen-reader smoke test on a Mac.
- **Dragon NaturallySpeaking / macOS Voice Control** — enable macOS Voice Control (System Settings → Accessibility) and say "show numbers" to see the voice-control overlay on any page. Any button showing `?` instead of a number is broken for voice users.
- **Switch Control (macOS / iOS)** — enable in System Settings → Accessibility → Switch Control. Scan through your UI with the keyboard switch and confirm the dialog trap holds.
- **Chrome DevTools → Performance panel** — record a profile while opening the dialog. Verify the focus-management code does not cause layout thrash (reading `offsetTop` then writing style in a loop).
- **NVDA (Windows, free)** — the most widely used screen reader. Open Firefox + NVDA and navigate the dialog; verify form mode activates inside inputs and browse mode is suppressed by `aria-modal`.
