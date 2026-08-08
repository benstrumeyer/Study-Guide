# JSX and TypeScript Transforms
> **Babel as a syntax stripper**: Babel compiles JSX to function calls and erases TypeScript types — it does neither rendering nor type-checking.

**Tier:** Advanced  ·  **Lesson handle:** Set up a build that handles `.tsx` and `.jsx` through `@babel/preset-typescript` + `@babel/preset-react` (automatic runtime), demonstrate JSX lowering in the output, and prove Babel does not type-check by showing a deliberate type error compiles cleanly while `tsc --noEmit` flags it.

---

## Intuition

Imagine you are a printing press operator in 1850. A typesetter hands you a manuscript written partly in English and partly in shorthand notation that only certain compositors understand. Your job is not to understand the manuscript — not to check whether the arguments are logically sound or whether the shorthand is being used correctly. Your only job is to convert the shorthand symbols into plain English equivalents so that the press can print it. You are a mechanical translator, not an editor.

That is exactly what Babel does with JSX and TypeScript.

**JSX** is shorthand. `<Button color="red">Click me</Button>` is not valid JavaScript — no JavaScript engine in existence can parse it. Babel converts it into a plain function call: `React.createElement(Button, { color: "red" }, "Click me")` (or the newer `jsx(Button, { color: "red", children: "Click me" })` under the automatic runtime). The browser never sees angle brackets. It only ever sees function calls.

**TypeScript** is annotation. `: string`, `interface User { id: number }`, `as unknown`, `readonly` — none of these affect runtime behavior. When Babel processes a TypeScript file, it reads the file character by character, keeps everything that is valid JavaScript, and throws away everything that is a TypeScript annotation. It does this without knowing anything about your types. It does not know whether `user.id` is actually a number. It does not know whether you forgot to implement a required interface member. It does not care. It just erases the annotations and moves on.

This is both the source of Babel's speed advantage over `tsc` for emit-only work, and the source of the most common production bugs teams hit when they first adopt Babel for TypeScript: **the build passes; the types are wrong; the bug ships**.

Internalizing this distinction — Babel transforms syntax, `tsc` checks types — is the entire lesson. Everything else is plumbing.

---

## What's actually happening

### JSX: from angle brackets to function calls

When the Babel parser encounters a `.jsx` or `.tsx` file, the JSX plugin extends the parser's grammar to treat angle-bracket syntax as a first-class node type in the AST. The resulting AST node is called a `JSXElement`. It has a `openingElement`, optional `children`, and a `closingElement` — a tree of JSX-specific node types that JavaScript's own grammar does not define.

`@babel/preset-react` (or the underlying `@babel/plugin-transform-react-jsx`) then visits each `JSXElement` node and rewrites it as a `CallExpression`. Two compilation modes exist:

**Classic runtime** (the historical default):
```jsx
// Input
const el = <div className="box">Hello</div>;

// Output
const el = React.createElement("div", { className: "box" }, "Hello");
```
The classic mode requires `React` to be in scope on every file that uses JSX. That is why, before React 17, every file started with `import React from 'react'` — not because you called `React` anywhere visible, but because the compiled output would reference it.

**Automatic runtime** (current default):
```jsx
// Input
const el = <div className="box">Hello</div>;

// Output (Babel inserts this import automatically)
import { jsx as _jsx } from "react/jsx-runtime";
const el = _jsx("div", { children: "Hello", className: "box" });
```
With `runtime: "automatic"`, Babel inserts the import of `jsx` or `jsxs` (for elements with multiple children) at the top of the file. You no longer need to import React in every file just for the transform to work. This is the mode you should use for all new projects targeting React 17 or later (check the React docs for the minimum version that ships `react/jsx-runtime`).

**Fragments** (`<>...</>`) compile to `React.Fragment` calls under classic, or to the `Fragment` export from `react/jsx-runtime` under automatic.

**Development niceties**: When `development: true` is set (usually keyed off `NODE_ENV`), `@babel/preset-react` adds `__self` and `__source` props to each JSX element. These props carry the file path and line number where the element was defined, which is what powers React DevTools' "click to open in editor" feature and more precise stack traces in error overlays.

### TypeScript: erasure, not compilation

`@babel/preset-typescript` (or the underlying `@babel/plugin-transform-typescript`) does something conceptually simpler than you might expect: it strips everything that is TypeScript-only syntax, leaving valid JavaScript behind.

