# Design-system architecture

> The gap between "a component library" and "a design system" is a token layer: a single source of truth that every primitive reads from, so changing a theme is one assignment, not a search-and-replace across ten files.

## Intuition

Think of a music streaming app that supports both a light mode and a "concert dark" skin. Every button, every input, every badge needs to change color — but you don't want to hunt through every component. So you write the colors down once in a **token dictionary** (a plain object or CSS custom property file), and every component reads from it. Swap the dictionary, everything updates.

That dictionary is the token layer. The components that use it are **primitives**. The screens that compose primitives are **patterns** (or apps). This three-layer stack — **tokens → primitives → patterns** — is what "design-system architecture" means.

## What's actually happening

A design system has three distinct layers, each with a single job:

**1. Token layer** — a framework-agnostic object (or CSS custom properties file, or JSON) that names every raw value: colors by intent (`brand.500`, `danger.700`), spacing steps, border radii, font sizes, shadows. No component logic lives here. Because it's plain data, it's portable: the same object can be fed to a web app, converted to Swift `UIColor`, or exported as Android XML.

**2. Primitive layer** — the smallest useful, a11y-correct UI units: `Button`, `TextInput`, `Badge`. Each primitive has one job and exposes a tight, composable API (variant, size, intent). Critically, primitives **never hardcode a value** — they read every color and spacing unit from the token layer via a context hook. This is what makes them themable without forking.

**3. Pattern layer** — full product screens that compose primitives. A signup form is a pattern. A notification feed is a pattern. Patterns are where product logic lives; they don't reach into tokens directly.

**Accessibility is baked in at the primitive layer.** `TextInput` links its label via `useId`, marks itself `aria-invalid` when an error exists, and exposes `aria-describedby` pointing to the error message. `Button` accepts `aria-label` and manages focus outline via the browser default. The pattern layer inherits all of this for free.

**Theming works through React Context.** A `ThemeCtx.Provider` wraps the whole tree and provides the resolved token set. Each primitive calls `useTokens()` — a two-line custom hook — to get the current values. When the mode flips from `'dark'` to `'light'`, React re-renders every consumer with the new token object. No prop-drilling. No CSS class toggling (though CSS custom properties would also work and are more performant for large trees).

## Walkthrough

The demo is organized in four zones.

**Theme toggle** — the button at the top switches between light and dark modes. The swap is immediate and applies to both apps simultaneously, because both read from the same Context value.

**Token explorer** — below the toggle, a grid of color swatches shows the resolved token values for the active theme. Each swatch is the actual background color the primitive will use — so you can see the before/after of a theme switch in the raw values, not just the end result.

**App A — Signup form** uses all three primitives:
- `TextInput` (name + email) — renders a label, input, and inline error message as an accessible unit. The error state (`aria-invalid`, `role="alert"`) is part of the primitive, not the form.
- `Button` (primary + ghost variants) — the "Sign up" button is disabled until both fields are valid; the "Clear" button uses the ghost variant to signal secondary action.
- `Badge` in the subtitle shows which primitives are in use.
- On successful submit, an animated success state appears via `AnimatePresence`. The "Start over" link resets all state.

**App B — Notification feed** uses the same Button and Badge primitives in a completely different composition:
- Four preset buttons add notifications of different intents (success / danger / info / neutral). The feed animates items in on the right and out on the left with `AnimatePresence`.
- Each notification row is a Badge (intent) + text + dismiss Button, assembled in the pattern layer with no new primitives required.
- The feed `div` carries `role="log"` and `aria-live="polite"` so screen readers announce new items automatically — a11y at the pattern layer using browser semantics, not custom ARIA magic.

The key observation: both apps feel visually coherent even though they never share application-level code. They share only the three primitives, and the primitives share only the token layer.

## Tools

- **React `createContext` / `useContext`** — distributes the resolved token set to every primitive without props; use it whenever multiple components at different tree depths need the same configuration value.
- **`useId`** — generates a stable, unique ID for label/input/error association; essential for accessible forms; use it instead of hand-generating IDs that may collide in server-rendered HTML.
- **Framer Motion (`AnimatePresence`, `motion.div`)** — handles enter/exit animations for list items and conditional sections without managing a "leaving" state manually; use it for any UI where items mount and unmount.
- **Lucide React** — icon set with consistent sizing and `aria-hidden` support; use it for decorative icons (always add `aria-hidden="true"`) and icons-as-labels (pair with `aria-label` on the parent button).
- **React DevTools → Components panel** — inspect the Context value in the tree to verify the right token object is reaching each primitive; use it when a primitive renders the wrong color and you suspect a Context boundary mismatch.
- **React DevTools → Profiler** — record a theme toggle to confirm only the primitives re-render, not the whole tree; use it to catch unnecessary renders caused by unstable context values (e.g., a new object created on every render).
- **axe DevTools (browser extension)** — automated a11y audit; run it on both apps to verify label associations, contrast ratios, and live-region setup; use it as the first pass before any manual screen-reader testing.
- **Chrome DevTools → Accessibility tree** — shows the flattened a11y tree the browser exposes to assistive tech; use it to verify that `aria-invalid`, `aria-describedby`, and `role="log"` are wired correctly on the rendered DOM.
- **Style Dictionary (npm)** — in a real system, converts your token JSON into CSS custom properties, iOS Swift, Android XML from one source; use it when your tokens need to cross platform boundaries.
