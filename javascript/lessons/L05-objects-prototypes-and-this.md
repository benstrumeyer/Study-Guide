# Objects, the Prototype Chain, and this-Binding
> **Delegation, not inheritance**: JavaScript's object model is a chain of live links between objects, and `this` is a decision made at call time — not at definition time.

**Tier:** Intermediate  ·  **Lesson handle:** Recreate a small class hierarchy two ways — once with the `class` keyword and once with raw prototypes and `Object.create` — making them behaviorally identical, then write a function whose `this` resolves differently under all four binding rules and explain each call.

---

## Intuition

Imagine a company with one canonical employee handbook in the break room. Desks don't hold their own copies — when someone needs the vacation policy, they walk down the hall and read it there. The desk is not the *owner* of the policy; it is a *delegator* to the place where the policy lives.

That is the JavaScript prototype chain. When you write `obj.greet()` and `obj` has no property called `greet`, the engine follows a hidden link (`[[Prototype]]`) to the next object up the chain and looks there, repeating until it finds the property or reaches `null`. Every object you have ever created participates in this system.

Second twist: when `greet` is found and called, *which object is `this` inside it?* Not the object where the function was defined — the answer depends on how it was **invoked**. JavaScript decides `this` fresh at every call site by applying four rules in priority order. Miss this mental model and `this` is an endless source of bugs; own it and the language snaps into focus.

Class syntax changes none of this. `class` is a convenience layer that writes the prototype wiring for you. Being able to write the wiring by hand is the proof that you understand what the syntax hides.

---

## What's Actually Happening

### Property Descriptors: What a Property Really Is

When you write `obj.x = 42`, you create a **property descriptor** — a small record with up to four slots:

| Slot | Meaning | Default when you assign literally |
|---|---|---|
| `value` | The stored value | The value you assigned |
| `writable` | Can `value` be changed? | `true` |
| `enumerable` | Does it show up in `for...in` / `Object.keys`? | `true` |
| `configurable` | Can the descriptor itself be changed or the property deleted? | `true` |

Inspect any property's descriptor with `Object.getOwnPropertyDescriptor(obj, 'x')`; define one explicitly with `Object.defineProperty`:

```js
const config = {};

Object.defineProperty(config, 'MAX_RETRIES', {
  value: 3,
  writable: false,      // cannot reassign
  enumerable: true,
  configurable: false,  // cannot reconfigure or delete
});

config.MAX_RETRIES = 99; // silently fails in sloppy mode; throws in strict mode
console.log(config.MAX_RETRIES); // 3
```

There is a second descriptor shape for **accessor properties** — properties backed by functions rather than a stored value:

```js
const user = {
  _firstName: 'Ada',
  _lastName: 'Lovelace',

  get fullName() {
    return `${this._firstName} ${this._lastName}`;
  },

  set fullName(value) {
    [this._firstName, this._lastName] = value.split(' ');
  },
};

console.log(user.fullName);       // "Ada Lovelace"
user.fullName = 'Grace Hopper';
console.log(user._firstName);     // "Grace"
```

Accessor descriptors have `get`/`set` slots instead of `value`/`writable`. They look like plain property accesses to callers but run code on every read or write — this is how Vue 2's reactivity system was built, and how many frameworks intercept mutations.

### The Prototype Chain

Every object has an internal slot called `[[Prototype]]`. Three ways to interact with it:

- `Object.getPrototypeOf(obj)` — the correct, spec-blessed read
- `Object.setPrototypeOf(obj, proto)` — works, but mutating the chain at runtime is slow; avoid in hot code
- `obj.__proto__` — a legacy accessor kept in the spec only for web compatibility; use `getPrototypeOf` in production code

When you access `obj.prop`:
1. Does `obj` have an **own** property named `prop`? If yes, return it.
2. Follow `[[Prototype]]` to the next object. Repeat step 1.
3. If `[[Prototype]]` is `null`, return `undefined`.

You can build the chain manually with `Object.create(proto)`, which creates a new object whose `[[Prototype]]` is `proto`:

```js
const animal = {
  breathe() { return `${this.name} breathes`; },
};

const dog = Object.create(animal);
dog.name = 'Rex';
dog.bark = function() { return 'Woof'; };

console.log(dog.breathe()); // "Rex breathes" — found on animal via delegation
console.log(Object.getPrototypeOf(dog) === animal); // true
```