What gets stripped:
- Type annotations on variables, parameters, and return types: `: string`, `: User`, `: Promise<void>`
- Interface and type alias declarations: `interface Foo {}`, `type Bar = ...`
- Type-only imports and exports: `import type { Foo } from './types'`
- Generic type parameters on function calls: `identity<string>('hello')` → `identity('hello')`
- Type assertions: `value as string` → `value`, `<string>value` → `value`
- Non-null assertions: `user!.name` → `user.name`
- Access modifiers on class members: `private`, `protected`, `public`, `readonly` (the member remains; the modifier is removed)
- Abstract class and method markers
- Decorators with type-only semantics (see pitfalls)

What Babel's TypeScript plugin **cannot** do:
- Emit declaration files (`.d.ts`). There is no type information to emit from.
- Check whether a type assertion is valid.
- Evaluate `const enum` members (more on this below).
- Understand `namespace` merging at the type level.
- Run any TypeScript compiler diagnostic.

The practical result: every TypeScript file Babel processes compiles in **isolation**. The plugin has no project-wide context. It cannot follow imports to understand what type a value has. It cannot resolve ambient declarations. It operates purely on the syntax of the single file in front of it, which is exactly what makes it fast and exactly what makes it dangerous if used without a separate type-checking pass.

### The isolatedModules constraint

Because Babel compiles files one at a time, any TypeScript feature that requires cross-file type information to emit correctly is off-limits. The TypeScript compiler has a flag, `--isolatedModules`, that enforces this same constraint: it makes `tsc` itself error on code that would be unsafe to compile in isolation.

You should always enable `"isolatedModules": true` in your `tsconfig.json` when using Babel as the TypeScript emitter. This turns the invisible footgun into a visible compile-time error — from `tsc`, not from Babel.

The most common isolatedModules violations:
- Re-exporting a type without the `type` keyword: `export { Foo }` when `Foo` is a type. Safe form: `export type { Foo }`.
- Using a `const enum` (see pitfalls).
- Using ambient module augmentation in a file that has no imports or exports (becomes a script, not a module).

### The preset-react + preset-typescript interaction

When both presets are active, Babel first strips TypeScript syntax (making the file valid JSX), then transforms JSX syntax (making the file valid JavaScript). Preset order in Babel runs last-to-first in the array, so in your config:

```json
{
  "presets": [
    ["@babel/preset-env", { "targets": "defaults" }],
    ["@babel/preset-react", { "runtime": "automatic" }],
    "@babel/preset-typescript"
  ]
}
```

`@babel/preset-typescript` runs first (it is last in the array), then `@babel/preset-react`, then `@babel/preset-env`. The TypeScript erasure happens before the JSX transform sees the file. This ordering is correct and intentional. If you reverse them, the JSX transform will encounter TypeScript generics it cannot parse as JSX attributes.

```mermaid
flowchart TD
    A[".tsx source file"] --> B["@babel/preset-typescript<br/>strips types, interfaces,<br/>import type declarations"]
    B --> C["@babel/preset-react<br/>rewrites JSXElement nodes<br/>into jsx() runtime calls"]
    C --> D["@babel/preset-env<br/>downlevels remaining syntax<br/>for declared targets"]
    D --> E["Plain JavaScript output"]
```
*Actual execution order for a `.tsx` file, despite `preset-env` being listed first in the config array — presets run last-to-first.*

---

## The workflow (copy this)

This is the full procedure for wiring up a project that compiles `.tsx`/`.jsx` with Babel and type-checks with `tsc`.

**Step 1 — Initialize the project**

```bash
mkdir babel-tsx-demo && cd babel-tsx-demo
npm init -y
```

**Step 2 — Install Babel packages**

```bash
npm install --save-dev \
  @babel/core \
  @babel/cli \
  @babel/preset-env \
  @babel/preset-react \
  @babel/preset-typescript
```

**Step 3 — Install React (needed at runtime for the automatic JSX runtime)**

```bash
npm install react react-dom
npm install --save-dev @types/react @types/react-dom
```

**Step 4 — Install TypeScript (for the type-checking step only; not used to emit)**

```bash
npm install --save-dev typescript
```

**Step 5 — Write `babel.config.json`**

```json
{
  "presets": [
    [
      "@babel/preset-env",
      {
        "targets": { "node": "current" }
      }
    ],
    [
      "@babel/preset-react",
      {
        "runtime": "automatic",
        "development": true
      }
    ],
    "@babel/preset-typescript"
  ]
}
```

Note: `"targets": { "node": "current" }` is used here for simplicity. In a browser project you would replace this with a Browserslist query (see L05).

**Step 6 — Write `tsconfig.json`**

