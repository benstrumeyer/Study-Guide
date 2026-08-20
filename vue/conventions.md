# Vue Conventions

> The rules a strong team enforces in code review. Written against Vue 3 with `<script setup>`, TypeScript and Vite; version-dependent claims are marked. Options API is treated as legacy — fine in files that already use it, not for new work.

Vue gives you more than React does: a compiler that sees your template, a reactivity system that tracks dependencies for you, and a component format that keeps markup, logic and styles together. The failure mode is different too. React teams over-render; Vue teams over-watch — building chains of watchers that write state that triggers other watchers, until nobody can say what caused what.

## Single-file component structure

**Block order is `<script setup>`, `<template>`, `<style>`.** Fixed, in every file. The official style guide is agnostic; consistency is what matters, and script-first matches the order in which a reader needs the information — what does this component take, then what does it draw.

**`<script setup>` is the default for new components.** It is less code, it gives better type inference, it compiles bindings into the render function rather than exposing them through a proxy, and it is the only form with first-class compiler macros. Reach for `defineComponent` with a `setup()` return only when you need a runtime option `<script setup>` cannot express, in which case use a second, plain `<script>` block alongside it.

```vue
<script lang="ts">
// only for options that must exist at module scope
export default { inheritAttrs: false }
</script>

<script setup lang="ts">
const props = defineProps<{ invoiceId: string }>()
</script>
```

**`<style scoped>` by default.** Unscoped global styles in a component are a cross-component action at a distance. Use `:deep()` sparingly and deliberately when you must reach into a child; a file full of `:deep()` means the child needs a prop or a slot, not a selector.

**One component per file, named after the file.** `InvoiceRow.vue` is `InvoiceRow`. The compiler infers the name from the filename for devtools and recursion, so the filename is load-bearing.

**No `<style>` without `scoped` or `module` except in a dedicated global stylesheet.** Design tokens live in CSS custom properties in one place, not duplicated per component.

## Naming

| Thing | Convention | Example |
|---|---|---|
| Component file | `PascalCase.vue`, multi-word | `InvoiceRow.vue`, `TheHeader.vue` |
| Component in template | `<PascalCase />` | `<InvoiceRow />` |
| Base / presentational primitives | Shared prefix | `BaseButton`, `AppButton` |
| Single-instance components | `The` prefix | `TheSidebar`, `TheNavbar` |
| Tightly coupled children | Parent name as prefix | `InvoiceListItem`, not `ListItem` |
| Prop declaration | `camelCase` | `invoiceId` |
| Prop in template | `kebab-case` | `:invoice-id="id"` |
| Emitted event | `camelCase` in `defineEmits`, `kebab-case` in template | `defineEmits<{ updateTotal: [n: number] }>` / `@update-total` |
| Composable | `useX.ts` | `useInvoiceTotals.ts` |
| Store | `useXStore` | `useCartStore` |

**Component names must be multi-word** — `Item.vue` collides with current or future HTML elements, which are always single-word. `App` and `The*` singletons are the sanctioned exceptions.

**PascalCase in single-file components, always.** The template compiler resolves it; only in-DOM templates need kebab-case, and you should not be using in-DOM templates.

**Prefix tightly coupled children with the parent's name.** `InvoiceListItem` sorts next to `InvoiceList` in the directory and announces that it is not reusable. A generic `ListItem` that reads `InvoiceList`'s context is a trap.

## Props and emits

**Declare props with types, not with the runtime object form**, unless you need runtime validation the type system cannot express.

```ts
const props = withDefaults(
  defineProps<{
    invoiceId: string
    variant?: 'compact' | 'full'
    rows?: Row[]
  }>(),
  { variant: 'full', rows: () => [] },
)
```

Vue 3.5+ also offers reactive props destructure, where destructured props stay reactive and can carry defaults inline. It is stable from 3.5; use it consistently or not at all, because a codebase where half the files destructure and half do not is a codebase where nobody knows whether `variant` is reactive.

