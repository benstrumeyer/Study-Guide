# Rung 4 — Theming and Modes

> **Dark mode without the nightmare**: Swap every visual look in your system by rebinding a single layer of aliases — never by forking a component.

**Tier:** Novice  ·  **Lesson handle:** A working light/dark plus one alternate brand theming setup driven entirely by rebinding semantic aliases, including mode detection, user override, persistence, and a flash-of-wrong-theme mitigation.

---

## Intuition

Picture a theatrical lighting rig. A Broadway stage has dozens of instruments — a spotlight here, a wash there, a back-light, a floor fill. Each one is connected to a dimmer board. The actors, the set, the blocking — none of that changes between shows. What changes is the cue sheet: a list of which dimmer gets what value for each scene. Want a warm afternoon in act one and a cold midnight in act three? You update the cue sheet. You do not repaint the set or hire different actors.

A design system's token architecture is that lighting rig. Primitive tokens are the individual instruments — every raw color, spacing step, and radius you will ever use. Semantic tokens are the dimmer board — each one is a named channel (color-background-surface, color-text-primary, color-border-interactive) that, at any moment, is patched to one instrument. A theme is a cue sheet: a document that says "for this brand, patch these channels to these instruments." A mode — light, dark, high-contrast, compact — is a scene change within the same show.

When a user toggles dark mode, exactly one thing changes in your system: which primitive each semantic alias points at. The components never change. The spacing never changes. The interaction logic never changes. The set dressing is the same. Only the cue sheet is swapped.

This is the mental model you must hold throughout this lesson. Every decision here is a consequence of it.

---

## What's actually happening

### Theme vs. mode — not the same word

These two terms get conflated constantly, and the confusion causes architecture mistakes. They are distinct axes.

A **theme** is a brand or product skin. If your organization runs two products — say, a consumer app and an enterprise dashboard — they may share every component but look entirely different. Different brand colors, different typographic personalities, different border-radius sensibilities. Each of those looks is a theme. Themes sit at the top of the axis: they define the overall identity.

A **mode** is a variant within a theme. Light and dark are the most common, but high-contrast (for accessibility), comfortable vs. compact density, and even print are also modes. A theme can have multiple modes. Your enterprise theme has a light mode and a dark mode. Your consumer theme has a light mode, a dark mode, and a high-contrast mode for accessibility compliance. The two axes are independent.

When you model this in your token files, you end up with a matrix:

```
consumer-theme / light-mode
consumer-theme / dark-mode
consumer-theme / high-contrast-mode
enterprise-theme / light-mode
enterprise-theme / dark-mode
```

Each cell in that matrix is a complete set of semantic alias bindings. The primitives underneath do not change per cell — only which primitive each alias points at.

The most important architectural discipline that follows from this: **a theme or mode rebinds only semantic aliases**. Primitives stay untouched. Components stay untouched. If you find yourself writing component-level code that says "if the current theme is enterprise, render this differently," you have broken the cardinal rule and you will pay for it in maintenance.

### Why the cardinal rule matters so much

Think about what happens when you break it. You have a Button component. You add a prop check: `if (theme === 'enterprise') { borderRadius = '2px' }`. Now you have one component that is actually two components — it has a branch. Multiply that by forty components and three themes. You now have a maintenance matrix of one hundred and twenty invisible components living inside forty files. Every new theme means touching every component file. Every component change must be tested across every theme. You have forked your components by stealth.

The three-tier token architecture from Rung 3 exists precisely to prevent this. If your semantic tokens are well-modeled, every visual difference between themes is already captured as a data difference (which alias points where), not a code difference. The component renders `color-background-interactive-primary` and does not know or care whether that is `blue-600` in the consumer theme or `indigo-700` in the enterprise theme. The theme definition is a data file. Components are data-agnostic machines.

### Runtime theming

The most common modern approach on the web is runtime theming via CSS custom properties. The idea is straightforward.

During your token pipeline build, you emit a CSS file for each theme/mode combination that sets every semantic alias as a custom property on a scoped selector — usually the root element or a data attribute:

```css
/* consumer-light.css */
[data-theme="consumer"][data-mode="light"] {
  --color-background-surface: #ffffff;
  --color-text-primary: #111827;
  --color-border-interactive: #3b82f6;
  /* ... every semantic alias ... */
}

/* consumer-dark.css */
[data-theme="consumer"][data-mode="dark"] {
  --color-background-surface: #111827;
  --color-text-primary: #f9fafb;
  --color-border-interactive: #60a5fa;
  /* ... every semantic alias ... */
}
```

