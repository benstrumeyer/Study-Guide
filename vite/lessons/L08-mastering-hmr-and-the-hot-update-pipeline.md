# Mastering HMR and the Hot-Update Pipeline
> **Under the hood of instant feedback**: how Vite's WebSocket channel, module graph, and accept/dispose boundaries decide hot swap vs. full reload — and how to control all three.

**Tier:** Advanced  ·  **Lesson handle:** Add `import.meta.hot.accept` with a `dispose` handler to a hand-written module so its state survives edits, send a custom HMR event from a plugin's `hotUpdate` hook and handle it on the client, and diagnose one case where an edit forces a full reload instead of a hot swap.

---

## Intuition

Picture a live stage production. When an actor flubs a line, you don't evacuate the theater, rebuild the set, and seat the audience again from scratch — a stagehand whispers the correct line and the show continues. That is hot module replacement. A full page reload is the evacuation: all state gone, the browser starts from zero. HMR is the whispered correction: only the changed module swaps in, and everything else — scroll position, form input, running timers, component state — stays exactly where it was.

The catch is that the "stagehand" has to know which parts of the show can absorb a correction mid-scene. Not every module can. If the module being changed has side effects that are baked into the DOM or into other modules' closures, swapping it silently would produce a desynchronized mess. The stagehand needs an explicit signal: "I, this module, promise to handle my own replacement cleanly." That signal is `import.meta.hot.accept`. A module that calls `accept` is an **HMR boundary** — the blast radius of any edit stops there.

Everything in this lesson follows from that one idea. The WebSocket channel is the stagehand's earpiece. The module graph is the map of every actor's dependencies. `accept` draws the boundary. `dispose` is the cleanup instruction. `hotUpdate` is how you, the plugin author, redirect the stagehand to do something completely custom.

---

## What's actually happening

### The WebSocket channel

When `vite dev` starts, the dev server opens a WebSocket connection to every browser tab running your app. Vite's client-side runtime (`/@vite/client`, injected automatically into `index.html`) maintains this socket.

When you save a file, the OS notifies Vite's file watcher (powered by `chokidar`). Vite then:

1. Identifies which module(s) in its graph correspond to the changed file.
2. Walks the importers of that module upward, looking for the nearest ancestor that has declared itself an HMR boundary.
3. If a boundary is found, sends a `{ type: 'update', ... }` message over the WebSocket containing the URLs of the modules that need to be re-fetched.
4. If no boundary is found before the graph root (your `main.js`), sends `{ type: 'full-reload' }` instead.

The client runtime receives the message, dynamically re-imports the changed modules via native ESM (the browser fetches them fresh from the dev server, bypassing the old in-memory copy), and calls the `accept` callback you registered.

```mermaid
flowchart TD
    A[File saved] --> B[Vite identifies changed module in graph]
    B --> C[Walk importers upward]
    C --> D{"Self-accepting<br/>boundary found?"}
    D -->|Yes| E[Send 'update' over WebSocket<br/>module swaps in place, state kept]
    D -->|No, reached root| F[Send 'full-reload' over WebSocket<br/>browser reloads, state lost]
```
*Whether an edit hot-swaps or forces a reload depends entirely on finding an accept boundary between the changed file and the graph root.*

### The module graph

Vite maintains an in-memory directed graph of every module the dev server has served. Each node (`ModuleNode`) tracks:

- The module's URL and resolved ID.
- Its **importers** (who imports this module).
- Its **importees** / dependencies (what this module imports).
- Whether the module has declared itself self-accepting.

This graph is what makes HMR propagation precise. When `src/utils/counter.js` changes, Vite doesn't guess — it walks the `importers` edges until it either hits a self-accepting module (boundary found, hot update) or the top of the tree (no boundary, full reload).

### Accept boundaries in detail

There are three calling forms of `import.meta.hot.accept`:

**Self-accept** — the module handles its own replacement:
```js
import.meta.hot.accept((newModule) => {
  // newModule is the fresh module namespace object
  // re-run whatever initialization the module does
})
```

**Accept a specific dependency** — this module handles updates to one of its imports:
```js
import.meta.hot.accept('./utils.js', (newUtils) => {
  // newUtils is the fresh namespace of utils.js
})
```

**Accept multiple dependencies** — handle updates to several imports at once:
```js
import.meta.hot.accept(['./a.js', './b.js'], ([newA, newB]) => {
  // called whenever either dep changes
})
```

Only modules that call one of these forms are considered boundaries. Everything else is opaque to HMR — changes propagate through them looking for something upstream that can absorb the update.