```ts
// Vue 3.5+, reactive props destructure
const { variant = 'full', rows = [] } = defineProps<{ ... }>()
```

**Object and array defaults must be factory functions** in the runtime form (`() => []`), or every instance shares one object. `withDefaults` enforces this in types.

**Props are one-way and must never be mutated.** The parent owns the value; mutating a prop desyncs it on the next parent render and warns. If the child needs to change it, emit; if the child needs a local editable copy, make the copy explicit.

```ts
// Bad
props.rows.push(newRow)
// Good
const emit = defineEmits<{ addRow: [row: Row] }>()
emit('addRow', newRow)
```

**Declare every emitted event with `defineEmits`.** Undeclared events fall through as native listeners on the root element via `$attrs`, so `@click` fires twice and nobody knows why. Declaring also gives you type-checked payloads.

```ts
const emit = defineEmits<{
  select: [id: string]
  'update:modelValue': [value: string]
}>()
```

**`v-model` conventions.** `defineModel()` (stable from 3.4) is the correct way to implement it — it declares the prop and the event and gives you a writable ref.

```vue
<script setup lang="ts">
const model = defineModel<string>({ required: true })
const open = defineModel<boolean>('open', { default: false })
</script>
<template><input v-model="model" /></template>
```

Name multiple models after what they are (`v-model:open`, `v-model:query`), and use `v-model` unnamed only for the component's single primary value.

**Prop count is a design signal.** Past roughly eight, you have a configuration object or a missing sub-component. Past two booleans, you probably have a variant union.

**Set `inheritAttrs: false` and bind `$attrs` explicitly** whenever the root element is not the element a caller means to target — a wrapper `div` around an `input`, for example. Otherwise `class`, `id` and listeners land on the wrapper.

## Reactivity

**`ref` is the default; `reactive` is the exception.** Reasons, in order of how often they bite:

1. `reactive` cannot hold a primitive, so half your state cannot use it and you end up with both anyway.
2. Destructuring a `reactive` object loses reactivity silently — no error, just a value that never updates.
3. Reassigning a `reactive` object (`state = newState`) breaks the proxy identity and every existing binding.
4. `ref` is uniform: `.value` in script, auto-unwrapped in templates, and works for objects too.

```ts
// Bad
const state = reactive({ query: '', page: 1 })
const { query } = state          // dead — a plain string copy

// Good
const query = ref('')
const page = ref(1)
```

`reactive` is defensible for a fixed, never-reassigned bag of related values that is always accessed through the object. That is a narrow case.

**`.value` in script, never in template.** Templates unwrap top-level refs. A ref nested inside a plain object is *not* unwrapped in a template — another reason to keep refs flat.

**`shallowRef` for large immutable payloads and for non-reactive third-party instances.** Deep reactivity walks the whole object on creation and on write; for a 10,000-row dataset that you replace wholesale, `shallowRef` plus reassignment is dramatically cheaper and semantically correct.

```ts
const rows = shallowRef<Row[]>([])
rows.value = await fetchRows()      // triggers; mutating rows.value[0] would not
```

**`markRaw` for anything that must never be proxied** — a chart instance, a map, a WebSocket, a class with private fields. Making these reactive is at best wasted work and at worst a crash, because the proxy breaks identity checks and private field access.

**`computed` over `watch` for anything derived.** A computed is pull-based, cached, lazily evaluated, and its dependency graph is explicit. A watcher that sets a ref is a computed written with extra steps and an extra tick of staleness.

```ts
// Bad
const total = ref(0)
watch(items, () => { total.value = items.value.reduce((a, i) => a + i.price, 0) })
// Good
const total = computed(() => items.value.reduce((a, i) => a + i.price, 0))
```

**Computeds must be pure and side-effect free.** No fetching, no mutation, no writing other refs. They may run at unexpected times and may not run at all.

**Writable computeds only for genuine two-way transforms** (a formatted input, a `v-model` adapter). A writable computed whose setter does anything other than write its source is a watcher in disguise.