```mermaid
graph TD
    rex["rex (instance)<br/>name: 'Rex'"] -->|"[[Prototype]]"| dp["Dog.prototype<br/>bark()"]
    dp -->|"[[Prototype]]"| ap["Animal.prototype<br/>breathe()"]
    ap -->|"[[Prototype]]"| op["Object.prototype<br/>toString(), hasOwnProperty()..."]
    op -->|"[[Prototype]]"| null["null (end of chain)"]
```

**Property lookup walks this exact chain of `[[Prototype]]` links, top to bottom, and stops at the first match or at `null`.**

### Constructor Functions and the `.prototype` Property

Before `class` existed, the pattern for creating multiple objects of the same "shape" was a constructor function plus its `.prototype` object. The naming trips up newcomers:

- `Dog.prototype` is **not** the prototype of `Dog` (the function).
- `Dog.prototype` **is** the object that becomes `[[Prototype]]` of any object created with `new Dog()`.

```js
function Dog(name) {
  this.name = name;
}

Dog.prototype.bark = function() {
  return `${this.name} says woof`;
};

const rex = new Dog('Rex');
console.log(rex.bark());                          // "Rex says woof"
console.log(Object.getPrototypeOf(rex) === Dog.prototype); // true
```

The `new` keyword does four things:
1. Creates a fresh empty object.
2. Sets its `[[Prototype]]` to `Constructor.prototype`.
3. Calls the constructor with `this` bound to that new object.
4. Returns the new object (unless the constructor explicitly returns a different object).

### class Is Sugar

Every `class` declaration desugars into the constructor-function + prototype pattern above. There is no new runtime mechanism — only nicer syntax and a few guardrails (classes are always strict, you cannot call them without `new`, `super` wiring is handled for you).

> **Common misconception:** `class` gave JavaScript "real" class-based inheritance like Java or C#. It did not — instances still delegate to shared prototype objects through the same `[[Prototype]]` chain, and everything `class` does can be written by hand with constructor functions and `Object.create`.

```js
class Animal {
  constructor(name) {
    this.name = name;
  }
  breathe() {
    return `${this.name} breathes`;
  }
}

class Dog extends Animal {
  constructor(name) {
    super(name);
  }
  bark() {
    return `${this.name} says woof`;
  }
}
```

Under the hood, `extends` sets up a two-level prototype chain:
- `Dog.prototype.[[Prototype]]` = `Animal.prototype`
- Each `Dog` instance's `[[Prototype]]` = `Dog.prototype`

So `dog.breathe()` walks: instance → `Dog.prototype` (not found) → `Animal.prototype` (found).

### The Four this-Binding Rules

`this` inside a regular function is not captured at definition time. It is resolved at **call time** by exactly one of four rules, applied in priority order:

> **Common misconception:** `this` refers to the object a function "belongs to" or the scope where it was written. For regular functions, `this` is determined entirely by the call site — the same function can get a different `this` on every invocation.

```mermaid
flowchart TD
    A["How is the function called?"] --> B{"Called with new?"}
    B -->|yes| C["this = the freshly created object"]
    B -->|no| D{"Called via call / apply,<br/>or is it bind-produced?"}
    D -->|yes| E["this = the supplied ctx"]
    D -->|no| F{"Called as obj.fn()?"}
    F -->|yes| G["this = obj (left of the dot)"]
    F -->|no| H["Default: undefined (strict)<br/>globalThis (sloppy)"]
```

**To resolve `this`, ask these questions about the call site in this exact order — the first "yes" wins. (Arrow functions skip all of it; see below.)**

#### Rule 1 — new binding (highest priority)
When a function is called with `new`, `this` is the freshly created object.

```js
function Point(x, y) {
  this.x = x;   // this = the new Point object
  this.y = y;
}
const p = new Point(3, 4);
console.log(p.x); // 3
```

#### Rule 2 — Explicit binding via call / apply / bind
When you explicitly supply a `this` value using `.call(ctx, args...)`, `.apply(ctx, [args])`, or `.bind(ctx)`, that value wins.

```js
function greet(greeting) {
  return `${greeting}, ${this.name}`;
}
const ada = { name: 'Ada' };
console.log(greet.call(ada, 'Hello'));   // "Hello, Ada"
console.log(greet.apply(ada, ['Hi']));  // "Hi, Ada"

const boundGreet = greet.bind(ada);
console.log(boundGreet('Hey'));         // "Hey, Ada"
```