### dispose and prune

`import.meta.hot.dispose(cb)` registers a cleanup callback that runs *before* the new module version takes over. It is the right place to cancel timers, remove event listeners, disconnect WebSocket connections, or unsubscribe from stores — anything the old module instance set up as a side effect.

```js
let interval

export function startClock() {
  interval = setInterval(() => console.log(Date.now()), 1000)
}

if (import.meta.hot) {
  import.meta.hot.dispose(() => {
    clearInterval(interval) // clean up before the new version loads
  })
}
```

`import.meta.hot.prune(cb)` is a lighter variant: it runs only when the module is *removed from the page entirely* (the importer stops importing it), not on every hot update. Use it when the module cleans itself up on updates anyway and only needs to do final teardown when fully ejected.

### import.meta.hot.data — persisting state across updates

The `data` object on `import.meta.hot` is a plain object that persists across hot replacements of the same module. When a new version of a module loads, its `import.meta.hot.data` already contains whatever the `dispose` handler (or the previous version) wrote into it.

The canonical pattern:

```js
// Initialize from persisted data, or from scratch on first load
let count = import.meta.hot?.data.count ?? 0

export function increment() { count++ }
export function getCount() { return count }

if (import.meta.hot) {
  import.meta.hot.dispose((data) => {
    data.count = count  // hand state forward to the next version
  })

  import.meta.hot.accept()  // self-accept so we are the boundary
}
```

Important: mutate the `data` object's properties in place — do not re-assign `data` itself (`data = something` will not work; the reference is managed by Vite's runtime).

### invalidate

`import.meta.hot.invalidate(message?)` is an *action*, not a lifecycle hook. Call it inside an `accept` callback when you realize at runtime that the update cannot be applied cleanly. Vite will invalidate the module and propagate the update upward to the next boundary — or trigger a full reload if there is none.

```js
import.meta.hot.accept((newModule) => {
  if (newModule.API_VERSION !== currentApiVersion) {
    import.meta.hot.invalidate('API version changed, need full reload')
  }
})
```

### The hotUpdate plugin hook

On the server side, plugins can intercept every hot update via the `hotUpdate` hook (introduced in Vite 6; the older `handleHotUpdate` hook is deprecated as of Vite 6 and slated for removal — check current docs for exact version). This hook is called for each environment separately.

```js
// vite.config.js
export default {
  plugins: [
    {
      name: 'my-hmr-plugin',
      hotUpdate({ file, modules, server, timestamp, type }) {
        // type: 'create' | 'update' | 'delete'
        if (file.endsWith('.data.json')) {
          // Send a custom event instead of the default update
          server.hot.send({
            type: 'custom',
            event: 'data-file-changed',
            data: { file, timestamp }
          })
          // Return empty array to suppress the default module invalidation
          return []
        }
      }
    }
  ]
}
```

The hook receives a `HotUpdateOptions` object:

| Field | Type | Meaning |
|---|---|---|
| `type` | `'create' \| 'update' \| 'delete'` | What happened to the file |
| `file` | `string` | Absolute path of the changed file |
| `timestamp` | `number` | When the change was detected |
| `modules` | `EnvironmentModuleNode[]` | Affected module nodes |
| `read` | `() => string \| Promise<string>` | Safe async file reader (handles editor flush timing) |
| `server` | `ViteDevServer` | Access to the full server, module graph, and WebSocket |

Returning `[]` (empty array) tells Vite no modules need updating via the default path — your custom event has taken over. Returning `undefined` (or not returning) lets Vite proceed normally. Returning a filtered or expanded array changes which modules are invalidated.

### Receiving custom events on the client

Custom events sent via `server.hot.send({ type: 'custom', event: 'my-event', data })` are received with:

```js
if (import.meta.hot) {
  import.meta.hot.on('my-event', (data) => {
    // data is whatever you passed in the plugin
    console.log('Custom HMR event received:', data)
  })
}
```

You can also send events *from the client to the server* with `import.meta.hot.send('my-client-event', data)` and receive them in the plugin with `server.hot.on('my-client-event', (data, client) => { ... })`. This two-way channel lets you build rich developer tooling.

### Framework HMR boundaries: React Fast Refresh and Vue

You rarely call `import.meta.hot.accept` yourself in a React or Vue project because the framework plugins do it for you:

- **`@vitejs/plugin-react`** uses React Fast Refresh. Every `.jsx` / `.tsx` file that exports only React components is automatically wrapped with Fast Refresh boundary code. The plugin injects `import.meta.hot.accept` calls and the Fast Refresh runtime, which can preserve component state (hooks values) across edits *without* unmounting and remounting.
- **`@vitejs/plugin-vue`** similarly registers each `.vue` SFC as a self-accepting HMR boundary, and uses Vue's own HMR runtime to patch component definitions in place.