**`watch` for side effects triggered by a specific source; `watchEffect` when the dependencies are obvious and numerous.** `watch` is explicit about what it observes, gives you the old value, and can be lazy or immediate. `watchEffect` tracks whatever it touched on its first run, which means adding a conditional read can silently change what it observes. Default to `watch`.

```ts
watch(
  () => props.invoiceId,          // getter source — required for a prop or reactive field
  (id, prevId, onCleanup) => {
    const ac = new AbortController()
    onCleanup(() => ac.abort())
    void load(id, ac.signal)
  },
  { immediate: true },
)
```

**Watch sources must be a ref, a getter, or an array of them.** `watch(props.invoiceId, ...)` watches a plain string and never fires — the single most common Vue reactivity bug. Pass `() => props.invoiceId`.

**`deep: true` is a smell.** It walks the whole structure on every change and tells you nothing about what changed. Watch the specific getter you care about. If you genuinely need deep watching of a large object, ask why that object is one unit of state.

**Flush timing.** `flush: 'pre'` (the default) runs before the component re-renders, so the DOM is stale inside the callback. `flush: 'post'` runs after — this is what you want when you need to read the DOM. `flush: 'sync'` fires synchronously on every change and is almost always wrong; it defeats batching.

```ts
watch(items, () => { measureList() }, { flush: 'post' })
```

**`nextTick` when you must act after the DOM updates from an imperative path** (focus a newly rendered input). Prefer a `post`-flush watcher or a template ref callback when there is one.

**Stop watcher cascades.** If a watcher writes state that another watcher observes, you have an implicit state machine with no name. Refactor to: computeds for derivations, one watcher at the edge that performs the side effect, and explicit functions for transitions. The test: can you say, in one sentence, what causes a given ref to change? If not, the cascade has already won.

**`toRef` / `toRefs` at composable boundaries.** `toRefs(props)` keeps reactivity when you pass individual props onward; `toRef(props, 'id')` for one. Do not use `toRefs` on a store — Pinia's `storeToRefs` exists for that and skips actions.

**Never mutate state during render.** Template expressions and computeds run during render; a method called from a template that writes a ref is an infinite loop waiting for the right data.

## Templates

**`v-for` always has a `:key`**, stable and derived from the data. Index keys break the same way they do in React: on insert or reorder, Vue patches the wrong element and component state, input values and transitions follow the wrong row.

```vue
<!-- Bad -->
<li v-for="(item, i) in items" :key="i">
<!-- Good -->
<li v-for="item in items" :key="item.id">
```

**Never put `v-if` and `v-for` on the same element.** In Vue 3, `v-if` has the higher priority, so it evaluates before the loop variable exists — a compile-time error if it references the item, and a needlessly re-evaluated condition if it does not. Filter in a computed, or move `v-if` to a wrapping `<template>`.

```vue
<!-- Bad -->
<li v-for="u in users" v-if="u.isActive" :key="u.id">
<!-- Good: filter where filtering belongs -->
<li v-for="u in activeUsers" :key="u.id">
<!-- Or, when the condition is about the list, not the item -->
<template v-if="hasUsers"><li v-for="u in users" :key="u.id"/></template>
```

**Extract complex expressions into computeds.** A template is for structure. Anything with a ternary chain, a `.filter().map()`, or a formatting call belongs in a named computed — it becomes testable, cached, and self-documenting.

```vue
<!-- Bad -->
{{ user.firstName.trim() + ' ' + user.lastName.trim().toUpperCase() }}
<!-- Good -->
{{ displayName }}
```

**One binding style, consistently: shorthand.** `:prop`, `@event`, `#slot`. Mixing `v-bind:` and `:` in the same codebase is noise.

**Attribute order follows the style guide** — `v-if`/`v-for`, then `key`/`ref`, then two-way bindings, then other props, then events, then content. Let the linter enforce it and stop discussing it.

**`v-html` is an XSS hole.** Never on user-supplied content. If a product requirement forces it, sanitise server-side, and note in a comment why it exists.