```json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "preserve",
    "strict": true,
    "isolatedModules": true,
    "noEmit": true,
    "skipLibCheck": false
  },
  "include": ["src"]
}
```

Key settings to understand:
- `"jsx": "preserve"` — tells `tsc` to leave JSX syntax alone (since Babel, not `tsc`, is handling it). Without this, `tsc` would try to transform JSX itself.
- `"noEmit": true` — tells `tsc` to check types but write no files. Babel owns emit.
- `"isolatedModules": true` — flags code that is unsafe to compile in isolation, matching Babel's actual compilation model.
- `"strict": true` — enables the full suite of strict type checks. This is where the safety comes from.

**Step 7 — Create source files**

Create `src/` with the files described in the next section.

**Step 8 — Add scripts to `package.json`**

```json
{
  "scripts": {
    "build": "babel src --out-dir dist --extensions '.ts,.tsx,.js,.jsx'",
    "typecheck": "tsc --noEmit",
    "check": "npm run typecheck && npm run build"
  }
}
```

The `--extensions` flag is important: Babel's CLI defaults to `.js` only. You must explicitly tell it to process `.ts` and `.tsx` files.

**Step 9 — Run and compare**

```bash
npm run build      # should succeed even with type errors
npm run typecheck  # should fail on deliberate type errors
npm run check      # full pipeline: types then emit
```

---

## Produce the artifact

Create these four files under `src/`.

**`src/types.ts`** — a type-only module to exercise `import type`

```typescript
// This file has no runtime content — just type definitions.
// The entire file will be erased by Babel.

export interface User {
  id: number;
  name: string;
  email: string;
}

export type ButtonVariant = "primary" | "secondary" | "danger";
```

**`src/Button.tsx`** — a typed React component

```tsx
import type { ButtonVariant } from "./types";

interface ButtonProps {
  label: string;
  variant?: ButtonVariant;
  onClick?: () => void;
}

// Note: no `import React` needed with the automatic runtime.
export function Button({ label, variant = "primary", onClick }: ButtonProps) {
  return (
    <button
      className={`btn btn--${variant}`}
      onClick={onClick}
    >
      {label}
    </button>
  );
}
```

**`src/App.tsx`** — a component that uses Button, plus a deliberate type error

```tsx
import type { User } from "./types";
import { Button } from "./Button";

// Deliberate type error: 'id' should be a number, not a string.
// Babel will compile this file cleanly.
// tsc will reject it.
const currentUser: User = {
  id: "not-a-number",   // TYPE ERROR: Type 'string' is not assignable to type 'number'
  name: "Alice",
  email: "alice@example.com",
};

export function App() {
  return (
    <div>
      <h1>Hello, {currentUser.name}</h1>
      <Button
        label="Click me"
        variant="primary"
        onClick={() => console.log("clicked")}
      />
    </div>
  );
}
```

**`src/index.ts`** — an entry point (plain `.ts`, no JSX)

```typescript
import type { User } from "./types";

// Exercises generic erasure and type annotation erasure.
function greet(user: User): string {
  return `Hello, ${user.name}`;
}

// Exercises type assertion erasure.
const raw: unknown = JSON.parse('{"id": 1, "name": "Bob", "email": "bob@example.com"}');
const user = raw as User;

console.log(greet(user));
```

**Now run the build** and inspect `dist/Button.js`. You will see something like:

```javascript
"use strict";

Object.defineProperty(exports, "__esModule", {
  value: true
});
exports.Button = Button;
var _jsxRuntime = require("react/jsx-runtime");

function Button({
  label,
  variant = "primary",
  onClick
}) {
  return (0, _jsxRuntime.jsx)("button", {
    className: `btn btn--${variant}`,
    onClick: onClick,
    children: label
  });
}
```

Notice what happened:
1. `import type { ButtonVariant } from "./types"` is **gone entirely** — it was a type-only import.
2. The `interface ButtonProps` is **gone** — erased as a type declaration.
3. The type annotations on the function parameters (`: ButtonProps`, `= "primary"`) are **gone** — only the default value remains.
4. The JSX `<button ...>` is **replaced** with `(0, _jsxRuntime.jsx)(...)` — a call to the automatic runtime.
5. `import React` was **never needed** — the automatic runtime import was inserted by Babel.

**Now run the typecheck** and observe:

```
error TS2322: Type 'string' is not assignable to type 'number'.
  'id' should be a number.
```

`tsc` catches the error. Babel did not. This is the lesson.

---

## Pitfalls