The consequence: if you add a non-component export (a plain constant, a class, a utility function) to a `.jsx` file that otherwise only exports components, React Fast Refresh may decide the file is no longer a "pure components" file and fall back to a full component remount (still not a full page reload, but state is lost). This is the most common source of "why did my state reset?" surprises in React+Vite projects.

### Why a full reload happens instead of a hot swap

The most frequent causes of full reloads:

1. **No accept boundary found.** The changed module has no `accept` call, and neither do any of its importers up to the root. Vite falls back to `full-reload`.
2. **Circular dependency in the update path.** Vite cannot safely determine execution order through a cycle and forces a reload.
3. **A plugin's `hotUpdate` explicitly sends `{ type: 'full-reload' }`.** Sometimes a plugin decides the change is too structural to patch (e.g., Vite itself does this for `vite.config.js` changes).
4. **The module calls `import.meta.hot.invalidate()` and no boundary exists above it.**
5. **React Fast Refresh sees a non-component export.** As described above, it degrades to a remount or reload rather than a state-preserving swap.
6. **The module is not in the module graph.** Statically unreachable modules (e.g., something only loaded via `new URL(...)` in a worker) may not be tracked.

Vite fires a `vite:beforeFullReload` event on the client before the reload happens:

```js
if (import.meta.hot) {
  import.meta.hot.on('vite:beforeFullReload', (payload) => {
    console.warn('Full reload incoming, reason:', payload)
  })
}
```

Listening here is a useful diagnostic tool — log the payload to see which file triggered the reload and trace back why no boundary was found.

---

## The workflow (copy this)

This workflow has three parts that each map directly to the lesson handle: first you wire up a self-accepting module with state persistence, then you send a custom HMR event from a plugin, then you deliberately trigger and diagnose a full reload.

**Part A — State-preserving module**

1. Create `src/counter.js` (plain JS, no framework):
   ```js
   let count = import.meta.hot?.data.count ?? 0

   export function increment() { return ++count }
   export function getCount()  { return count }

   if (import.meta.hot) {
     import.meta.hot.dispose((data) => {
       data.count = count
     })
     import.meta.hot.accept()
   }
   ```

2. Import and call it from `src/main.js`:
   ```js
   import { increment, getCount } from './counter.js'

   const btn = document.createElement('button')
   btn.textContent = `Clicked: ${getCount()}`
   btn.onclick = () => { increment(); btn.textContent = `Clicked: ${getCount()}` }
   document.body.appendChild(btn)
   ```

3. Run `npm run dev`. Click the button three times (count = 3).

4. Edit `counter.js` — change the `increment` logic or add a `console.log`. Save.

5. Verify: the button still shows `Clicked: 3`. State survived the hot swap.

6. Remove the `import.meta.hot.accept()` call. Save again. Observe: the browser does a full reload and the counter resets to 0. This confirms that `counter.js` was no longer a boundary and the update propagated all the way to the root.

**Part B — Custom HMR event from a plugin**

1. In `vite.config.js`, add a plugin:
   ```js
   import { defineConfig } from 'vite'

   export default defineConfig({
     plugins: [
       {
         name: 'data-watcher',
         hotUpdate({ file, server, timestamp }) {
           if (file.endsWith('.data.json')) {
             server.hot.send({
               type: 'custom',
               event: 'data-updated',
               data: { file, timestamp }
             })
             return []  // suppress default update
           }
         }
       }
     ]
   })
   ```

2. Create `src/app-data.data.json` with any valid JSON content.

3. In `src/main.js`, register the custom event listener:
   ```js
   if (import.meta.hot) {
     import.meta.hot.on('data-updated', ({ file, timestamp }) => {
       console.log(`[HMR] data file refreshed: ${file} at ${timestamp}`)
       // in a real app: re-fetch and re-render
     })
   }
   ```

4. Save `app-data.data.json` with any change. Verify: the console logs the custom event, no module reload occurs, the page does not flicker.

**Part C — Diagnose a forced full reload**

1. Restore `import.meta.hot.accept()` in `counter.js`.
2. Create `src/shared.js`:
   ```js
   export const VERSION = 1
   ```