Your components consume only the custom property names — never raw values:

```css
.button-primary {
  background-color: var(--color-background-interactive-primary);
  color: var(--color-text-on-interactive);
}
```

When you want to switch themes or modes, you update the `data-theme` and `data-mode` attributes on the root element. The browser resolves every custom property fresh. One JavaScript call, zero component re-renders in most frameworks, instant visual update.

The great advantage of runtime theming is that you ship one bundle. Every theme and mode is in that bundle. The user does not have to reload or re-fetch anything to switch. This makes user-controlled switching (the toggle in the settings menu) completely seamless. It also means you can build theme-switching tooling — a preview in your documentation site, an admin tool for white-labeling — without any server involvement.

The cost is bundle size: you are shipping the values for every theme and mode up front, even ones the current user will never use. For most systems this cost is trivial — token files are small. But for a system with a large number of themes (say, a SaaS platform that white-labels for dozens of enterprise customers), this can become meaningful.

### Build-time theming

The alternative is to generate separate per-theme artifacts at build time and deliver only the right one. At build, your token pipeline runs once per theme/mode combination and emits separate CSS files. Your deployment layer then serves the correct CSS file based on who is logged in or which domain is being served.

The benefit is that each individual file is smaller. An enterprise customer loading the enterprise theme never downloads consumer theme tokens. For white-label products with genuinely distinct audiences, this is appealing.

The costs are real. You now have multiple CSS artifacts to version and deploy. Your CDN needs to serve different files to different requests. Server-side rendering needs to know which theme to reference before the page renders. Switching themes at runtime (if you even allow it) requires a page reload or a dynamic style injection. The operational complexity is meaningfully higher.

Neither approach is universally correct. The runtime approach is almost always the right starting point. Move to build-time only when you have measured that bundle size is actually hurting load performance, or when your security or white-labeling requirements demand that customers not receive other customers' tokens.

### Spectrum: from simple to complex

It is worth acknowledging that theming has a spectrum of complexity, and most teams start on the simple end.

**Level 1: One theme, light and dark modes.** This is the vast majority of products. Two mode files. One set of semantic aliases per mode. This is the sweet spot for the investment — you get the perceived value of dark mode support without the maintenance weight of true multi-brand theming.

**Level 2: Two or three themes with modes.** Maybe your product launched a mobile app that has a slightly different visual personality, or you are beginning to white-label. You now have a small matrix. The architecture stays the same — each cell is a set of alias bindings — but you need discipline to ensure primitives are truly shared and no theme bleeds into component code.

**Level 3: Dynamic/user-generated themes.** Some products let customers choose a brand color and the system generates a coherent theme from it. This requires algorithmic generation of semantic aliases from a small number of inputs. It is possible, but it is a significant undertaking. If you are on Rung 4 and someone asks for this, scope it carefully.

Start at Level 1. Extend only when a concrete product requirement demands it.

### Mode detection and the user preference signal

The browser exposes the operating system's preferred color scheme through the CSS media feature `prefers-color-scheme: dark`. This is how you know what the user's machine is set to without asking them. When your page loads, you should read this preference and apply the corresponding mode as the default.

There are three sources of truth to juggle:

1. **OS preference** (`prefers-color-scheme`). The baseline signal. If the user has set their OS to dark mode, they probably want dark mode everywhere.
2. **User override**. The user can explicitly choose light, dark, or "follow system" within your product. This should take precedence over the OS preference.
3. **Persisted preference**. Once the user has set an override, you need to remember it across sessions. The common choices are `localStorage`, a cookie, or a server-side user setting.

The priority order is: persisted override > OS preference. "Follow system" means the persisted override is cleared and the OS preference takes over.

Reading the OS preference in JavaScript looks like:

```javascript
const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
```

You can also add an event listener so the mode updates live if the user changes their OS setting while your page is open — a nice touch that most implementations miss.

### The flash-of-wrong-theme problem

Here is the moment that catches almost every team that implements theming for the first time.

Your application uses server-side rendering (SSR) or static site generation. The server renders the HTML with a default theme applied — say, light mode. The HTML arrives in the browser. The browser paints it. A fraction of a second later, your JavaScript loads, reads `localStorage` for the persisted mode preference, discovers the user wants dark mode, and swaps the attribute on the root element. The page flashes from light to dark.