**Prefer `v-show` for frequent toggles of an always-mounted element, `v-if` for anything expensive or conditional in structure.** `v-show` toggles `display`; the component stays mounted and keeps its state and its subscriptions.

**Do not use `ref` on a child to reach into it as a matter of course.** A template ref for `focus()` or `scrollIntoView()` is fine; a template ref used to call the child's internal methods is a broken boundary. Use `defineExpose` to declare a deliberate, minimal imperative API when one is genuinely needed.

**`v-once` and `v-memo` are performance tools, not defaults.** See below.

## Composables

**Name them `useX`, put one responsibility in each, and return refs.** A composable is a function that uses reactivity — that is the whole contract. It does not have to be reusable to be worth extracting; extracting `useInvoiceFilters` from a 300-line screen is worth it for readability alone.

**Return refs, not unwrapped values.** Returning `count.value` returns a dead number. Return the ref, or return a `reactive` object only when the caller will never destructure.

```ts
export function useCounter(initial = 0) {
  const count = ref(initial)
  const increment = () => { count.value += 1 }
  return { count, increment }         // caller destructures; refs survive
}
```

**Accept refs, getters or plain values, and normalise with `toValue`.** `toValue` (3.3+) unwraps all three, which makes the composable work whether the caller passes a constant, a ref, or `() => props.id`.

```ts
export function useInvoice(id: MaybeRefOrGetter<string>) {
  const invoice = ref<Invoice>()
  watchEffect(async () => { invoice.value = await fetchInvoice(toValue(id)) })
  return { invoice }
}
```

**Call composables synchronously at the top of `setup`.** They register lifecycle hooks and effect scopes against the current instance; calling one after an `await`, inside a conditional, or in a callback either throws or silently leaks. The same discipline as React's rules of hooks, for the same underlying reason — an implicit "current instance".

**Clean up with `onScopeDispose`, not only with `onUnmounted`.** `onUnmounted` only exists inside a component; `onScopeDispose` works in any effect scope, so the composable stays usable inside a store, a detached scope, or another composable.

```ts
export function useEventListener(target: EventTarget, type: string, fn: EventListener) {
  target.addEventListener(type, fn)
  onScopeDispose(() => target.removeEventListener(type, fn))
}
```

**Use `effectScope` when you create effects outside a component** and need to dispose of them as a group.

**A composable that only wraps a fetch is usually a query hook.** Do not hand-roll caching, staleness and retries in a composable; that is what Vue Query is for.

**Composables live with the feature they serve.** `features/invoices/useInvoiceFilters.ts`, not a global `composables/` bin.

## State with Pinia

**Pinia, in setup-store form.** Setup stores read like a composable, type inference works without helper generics, and the same mental model applies.

```ts
export const useCartStore = defineStore('cart', () => {
  const items = ref<CartItem[]>([])
  const total = computed(() => items.value.reduce((a, i) => a + i.price * i.qty, 0))
  function add(item: CartItem) { items.value.push(item) }
  return { items, total, add }
})
```

**`storeToRefs` when destructuring state or getters; destructure actions directly.**

```ts
const cart = useCartStore()
const { items, total } = storeToRefs(cart)   // stay reactive
const { add } = cart                          // actions are plain functions
```

**Choose between store, composable and props on ownership, not on convenience:**

| Need | Use |
|---|---|
| One shared instance across the app, survives route changes | Store |
| Per-consumer instance of some logic | Composable |
| Data one parent owns and a child renders | Props and emits |
| Server data | Vue Query, not a store |

**Never mirror server data into a store.** It is the same two-sources-of-truth mistake as on React, and Pinia gives you none of the caching or revalidation you will then have to write.

**Stores are flat and feature-scoped.** One `useAuthStore`, one `useCartStore`. A single `useAppStore` becomes an unreviewable global.

**Mutate state inside actions, not from components.** Pinia allows direct mutation and it is convenient; it also means "who set this?" has no answer. Actions give you a name in devtools and a place for invariants.

## Slots

**Slots are Vue's composition primitive; use them before you add configuration props.** The same argument as React's `children`: a named `ReactNode`-shaped prop is a slot with worse ergonomics.