3. Import it from both `counter.js` and `main.js` (creating a two-importer situation, not a cycle but a diamond).
4. Edit `shared.js`. Observe in the console whether Vite does a hot swap or a full reload. (Both importers may be invalidated — if `main.js` is not a boundary, you get a reload.)
5. Add `import.meta.hot?.accept()` to `shared.js` itself. Edit it again. Now it self-accepts and the reload stops.
6. Open the browser console and listen to `vite:beforeFullReload` to confirm which path is being taken at each step.

---

## Produce the artifact

Below is the complete, standalone deliverable for this lesson — three files that together demonstrate all three lesson-handle skills. Copy them into a fresh `npm create vite@latest` scaffold (vanilla template, no framework).

**`vite.config.js`**
```js
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [
    {
      name: 'data-watcher',
      hotUpdate({ file, server, timestamp }) {
        if (file.endsWith('.data.json')) {
          server.hot.send({
            type: 'custom',
            event: 'data-updated',
            data: { file, timestamp }
          })
          return [] // skip default module invalidation
        }
      }
    }
  ]
})
```

**`src/counter.js`**
```js
// State is initialized from import.meta.hot.data if available (hot swap),
// or from 0 if this is a cold start or a full reload.
let count = import.meta.hot?.data.count ?? 0

export function increment() { return ++count }
export function decrement() { return --count }
export function getCount()  { return count }
export function reset()     { count = 0 }

if (import.meta.hot) {
  // Before this module is replaced, hand state forward to the next version.
  import.meta.hot.dispose((data) => {
    data.count = count
  })

  // Declare this module as an HMR boundary.
  // The accept callback receives the new module namespace; we do not need
  // to do anything here because the module-level code already re-initializes
  // from data.count on the next load.
  import.meta.hot.accept()
}
```

**`src/main.js`**
```js
import { increment, decrement, getCount } from './counter.js'

// --- UI ---
const display = document.createElement('p')
const inc = document.createElement('button')
const dec = document.createElement('button')

inc.textContent = '+'
dec.textContent = '−'

function render() {
  display.textContent = `Count: ${getCount()}`
}

inc.onclick = () => { increment(); render() }
dec.onclick = () => { decrement(); render() }

document.body.append(display, dec, inc)
render()

// --- Custom HMR event listener ---
if (import.meta.hot) {
  // Diagnose full reloads before they happen
  import.meta.hot.on('vite:beforeFullReload', (payload) => {
    console.warn('[HMR] Full reload triggered. Payload:', payload)
  })

  // Receive custom events pushed by the data-watcher plugin
  import.meta.hot.on('data-updated', ({ file, timestamp }) => {
    console.log(`[HMR] data file changed: ${file} @ ${new Date(timestamp).toISOString()}`)
    // A real app would re-fetch the JSON and re-render here
  })
}
```

**`src/app-data.data.json`** (any valid JSON; change it while dev server runs)
```json
{ "greeting": "hello", "version": 1 }
```

---

## Pitfalls

**Pitfall 1: Re-assigning `import.meta.hot.data` instead of mutating it**

Wrong:
```js
import.meta.hot.dispose((data) => {
  data = { count }  // this does nothing; data is a reference
})
```

Right:
```js
import.meta.hot.dispose((data) => {
  data.count = count  // mutate in place
})
```

The `data` object is the actual persisted object managed by Vite's runtime. Reassigning the local parameter `data` does not replace it.

---

**Pitfall 2: Calling `import.meta.hot.accept()` outside an `if (import.meta.hot)` guard**

In production builds, `import.meta.hot` is `undefined`. Accessing `.accept()` on `undefined` throws at runtime. Always guard:

```js
if (import.meta.hot) {
  import.meta.hot.accept(/* ... */)
}
```

The guard also helps bundlers tree-shake the HMR block entirely from production output, since `import.meta.hot` evaluates to `false` in production.

---

**Pitfall 3: Accepting a dependency but not the right path**

`import.meta.hot.accept` path strings must match the import specifier exactly as written, not as resolved on disk.

```js
// In src/app.js which imports './utils/format.js':
import.meta.hot.accept('./utils/format.js', (newModule) => { ... })
// NOT: import.meta.hot.accept('/src/utils/format.js', ...)
```

An unmatched path silently does nothing — the module is not registered as a boundary and edits to that dep will propagate further up the tree.

---

**Pitfall 4: Forgetting that `dispose` runs before the new module executes**

The ordering is: `dispose` callback → new module loads and runs its top-level code → `accept` callback. If your `dispose` callback reads from the new module (which has not loaded yet), you will get `undefined`. Data handoff only goes one direction: old → new via `hot.data`.

---

**Pitfall 5: Adding non-component exports to React Fast Refresh files**

