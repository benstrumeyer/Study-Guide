# React Conventions

> The rules a strong team enforces in code review. Every entry is a rule, the reason it exists, and where it earns it, a before/after. Written against React 19 with TypeScript; version-specific claims are marked.

Conventions are not taste. A convention earns its place when it removes a class of bug, removes an argument, or makes a diff readable by someone who did not write it. If a rule below cannot be defended on one of those three grounds, drop it from your codebase.

## File and folder structure

**Organise by feature, not by kind.** A `components/`, `hooks/`, `utils/` top-level split scales to about twenty files and then becomes a directory of strangers. Feature folders keep the blast radius of a change inside one directory and make deletion trivial.

```
src/
  features/
    checkout/
      CheckoutPage.tsx
      PaymentMethodList.tsx
      usePaymentMethods.ts
      checkout.queries.ts
      checkout.types.ts
      __tests__/CheckoutPage.test.tsx
    orders/
  shared/
    ui/          # Button, Dialog — no feature knowledge
    lib/         # formatCurrency, invariant
  app/           # router, providers, entry
```

**Colocate until it hurts.** A helper used by exactly one component lives in that component's file, or beside it. Promote to `shared/` on the second consumer, not on the first speculative one. Premature promotion creates a shared module that nobody owns and everybody is afraid to change.

**One exported component per file, and the file is named after it.** `PaymentMethodList.tsx` exports `PaymentMethodList`. Small private subcomponents may live in the same file when they are not used elsewhere and the file stays short. Why: search, stack traces and lazy imports all key off the filename, and a file exporting three components has three reasons to change.

**Do not use barrel files (`index.ts` re-exports) inside the app.** They defeat tree-shaking in many bundler configurations, create import cycles that surface as `undefined` at runtime rather than as a compile error, and make "who imports this?" unanswerable. They are acceptable at exactly one boundary: the public surface of a published package, or a design-system directory that is intentionally a single import point.

```ts
// Bad: shared/ui/index.ts re-exports 60 components; importing Button pulls the graph
import { Button } from '@/shared/ui'
// Good
import { Button } from '@/shared/ui/Button'
```

**Import direction is one-way.** `features/*` may import from `shared/*`; `shared/*` may never import from `features/*`; features may not import each other's internals. Enforce it with `eslint-plugin-import`'s `no-restricted-paths` or `eslint-plugin-boundaries` — a convention nobody can violate is worth ten a reviewer has to remember.

**Absolute imports from the app root.** `@/features/checkout/...` rather than `../../../`. Relative imports are fine within a feature folder, where they express genuine locality.

**Naming.** Component files `PascalCase.tsx`. Everything else `camelCase.ts` or `kebab-case.ts` — pick one and configure the linter. Test files sit in `__tests__/` or beside the file as `X.test.tsx`; be consistent, because a glob in CI depends on it.

## Component design

**Composition over configuration.** When a component grows a boolean or enum prop to select between layouts, you have discovered a second component. Configuration props multiply: three booleans is eight states, of which you have tested two.

```tsx
// Bad
<Card withHeader withFooter compact headerIcon={<Icon/>} footerAlign="right" />

// Good
<Card>
  <Card.Header><Icon/> Title</Card.Header>
  <Card.Body>...</Card.Body>
  <Card.Footer align="right">...</Card.Footer>
</Card>
```

**Take `children` before you take a `content` prop.** A `ReactNode` prop named `content` is `children` with worse ergonomics and no JSX highlighting. Use named `ReactNode` props (slots) only when there is more than one hole: `<Dialog title={...} actions={...}>`.

**Compound components for coupled parts.** Attach the parts to the parent (`Card.Header`) and share state through a private context. Throw a clear error when a part is used outside its parent — the alternative is a null-context crash three frames down.

```tsx
const TabsContext = createContext<TabsCtx | null>(null)
function useTabs() {
  const ctx = useContext(TabsContext)
  if (!ctx) throw new Error('Tabs.* must be rendered inside <Tabs>')
  return ctx
}
```