This is jarring. It is especially bad for users with vestibular sensitivities, for whom unexpected visual changes can be uncomfortable. And it signals to users that your system is a bit amateurish.

The flash happens because there is a gap between when the browser first paints (using the server-rendered HTML with its default theme) and when your application JavaScript runs (which knows the real preference). The naive fix — set the right theme in your main JavaScript bundle — does not work because browsers render the first paint before executing non-blocking scripts.

```mermaid
sequenceDiagram
    participant Server
    participant Browser
    participant AppJS as Application JS

    Server->>Browser: HTML with default theme, light mode
    Browser->>Browser: First paint, light theme rendered
    Browser->>AppJS: Load and execute bundle
    AppJS->>AppJS: Read localStorage preferred-mode
    AppJS->>Browser: Set data-mode="dark" on html element
    Browser->>Browser: Repaint, dark theme rendered
    Note over Browser: User sees light, then a flash to dark
```

*The gap between server-rendered first paint and the JavaScript that knows the real preference is where the flash lives.*

The reliable mitigation strategies:

**Inline script in the `<head>`**. A small, synchronous script runs before any HTML is painted. It reads `localStorage` (or a cookie), determines the correct theme, and sets the `data-mode` attribute on `<html>` before the browser paints a single pixel. Because it is synchronous and inline, it blocks the parser just long enough to prevent the wrong theme from ever appearing. Keep this script tiny — it is blocking. Its only job is to read one value and set one attribute.

```html
<script>
  (function() {
    var saved = localStorage.getItem('preferred-mode');
    var prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
    var mode = saved || (prefersDark ? 'dark' : 'light');
    document.documentElement.setAttribute('data-mode', mode);
  })();
</script>
```

**Cookie or HTTP header**. If your server renders different HTML based on the theme, you can store the preference in a cookie and read it on the server before rendering. The server can then emit the correct `data-mode` attribute directly in the HTML. This requires no inline script and produces a completely clean first paint. The tradeoff is that your server rendering pipeline must understand themes, and the cookie must be set on the correct domain and path.

**CSS-only mode detection with `prefers-color-scheme` media query**. For the case where you are not persisting user overrides at all — just following OS preference — you can skip JavaScript entirely and use the media query in CSS:

```css
@media (prefers-color-scheme: dark) {
  :root {
    --color-background-surface: #111827;
    /* ... */
  }
}
```

This produces zero flash because the browser applies media queries before first paint. The downside is that user overrides require JavaScript anyway, so this only covers the no-override case.

In practice, most teams use a combination: the CSS media query provides a flash-free baseline for OS preference, and the inline script overrides it when a persisted user preference exists.

---

## The workflow (copy this)

This is the sequence to follow when implementing theming and modes for the first time, or when adding a new theme or mode to an existing system.

**Step 1: Audit your semantic aliases.**
Before adding theming, confirm that your semantic tokens are named by role, not by value. If you find tokens named `color-blue-primary` or `color-gray-100-background`, rename them to role-based names like `color-background-surface` and `color-text-primary`. You cannot theme by rebinding aliases unless the aliases are named for what they mean, not what they look like.

**Step 2: Define your primitive tokens once.**
Your primitive tier is a complete, named palette. `blue-600`, `gray-900`, `space-400`. These do not change per theme or mode. They are the raw material. Confirm they are in one file (or one section of your token pipeline) with no duplication.

**Step 3: Create one alias-binding file per theme/mode cell.**
For each cell in your theme × mode matrix, create a file that contains only alias assignments. No values — only pointers from semantic names to primitive names:

```json
// consumer/light.json
{
  "color-background-surface": { "value": "{blue.50}" },
  "color-text-primary": { "value": "{gray.900}" },
  "color-border-interactive": { "value": "{blue.600}" }
}
```

```json
// consumer/dark.json
{
  "color-background-surface": { "value": "{gray.900}" },
  "color-text-primary": { "value": "{gray.50}" },
  "color-border-interactive": { "value": "{blue.400}" }
}
```

Notice these files contain zero raw color values. They are purely mappings. If you ever need to change what dark mode looks like, you edit these files, not your components.

**Step 4: Run your token pipeline to emit CSS custom properties.**
Configure your token transformation to emit a scoped CSS block for each file. The scope can be a data attribute on the root element (`[data-theme="consumer"][data-mode="dark"]`) or a CSS class. Data attributes are preferable because they compose cleanly and can be set from JavaScript or server-rendered HTML without class-management complexity.

