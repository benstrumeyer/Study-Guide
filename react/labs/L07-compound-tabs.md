# Compound Tabs

> A component-library primitive that separates *what it does* from *how it looks* — by sharing state through context instead of stacking props, callers get full layout control without the library growing a new prop for every use case.

## Intuition

Picture a TV remote. A **config API** is like a remote where every button is behind a single "actions" list you pass to the manufacturer — flexible on paper, but you can't move the volume button without calling them. A **compound-component API** is like giving you individual buttons you snap into any layout you want. The remote still knows which button is pressed, but you decide where to put each piece.

In React terms: instead of passing a `tabs={[…]}` array into one big component, you get `<Tabs>`, `<Tabs.List>`, `<Tabs.Tab>`, and `<Tabs.Panel>` — each a separate element you place freely in JSX. They share a small **context** blob (`active`, `setActive`, `baseId`) so they stay in sync without any prop-drilling.

## What's actually happening

**Compound components** are a pattern where a parent component creates a React context and a set of sub-components read from it. The result looks like this:

```tsx
<Tabs value={tab} onChange={setTab}>
  <Tabs.List>
    <Tabs.Tab id="overview">Overview</Tabs.Tab>
  </Tabs.List>
  <Tabs.Panel id="overview">…</Tabs.Panel>
</Tabs>
```

The pieces:

1. **`<Tabs>` (the root)** — calls `useControllable` to unify controlled and uncontrolled modes into one `[active, setActive]` pair, creates a `TabsContext.Provider`, and renders its `children` verbatim. It does not care about layout.

2. **Controlled vs uncontrolled duality** — `useControllable(value, onChange, defaultValue)` checks whether `value` is `undefined`. If yes, an internal `useState` owns the active tab and `setActive` just calls `setInternal`. If no, the caller owns state and `setActive` only calls `onChange`. Both callers use the same sub-components. This is the same pattern used by every serious input primitive (`<input>`, Radix, Headless UI).

3. **`<Tabs.Tab>` (trigger)** — reads `active` and `setActive` from context; renders a `role="tab"` button with `aria-selected`, `aria-controls`, and an animated underline indicator when active. It does not know about panels — context is the only wire.

4. **`<Tabs.Panel>` (content)** — reads `active` from context; short-circuits and returns `null` when its `id` does not match. Nothing else: no animation, no visibility trick — just null vs children.

5. **`useId()`** — generates a stable, collision-free prefix so `aria-controls` / `aria-labelledby` pairs link the right tabs to the right panels, even when you render two `<Tabs>` on the same page.

6. **Composition over config** — the caller decides the DOM structure. Want vertical tabs? Put `Tabs.List` on the left. Want the panels above the tabs? Swap their order in JSX. The library does not need a `orientation="vertical"` prop — the caller just writes the layout.

## Walkthrough

The PoC renders two side-by-side instances and a pattern comparison at the bottom.

**Left — uncontrolled:** `defaultValue="overview"` is passed; the `<Tabs>` component manages its own state. Click any tab — no external state changes. This is the right choice for tabs whose active state does not need to leave the component (no URL sync, no external reset).

**Right — controlled:** `value={controlled}` and `onChange={handleControlledChange}` are passed. The parent `Demo` component owns the active tab in its own `useState`. Two things become possible that the uncontrolled instance cannot do:

- The **external control buttons** below the tab bar switch the active tab from outside the `<Tabs>` tree, proving the parent is truly in charge.
- The **onChange log** records every `onChange` call so you can see that the callback fires even when you click an already-active tab would not fire it (because `setControlled` is only called on click, not re-render).

**Disabled tab:** the "Disabled" tab appears in both instances but cannot be activated — `aria-disabled` is set, clicks are suppressed, and it is intentionally excluded from the external buttons to show that the caller decides the disabled set.

**Pattern comparison (bottom):** side-by-side code blocks showing the config-API version versus the compound-component version. The config API forces the library to own the DOM structure and grow a new prop for every layout variation (`showIndicator`, `indicatorColor`, `orientation`). The compound API offloads layout entirely to the caller; the library only owns the state-sharing wiring.

**The animated indicator** uses Framer Motion's `layoutId` on the `<Tabs.Tab>` underline span. Because every `Tab` within the same `<Tabs>` root shares the same `layoutId` (scoped by `useId`), Framer automatically animates the indicator sliding from the old tab to the new one without the `Tabs` component knowing anything about animation.

## Tools

- **`createContext` / `useContext`** — the mechanism that lets sub-components read shared state without props. Use whenever you have a tight family of components that logically belong together but are placed independently in the caller's JSX.
- **`useId`** — generates a stable, server-safe ID scoped to a component instance. Use for any ARIA relationship that needs unique IDs (`aria-controls`, `aria-labelledby`, `for`/`id` pairs) so two instances on the same page never collide.
- **`useState` (uncontrolled) / prop-callback pair (controlled)** — the two-mode pattern. Use when building any input-like primitive: always accept both modes so callers are not forced into one.
- **`framer-motion` `layoutId`** — animate a shared element (like a sliding indicator) between positions in the DOM without tracking coordinates. Use for any "active indicator moves between siblings" UI.
- **React DevTools → Components panel** — inspect the context value live as you click tabs. Use it to verify `active`, `setActive`, and `baseId` flow correctly into each sub-component.
- **React DevTools → Profiler** — record interactions and check that only the active-change renders re-paint; compound components should not cause full-tree re-renders. Use when you suspect unnecessary renders from context.
- **axe DevTools / browser accessibility tree** — verify `role="tab"`, `aria-selected`, `aria-controls`, and `role="tabpanel"` are correct and linked. Use before shipping any ARIA widget.
- **Chrome DevTools → Elements → Accessibility panel** — shows the computed accessibility name and role of any node, and whether `aria-controls` resolves to a real element. Use when screen-reader behavior is wrong but the markup looks right.