`bind` returns a **new function** permanently wired to that `this` — later `call`/`apply` cannot change it. The one exception is `new`: calling a bound function as a constructor lets the new binding win, and `this` becomes the fresh object (the bound arguments still apply). This edge case is rare in practice.

#### Rule 3 — Implicit binding
When a function is called as a method of an object (`obj.fn()`), `this` is `obj`.

```js
const counter = {
  count: 0,
  increment() {
    this.count++;  // this = counter
  },
};
counter.increment();
console.log(counter.count); // 1
```

The crucial trap: the implicit binding is **lost the moment you detach the function from the object**.

```js
const inc = counter.increment; // just a reference to the function
inc();  // this = undefined (strict) or globalThis (sloppy)
        // counter.count is NOT incremented
```

#### Rule 4 — Default binding (lowest priority)
If no other rule applies, `this` is `globalThis` in sloppy mode and `undefined` in strict mode. In a browser `globalThis` is `window`; in Node.js it is the `global` object. This is the rule behind accidental global mutations.

```js
function whoAmI() {
  console.log(this);
}
whoAmI(); // globalThis in sloppy, undefined in strict
```

### Arrow Functions: Opting Out

Arrow functions have no `this` binding of their own. When an arrow function references `this`, it uses the `this` of the enclosing **lexical** scope where the arrow was *defined* — the same way a closure captures variables.

```js
class Timer {
  constructor() {
    this.seconds = 0;
  }
  start() {
    // Arrow function captures `this` from start()'s lexical scope,
    // which is the Timer instance.
    setInterval(() => {
      this.seconds++;  // correct — this is the Timer instance
    }, 1000);
  }
}
```

If `start` used a regular function instead of an arrow, `this` inside `setInterval`'s callback would be `undefined` (strict), because `setInterval` invokes the callback without an object context — rule 4 applies.

**Arrow functions cannot be used as constructors.** `new (() => {})` throws. And `call`/`apply`/`bind` cannot override their `this` — those calls work but silently ignore the supplied `this`.

---

## The Workflow (Copy This)

Work through this procedure in a fresh file.

**Step 1 — Build the class version first.**

Write a small two-level hierarchy using `class`: an `Animal` base class with a `name` and a `speak()` method, a `Dog` subclass that overrides `speak()` and adds `fetch()`.

**Step 2 — Reproduce it with raw prototypes.**

Create `AnimalProto` and `DogProto` plain objects, wiring `DogProto`'s `[[Prototype]]` to `AnimalProto` via `Object.create`. Write a factory (or constructor function) for each that initializes own properties. Verify `Object.getPrototypeOf(dogInstance)` chains correctly.

**Step 3 — Prove behavioral identity.**

Run the same method calls against both the class-based and prototype-based instances. Output should be identical.

**Step 4 — Write a four-binding test harness.**

Write a single function `describe()` that logs `this.label`. Call it four ways:
- Standalone call (default binding)
- As a method on an object (implicit binding)
- With `.call({ label: 'explicit' })` (explicit binding)
- With `new` after adding `this.label = 'constructed'` to the function body (new binding)

Write a comment predicting each result before you run it.

**Step 5 — Add an arrow function trap.**

Add a method that stores an arrow function in a variable and calls it later (via `setTimeout` or a plain delayed call). Confirm `this` inside the arrow still refers to the instance. Then try the same with a regular function and observe the difference.

**Step 6 — Inspect a descriptor.**

Use `Object.getOwnPropertyDescriptor` on a property you defined. Then use `Object.defineProperty` to make a property non-writable and confirm that re-assigning it fails silently (sloppy) or throws (strict).

---

## Produce the Artifact

Fill in every `// TODO` comment. Do not read ahead — predict first, then run.