**Model mutually exclusive props as a discriminated union.** Optional props that are only valid together are a lie the type system will happily tell.

```tsx
// Bad
type Props = { variant: 'link' | 'button'; href?: string; onClick?: () => void }

// Good
type Props =
  | { variant: 'link'; href: string }
  | { variant: 'button'; onClick: () => void }
```

**Polymorphic `as` only for genuinely element-agnostic primitives** (`Box`, `Text`, a button that is sometimes a link). It costs real type complexity, so do not add it to feature components.

```tsx
type PolymorphicProps<E extends ElementType> = { as?: E } &
  Omit<ComponentPropsWithoutRef<E>, 'as'>

function Text<E extends ElementType = 'span'>({ as, ...rest }: PolymorphicProps<E>) {
  const Tag = as ?? 'span'
  return <Tag {...rest} />
}
```

**Prop spreading order is a contract.** Spread first, then your overrides, and merge `className`, `style` and handlers deliberately. Spreading last silently lets a caller break the component's invariants.

```tsx
// Good: caller can extend, component keeps control of what matters
<button
  type="button"
  {...rest}
  className={cn('btn', rest.className)}
  onClick={(e) => { rest.onClick?.(e); if (!e.defaultPrevented) select() }}
/>
```

Do not spread untyped data onto DOM elements. React 19 forwards unknown attributes to the DOM instead of dropping them, so a typo becomes a stray HTML attribute rather than a warning.

**Forward refs on anything wrapping a DOM node.** From React 19, `ref` is an ordinary prop on function components and `forwardRef` is no longer required; keep `forwardRef` in libraries that still support React 18. Either way the rule stands: a leaf UI component that cannot be measured or focused will block someone within a month.

**Container and presentational as a tendency, not a law.** Prefer components that fetch nothing and take data as props, plus a thin screen component that does the fetching. It makes the leaves trivially testable and easy to put in Storybook. Do not create an `XContainer` for every `X` out of ritual.

**Never define a component inside another component's body.** It is a new type on every render, so React unmounts and remounts the subtree, destroying its state and its DOM.

```tsx
// Bad
function Page() {
  const Row = () => <li/>          // new identity every render
  return <ul>{items.map(() => <Row/>)}</ul>
}
```

**Return early for loading and error states**; do not nest the happy path three ternaries deep. And guard with a boolean, not a number — `&&` renders `0`.

```tsx
{count && <Badge/>}      // renders "0" when count is 0
{count > 0 && <Badge/>}  // correct
```

## Naming

| Thing | Convention | Example |
|---|---|---|
| Component | `PascalCase`, noun phrase | `InvoiceRow` |
| Hook | `useX`, camelCase | `useInvoiceTotals` |
| Handler inside a component | `handleX` | `handleSubmit` |
| Event prop on a component | `onX` | `onSelect`, `onSubmit` |
| Boolean prop | `is` / `has` / `can` / `should` | `isDisabled`, `hasError` |
| Render prop | `renderX` | `renderEmpty` |
| Slot prop (`ReactNode`) | noun | `actions`, `title` |
| Context | `XContext`, hook `useX` | `ThemeContext` / `useTheme` |
| Module-scope constant | `SCREAMING_SNAKE` | `MAX_UPLOAD_BYTES` |

**Name event props after what happened, not after what the parent will do.** `onSelect`, not `onOpenModal` — the component does not know what the parent does next, and the second name is wrong the moment the parent changes.

**Do not prefix booleans with a negative.** `isDisabled` beats `notEnabled`; `!isDisabled` reads, `!notEnabled` does not.

**Do not abbreviate.** `props`, `ref`, `e` for event and `i` for index are the accepted exceptions. Everything else spelled out.

## Hooks

