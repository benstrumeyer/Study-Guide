# Pinia + Vue Router auth SPA

> Pinia is the single source of truth for session state; Vue Router's navigation guards are the gatekeepers — every route transition asks Pinia "are you allowed?" before it lets you through.

## Intuition

Think of a building with a keycard system. The doors (routes) don't check permissions themselves; a central security desk (the navigation guard) intercepts every entry attempt and consults the employee database (Pinia store) before unlocking anything. The database knows who you are and what role you have. The desk enforces the rules. The doors just open or stay shut.

This separation of concerns is the point: your components never ask "am I allowed to be here?" That logic lives in one place — the guard.

## What's actually happening

**Pinia** is Vue's official state-management library. A store is defined with `defineStore('id', { state, getters, actions })`. Once installed via `app.use(pinia)`, any component or guard can call `useSessionStore()` to get a reactive reference to the *same shared instance*. This is a Proxy under the hood — reads are tracked, writes trigger reactive updates across every consumer simultaneously.

**Vue Router** manages a URL-driven component tree. Routes are declared with `path → component` mappings plus a `meta` object for arbitrary flags (`requiresAuth`, `requiresAdmin`). `createWebHashHistory()` keeps navigation inside the hash (`#/home`) so no server config is needed in this embedded demo.

**Navigation guards** (`router.beforeEach`) run *before* every route transition. They receive the target route and return `true` to allow, a path string to redirect, or `false` to cancel. The guard reads `to.meta` flags and calls `useSessionStore(pinia)` — passing the Pinia instance explicitly because the guard runs outside Vue component context.

**Lazy loading** with `defineAsyncComponent` defers the component module load until the route is first visited. Here the Admin view simulates a 400 ms async import. In a real build you'd use `() => import('./AdminView.vue')` for genuine code-splitting.

The flow: `router.push('/admin')` → guard fires → reads `session.isAdmin` from Pinia → if false, returns `'/dashboard'` redirect → if true, resolves `AdminView` (async) → component renders with Pinia data.

## Walkthrough

**Accounts:** `alice` / `password` (admin) and `bob` / `password` (user). The credentials check happens inside `session.login()` — a Pinia action — keeping that logic out of the component.

**Sign in:** Fill the login form and submit. `session.login()` sets `username` and `role` in Pinia state. The guard's `guestOnly` check then redirects you away from `/login` to `/home`. The nav bar re-renders reactively because it reads `session.isLoggedIn`.

**Home / Dashboard / Log:** These routes only require `requiresAuth`. Both alice and bob can visit them. The Dashboard shows the guard message explaining you were redirected post-login.

**Admin (role guard + lazy load):**
- As **alice**: clicking Admin navigates there. You will see a brief "Loading admin module…" flash (the 400 ms simulated async load), then the Admin Panel renders.
- As **bob**: the guard reads `session.isAdmin === false` and returns `'/dashboard'`, redirecting you before the component ever loads. The guard info strip updates to show the redirect path.

**Activity log:** Every login and logout appends a timestamped entry to `session.loginLog` (a Pinia state array). The Log view renders that array reactively — no props passed, no events emitted, just a second consumer reading the same store.

**Sign out:** `session.logout()` clears `username`/`role`, appends to the log, and the router pushes to `/login`. Because `requiresAuth` guards the other routes, manually editing the hash to `#/home` will redirect back to login immediately.

**Guard info strip:** The thin bar below the nav shows every navigation event in real time, so you can watch the guard redirect happening as you click.

## Tools

- **Pinia (`defineStore`, `useStore`)** — Vue's official store; replaces Vuex. Define state/getters/actions in one object, install once with `app.use(pinia)`, then call `useSessionStore()` anywhere — in components, in guards, in composables. Reactive everywhere.
- **Vue Router (`createRouter`, `createWebHashHistory`, `router.beforeEach`)** — maps URLs to components; `beforeEach` is the canonical place for auth logic. Access `to.meta` for route-level config flags.
- **`defineAsyncComponent`** — wraps a lazy import so Vue renders a loading slot until the module resolves; the correct hook for lazy-loading route-level components without a full Suspense boundary.
- **`useRouter()` / `useRoute()`** — Composition API hooks for imperative navigation and reading the current route inside `setup()`.
- **Vue DevTools (browser extension)** — inspect Pinia store state live in the "Pinia" tab; see every action dispatched, time-travel between states, and watch reactive getters recalculate. The indispensable debugging tool for this PoC.
- **Vue DevTools — Router tab** — shows the current matched route, its params, and the full route record including `meta` flags; essential for debugging guard logic.
- **`console.log` inside `router.beforeEach`** — the fastest way to trace guard execution order and see what `to.meta` contains when a redirect fires.
- **Vite** — dev server powering the shell; `@vitejs/plugin-vue` compiles SFCs; Pinia and Vue Router are tree-shaken in production builds.