```js
// ── PART A: Class-based hierarchy ──────────────────────────────────────────

class Animal {
  constructor(name) {
    this.name = name;
  }
  speak() {
    return `${this.name} makes a sound`;
  }
}

class Dog extends Animal {
  // TODO: call super, then add this.breed = breed
  constructor(name, breed) {}

  speak() {
    // TODO: override — return `${this.name} barks`
  }

  fetch(item) {
    return `${this.name} fetches the ${item}`;
  }
}

const classDog = new Dog('Rex', 'Labrador');
console.log(classDog.speak());       // "Rex barks"
console.log(classDog.fetch('ball')); // "Rex fetches the ball"
console.log(classDog instanceof Dog);    // true
console.log(classDog instanceof Animal); // true


// ── PART B: Raw-prototype equivalent ────────────────────────────────────────

const AnimalProto = {
  speak() {
    return `${this.name} makes a sound`;
  },
};

// TODO: create DogProto whose [[Prototype]] is AnimalProto
// Hint: Object.create(AnimalProto)
const DogProto = /* TODO */ null;

// TODO: add speak() override and fetch() to DogProto
DogProto.speak = function() { /* TODO */ };
DogProto.fetch = function(item) { return `${this.name} fetches the ${item}`; };

// TODO: write a makeDog(name, breed) factory that:
//   1. creates an object via Object.create(DogProto)
//   2. sets .name and .breed on it
//   3. returns it
function makeDog(name, breed) {
  // TODO
}

const protoDog = makeDog('Rex', 'Labrador');
console.log(protoDog.speak());       // should match classDog.speak()
console.log(protoDog.fetch('ball')); // should match classDog.fetch('ball')

// Verify chain
console.log(Object.getPrototypeOf(protoDog) === DogProto);    // true
console.log(Object.getPrototypeOf(DogProto) === AnimalProto); // true


// ── PART C: Four this-binding rules ─────────────────────────────────────────

function describe() {
  // In strict mode, default binding gives undefined.
  // Add 'use strict'; at the top of this file to see that behavior.
  console.log('this.label =', this?.label ?? '(no label — default binding)');
}

// Rule 4 — default
// TODO: Predict what this prints, then call: describe()
describe();

// Rule 3 — implicit
const obj = { label: 'implicit', describe };
// TODO: Predict, then call obj.describe()
obj.describe();

// Rule 2 — explicit
// TODO: Predict, then call describe with .call({ label: 'explicit' })
describe.call({ label: 'explicit' });

// Rule 1 — new
function Labeled() {
  this.label = 'constructed';
  // The function also acts as describe for this example:
  console.log('this.label =', this.label);
}
// TODO: Predict, then call: new Labeled()
new Labeled();


// ── PART D: Arrow function vs regular function in a callback ─────────────────

class Ticker {
  constructor(name) {
    this.name = name;
    this.ticks = 0;
  }

  startArrow() {
    // Simulate a deferred callback — arrow captures lexical this
    const cb = () => {
      this.ticks++;
      console.log(`[arrow] ${this.name} ticks: ${this.ticks}`);
    };
    cb(); // called without object context — but arrow doesn't care
  }

  startRegular() {
    // TODO: do the same but with a regular function expression.
    // What is `this` inside it when called as cb()?
    // How do you fix it so it still increments this.ticks?
    const cb = function() {
      // TODO
    };
    cb();
  }
}

const ticker = new Ticker('clock');
ticker.startArrow();   // should print "[arrow] clock ticks: 1"
ticker.startRegular(); // TODO — fix so it prints "[regular] clock ticks: 2"


// ── PART E: Property descriptors ────────────────────────────────────────────

const settings = { theme: 'dark' };

// Inspect before
console.log(Object.getOwnPropertyDescriptor(settings, 'theme'));
// { value: 'dark', writable: true, enumerable: true, configurable: true }

// Make it read-only
Object.defineProperty(settings, 'theme', { writable: false });

// TODO: try to reassign settings.theme = 'light' and log settings.theme
// Predict: does it change?
settings.theme = 'light'; // in strict mode this throws TypeError
console.log(settings.theme); // TODO — what do you expect?
```

---

## Pitfalls

### 1. Losing implicit binding by detaching a method

```js
const greeter = {
  name: 'Ada',
  greet() { return `Hi, I'm ${this.name}`; },
};

const fn = greeter.greet;
fn(); // TypeError or "Hi, I'm undefined" — `this` is not `greeter`
```

**Fix:** Bind at the point of extraction, or use an arrow wrapper.

```js
const fn = greeter.greet.bind(greeter);
// or
const fn = () => greeter.greet();
```

### 2. Using arrow functions as prototype methods

```js
function Counter() { this.value = 0; }

Counter.prototype.increment = () => {
  this.value++; // `this` is the enclosing lexical scope at definition time,
                // NOT the Counter instance
};