**The rules of hooks, and why they exist.** Hooks are matched to their state slot by call order within a component's hook list, not by name. A conditional or looped call shifts every subsequent slot, so `useState` returns another hook's value. This is why `eslint-plugin-react-hooks` is not optional — run it as an error, `exhaustive-deps` included.

**Custom hooks start with `use` and obey the same rules.** The prefix is what tells the linter to apply them; a helper named `getUser` that calls `useContext` is invisible to the linter and will break the first time someone calls it conditionally.

**One responsibility per hook, and return the smallest thing that works.** A `useTable` that fetches, sorts, paginates and persists to the URL is four hooks wearing a coat. Return an object with named fields when there is more than one value; return a tuple only when the caller is expected to rename, as with `useState`.

**Dependency arrays are not a suggestion.** Never silence `exhaustive-deps` with a comment; fix the cause.

| Symptom | Fix |
|---|---|
| Function dep changes every render | Define it inside the effect, hoist it out of the component, or `useCallback` it at the source |
| Object or array literal dep | Depend on the primitive fields, or memoise the object where it is created |
| You want "run once" but the effect reads live values | You want a ref or an event handler, not an effect |

**Stale closures.** An effect or callback captures that render's variables. When you need the latest value without re-subscribing, use a ref — adding the value to the deps tears the subscription down and rebuilds it on every change.

```tsx
function useLatest<T>(value: T) {
  const ref = useRef(value)
  useLayoutEffect(() => { ref.current = value })
  return ref
}

function useInterval(cb: () => void, ms: number) {
  const latest = useLatest(cb)
  useEffect(() => {
    const id = setInterval(() => latest.current(), ms)
    return () => clearInterval(id)
  }, [ms, latest])
}
```

React's `useEffectEvent` is the sanctioned version of this pattern; it remains experimental (canary) at the time of writing, so `useLatest` is the convention until it ships in a stable release.

**Do not use an effect to derive state.** Derive during render. An effect that sets state from props costs an extra render and can paint a stale frame first.

```tsx
// Bad
const [full, setFull] = useState('')
useEffect(() => setFull(`${first} ${last}`), [first, last])

// Good
const full = `${first} ${last}`
```

**Do not use an effect to respond to a user action.** Put it in the handler. Effects that watch a state flag to fire a request are untraceable and re-fire on remount.

```tsx
// Bad
useEffect(() => { if (submitted) send(form) }, [submitted])
// Good
function handleSubmit() { send(form) }
```

**Do not use an effect to reset state when a prop changes.** Give the subtree a `key` and let React remount it. This is the highest-leverage React idiom most teams do not use.

```tsx
// Bad: an effect clearing the draft whenever userId changes
// Good
<ProfileEditor key={userId} userId={userId} />
```

**Effects are for synchronising with something outside React**: subscriptions, timers, `window` listeners, imperative widgets, non-React stores, analytics on mount. Everything an effect creates, its cleanup destroys — no exceptions. StrictMode in development mounts, unmounts and remounts once, precisely so a missing cleanup fails loudly.

**Prefer `useSyncExternalStore` to a `useEffect` + `useState` subscription.** It is tear-free under concurrent rendering and takes an explicit server snapshot.

```tsx
const isOnline = useSyncExternalStore(
  (cb) => {
    addEventListener('online', cb); addEventListener('offline', cb)
    return () => { removeEventListener('online', cb); removeEventListener('offline', cb) }
  },
  () => navigator.onLine,
  () => true, // server snapshot
)
```

**`useLayoutEffect` only to read layout before paint.** It blocks paint and it warns during SSR. If you are not measuring, or not preventing a visible flash, use `useEffect`.

**`useReducer` when transitions are related.** Three `useState` calls that must always change together are one reducer. It also puts the state machine in one reviewable place and makes it testable without rendering.

**Refs are for values that must not trigger a render.** Do not read or write `ref.current` during render — React may render twice or discard the render. Do not use a ref to cache derived values that `useMemo` should own.

## State architecture