**Step 5: Wire the root element.**
In your application shell, set the initial `data-theme` and `data-mode` attributes. These are the only two attributes in your entire codebase that carry theme state. Nothing else needs to know.

**Step 6: Add the inline head script for flash-of-wrong-theme mitigation.**
Write the small synchronous inline script described above. It should read `localStorage` for `preferred-mode`, fall back to `prefers-color-scheme`, and set `data-mode` on `document.documentElement` before any paint. Test it by toggling dark mode in your OS settings, hard-reloading, and confirming no flash.

**Step 7: Build the mode toggle UI.**
The toggle component reads the current mode from the root element's attribute and calls a setter that: (a) sets the attribute, (b) writes to `localStorage`, (c) optionally fires an event for anything else that needs to know. Keep this logic in one place — a single hook, context, or module. Do not scatter `localStorage` reads throughout your component tree.

**Step 8: Add the OS preference listener.**
After your app mounts, add:

```javascript
window.matchMedia('(prefers-color-scheme: dark)').addEventListener('change', (e) => {
  const hasOverride = localStorage.getItem('preferred-mode');
  if (!hasOverride) {
    document.documentElement.setAttribute('data-mode', e.matches ? 'dark' : 'light');
  }
});
```

This makes "follow system" work in real time — the page changes if the user changes their OS setting, but only if they have not set an explicit override.

**Step 9: Verify one component across every theme × mode cell.**
Pick a component that uses many semantic aliases — a card, a dialog, or a form field. Run through every cell in your matrix. Confirm that the component renders correctly in each cell with no hardcoded values and no conditional logic inside the component itself.

**Step 10: Write a smoke test for the anti-patterns.**
Grep your component files for any raw color values, any theme-name conditionals, and any direct primitive token references where semantic tokens should be used. Even a simple CI check that flags these patterns will prevent the most common drift from sneaking back in.

---

## Produce the artifact

Below is a complete template for the core files of a light/dark setup with one alternate brand theme. Fill in the values for your system. The structure is what matters — copy it and adapt.

```
tokens/
  primitives.json          ← one file, all raw values, never changes per theme
  consumer/
    light.json             ← alias bindings for consumer light
    dark.json              ← alias bindings for consumer dark
  enterprise/
    light.json             ← alias bindings for enterprise light
    dark.json              ← alias bindings for enterprise dark
  _generated/
    consumer-light.css     ← emitted by token pipeline, do not hand-edit
    consumer-dark.css
    enterprise-light.css
    enterprise-dark.css
src/
  theme.ts                 ← the single module that owns theme state
  head-script.html         ← the inline blocking script for SSR flash prevention
```

**primitives.json (excerpt)**

```json
{
  "blue": {
    "400": { "value": "#60a5fa" },
    "600": { "value": "#2563eb" },
    "50":  { "value": "#eff6ff" }
  },
  "gray": {
    "50":  { "value": "#f9fafb" },
    "900": { "value": "#111827" }
  },
  "indigo": {
    "600": { "value": "#4f46e5" },
    "400": { "value": "#818cf8" }
  }
}
```

**consumer/light.json (excerpt)**

```json
{
  "color-background-surface":              { "value": "{blue.50}" },
  "color-background-surface-raised":       { "value": "#ffffff" },
  "color-text-primary":                    { "value": "{gray.900}" },
  "color-text-secondary":                  { "value": "#6b7280" },
  "color-border-default":                  { "value": "#e5e7eb" },
  "color-interactive-primary":             { "value": "{blue.600}" },
  "color-interactive-primary-hover":       { "value": "#1d4ed8" },
  "color-on-interactive-primary":          { "value": "#ffffff" }
}
```

**consumer/dark.json (excerpt)**

```json
{
  "color-background-surface":              { "value": "{gray.900}" },
  "color-background-surface-raised":       { "value": "#1f2937" },
  "color-text-primary":                    { "value": "{gray.50}" },
  "color-text-secondary":                  { "value": "#9ca3af" },
  "color-border-default":                  { "value": "#374151" },
  "color-interactive-primary":             { "value": "{blue.400}" },
  "color-interactive-primary-hover":       { "value": "#93c5fd" },
  "color-on-interactive-primary":          { "value": "{gray.900}" }
}
```

**enterprise/light.json (excerpt — note: different brand hue, otherwise same alias names)**