If you export a plain constant or utility from a `.jsx` file that also exports React components, `@vitejs/plugin-react` may disable Fast Refresh for that file and fall back to a full component remount. The solution: keep utility code in `.js` files, keep React component files pure (only export React components and hooks).

Watch for this warning in the dev server console:
```
[vite] warning: /src/Foo.jsx: Fast Refresh only works when a file has exports of React components. Move utility functions out of that file.
```

---

**Pitfall 6: `hotUpdate` returning `undefined` when you mean to suppress**

In a plugin, `return undefined` (implicit or explicit) means "proceed normally." To suppress the default update, return `[]` (empty array). This is easy to forget:

```js
hotUpdate({ file, server }) {
  if (file.endsWith('.data.json')) {
    server.hot.send({ type: 'custom', event: 'data-updated', data: {} })
    // If you forget to return [], Vite will ALSO do the default invalidation
    return []  // must be explicit
  }
}
```

---

**Pitfall 7: Expecting HMR to work for dynamically loaded modules outside the graph**

If a module is loaded via `new URL('./worker.js', import.meta.url)` into a Web Worker, or fetched manually with `fetch`, Vite does not track it in the main module graph. Edits to those files will not trigger HMR for the main thread. You may need a custom plugin that watches those files explicitly and sends a tailored event or invalidates a proxy module.

---

## Terms used

**HMR (Hot Module Replacement):** The mechanism by which changed modules are swapped into a running application without a full page reload, preserving application state.

**Accept boundary:** A module that calls `import.meta.hot.accept()` and thus promises to handle its own (or a dependency's) hot replacement. The boundary is where update propagation stops.

**Module graph:** Vite's in-memory directed graph of every module the dev server has served, tracking importers and importees so that HMR propagation can walk the dependency tree precisely.

**`import.meta.hot.data`:** A plain object that persists across hot replacements of the same module. Used to hand state from the outgoing module instance to the incoming one.

**`import.meta.hot.dispose(cb)`:** Registers a cleanup callback that runs just before the current module version is replaced. The callback receives `hot.data` as its argument.

**`import.meta.hot.prune(cb)`:** Like `dispose`, but runs only when the module is fully removed from the page (no longer imported by anything), not on every update.

**`import.meta.hot.invalidate(msg?)`:** An action (not a hook) that forces the current module's importers to be re-evaluated. Used inside `accept` when a hot swap is impossible at runtime.

**`hotUpdate` hook:** A Vite plugin hook called for each file change in each environment. It can read the changed file, inspect affected modules, return a custom module list, or send custom WebSocket events. Supersedes the older `handleHotUpdate` hook (deprecated in Vite 6).

**`handleHotUpdate` hook:** The predecessor to `hotUpdate`, deprecated as of Vite 6. Functioned similarly but was not environment-aware. Check current Vite docs for removal timeline.

**Custom HMR event:** An arbitrary message sent over the HMR WebSocket via `server.hot.send({ type: 'custom', event: 'name', data })` from the server and received on the client with `import.meta.hot.on('name', handler)`.

**`vite:beforeFullReload`:** A built-in HMR event fired by Vite's client runtime just before a full page reload occurs. Useful for diagnostic logging.

**React Fast Refresh:** The HMR strategy used by `@vitejs/plugin-react`. It patches React component definitions in place and preserves hook state without unmounting, but requires component files to export only React components.

**`ModuleNode` / `EnvironmentModuleNode`:** The internal data structure representing a module in Vite's module graph. Used by plugin hooks and accessible via `server.moduleGraph`.

---

## Going deeper

The natural next step from mastering HMR is understanding the two non-app build targets: **SSR** and **library mode**. In an SSR setup, there are actually *two* module graphs — one for the server, one for the client — and HMR must update both correctly. The `ModuleRunner` / `Environment API` (the newer approach that is replacing `ssrLoadModule`) is where the hot-update pipeline becomes environment-aware in a first-class way.

**Rung 9** (SSR, Library Mode, and Multi-Target Builds) starts exactly there: how Vite splits server and client module graphs, how `ssrLoadModule` works and why it is being replaced by the `ModuleRunner`/`Environment API`, and how library mode configures the build for package publication rather than app deployment. The mental model you built here — module graph, boundaries, environment-awareness — is exactly the foundation rung 9 builds on.

---

*Factual references: [Vite HMR API docs](https://vite.dev/guide/api-hmr) · [Vite Plugin API docs](https://vite.dev/guide/api-plugin) · [hotUpdate hook migration](https://vite.dev/changes/hotupdate-hook)*