**Classify the state before choosing a tool.** Most state arguments are category errors.

| Category | Lives in | Notes |
|---|---|---|
| Server state | TanStack Query, RTK Query, router loader | Needs caching, staleness, revalidation, retries. `useState` + `useEffect` cannot provide these. |
| URL state | Query string or route params | Filters, tabs, pagination, sort, selected id. Shareable, back-button correct, survives reload. |
| Form state | `react-hook-form` or local state | A draft is not app state; it dies with the form. |
| Ephemeral UI state | `useState` in the owning component | Open/closed, hover, focus index. |
| Global client state | Zustand, Jotai or Redux with selectors | Only genuinely cross-cutting things: auth session, theme, feature flags, a command palette. |

**Co-locate state as low as it can go, then lift only to the nearest common ancestor.** State parked at the top of the tree re-renders the tree.

**Context is dependency injection, not a state manager.** Every consumer re-renders when the value changes, regardless of which field it reads. Two consequences:

1. **Split contexts by change rate.** A frequently-changing value and a stable API belong in different providers.
2. **Memoise the provider value**, or its identity changes every render and defeats the point.

```tsx
// Good: the dispatch context is stable, so dispatch-only consumers never re-render
const StateCtx = createContext<State | null>(null)
const DispatchCtx = createContext<Dispatch<Action> | null>(null)

function Provider({ children }: { children: ReactNode }) {
  const [state, dispatch] = useReducer(reducer, init)
  return (
    <DispatchCtx.Provider value={dispatch}>
      <StateCtx.Provider value={state}>{children}</StateCtx.Provider>
    </DispatchCtx.Provider>
  )
}
```

**Reach for an external store with selectors when a value is read widely and changes often.** Context has no selector; a store subscribes each component to only the slice it reads.

```tsx
const count = useStore((s) => s.items.length)  // re-renders only when the length changes
```

**Never copy server data into client state.** Copying a query result into `useState` creates two sources of truth, one of them stale. If you need to edit it, hold an explicit draft and reconcile on save.

**Never store derived data.** If it can be computed from existing state, compute it. Storing it means keeping two things in sync forever.

**Normalise collections you address by id**: an array of ids plus a record. Repeated `find` over an array during render is both slow and a source of identity churn.

## Performance

**Measure first, and measure the right thing.** The React DevTools Profiler tells you which components rendered and why. Render *count* and render *cost* are different problems with different fixes. Optimising without a profile is how codebases acquire four hundred `useCallback`s and no speedup.

**Fix render count before render cost, in this order:**

1. **Move state down.** If only a subtree cares, push the `useState` into that subtree.
2. **Lift content up as `children`.** Children created by the grandparent are not recreated when the parent's state changes, so they bail out with no `memo` at all. This is the cheapest optimisation in React.

```tsx
// Bad: <ExpensiveTree/> re-renders on every open/close
function Layout() {
  const [open, setOpen] = useState(false)
  return <div>{open && <Panel/>}<ExpensiveTree/></div>
}

// Good: passed in as children, unaffected by Layout's state
function Layout({ children }: { children: ReactNode }) {
  const [open, setOpen] = useState(false)
  return <div>{open && <Panel/>}{children}</div>
}
```

3. **`memo` at a genuine boundary.** `memo` compares props shallowly; wrapping a component whose parent hands it a fresh object or arrow function every render costs a comparison and saves nothing. Memoise the leaf *and* stabilise the props feeding it — both or neither.
4. **`useMemo` for expensive computations, and for referential stability that a memo boundary or a dep array depends on.** Not for `a + b`. Every memo costs memory and a dependency comparison, and React is permitted to throw the cache away.
5. **`useCallback` only when the identity is observed** — by a `memo` child, a dep array or a subscription.

**Virtualise anything past a few hundred rows** (`@tanstack/react-virtual`). No amount of memoisation makes five thousand mounted rows cheap.