```json
{
  "color-background-surface":              { "value": "#f5f3ff" },
  "color-background-surface-raised":       { "value": "#ffffff" },
  "color-text-primary":                    { "value": "{gray.900}" },
  "color-text-secondary":                  { "value": "#6b7280" },
  "color-border-default":                  { "value": "#ede9fe" },
  "color-interactive-primary":             { "value": "{indigo.600}" },
  "color-interactive-primary-hover":       { "value": "#4338ca" },
  "color-on-interactive-primary":          { "value": "#ffffff" }
}
```

**Generated CSS (consumer-light.css)**

```css
[data-theme="consumer"][data-mode="light"] {
  --color-background-surface: #eff6ff;
  --color-background-surface-raised: #ffffff;
  --color-text-primary: #111827;
  --color-text-secondary: #6b7280;
  --color-border-default: #e5e7eb;
  --color-interactive-primary: #2563eb;
  --color-interactive-primary-hover: #1d4ed8;
  --color-on-interactive-primary: #ffffff;
}
```

**head-script.html**

```html
<script>
  (function() {
    try {
      var theme = localStorage.getItem('preferred-theme') || 'consumer';
      var mode  = localStorage.getItem('preferred-mode')  ||
                  (window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light');
      var el = document.documentElement;
      el.setAttribute('data-theme', theme);
      el.setAttribute('data-mode',  mode);
    } catch (e) {}
  })();
</script>
```

**theme.ts**

```typescript
type Theme = 'consumer' | 'enterprise';
type Mode  = 'light' | 'dark' | 'system';

function getResolvedMode(): 'light' | 'dark' {
  const saved = localStorage.getItem('preferred-mode') as Mode | null;
  if (saved === 'light') return 'light';
  if (saved === 'dark')  return 'dark';
  return window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
}

export function applyTheme(theme: Theme): void {
  document.documentElement.setAttribute('data-theme', theme);
  localStorage.setItem('preferred-theme', theme);
}

export function applyMode(mode: Mode): void {
  const resolved = mode === 'system' ? getResolvedMode() : mode;
  document.documentElement.setAttribute('data-mode', resolved);
  if (mode === 'system') {
    localStorage.removeItem('preferred-mode');
  } else {
    localStorage.setItem('preferred-mode', mode);
  }
}

export function initThemeListener(): void {
  window.matchMedia('(prefers-color-scheme: dark)').addEventListener('change', (e) => {
    const hasOverride = localStorage.getItem('preferred-mode');
    if (!hasOverride) {
      document.documentElement.setAttribute('data-mode', e.matches ? 'dark' : 'light');
    }
  });
}
```

---

## Pitfalls

**Pitfall 1: Component-level theme conditionals**
The tell: you open a component file and find `if (theme === 'enterprise') { ... }`, or a prop like `enterpriseVariant`. The component has become a junction box for theme logic that should live in token data files.
Fix: Extract the visual difference to semantic alias bindings. If the enterprise theme has a different border radius for buttons, add a `border-radius-button` semantic token and bind it differently per theme. The component reads the token. It does not know the theme.

**Pitfall 2: Theming primitives instead of aliases**
The tell: your theme files contain raw values like `"color-background-surface": "#2563eb"` instead of pointing at a named primitive. Or worse, your theme files modify primitive token values.
Fix: Theme files contain only alias-to-primitive pointers. Raw values live only in primitives. If you find yourself copying a hex code into a theme file, that value should first be added to primitives and then referenced.

**Pitfall 3: Ignoring flash-of-wrong-theme under SSR**
The tell: the first time a returning dark-mode user loads the page, there is a visible light→dark flash. The app works correctly after the flash, so the team calls it "good enough."
Fix: Add the inline synchronous head script. Test it specifically: set your OS to dark mode, set a user override to light, hard reload, and confirm no flash. Then clear the override, set OS to dark, hard reload, and confirm dark loads immediately.

**Pitfall 4: No persistence across sessions**
The tell: the user sets dark mode, refreshes the page, and the app is back to light mode. Or the user switches to the enterprise theme, navigates to a different page, and the consumer theme is back.
Fix: Every call to `applyTheme` and `applyMode` writes to `localStorage`. Every page load reads from `localStorage` before first paint (via the head script). For server-rendered apps, consider storing preference in a cookie so the server can render the correct theme without a client-side read.