const c = new Counter();
c.increment(); // does not increment c.value
```

Never place arrow functions on prototypes or as object method values if they need the instance. Use regular functions for methods; use arrows for callbacks inside methods.

### 3. Confusing `Dog.prototype` with "the prototype of Dog"

`Dog.prototype` is the object that instances inherit from. The prototype of `Dog` itself (as a function object) is `Function.prototype` — that is what `Object.getPrototypeOf(Dog)` returns. The naming is genuinely confusing; accept it as a historical quirk.

### 4. Mutating a shared prototype property

```js
function Person(name) { this.name = name; }
Person.prototype.hobbies = []; // shared array on the prototype

const alice = new Person('Alice');
const bob   = new Person('Bob');

alice.hobbies.push('chess'); // mutates the shared array
console.log(bob.hobbies);    // ['chess'] — oops
```

> **Common misconception:** "assignment and mutation behave the same through the prototype chain." Assigning `alice.hobbies = [...]` would create an *own* property on `alice` and leave the prototype alone — but *mutating* (`push`) walks the chain, finds the shared array, and changes it for every instance.

**Fix:** Initialize mutable own-properties inside the constructor, not on the prototype.

```js
function Person(name) {
  this.name = name;
  this.hobbies = []; // each instance gets its own array
}
```

### 5. Forgetting that class bodies are always strict

Even if the surrounding file is sloppy, code inside a `class` body runs in strict mode. So default binding inside class methods gives `this === undefined`, not `globalThis`. Usually correct behavior, but it surprises developers debugging detached method calls.

### 6. Chaining Object.create(null) and then calling methods

`Object.create(null)` creates an object with no prototype at all — not even `Object.prototype`. Built-ins like `.toString()`, `.hasOwnProperty()`, and `.valueOf()` are unavailable. Useful for true hash maps, but you cannot call standard methods on such objects.

```js
const map = Object.create(null);
map.key = 'value';
console.log(map.toString()); // TypeError: map.toString is not a function
```

### 7. Assuming instanceof checks the prototype chain correctly after reassignment

`instanceof` checks whether `Constructor.prototype` appears anywhere in the object's prototype chain. If you replace `Constructor.prototype` with a new object after instances exist, those older instances fail `instanceof` checks.

```js
function Foo() {}
const f = new Foo();
Foo.prototype = {}; // replaced!
console.log(f instanceof Foo); // false — the chain link is broken
```

---

## Terms Used

**Property descriptor** — the internal record that stores a property's value (or accessor), along with `writable`, `enumerable`, and `configurable` flags. Inspect with `Object.getOwnPropertyDescriptor`.

**Data property** — a property whose descriptor has `value` and `writable` slots.

**Accessor property** — a property backed by `get` and/or `set` functions rather than a stored value.

**`[[Prototype]]`** — the internal slot on every object that points to the next object in the delegation chain. Read via `Object.getPrototypeOf`.

**Prototype chain** — the sequence of objects linked by `[[Prototype]]` slots, terminated by `null`. Property lookup walks this chain.

**`Object.create(proto)`** — creates a new object whose `[[Prototype]]` is `proto`. The canonical way to set up a prototype relationship without constructors.

**`Constructor.prototype`** — the object that becomes the `[[Prototype]]` of every instance produced by calling `Constructor` with `new`.

**`new` binding** — the highest-priority `this` rule: when a function is invoked with `new`, `this` is the freshly created object.

**Explicit binding** — supplying `this` directly via `.call(ctx)`, `.apply(ctx, args)`, or `.bind(ctx)`.

**Implicit binding** — `this` is the object to the left of the dot when a method is called: `obj.fn()` → `this === obj`.

**Default binding** — the fallback when no other rule applies: `globalThis` in sloppy mode, `undefined` in strict mode.

**Lexical this** — the mechanism by which arrow functions inherit `this` from the enclosing scope at definition time, bypassing all four binding rules.

**`writable`** — descriptor flag controlling whether the `value` slot of a data property can be changed.

**`enumerable`** — descriptor flag controlling whether the property appears in `for...in` loops and `Object.keys`.

**`configurable`** — descriptor flag controlling whether the descriptor itself can be modified and whether the property can be deleted.

---

## Going Deeper

**Extend the hierarchy.** Add a third level — a `ServiceDog` that extends `Dog` — first with `class`, then with raw prototypes. The raw version requires chaining `Object.create(DogProto)`, which makes the chain structure viscerally clear.

**Inspect the class-generated chain.** After defining `class Dog extends Animal {}`, run:

```js
console.log(Object.getPrototypeOf(Dog.prototype) === Animal.prototype); // true
console.log(Object.getPrototypeOf(Dog) === Animal);                     // true
```

The second line surprises most people: `extends` also wires up the constructor functions themselves so that static methods are inherited. The class machinery sets up two parallel chains — one for instances, one for the constructors.

**Study Reflect and Proxy.** With descriptors and the prototype chain understood, `Proxy` becomes approachable: it intercepts fundamental object operations — property get, set, delete, `has`, `defineProperty`, `getPrototypeOf`, and more — via trap functions. It is the mechanism behind Vue 3's reactivity system.

**Next rung — L06: Core Collections and Iteration Protocols.** The next lesson maps JavaScript's purpose-built collection types (`Map`, `Set`, `WeakMap`, `WeakSet`) to the jobs they suit, then exposes the iteration protocol — the `Symbol.iterator` contract — that unifies them. You will make a custom object iterable by hand, the same mechanism behind `for...of` and spread on generators, strings, and DOM NodeLists.

---

## Check yourself

1. When you access `obj.prop` and `obj` has no own property named `prop`, what does the engine do, step by step, and when does it stop?
2. List the four `this`-binding rules in priority order and give a one-line call-site example of each.
3. `Dog.prototype` and `Object.getPrototypeOf(Dog)` are different objects. What is each one, and what role does each play?
4. Why does storing an arrow function on `Counter.prototype` break `this.value++`, while an arrow inside a method's `setInterval` callback works correctly?
5. `Person.prototype.hobbies = []` — why does `alice.hobbies.push('chess')` leak into `bob.hobbies`, but `alice.hobbies = ['chess']` would not?

<details><summary>Answers</summary>

1. It follows the object's `[[Prototype]]` link and checks for an own property there, repeating up the chain. It stops when it finds the property (returns it) or reaches `null` (returns `undefined`).
2. (1) **new**: `new Fn()` → `this` is the fresh object. (2) **Explicit**: `fn.call(ctx)` / `fn.apply(ctx)` / `fn.bind(ctx)()` → `this` is `ctx`. (3) **Implicit**: `obj.fn()` → `this` is `obj`. (4) **Default**: `fn()` → `undefined` in strict mode, `globalThis` in sloppy.
3. `Dog.prototype` is the object that becomes the `[[Prototype]]` of every instance made with `new Dog()`. `Object.getPrototypeOf(Dog)` is the prototype of the `Dog` function object itself — `Function.prototype` normally, or the parent class if `Dog extends Animal`.
4. An arrow has no own `this`; it captures the `this` of the scope where it is *defined*. A prototype-level arrow is defined in module/global scope, so `this` is never the instance. An arrow defined inside a method captures that method's `this`, which is the instance at call time.
5. `push` is a *mutation*: property lookup walks the chain, finds the single shared array on the prototype, and mutates it for everyone. Assignment (`alice.hobbies = [...]`) creates a new *own* property on `alice`, shadowing the prototype's array without touching it.

</details>

---

## TL;DR

- A property is a **descriptor**: `value`/`writable`/`enumerable`/`configurable`, or `get`/`set` for accessor properties. Inspect with `Object.getOwnPropertyDescriptor`, define with `Object.defineProperty`.
- Property lookup walks the `[[Prototype]]` chain — own property first, then each linked object, until found or `null`.
- `Object.create(proto)` makes an object whose `[[Prototype]]` is `proto`; `Object.getPrototypeOf` reads the link.
- `Ctor.prototype` is what instances of `new Ctor()` delegate to — it is *not* the prototype of the constructor function itself.
- `new` does: create object → link to `Ctor.prototype` → call with `this` = new object → return it (unless the constructor returns another object).
- `class` is sugar over constructors + prototypes: same mechanism, plus strict mode, mandatory `new`, and `super` wiring. `extends` links both `prototype` objects and the constructors (for statics).
- `this` in regular functions is resolved at the **call site**, priority order: `new` > explicit (`call`/`apply`/`bind`) > implicit (`obj.fn()`) > default (`undefined` strict / `globalThis` sloppy).
- Detaching a method (`const f = obj.fn`) loses implicit binding — fix with `bind` or an arrow wrapper.
- Arrow functions have no own `this`: they capture the enclosing scope's `this` at definition, ignore `call`/`apply`/`bind`, and cannot be `new`-ed. Use them for callbacks, never as prototype/object methods.
- Put mutable state (arrays, objects) on instances in the constructor, never on the prototype — prototype state is shared by every instance.