**Keys must be stable, unique among siblings and derived from the data.** The array index is not a key: on insert, delete or reorder React matches the wrong element and state travels to the wrong row — the checkbox-follows-the-wrong-item bug. `Math.random()` as a key remounts everything on every render. If your data genuinely has no id, generate one when the item is created, not when it is rendered.

**Do not create objects, arrays or functions in JSX props on hot paths** where the child is memoised, because it defeats the memo. Everywhere else it is fine and readable; do not turn this into a religion.

**Split code at the route and at heavy widgets.** `React.lazy` plus `Suspense`, with a fallback sized to the real content so the layout does not jump.

**React Compiler changes the calculus, not the rules.** The compiler (React 19-era, an opt-in build plugin; treat its stability as still evolving) auto-memoises components and hooks, which makes most manual `useMemo` and `useCallback` redundant. It only works on code that follows the Rules of React — pure render, no mutation of props or state, no reading refs during render. The practical convention: write rule-abiding code, keep manual memoisation minimal, and if you adopt the compiler, delete manual memos rather than layering on top of them. It removes recomputation; it does not remove renders you asked for, so it will not rescue an architecture that re-renders the tree on every keystroke.

**`useTransition` and `useDeferredValue` for updates that must not block input.** Filtering a large list is the canonical case: keep the input state urgent, mark the list update as a transition.

## TypeScript in React

**Type props with a named `type` or `interface`, and do not annotate the component with `React.FC`.** `React.FC` adds nothing now that React 18 removed its implicit `children`, and it breaks generic components.

```tsx
// Bad
const Row: React.FC<RowProps> = ({ id }) => ...
// Good
function Row({ id }: RowProps) { ... }
```

**Extend DOM props with `ComponentPropsWithoutRef`.** Use `ComponentPropsWithRef` when the component forwards a ref, and `ComponentProps<typeof X>` to borrow another component's props.

```tsx
type ButtonProps = ComponentPropsWithoutRef<'button'> & {
  variant?: 'primary' | 'ghost'
}
```

**`children: ReactNode`.** Not `JSX.Element`, which excludes strings, arrays and null. Use `ReactElement` only when you genuinely require a single element and intend to `cloneElement` — and prefer not to `cloneElement` at all: it is effectively untypeable and breaks the moment a caller wraps the child.

**Generics in `.tsx` need the trailing comma**, or the parser reads `<T>` as JSX.

```tsx
const first = <T,>(xs: T[]): T | undefined => xs[0]
// a constraint disambiguates too: <T extends unknown>
```

**Prefer discriminated unions to optional-prop soup** and let the compiler narrow inside the body. Never use a bare `string` prop where a union of literals will do.

**`as const` for literal tuples and config objects**, so their types stay narrow.

```tsx
const STATUSES = ['draft', 'sent', 'paid'] as const
type Status = (typeof STATUSES)[number]
```

**Ban `any`; use `unknown` at boundaries and narrow.** Ban the non-null `!` except immediately after a check. Prefer type predicates to casts.

**Type event handlers from the element**, not by hand: `(e: React.ChangeEvent<HTMLInputElement>)`. If you find yourself writing `e: any`, you have attached the handler to the wrong element.

**Validate data crossing the network boundary at runtime** (Zod or equivalent) and derive the TypeScript type from the schema. A generated API type is a promise, not a guarantee.

## Data fetching with TanStack Query

**One `QueryClient`, created outside the component or in a lazy initialiser.** Creating it in the render body throws the cache away on every render.

```tsx
const queryClient = new QueryClient({
  defaultOptions: { queries: { staleTime: 30_000, retry: shouldRetry } },
})
export const App = () => (
  <QueryClientProvider client={queryClient}><Routes/></QueryClientProvider>
)
```

**Query keys come from a factory, never written inline.** Inline keys drift, and invalidation then silently misses.