**Pitfall 5: High-contrast and reduced-motion modes forgotten**
The tell: the system has a robust light/dark toggle but no high-contrast mode, and animations have no reduced-motion variant. Users who depend on `prefers-contrast: high` or `prefers-reduced-motion: reduce` experience an inaccessible interface.
Fix: Treat high-contrast as a first-class mode with its own alias binding file — typically intensifying border contrast, removing background gradients, and eliminating subtle opacity differences. Treat `prefers-reduced-motion` as a global mode override that sets your motion tokens to near-zero duration and linear easing. Both can be detected via `window.matchMedia` and applied through the same attribute mechanism.

**Pitfall 6: Testing only one theme/mode combination**
The tell: your visual regression tests only run against the consumer light theme. A change to a semantic alias that looks fine in consumer light breaks enterprise dark, and the regression ships.
Fix: Run visual regression snapshots (or at minimum a smoke render) against every cell in your theme × mode matrix. This does not have to be expensive — even a single story per component rendered in all four (or eight, or however many) combinations with a screenshot diff catches the vast majority of regressions.

---

## Terms used

- **Theme** — a brand or product skin implemented as a set of semantic alias bindings, leaving primitives and components untouched.
- **Mode** — a variant within a theme such as light, dark, high-contrast, or density (comfortable/compact).
- **Semantic token (alias token)** — a token named for its role (color-background-surface) that points at a primitive, forming the seam along which theming happens.
- **Primitive token (global token)** — the raw, value-named tier of tokens (blue-600, space-200); a flat, exhaustive palette used as the target for alias bindings.
- **Aliasing** — pointing one token at another (semantic at primitive) so re-skinning means rebinding aliases rather than editing components.
- **Runtime theming** — swapping CSS custom properties at a root element so one bundle serves every theme and switching is instant.
- **Build-time theming** — generating separate per-theme artifacts at build, smaller individually but multiplied by theme count.
- **CSS custom properties** — native CSS variables, the common runtime mechanism for delivering and swapping token values on the web.
- **Flash-of-wrong-theme** — the brief render of the wrong theme on first paint (sharpest under SSR) before the correct theme is applied.
- **Token transformation** — converting one structured token source into per-platform outputs (CSS custom properties, iOS, Android, JSON).
- **Drift** — the slow divergence between design intent and shipped code; theming without the cardinal rule causes drift by stealth as theme conditionals multiply in component files.
- **Design system** — the contract binding tokens, components, documentation, and governance into one coherent source of truth for UI.
- **Three-tier token architecture** — the structure primitive → semantic → component that separates raw values, role-based meaning, and component-scoped overrides.
- **Reduced motion** — the user preference to minimize animation, respected through motion tokens and a mode binding.
- **Accessibility (a11y)** — the property of being usable by people with disabilities; high-contrast mode is one direct expression of this.

---

## Going deeper

**Read:**
- The W3C CSS Color specification's section on custom properties is dry but precise about the cascade behavior that makes runtime theming work. Understanding the cascade order (specificity, then order) explains why scoped data-attribute selectors behave as expected.
- The WCAG success criteria for contrast (1.4.3 and 1.4.6 for enhanced) explain why high-contrast mode cannot be an afterthought. If you have not read them, read them now before you design your high-contrast alias bindings.

**Practice:**
1. Take a component you have already built (or a simple card from a starter) and deliberately implement it with raw color values. Then migrate it to CSS custom properties. Notice the exact moment the component stops knowing about color.
2. Build the full light/dark toggle described in this lesson from scratch, including the head script. Find a way to trigger the flash deliberately (comment out the head script, add an artificial delay), observe it, then fix it. You will remember the mitigation much more clearly after seeing the problem.
3. Add a second theme (even a trivial one — change the brand hue from blue to green) and confirm no component files need to change. If any do, those components have leaked theme knowledge and should be fixed.

**Bridge to Rung 5:**
Rung 5 is about components themselves — their public API, their variant modeling, and the line between what belongs in the system and what stays product-local. Everything you have built in this lesson (the semantic aliases, the theme and mode data files, the CSS custom properties in the generated output) is the substrate that components consume. When you reach Rung 5, you will see how a component's `variant` prop maps to token-driven styles, how interaction states (hover, focus, disabled) are handled through tokens rather than hardcoded overrides, and how the public API of a component is designed to stay stable across all the theme × mode cells you have just defined. The cleaner your token layer is coming out of Rungs 2–4, the simpler the component layer in Rung 5 becomes.
