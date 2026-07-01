# Focus management & ARIA

> Keyboard users and screen-reader users navigate your UI through focus and announcements — if you mismanage either, they're locked out entirely, no matter how good the visual design looks.

## Intuition

Think of focus like a spotlight on a stage. When you open a curtain (a modal), the spotlight must jump to the new scene immediately — it can't linger on props behind the curtain. While the scene plays, the spotlight is **trapped**: actors only accept direction within that scene. When the curtain closes, the spotlight snaps back to exactly the spot it left — the seat the director was last pointing at.

Screen readers add a narrator who reads whatever the spotlight lands on. But for status updates that happen *off to the side* — "your file saved", "3 new messages" — the narrator needs a **live region**: a designated corner of the stage that the narrator is always watching, even when the spotlight is somewhere else.

## What's actually happening

**Focus trap** — When a modal opens, keyboard users pressing `Tab` must stay inside the dialog. The browser doesn't enforce this automatically. You query all focusable descendants (buttons, inputs, links, anything with `tabindex ≥ 0`), then intercept `Tab` and `Shift+Tab` to cycle within that set. When `Tab` reaches the last item, it wraps to the first; `Shift+Tab` on the first wraps to the last.

**Return focus** — The element that triggered the modal (your "Open modal" button) must regain focus when the dialog closes. Store a ref to it before opening; call `.focus()` after the dialog unmounts. Without this, keyboard users are dropped at the top of the document and have to re-navigate to where they were.

**Escape** — The WAI-ARIA pattern for dialogs mandates `Escape` to close. Listen on `document` while the modal is mounted; close and return focus on that key.

**ARIA dialog semantics** — The `<div>` wrapping the dialog needs:
- `role="dialog"` — tells assistive technology this is a modal dialog widget.
- `aria-modal="true"` — tells modern screen readers to hide background content (so users aren't confused by content they can hear but can't interact with).
- `aria-labelledby="<id>"` — points to the dialog's heading so SRs announce "Subscribe to updates, dialog" when focus moves in.

**Live regions** — An `aria-live` region is a DOM node the screen reader watches passively. When its text changes, the SR announces the new content without moving focus. Two politeness levels:
- `aria-live="polite"` — wait until the user pauses, then announce. Use for non-critical updates (save confirmations, data load completions).
- `aria-live="assertive"` — interrupt immediately. Use sparingly — only for errors or genuinely urgent alerts.
- `aria-atomic="true"` — when any part changes, read the whole region (not just the diff). Critical for short status messages.

The timing trick: set the region's content to `""` first, then set the real text after a small delay (≈ 100 ms). Some SRs ignore a mutation that happens immediately after the element appears; the reset-then-set pattern reliably triggers the announcement.

## Walkthrough

The PoC has two independent sections.

**Focus trap section** — Click "Open modal". The dialog appears with `role="dialog" aria-modal="true"` and `aria-labelledby` pointing to its `<h2>`. Focus moves automatically to the first focusable element inside (the email input). Press `Tab` repeatedly — focus cycles through the email input, Subscribe, Cancel, and the ✕ close button, then wraps back to the email input. It never reaches the "Open modal" button behind the backdrop. Press `Esc` (or Cancel, or ✕) — the dialog closes and focus returns to the "Open modal" button. The three attribute callout cards explain what each ARIA attribute contributes.

**Live-region announcer section** — Type a message, choose a politeness level (`polite` waits for a gap in speech; `assertive` interrupts), choose a visual variant (info/success/warning), and click Announce. Two hidden `<div>`s with `aria-live="polite"` and `aria-live="assertive"` sit in the DOM at all times (they have the `sr-only` class — visually hidden but present). Clicking Announce writes the message to the appropriate region after a short reset delay, triggering the SR. The announcement log below shows the last six announcements, newest first, with the politeness label. The four ARIA attribute cards at the bottom explain each attribute's meaning. If you have VoiceOver (macOS: `Cmd+F5`) or NVDA active, you'll hear the announcements without any focus change.

Edge cases handled: Escape is cleaned up when the modal closes (no stale listener). Return focus uses `requestAnimationFrame` so the button is focusable again before `.focus()` is called. The live-region timeout is cleared on re-announce to prevent overlapping writes.

## Tools

- **`useFocusTrap` (custom hook)** — the hook in this PoC: queries `FOCUSABLE` selectors on mount, intercepts Tab/Shift+Tab, and cleans up on unmount. Use this pattern (or a library like `focus-trap-react`) in every modal, drawer, or popover.
- **`aria-live` / `aria-atomic`** — native browser attributes; no library needed. Set on a visually hidden element that's always in the DOM. Use `polite` for status, `assertive` for errors.
- **WAI-ARIA Authoring Practices Guide (APG)** — [aria-at.w3.org](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) — the authoritative keyboard and ARIA patterns for every widget, including the dialog pattern used here.
- **VoiceOver (macOS / iOS)** — built-in SR, `Cmd+F5` to toggle. Use when testing macOS/iOS support or verifying live-region announcements; open the VoiceOver Utility to see the accessibility tree live.
- **NVDA (Windows, free)** — the most-used Windows screen reader. Test with Chrome + NVDA as the real-world baseline for Windows SR behavior.
- **Chrome DevTools → Accessibility panel** — inspect any element's computed role, name, description, and full accessibility tree. Open DevTools → Elements → Accessibility tab. Use whenever an ARIA attribute doesn't seem to work.
- **axe DevTools browser extension** — automated a11y audit; flags missing labels, invalid ARIA usage, insufficient contrast. Use as a first pass before manual SR testing; a passing axe score is necessary but not sufficient.
- **Chrome DevTools → Sources → Event Listeners** — inspect which keydown listeners are attached to `document`. Use when focus-management bugs appear and you need to see if Escape or Tab intercepts are wired correctly.
- **`focus-trap-react` / `@radix-ui/react-dialog`** — production libraries that implement the full APG dialog pattern (including inert polyfill for background content). Prefer them over a hand-rolled trap in production; use this PoC's implementation to understand what they do under the hood.