```ts
export const invoiceKeys = {
  all: ['invoices'] as const,
  lists: () => [...invoiceKeys.all, 'list'] as const,
  list: (filters: InvoiceFilters) => [...invoiceKeys.lists(), filters] as const,
  details: () => [...invoiceKeys.all, 'detail'] as const,
  detail: (id: string) => [...invoiceKeys.details(), id] as const,
}
// invalidate every list, leave details alone:
queryClient.invalidateQueries({ queryKey: invoiceKeys.lists() })
```

**Every variable the query function reads must appear in the key.** The key *is* the cache identity; a missing variable serves another request's data.

**`staleTime` and `gcTime` answer different questions.** `staleTime` (default `0`) is how long data counts as fresh — while fresh, no refetch on mount, on window focus, or on reconnect. `gcTime` (default five minutes; called `cacheTime` before v5) is how long an unobserved cache entry survives before collection. Set `staleTime` deliberately per query family: reference data in minutes, dashboards in seconds, a live price at zero.

**`enabled` for dependent queries; never call the hook conditionally.**

```tsx
const { data: user } = useQuery({ queryKey: userKeys.me(), queryFn: fetchMe })
const { data: orders } = useQuery({
  queryKey: orderKeys.byUser(user?.id),
  queryFn: () => fetchOrders(user!.id),
  enabled: Boolean(user?.id),
})
```

**Pass the `signal` through to `fetch`.** Free cancellation of superseded requests; without it, a fast typist leaves a queue of in-flight requests racing to resolve, and the loser can win.

```ts
queryFn: ({ signal }) => fetch(url, { signal }).then(assertOk)
```

**`select` to narrow and transform**, so a component re-renders only when its slice changes. Keep the `select` function stable (module scope, or `useCallback`) or it recomputes on every render.

**Mutations invalidate; they do not hand-patch unless you have a measured reason.** `invalidateQueries` in `onSettled` is the default. Writing the server response into the cache with `setQueryData` is an optimisation you take when the response is authoritative and complete.

**Optimistic updates have four steps and the rollback is mandatory: cancel, snapshot, write, reconcile.**

```tsx
useMutation({
  mutationFn: renameInvoice,
  onMutate: async (next) => {
    await queryClient.cancelQueries({ queryKey: invoiceKeys.detail(next.id) })
    const previous = queryClient.getQueryData(invoiceKeys.detail(next.id))
    queryClient.setQueryData(invoiceKeys.detail(next.id),
      (old: Invoice) => ({ ...old, name: next.name }))
    return { previous }
  },
  onError: (_err, next, ctx) =>
    queryClient.setQueryData(invoiceKeys.detail(next.id), ctx?.previous),
  onSettled: (_d, _e, next) =>
    queryClient.invalidateQueries({ queryKey: invoiceKeys.detail(next.id) }),
})
```

Skipping `cancelQueries` is the classic bug: an in-flight refetch resolves after your optimistic write and stomps it.

**Retry policy must skip 4xx.** The default retries three times with exponential backoff, which turns a 403 into four 403s and a slow error state.

```ts
const shouldRetry = (failureCount: number, error: unknown) => {
  const status = (error as HttpError).status
  if (status && status >= 400 && status < 500 && status !== 408 && status !== 429) return false
  return failureCount < 3
}
```

**Throw on non-2xx inside `queryFn`.** `fetch` does not reject on 4xx or 5xx; a query that resolves with an error body puts the error in `data` and reports success.

**Use the v5 status names.** `isPending` means "no data yet", `isFetching` means "a request is in flight", `isError`/`isSuccess` are terminal. In v5 `isLoading` is the narrower "pending and fetching for the first time" — usually not the flag you want for a skeleton on a cached screen.

**Query hooks live in the feature, not in the component.** `useInvoice(id)` wraps `useQuery` with the key, the fetcher and the `select`; components import the hook. This is what makes swapping the transport a one-file change.

**Prefetch on intent** — row hover, route match — rather than after mount. Use `placeholderData: keepPreviousData` for paginated tables so the table does not blank between pages.