### Pitfall 1: `const enum` — the silent breakage

TypeScript's `const enum` is a feature where enum values are inlined at every usage site by the TypeScript compiler. Given:

```typescript
const enum Direction {
  Up = 0,
  Down = 1,
}
const d = Direction.Up; // tsc emits: const d = 0;
```

Babel does not know the values of `Direction.Up`. It cannot inline them because doing so requires type information from the declaration. By default, Babel emits a runtime reference to `Direction.Up`, which will throw a `ReferenceError` because `Direction` was never declared as a runtime value — only as a type.

**The fix**: Replace `const enum` with a plain `enum` (which generates a runtime object), or with a `const` object:

```typescript
// Safe with Babel:
const Direction = { Up: 0, Down: 1 } as const;
type Direction = typeof Direction[keyof typeof Direction];
```

Alternatively, use the `babel-plugin-const-enum` community plugin, which handles the inline substitution. Verify the plugin's maintenance status before adopting it.

### Pitfall 2: TypeScript `namespace` with runtime behavior

`namespace` declarations that contain runtime values (functions, classes, variables — not just types) generate a runtime IIFE in `tsc`'s output. Babel's erasure pass handles simple cases, but namespace merging — where the same `namespace` name appears across multiple declarations or files — requires cross-file understanding that Babel cannot perform.

**The fix**: Avoid `namespace` for runtime code. Use ES modules (named exports) instead. Namespaces with only type contents are fine; Babel erases them completely. `"isolatedModules": true` will flag dangerous cases.

### Pitfall 3: Decorators version mismatch

TypeScript and Babel have had separate, historically incompatible decorator implementations. The TC39 decorator proposal has gone through significant revision. Babel ships support for the legacy decorator proposal (used by Angular, some NestJS setups, and older TypeScript configs with `"experimentalDecorators": true`) and for the current TC39 stage-3 proposal, but these are different plugins with different behavior.

If you use decorators, you must explicitly choose a decorator plugin and ensure your `tsconfig.json` matches (or does not conflict). Mixing the wrong plugin version with the wrong `tsconfig` setting produces decorators that appear to work but behave incorrectly at runtime in subtle ways.

**The fix**: Identify which decorator spec your codebase uses. If it is the legacy spec (`experimentalDecorators: true` in tsconfig), use `@babel/plugin-proposal-decorators` with `{ "version": "legacy" }`. If it is the TC39 stage-3 spec, use the appropriate plugin version. Check Babel's current documentation — decorator support has been in active flux and the correct configuration changes across Babel major versions.

### Pitfall 4: Forgetting `--extensions` on the CLI

Running `babel src --out-dir dist` with no `--extensions` flag will silently skip every `.ts` and `.tsx` file. You will get an empty `dist/` directory (or one with only `.js` files) and no error message. This is the most common "Babel isn't working" complaint for TypeScript projects using the CLI.

**The fix**: Always pass `--extensions '.ts,.tsx,.js,.jsx'` (adjust to what your project actually uses). Or use a bundler (Webpack, Vite, Rollup) that drives Babel through a loader, which handles extension resolution for you.

### Pitfall 5: Running only the build, never the typecheck

When your pipeline is `npm run build` (Babel), it always succeeds on type errors. If you only ever run `npm run build`, you are getting none of the safety TypeScript promises. This is especially dangerous in CI.

