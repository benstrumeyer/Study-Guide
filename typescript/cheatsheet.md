# TypeScript Cheatsheet

## The one screen

```ts
// types
string number boolean bigint symbol undefined null
unknown        // safe any — must narrow before use
never          // impossible; use for exhaustiveness
string[]  Array<string>  [string, number]   // arrays / tuples
{ a: 1 } as const                            // literal + deep readonly

type Status = "idle" | "loading" | "done"    // union
type Both   = A & B                          // intersection

// narrowing
typeof x === "string"   x instanceof Date   "k" in obj   Array.isArray(x)
x?.y ?? fallback
function isUser(v: unknown): v is User { ... }        // type predicate

// discriminated union — the workhorse
type Result = { kind: "ok"; value: T } | { kind: "err"; error: Error }
switch (r.kind) { case "ok": ...; default: const _: never = r }

// generics
function pick<T, K extends keyof T>(o: T, k: K): T[K] { return o[k] }

// key operators
keyof T   T[K]   typeof x   T extends U ? X : Y   infer R   as const   satisfies

// utilities
Partial Required Readonly Pick Omit Record Exclude Extract NonNullable
ReturnType Parameters Awaited
```

**Three rules that prevent most bugs:** turn on `strict`; never use `as` to fix a type error (it's a lie, not a cast); validate external data at the boundary, because types are erased at runtime.

---

*Full reference below.*

## Primitives & basics

```ts
let s: string; let n: number; let b: boolean; let big: bigint; let sym: symbol
let u: undefined; let nl: null; let a: any; let un: unknown; let nv: never
let arr: string[]            // or Array<string>
let tup: [string, number]    // fixed length + types
let tup2: [string, ...number[]]   // variadic tuple
const obj = { a: 1 } as const     // deep readonly, literal types
```

`any` disables checking. **`unknown` is the safe one** — must narrow before use. `never` = impossible (exhaustiveness).

## Unions, intersections, literals

```ts
type Status = "idle" | "loading" | "done"      // literal union
type A = { a: 1 } & { b: 2 }                   // intersection (both)
type MaybeUser = User | null
function f(x: string | number) {}
```

## Narrowing

```ts
typeof x === "string"          // primitives
x instanceof Date              // classes
"key" in obj                   // property presence
Array.isArray(x)
if (!x) return                 // truthiness
x?.y ?? fallback               // optional chain / nullish coalesce

function isUser(v: unknown): v is User {        // type predicate
  return typeof v === "object" && v !== null && "id" in v
}
function assertUser(v: unknown): asserts v is User { if (!isUser(v)) throw new Error() }
```

## Discriminated unions — the workhorse

```ts
type Result =
  | { kind: "ok"; value: string }
  | { kind: "err"; error: Error }

switch (r.kind) {
  case "ok":  return r.value
  case "err": return r.error.message
  default:    const _x: never = r; return _x    // compile error if a case is missed
}
```

## Interface vs type

```ts
interface User { id: string; name?: string; readonly createdAt: Date }
interface User { email: string }        // declaration merging (interfaces only)
interface Admin extends User { role: string }

type Point = { x: number; y: number }   // can express unions/mapped/conditional
```

Rule of thumb: `interface` for object shapes you may extend or merge; `type` for everything else.

## Functions

```ts
function f(a: string, b = 1, ...rest: number[]): void {}
const g = (x: number): string => String(x)
type Handler = (e: Event) => void
function overload(x: string): string          // overload signatures
function overload(x: number): number
function overload(x: any): any { return x }
```

## Generics

```ts
function first<T>(xs: T[]): T | undefined { return xs[0] }
function pick<T, K extends keyof T>(o: T, k: K): T[K] { return o[k] }
class Box<T = string> { constructor(public value: T) {} }
type Nullable<T> = T | null
```

## Key operators

| Operator | Does | Example |
|---|---|---|
| `keyof T` | union of keys | `keyof {a:1,b:2}` → `"a"\|"b"` |
| `T[K]` | indexed access | `User["id"]` → `string` |
| `typeof x` | type of a *value* | `typeof config` |
| `T extends U ? X : Y` | conditional | `T extends any[] ? true : false` |
| `infer R` | extract inside conditional | `T extends Promise<infer R> ? R : T` |
| `as const` | literal + readonly | `["a","b"] as const` |
| `satisfies` | check without widening | `cfg satisfies Config` |

## Mapped & template literal types

```ts
type Optional<T> = { [K in keyof T]?: T[K] }
type Getters<T> = { [K in keyof T & string as `get${Capitalize<K>}`]: () => T[K] }
type Route = `/${string}`
type Immutable<T> = { readonly [K in keyof T]: T[K] }
```

Modifiers: `-?` removes optional, `-readonly` removes readonly.

## Built-in utility types

| Type | Meaning |
|---|---|
| `Partial<T>` / `Required<T>` | all optional / all required |
| `Readonly<T>` | all readonly |
| `Pick<T,K>` / `Omit<T,K>` | keep / drop keys |
| `Record<K,V>` | object with keys `K`, values `V` |
| `Exclude<T,U>` / `Extract<T,U>` | filter a union |
| `NonNullable<T>` | drop `null \| undefined` |
| `ReturnType<F>` / `Parameters<F>` | function's return / args tuple |
| `Awaited<T>` | unwrap `Promise` |

## Classes

```ts
class Service {
  private readonly url: string          // private / protected / public
  #secret = 1                           // true JS private
  static instances = 0
  constructor(url: string) { this.url = url }
  get host(): string { return new URL(this.url).host }
}
abstract class Base { abstract run(): void }
class Impl extends Base implements Runnable { run() {} }
```

## Modules & declarations

```ts
export type { User }                 // type-only export
import type { User } from "./user"   // type-only import (erased at runtime)
export default class {}
declare global { interface Window { myApp: App } }
declare module "untyped-lib" { export function f(): void }
```

## tsconfig essentials

```jsonc
{ "compilerOptions": {
  "strict": true,                     // turn this on; the rest follows
  "target": "ES2022", "module": "NodeNext", "moduleResolution": "NodeNext",
  "noUncheckedIndexedAccess": true,   // arr[i] is T | undefined — catches real bugs
  "exactOptionalPropertyTypes": true,
  "noEmit": true, "skipLibCheck": true, "esModuleInterop": true
}}
```

## Gotchas

- **Types are erased.** No runtime checks — validate external data (zod, valibot) at the boundary.
- **`as` is a lie, not a cast.** It silences the compiler without changing anything at runtime.
- **Excess property checks fire only on object literals**, not on a variable you pass in.
- **`enum` emits runtime code**; prefer `as const` objects or literal unions.
- **Structural typing:** a type matches if the shape matches — names are irrelevant.