## Forms

**Uncontrolled by default for anything non-trivial**; `react-hook-form` with a Zod resolver. Controlling every keystroke re-renders the whole form on a twenty-field page.

**One schema, two uses.** The Zod schema validates the form and types the payload. Do not maintain a separate TypeScript interface for the same shape.

**Validate on blur, then revalidate on change after the first error.** Validating from the first keystroke shouts at a user who is still typing their email address.

**Disable submit while submitting, and reset from the server response rather than from the local draft.** Otherwise server-side normalisation (a trimmed name, a canonicalised phone number) is invisible until reload.

**Errors belong next to the field**, wired with `aria-describedby` and `aria-invalid`. A summary at the top of a long form is an addition, not a replacement.

**Never hang a submit handler off a `div`.** Use `<form onSubmit>` so Enter submits and the browser's own semantics apply.

## Error boundaries and Suspense

**Error boundaries go at meaningful blast-radius boundaries**: the app shell, each route, and any widget that can fail independently (a chart, an embedded third party). A single boundary at the root means any error blanks the app.

**Use `react-error-boundary` rather than hand-rolling one**, unless you need something specific; it gives you `resetKeys`, `onReset` and a `fallbackRender` that receives the error.

**Error boundaries do not catch** errors thrown in event handlers, in async callbacks, during SSR, or by the boundary itself. Handle those where they happen. For query errors, opt in deliberately with `throwOnError` so the boundary sees them.

```tsx
<QueryErrorResetBoundary>
  {({ reset }) => (
    <ErrorBoundary onReset={reset} fallbackRender={({ resetErrorBoundary }) => (
      <RetryPanel onRetry={resetErrorBoundary} />
    )}>
      <Suspense fallback={<TableSkeleton rows={10} />}><Invoices/></Suspense>
    </ErrorBoundary>
  )}
</QueryErrorResetBoundary>
```

**Suspense boundaries go where you want a loading shape, not where you happen to fetch.** A boundary too high blanks the page; a boundary per row produces a flicker storm. One per meaningful region, with a skeleton matching the final layout so nothing shifts.

**Log the error with context, then show a recoverable UI.** A fallback that says "Something went wrong" with no retry is a dead end.

## Accessibility

**Semantic elements first.** `<button>`, `<a href>`, `<nav>`, `<ul>`, `<label>`, `<dialog>`. Every ARIA attribute you add is a promise you must now keep by hand — focus, keyboard, state — that the native element keeps for free. The first rule of ARIA is not to use ARIA.

```tsx
// Bad: no keyboard, no focus, no role
<div onClick={save}>Save</div>
// Good
<button type="button" onClick={save}>Save</button>
```

**Always set `type` on buttons inside a form.** The default is `submit`, so a "Cancel" button submits the form.

**Every input has a programmatic label** — a `<label htmlFor>` bound with `useId`, or `aria-label` where a visible label genuinely does not exist. A placeholder is not a label; it disappears exactly when the user needs it.

**Manage focus on route change, on dialog open and on dialog close.** Move focus into the dialog, trap it while open, return it to the trigger on close. Use Radix or React Aria rather than reimplementing a focus trap.

**Never remove focus outlines without replacing them.** `:focus-visible` is the styling hook.

**Images take meaningful `alt`, or `alt=""` when decorative.** A missing `alt` announces the filename.

**Announce async results.** A live region (`role="status"`, `aria-live="polite"`) for "Saved", "3 results" and validation summaries. Assertive only for genuine interruptions.

**Colour is never the only signal.** Pair it with text or an icon, and check contrast at 4.5:1 for body text.

**Run `eslint-plugin-jsx-a11y` as errors and `axe` in the test suite.** Automated checks catch roughly a third of real issues — and that third is exactly the part that should never reach a human reviewer.

## Testing