```vue
<Card>
  <template #header><h2>{{ title }}</h2></template>
  <p>Body</p>
  <template #footer><Button @click="save">Save</Button></template>
</Card>
```

**Scoped slots to let a parent render a child's data.** This is how you build a `DataTable` that owns fetching, sorting and virtualisation while the caller owns every cell.

```vue
<!-- DataTable.vue -->
<tr v-for="row in visibleRows" :key="row.id">
  <slot name="row" :row="row" :isSelected="isSelected(row.id)" />
</tr>

<!-- caller -->
<DataTable :rows="rows">
  <template #row="{ row, isSelected }">
    <td><Checkbox :checked="isSelected" /></td>
    <td>{{ row.name }}</td>
  </template>
</DataTable>
```

**Provide a default slot content for optional slots** rather than making the caller handle an empty case.

**`useSlots()` and `$slots.x` to branch on presence** — render the header wrapper only if a header slot was passed, so an unused slot does not leave an empty bordered box.

**Prefer slots to render functions.** A component that takes a function prop returning VNodes is fighting the template compiler and loses all its optimisations.

**`provide` / `inject` for implicit trees that are genuinely deep** (a form context, a theme, a compound component's shared state), typed with an `InjectionKey`, and never as a substitute for props two levels down.

```ts
export const FormCtx: InjectionKey<FormContext> = Symbol('FormCtx')
// child
const form = inject(FormCtx)
if (!form) throw new Error('FormField must be used inside <Form>')
```

Provide refs or `readonly()` wrappers, not raw values, and keep mutation in the provider by also providing the mutator function.

## Data fetching with TanStack Vue Query

Everything in the React conventions about key factories, `staleTime` versus `gcTime`, `enabled`, `signal`, invalidation, the four-step optimistic update and skipping retries on 4xx applies unchanged. Two things are specific to Vue and both are the source of the same class of bug.

**Any option that depends on reactive state must be a getter or a computed.** Vue Query reads the options object once at setup unless the value is reactive. Passing `queryKey: ['invoice', props.id]` captures the id at setup time, and the query never refetches when the prop changes — no error, no warning, a screen that shows the first invoice forever.

```ts
// Bad — key captured once
const q = useQuery({
  queryKey: ['invoice', props.invoiceId],
  queryFn: () => fetchInvoice(props.invoiceId),
})

// Good — reactive key and reactive enabled
const q = useQuery({
  queryKey: computed(() => invoiceKeys.detail(props.invoiceId)),
  queryFn: ({ signal }) => fetchInvoice(props.invoiceId, signal),
  enabled: computed(() => Boolean(props.invoiceId)),
})
```

The same applies to `enabled`, `staleTime` and anything else you derive from props, route params or store state. Make the whole options object a getter if that is simpler:

```ts
const q = useQuery(() => ({
  queryKey: invoiceKeys.detail(route.params.id as string),
  queryFn: ({ signal }) => fetchInvoice(route.params.id as string, signal),
}))
```

**Vue Query returns refs, so derive with `computed`, not with `select`.** `select` exists and works, but in Vue the idiomatic and cheaper transform is a computed over `data` — it is cached, it is visible in devtools, and it does not need a stable function identity.

```ts
const { data } = useQuery({ queryKey: invoiceKeys.lists(), queryFn: fetchInvoices })
const overdue = computed(() => data.value?.filter((i) => i.dueAt < Date.now()) ?? [])
```

**Unwrap in the template, not in script.** `data` is a ref; `data.value` in script, `data` in template. A `v-if="isPending"` guard before touching `data` avoids optional chaining through the whole template.

**Install the plugin once with sane defaults**, and set `VueQueryPlugin` options rather than repeating `staleTime` in every call site.

**Query composables live in the feature** — `useInvoice(id)` wrapping `useQuery` with the key factory and the fetcher — exactly as on React. Components never construct a query key.

**With Nuxt, decide once between `useFetch`/`useAsyncData` and Vue Query and do not mix them for the same resource.** Nuxt's own composables handle SSR payload transfer; Vue Query needs `hydrate`/`dehydrate` wiring to do the same. Two caches over one endpoint is two truths.

## Performance

**The compiler already does most of it.** Vue 3 hoists static VNodes, patch-flags dynamic bindings so the diff only visits what can change, and (from 3.4) caches inline handlers. Vue 3.5's reactivity rewrite reduced memory and improved large-array performance. Do not hand-optimise what the compiler handles; profile first with the Vue DevTools performance timeline.

**`shallowRef` for large lists and large immutable payloads.** Deep reactivity is proportional to object size. This is the single biggest lever on data-heavy screens.

**`v-memo` for expensive lists whose rows rarely change.** It skips the sub-tree update entirely when the dependency array is unchanged — more aggressive than a patch-flag diff. It is easy to get wrong: a missing dependency means the row silently never updates. Use it only on a measured hot list.

```vue
<div v-for="row in rows" :key="row.id" v-memo="[row.id, row.updatedAt, row.id === selectedId]">
```

**`v-once` for genuinely static sub-trees** that contain interpolations evaluated once (a rendered legal notice, a static footer built from config).

**Virtualise past a few hundred rows** (`vue-virtual-scroller`, `@tanstack/vue-virtual`). No amount of memoisation makes thousands of mounted components cheap.

**`defineAsyncComponent` plus route-level lazy imports** for code splitting. Give async components a `loadingComponent` with the right dimensions so the layout does not shift.

**Keep expensive components out of `<KeepAlive>` unless you want their state and their subscriptions to persist.** `KeepAlive` is a memory decision as much as a speed one; pair it with `include`/`max` and use `onActivated`/`onDeactivated` for work that must follow visibility.

**Avoid deep watchers and giant `reactive` trees on hot paths** — both walk structures proportional to their size on every change.

**Vapor mode is not yet a convention.** It is Vue's compile-to-direct-DOM output with no virtual DOM, shipping incrementally and experimental in the 3.6 line at the time of writing, opt-in per component. Treat it as something to evaluate, not to adopt across a codebase: check the version you are on for exactly what is supported, particularly around mixing vapor and non-vapor components. Writing idiomatic `<script setup>` with `ref`-based state is the best preparation for it either way.

## TypeScript

**`lang="ts"` on every `<script setup>`, and `vue-tsc` in CI.** The IDE (Volar / the official Vue extension) type-checks templates; `vue-tsc --noEmit` is what makes that a merge gate rather than a suggestion.

**Type props and emits with the generic form** (`defineProps<T>()`, `defineEmits<T>()`), which needs no runtime declaration and gives exact payload types. Use the object form only when you need runtime validators.

**Generic components** with `<script setup lang="ts" generic="T">` (stable from 3.3) for `DataTable`, `Select` and other container components.

```vue
<script setup lang="ts" generic="T extends { id: string }">
defineProps<{ rows: T[]; renderKey: keyof T }>()
const emit = defineEmits<{ select: [row: T] }>()
</script>
```

**Type template refs by their element or component.**

```ts
const input = ref<HTMLInputElement | null>(null)
const table = ref<InstanceType<typeof DataTable> | null>(null)
```

From 3.5, `useTemplateRef('name')` is the preferred form and matches by the `ref` attribute string rather than by variable name.

**`InjectionKey<T>` for every `provide`/`inject` pair.** Untyped injection returns `unknown` at best and `any` in practice.

**Type the store's state explicitly when inference is not enough** — particularly `ref<Item[]>([])`, which otherwise infers `never[]`.

**Validate API responses at runtime** and derive types from the schema, as on React. `vue-tsc` cannot check what the server sent.

**Ban `any`; `unknown` at the boundaries.** `strict: true`, plus `noUncheckedIndexedAccess`.

## Testing

**Vue Testing Library over bare `@vue/test-utils`** for component behaviour. Test Utils is the lower-level tool and invites implementation testing — `wrapper.vm.someInternal`, `setData`, asserting on emitted internals. Testing Library's queries force you to assert what a user can see.

```ts
const user = userEvent.setup()
render(InvoiceRow, { props: { invoice } })
await user.click(screen.getByRole('button', { name: 'Mark paid' }))
expect(await screen.findByText('Paid')).toBeInTheDocument()
```

**Same query priority as the React conventions**: role with an accessible name first, then label, then text; `getByTestId` last.

**Assert on emitted events as the component's public contract**, not on internal refs. `emitted()` is legitimate — it is the component's API.

**A fresh Pinia per test** (`createTestingPinia()`), and a fresh `QueryClient` with `retry: false`. Shared instances leak state between tests and produce order-dependent failures.

**Mock at the network boundary with MSW.** Stubbing your own API module tests that you called your own module.

**Await the DOM.** Vue batches updates, so an assertion immediately after an interaction reads the previous DOM. `await nextTick()`, or Testing Library's `findBy*`, which does the waiting for you. `userEvent` interactions are already awaited.

**Test composables directly only when they are genuinely standalone.** If one uses lifecycle hooks, mount it inside a trivial test component — calling it outside a component instance either throws or leaks.

**Vitest, not Jest**, for a Vite project — same transform pipeline, no second config to keep in sync.

**Playwright for the two or three journeys that matter.** Component tests for logic and states.

## Accessibility

**Semantic elements first, and Vue makes it easy to forget** because `<div @click>` compiles happily. It has no role, no keyboard handling and no focus.

```vue
<!-- Bad -->
<div class="btn" @click="save">Save</div>
<!-- Good -->
<button type="button" @click="save">Save</button>
```

**Every input has a `<label for>`** bound to a `useId()`-generated id (`useId` is available from Vue 3.5; otherwise use a counter or the component uid). A placeholder is not a label.

**Manage focus on route change and on dialog open and close.** Use `<dialog>` or a headless library (Radix Vue / Reka UI, Headless UI) rather than reimplementing a focus trap; getting one right is a week you do not have.

**`aria-*` only when the semantics genuinely run out** — a custom combobox, a tab set, a live-updating region. Every ARIA attribute is a promise about keyboard and state that you now have to keep manually.

**`aria-live` for async results.** A "Saved" toast that only exists visually does not exist for a screen reader.

**Keep transitions accessible.** Respect `prefers-reduced-motion` in `<Transition>` styles, and never convey state by motion alone.

**Run `eslint-plugin-vuejs-accessibility` as errors**, and `axe` in the component test suite.

## Complexity limits

Review triggers, not build failures.

| Metric | Trigger | Reason |
|---|---|---|
| `.vue` file total | ~250 lines across all blocks | Beyond this the three blocks stop fitting together in one head |
| `<template>` block | ~100 lines | Extract a child component or a slot |
| `<script setup>` block | ~120 lines | Extract a composable |
| `<style scoped>` block | ~80 lines | Extract to a shared class or a token |
| Props on one component | ~8 | Configuration where composition belongs |
| `watch` / `watchEffect` per component | 2 | A third usually means a derivation that should be a computed |
| Template nesting depth | 4 | Deeper and the structure is invisible |
| Cyclomatic complexity per function | 10 | Standard threshold, enforced by ESLint |

**Rule of thumb:** a component should be describable in one sentence with no "and". Two watchers and three computeds over unrelated concerns is two components. Apply this before the line count — a 60-line component doing three things is worse than a 250-line form doing one.

## Tooling baseline

- ESLint with `eslint-plugin-vue` on `flat/recommended`, plus `vuejs-accessibility`. Run the rules as errors.
- `vue-tsc --noEmit` in CI. Template type errors that only appear in the editor are template type errors nobody fixes.
- Prettier for formatting; never argue about it in review.
- Vite, with the official Vue extension in the editor. Take Volar's `takeOverMode` or its modern equivalent so there is one language service, not two disagreeing ones.
- `typecheck`, `lint` and `test` block merge. A convention that is not enforced is a preference.