**The fix**: Make type-checking a required step in CI. The `"check"` script in the workflow above runs `tsc --noEmit` before `babel`. In CI, run `npm run check`, not `npm run build`. Some teams run `tsc --noEmit` in watch mode in a separate terminal during development and rely on editor integration (VS Code's TypeScript language server) for inline feedback — but CI must always enforce it.

### Pitfall 6: `jsx: "react"` in tsconfig conflicts with automatic runtime

If `tsconfig.json` has `"jsx": "react"` (the old classic-runtime setting) and your Babel config uses `runtime: "automatic"`, `tsc` will emit a diagnostic warning about missing React imports during its type-checking pass, even though Babel handles the imports correctly. The types and the transform are misaligned.

**The fix**: Set `"jsx": "react-jsx"` in `tsconfig.json` when using `runtime: "automatic"` in Babel. This tells `tsc`'s type-checker to use the automatic runtime's type definitions (which come from `@types/react`'s `JSX` namespace). Alternatively, `"jsx": "preserve"` is always safe — it tells `tsc` to leave JSX alone and trust the downstream tool.

### Pitfall 7: Type-only imports without the `type` keyword

Before TypeScript 3.8 (which introduced `import type`), you imported types and values with the same syntax. With `isolatedModules: true`, TypeScript requires that re-exports of type-only symbols use the `type` keyword. Without it, Babel might emit an import statement for a module that has no runtime exports, causing a runtime crash or an empty import.

```typescript
// Unsafe with isolatedModules:
import { User } from "./types"; // User is only a type
export { User };                // tsc will error; Babel will emit a broken import

// Safe:
import type { User } from "./types";
export type { User };
```

**The fix**: Enable `"isolatedModules": true` so `tsc` catches these at type-check time. Use `import type` and `export type` consistently for type-only symbols.

---

## Terms used

**JSX (JavaScript XML)**: A syntax extension to JavaScript that allows writing HTML-like markup inline. Not valid JavaScript; must be transformed before execution. Defined in the JSX specification (not the JavaScript specification).

**JSXElement**: The AST node type Babel uses to represent a JSX expression like `<div>...</div>`. Babel's JSX parser plugin extends the base parser grammar to produce these nodes.

**Classic runtime**: The original JSX compilation mode that transforms `<Foo />` into `React.createElement(Foo, null)`. Requires `React` to be in scope in every JSX file.

**Automatic runtime**: The newer JSX compilation mode (React 17+) that transforms `<Foo />` into `jsx(Foo, ...)` and auto-inserts the import of `jsx` from `react/jsx-runtime`. No manual `import React` needed.

**`react/jsx-runtime`**: A package (shipped with React 17+) that exports the `jsx`, `jsxs`, and `Fragment` helpers used by the automatic runtime. Babel imports from this package automatically when `runtime: "automatic"` is set.

**`@babel/preset-react`**: The Babel preset that packages the JSX transform plugin (and optionally the development-mode plugin for `__source`/`__self` annotations).

**`@babel/preset-typescript`**: The Babel preset that packages the TypeScript erasure plugin. Strips all TypeScript-specific syntax from a file without performing type checking.

**Type erasure**: The process of removing type annotations, type declarations, and type-only constructs from a TypeScript file, leaving valid JavaScript behind. Babel's approach to TypeScript is purely erasure-based.

**`isolatedModules`**: A TypeScript compiler option that enforces per-file compilation safety. Enables `tsc` to flag code that cannot be correctly compiled without cross-file type information — exactly the constraint Babel's TypeScript plugin operates under.

**`noEmit`**: A TypeScript compiler option that runs all type checks but writes no output files. Used when Babel (not `tsc`) owns the emit step.

**`"jsx": "preserve"`**: A `tsconfig.json` setting that tells `tsc` to leave JSX syntax in the output unchanged, delegating its transformation to a downstream tool like Babel.

**`const enum`**: A TypeScript-only construct where enum values are inlined at every usage site by the TypeScript compiler. Unsafe with Babel because Babel has no type information to perform the inlining.

**`import type` / `export type`**: TypeScript syntax for imports and exports that are guaranteed to be type-only. Babel erases them entirely. Required under `isolatedModules` when re-exporting type symbols.

**`__source` / `__self`**: Development-mode props injected by `@babel/preset-react` onto JSX elements. Carry file path, line number, and component reference for better DevTools integration.

---

## Going deeper

You now have the mental model — Babel transforms syntax, `tsc` checks types — and the wiring to put them in parallel. The two natural next steps pull in different directions.

**On the JSX side**: Explore how `@babel/preset-react` handles edge cases — fragments, spread attributes (`<div {...props} />`), and the difference between how children are represented in `createElement` versus the automatic runtime's `jsxs`. Reading the compiled output of increasingly complex JSX is the fastest way to build intuition for what the runtime actually receives.

**On the TypeScript side**: Study `tsc --watch` alongside `babel --watch`. In a mature project, these run in parallel in separate terminals: Babel hot-reloads the running app; `tsc` type-checks in the background and surfaces errors in the editor. Understanding how to integrate this into a dev server (Webpack's `fork-ts-checker-webpack-plugin`, Vite's `vite-plugin-checker`, or a standalone `tsc --watch` process) is the practical skill that makes the dual-tool approach comfortable day-to-day.

**Bridge to L08**: You have been using Babel as a consumer of plugins — presets that package transforms written by others. The next rung flips the perspective. L08 — Writing a Plugin: The Visitor Pattern — shows you how to write a transform yourself: how to implement a visitor, how to manipulate AST nodes through paths, how to reason about scope, and how to test your plugin against fixtures. Everything you have seen Babel do to JSX and TypeScript was built with exactly those primitives.