**Test what the user observes, not the implementation.** A test that asserts a mock was called with certain arguments passes when the feature is broken and fails when you rename a function. Assert on rendered output and on the state of the world: the request that went out, the row that disappeared.

**Query priority, in order.** `getByRole` with an accessible `name` first; then `getByLabelText`, `getByPlaceholderText`, `getByText`, `getByDisplayValue`; then `getByAltText` and `getByTitle`; `getByTestId` last. Role queries fail when the component stops being accessible, which is a feature, not friction.

**`getBy` throws, `queryBy` returns null, `findBy` is async.** Use `getBy` when it must already exist, `queryBy` only to assert absence, `findBy` for anything that appears after an await. Never wrap `getBy` in `waitFor` where `findBy` will do.

```tsx
// Bad
expect(queryByText('Saved')).toBeInTheDocument()
// Good
expect(await screen.findByText('Saved')).toBeInTheDocument()
expect(screen.queryByText('Error')).not.toBeInTheDocument()
```

**`userEvent` over `fireEvent`.** `fireEvent.click` dispatches one event; a real click is pointerdown, mousedown, focus, mouseup and click, and `userEvent` respects `disabled` and `pointer-events`. Set it up once per test with `const user = userEvent.setup()`.

**A fresh `QueryClient` per test, with `retry: false`.** A shared client leaks cache between tests; retries turn a failing-request assertion into a timeout.

```tsx
const renderWithQuery = (ui: ReactNode) => {
  const client = new QueryClient({ defaultOptions: { queries: { retry: false } } })
  return render(<QueryClientProvider client={client}>{ui}</QueryClientProvider>)
}
```

**Mock at the network boundary with MSW, not by mocking modules.** Mocking your own `api.ts` tests that you called your own function. MSW exercises the request that actually goes out, and the same handlers can serve Storybook and local dev.

**No snapshot tests of whole components.** They assert nothing in particular, they are approved unread, and they break on whitespace. Small inline snapshots of meaningful output are fine.

**Do not test `useState` in isolation.** Test the component. Use `renderHook` only for a genuinely reusable hook with no natural component to test it through.

**One `describe` per component; name tests as behaviour** — `shows a validation error when email is missing`, not `test 1`.

**Cover journeys with a different tool.** Component tests for logic and states, Playwright for the two or three critical journeys. Do not simulate a whole checkout in jsdom.

## Complexity limits

These numbers are review triggers, not build failures. A file over the limit is a prompt to ask "what are the two things this does?" — occasionally the honest answer is "one thing, verbosely".

| Metric | Trigger | Reason |
|---|---|---|
| Component file | ~200 lines | Beyond this the JSX and the logic no longer fit in one head |
| Component function body | ~80 lines | Split the JSX into subcomponents, or extract a hook |
| Hooks in one component | ~8 | A dozen hooks is a container with undeclared responsibilities |
| Props on one component | ~8, excluding spread DOM props | Suggests configuration where composition belongs |
| JSX nesting depth | 4 | Deeper and the structure is invisible; extract |
| Cyclomatic complexity per function | 10 | Standard threshold; enforce with ESLint's `complexity` rule |
| `useEffect` per component | 2 | Three effects almost always means derived state or handler logic in the wrong place |

**Rule of thumb:** a component should be describable in one sentence with no "and". If the sentence needs an "and", the second clause is another component or another hook. Apply this before the line count, because a 60-line component doing three things is worse than a 250-line form doing one.

## Tooling baseline

- ESLint with `eslint-plugin-react-hooks` (`rules-of-hooks` and `exhaustive-deps` both as errors), `jsx-a11y`, and import boundaries. Warnings that live permanently on screen are warnings nobody reads: errors or nothing.
- TypeScript `strict: true`, plus `noUncheckedIndexedAccess`. Without the latter, `arr[0]` is typed as present when it is not.
- Prettier for formatting, and never argue about it in review.
- `typecheck`, `lint` and `test` all run in CI on every pull request and block merge. A convention that is not enforced is a preference.
