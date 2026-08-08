# Functions, Structs, and Methods
> **Data gets behavior**: structs hold state, methods attach behavior, and pointer vs value receivers control who can mutate what.

**Tier:** Beginner  ·  **Lesson handle:** Model a small domain (a bank account store) with structs and methods, choosing value vs pointer receivers deliberately and justifying each choice.

---

## Intuition

In L01 you wrote imperative Go — variables, loops, `fmt.Println`. That's like giving someone a list of instructions written on sticky notes. It works for small tasks, but the moment you have a "bank account" concept, you want to bundle the data (balance, owner) with the operations that act on it (deposit, withdraw, statement). Otherwise every caller has to remember which variables go together and which functions operate on them. Chaos scales linearly with the number of callers.

Go's answer is the struct-and-method pair. Think of it like a filing cabinet drawer. The drawer holds folders (fields). The label on the drawer tells you what belongs inside. Methods are the procedures written on a card taped to the front: "to deposit money, follow these steps." The card can't exist without the drawer, and the drawer without the card is just storage.

The twist Go adds — the one that surprises everyone coming from Python, Java, or Ruby — is the distinction between working on a *copy* of the drawer and working on *the drawer itself*. When you hand a colleague your drawer's contents photocopied, any changes they make don't affect the original. When you hand them a key to the actual drawer, their changes do. That's value receivers vs pointer receivers, and choosing correctly is the central skill of this rung.

---

## What's actually happening

### Function declarations and multiple return values

Go functions are first-class: you can assign them to variables, pass them as arguments, and return them from other functions. The declaration form is:

```go
func functionName(param1 type1, param2 type2) (returnType1, returnType2) {
    // body
}
```

Go's most idiomatic feature here is **multiple return values**. Instead of using exceptions or out-parameters, Go functions routinely return `(result, error)` pairs. The caller deals with both at the call site, which makes error handling visible in the code rather than hidden in a stack-unwinding mechanism.

```go
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("divide by zero")
    }
    return a / b, nil
}

result, err := divide(10, 3)
if err != nil {
    log.Fatal(err)
}
fmt.Println(result) // 3.3333...
```

**Named return values** give the return variables names, which serves two purposes: documentation (the signature tells you what each value means) and the ability to use a bare `return`. Use named returns sparingly — mostly for short functions or when they improve clarity. Overuse produces code that's hard to scan because the reader has to track which variable is being modified:

```go
// Named returns clarify a two-value result
func minMax(nums []int) (min, max int) {
    min, max = nums[0], nums[0]
    for _, n := range nums[1:] {
        if n < min { min = n }
        if n > max { max = n }
    }
    return // bare return — returns min and max as currently set
}
```

**Consecutive parameters of the same type** can be grouped:

```go
func add(x, y int) int { return x + y }
```

### Structs and composite literals

A **struct** is an ordered collection of named fields, each with a type. It's a value type: assigning a struct variable copies all of its fields.

```go
type Account struct {
    ID      int
    Owner   string
    balance float64 // unexported — lowercase
}
```

You create a struct value using a **composite literal**:

```go
// Named fields — preferred; order-independent; self-documenting
a := Account{ID: 1, Owner: "Alice", balance: 0}

// Positional — fragile; breaks if fields are reordered; avoid
a := Account{1, "Alice", 0}
```

Always use named fields in composite literals. Positional literals break silently if anyone adds or reorders a field.

### Exported vs unexported identifiers

Go's visibility system is brutally simple: **if the name starts with a capital letter, it's exported (public). If it starts with a lowercase letter, it's unexported (package-private).** There is no `public`, `private`, or `protected` keyword.

```go
type Account struct {
    ID      int     // exported — visible to any package that imports this one
    Owner   string  // exported
    balance float64 // unexported — only code in the same package can read/write this
}
```

This rule applies to everything: types, functions, methods, struct fields, constants, variables. The implication for the `Account` type above is that outside packages can read `ID` and `Owner` directly, but can only touch `balance` through exported methods you choose to expose. That's your encapsulation boundary.

### Pointers and the address-of operator

A **pointer** holds the memory address of a value rather than the value itself. In Go:

- `&x` takes the address of `x`, producing a `*T` where `T` is the type of `x`
- `*p` dereferences a pointer `p`, giving you the value it points to

```go
a := Account{ID: 1, Owner: "Alice"}

p := &a       // p is *Account; p holds the memory address of a
p.Owner = "Bob" // Go automatically dereferences: equivalent to (*p).Owner = "Bob"

fmt.Println(a.Owner) // "Bob" — the original was mutated through the pointer
```

When you pass a struct to a function without a pointer, Go copies the entire struct. The function works on the copy; the original is unchanged. With a pointer, the function works on the original.

### Methods and receivers

A **method** is a function with a special first parameter called the **receiver**. The receiver appears in parentheses between `func` and the method name:

```go
// Value receiver — operates on a copy
func (a Account) String() string {
    return fmt.Sprintf("Account[%d] owner=%s balance=%.2f", a.ID, a.Owner, a.balance)
}

// Pointer receiver — operates on the original
func (a *Account) Deposit(amount float64) error {
    if amount <= 0 {
        return fmt.Errorf("deposit amount must be positive, got %.2f", amount)
    }
    a.balance += amount
    return nil
}
```

You call methods with dot notation, regardless of whether the receiver is a pointer or value:

```go
a := Account{ID: 1, Owner: "Alice"}
a.Deposit(100)       // Go automatically takes &a because Deposit has a pointer receiver
fmt.Println(a)       // calls String() automatically via the Stringer interface
```

### Value receiver vs pointer receiver — the decision

This is the most important judgment call in this rung. Use the following decision tree:

**Use a pointer receiver when:**
1. The method needs to mutate the receiver (change any field). This is the dominant case.
2. The struct is large enough that copying it on every call would be wasteful. There is no hard threshold; use judgment — a struct with more than a handful of fields is a candidate.
3. You want consistency: if *any* method on a type uses a pointer receiver, make *all* methods on that type use pointer receivers. Mixed receivers are legal but confusing.

**Use a value receiver when:**
1. The method only reads the receiver and the struct is small.
2. You explicitly want to prevent callers from mutating the receiver through the method.
3. You are implementing an interface where value-receiver semantics are expected (more on interfaces in L04).

```mermaid
flowchart TD
    A["Choosing a receiver for method M on type T"] --> B{"Does M mutate the receiver?"}
    B -->|"Yes"| C["Use pointer receiver *T"]
    B -->|"No"| D{"Is T large<br/>(more than a handful of fields)?"}
    D -->|"Yes"| C
    D -->|"No"| E{"Do other methods on T<br/>already use pointer receivers?"}
    E -->|"Yes"| C
    E -->|"No"| F["Use value receiver T"]
```

*Value vs pointer receiver is decided once per type, not method by method — the moment any method needs a pointer, consistency pulls the rest along.*

In practice, **most types whose methods mutate state end up with all pointer receivers**. Pure read-only value types (like a `Point{X, Y float64}` used only for math) are natural fits for value receivers.

```go
// Point is small and never mutated by these methods — value receivers are right
type Point struct{ X, Y float64 }

func (p Point) Distance(q Point) float64 {
    dx, dy := p.X-q.X, p.Y-q.Y
    return math.Sqrt(dx*dx + dy*dy)
}

// Account holds mutable state — pointer receivers throughout
type Account struct { ... }
func (a *Account) Deposit(amount float64) error { ... }
func (a *Account) Withdraw(amount float64) error { ... }
func (a *Account) Balance() float64 { return a.balance }
```

### Struct embedding for composition

Go has no inheritance. Instead it has **embedding**: you place one struct type inside another without giving it a field name. The embedded type's fields and methods are **promoted** — they appear as if they belong to the outer struct.

```go
type Timestamped struct {
    CreatedAt time.Time
    UpdatedAt time.Time
}

type Account struct {
    Timestamped        // embedded — no field name
    ID      int
    Owner   string
    balance float64
}

a := Account{
    Timestamped: Timestamped{
        CreatedAt: time.Now(),
        UpdatedAt: time.Now(),
    },
    ID:    1,
    Owner: "Alice",
}

fmt.Println(a.CreatedAt) // promoted — no need for a.Timestamped.CreatedAt
```

Embedding is composition, not inheritance. There is no polymorphism involved. If `Timestamped` has a method `Age()`, then `Account` also has that method through promotion — but an `Account` is not a `Timestamped`, and you cannot substitute one for the other without an interface. That distinction matters when you get to L04.

### The comma-ok idiom

Two situations in Go return an optional second boolean value to signal "did this succeed":

**Map lookups:**

```go
accounts := map[int]*Account{
    1: {ID: 1, Owner: "Alice"},
}

acc, ok := accounts[42] // ok is false if key 42 is not present
if !ok {
    fmt.Println("account not found")
    return
}
fmt.Println(acc.Owner)
```

Without the `, ok` pattern, a missing map key returns the zero value for the value type — `nil` for a pointer, `0` for an int. If you don't check, you'll dereference a nil pointer and panic.

**Type assertions** (preview — covered fully in L04):

```go
var i interface{} = "hello"
s, ok := i.(string) // ok is true; s is "hello"
n, ok := i.(int)    // ok is false; n is 0; no panic
```

The `, ok` form never panics. The single-value form `s := i.(string)` panics if the type doesn't match. Always use `, ok` unless you are certain of the type.

---

## The workflow (copy this)

Follow these steps each time you design a new type in Go:

1. **Name the concept.** Write the type name (capitalized, exported if it will be used outside the package) and ask: what data does this concept hold? List the fields.

2. **Choose visibility per field.** Fields that should be read or set directly by callers get capital letters. Fields that should only be changed through controlled methods get lowercase. When in doubt, lowercase first — you can always export later. You cannot unexport without a breaking change.

3. **Write a constructor function.** Go has no built-in constructors, but the convention is `New<Type>(...)`. It returns `*Type` (pointer) when the type will be mutated, `Type` (value) when it's immutable. The constructor validates arguments and sets up any invariants.

4. **List the behaviors (methods).** For each method ask: does this method mutate state? If yes, pointer receiver. If no but the struct is large, still pointer receiver for consistency. If it's a tiny read-only type, value receiver.

5. **Implement methods one at a time with error returns.** Return `error` as the last return value whenever the operation can fail. Use `fmt.Errorf("context: %w", err)` to wrap errors with context (L03 covers wrapping in depth).

6. **Test the comma-ok pattern at every map access.** If you have a store or registry keyed by ID, every lookup needs `acc, ok := store[id]; if !ok { ... }`.

7. **Run `go vet` and `gofmt`.** `gofmt` is not optional — it's the canonical Go formatting tool and the entire ecosystem assumes its output.

---

## Produce the artifact

Build a minimal bank account domain: an `Account` type, an `AccountStore` that manages multiple accounts, and a small `main` that exercises all of them. Fill in the `// TODO` comments.

```go
package main

import (
    "errors"
    "fmt"
    "time"
)

// --- Domain types ---

// Account represents a single bank account.
// balance is unexported: callers must use Deposit/Withdraw/Balance.
type Account struct {
    ID        int
    Owner     string
    CreatedAt time.Time
    balance   float64
}

// NewAccount constructs a valid Account. Returns an error if owner is empty.
func NewAccount(id int, owner string) (*Account, error) {
    if owner == "" {
        return nil, errors.New("owner must not be empty")
    }
    return &Account{
        ID:        id,
        Owner:     owner,
        CreatedAt: time.Now(),
    }, nil
}

// Balance returns the current balance. Value receiver: read-only, consistent
// with the principle that read-only methods on pointer-receiver types should
// still use pointer receivers for uniformity — but Balance is simple enough
// that either works. We use pointer here for consistency with Deposit/Withdraw.
func (a *Account) Balance() float64 {
    return a.balance
}

// Deposit adds amount to the balance. Pointer receiver: mutates a.balance.
func (a *Account) Deposit(amount float64) error {
    // TODO: return an error if amount <= 0
    a.balance += amount
    return nil
}

// Withdraw subtracts amount from the balance.
// Pointer receiver: mutates a.balance.
func (a *Account) Withdraw(amount float64) error {
    // TODO: return errors for amount <= 0 and insufficient funds
    a.balance -= amount
    return nil
}

// String implements fmt.Stringer. Value receiver would work too, but we use
// pointer for consistency. Go will automatically take the address when needed.
func (a *Account) String() string {
    return fmt.Sprintf("Account{ID:%d Owner:%q Balance:%.2f}", a.ID, a.Owner, a.balance)
}

// --- Store ---

// AccountStore is a registry of accounts keyed by ID.
// The map and nextID are unexported: all access goes through methods.
type AccountStore struct {
    accounts map[int]*Account
    nextID   int
}

// NewAccountStore constructs an empty store.
func NewAccountStore() *AccountStore {
    return &AccountStore{
        accounts: make(map[int]*Account),
        nextID:   1,
    }
}

// Create adds a new account for the given owner and returns it.
func (s *AccountStore) Create(owner string) (*Account, error) {
    acc, err := NewAccount(s.nextID, owner)
    if err != nil {
        return nil, fmt.Errorf("AccountStore.Create: %w", err)
    }
    s.accounts[s.nextID] = acc
    s.nextID++
    return acc, nil
}

// Get retrieves an account by ID. Returns an error if not found.
// Note the comma-ok pattern on the map lookup.
func (s *AccountStore) Get(id int) (*Account, error) {
    acc, ok := s.accounts[id]
    if !ok {
        return nil, fmt.Errorf("account %d not found", id)
    }
    return acc, nil
}

// Transfer moves amount from one account to another atomically (within this
// single-threaded context — real concurrency-safe transfers come in L06/L07).
func (s *AccountStore) Transfer(fromID, toID int, amount float64) error {
    from, err := s.Get(fromID)
    if err != nil {
        return fmt.Errorf("transfer source: %w", err)
    }
    to, err := s.Get(toID)
    if err != nil {
        return fmt.Errorf("transfer destination: %w", err)
    }
    if err := from.Withdraw(amount); err != nil {
        return fmt.Errorf("transfer withdraw: %w", err)
    }
    // TODO: if Deposit fails, you have a partial transfer. How would you fix it?
    return to.Deposit(amount)
}

// --- main ---

func main() {
    store := NewAccountStore()

    alice, err := store.Create("Alice")
    if err != nil {
        fmt.Println("error:", err)
        return
    }
    bob, _ := store.Create("Bob")

    alice.Deposit(500)
    alice.Deposit(200)
    bob.Deposit(100)

    fmt.Println(alice) // Account{ID:1 Owner:"Alice" Balance:700.00}
    fmt.Println(bob)   // Account{ID:2 Owner:"Bob" Balance:100.00}

    if err := store.Transfer(alice.ID, bob.ID, 150); err != nil {
        fmt.Println("transfer failed:", err)
    }

    fmt.Println(alice) // Balance:550.00
    fmt.Println(bob)   // Balance:250.00

    // Demonstrate comma-ok on a missing account
    _, err = store.Get(999)
    fmt.Println(err) // account 999 not found
}
```

**What to do with the TODOs:**

- `Deposit`: return `fmt.Errorf("deposit amount must be positive, got %.2f", amount)` when `amount <= 0`.
- `Withdraw`: return errors for non-positive amount and for `amount > a.balance` (insufficient funds).
- The partial-transfer question: consider checking `from.Balance() >= amount` before calling `Withdraw`, so you never mutate `from` unless the whole transfer can succeed.

Run it: `go run .` — it should print balances before and after the transfer, then the not-found error.

---

## Pitfalls

### 1. Mixing value and pointer receivers on the same type

```go
// BAD — inconsistent receivers confuse the method set rules
func (a Account) Balance() float64 { return a.balance }   // value
func (a *Account) Deposit(amount float64) { ... }         // pointer

// GOOD — all pointer receivers for a mutable type
func (a *Account) Balance() float64 { return a.balance }
func (a *Account) Deposit(amount float64) { ... }
```

The method set of `Account` (value) includes only value-receiver methods. The method set of `*Account` (pointer) includes both. Mixed receivers mean that `Account` does not satisfy interfaces requiring pointer-receiver methods, leading to compiler errors that are hard to diagnose if you don't know the rule.

### 2. Forgetting that struct assignment copies

```go
a := Account{ID: 1, Owner: "Alice", balance: 500}
b := a              // b is a full copy
b.balance = 0       // only b is changed
fmt.Println(a.balance) // still 500
```

This surprises people who come from reference-heavy languages. If you want `b` to refer to the same account as `a`, use `b := &a` (a pointer). But think carefully: sharing mutable state through raw pointers without synchronization will cause data races once goroutines enter the picture (L06).

### 3. Calling a pointer-receiver method on a non-addressable value

```go
func getAccount() Account {
    return Account{ID: 1, Owner: "Alice"}
}

getAccount().Deposit(100) // compile error: cannot take the address of getAccount()
```

Functions return values, not addressable locations. If `Deposit` has a pointer receiver and you try to call it on a function return, Go cannot automatically take the address. Fix: return `*Account` from the function, or assign the result to a variable first.

### 4. Uninitialized map in a struct

```go
type AccountStore struct {
    accounts map[int]*Account
}

var s AccountStore        // zero value — accounts is nil
s.accounts[1] = &Account{} // panic: assignment to entry in nil map
```

Always initialize maps before writing to them. Either use `make(map[int]*Account)` in a constructor, or use `make` inline. The zero value of a map is `nil`, which is readable (a lookup returns the zero value and `ok = false`) but not writable.

### 5. Ignoring the second return value of a map lookup

```go
acc := store.accounts[id]  // if id is missing, acc is nil
acc.Deposit(100)           // panic: nil pointer dereference
```

Always use the comma-ok pattern for map lookups where the key might be absent. The compiler does not enforce this — the single-value form is legal — so discipline is on you.

### 6. Unexported fields across package boundaries

```go
// package bank
type Account struct {
    ID      int
    balance float64 // unexported
}

// package main
import "bank"
a := bank.Account{ID: 1, balance: 500} // compile error: cannot refer to unexported field
```

Once a field is unexported, code outside the defining package cannot read or set it in a composite literal or directly. This is the encapsulation mechanism working as intended — but it means you must provide exported methods or constructors to initialize those fields.

### 7. Using a bare `return` in a long function with named returns

Named returns are convenient in short functions but become a maintenance hazard in longer ones, because a bare `return` anywhere returns the *current* values of the named variables — even if those variables were modified deep inside the function in ways the reader didn't notice.

```go
// RISKY in a long function
func process(x int) (result int, err error) {
    result = x * 2
    // ... 50 lines of code ...
    if someCondition {
        result = 0  // did you mean to return 0? Bare return below will.
    }
    return // returns whatever result and err currently hold
}
```

For functions longer than ten or fifteen lines, prefer explicit `return result, err` even with named return variables. Reserve bare returns for short helper functions where the intent is crystal clear.

---

## Terms used

**Composite literal** — Syntax for constructing a struct, array, slice, or map value inline: `Account{ID: 1, Owner: "Alice"}`. Named-field form is preferred over positional.

**Exported identifier** — Any top-level name (type, function, field, constant, variable) whose first character is an uppercase letter. Visible to code in other packages.

**Method** — A function with a receiver. Declared as `func (r ReceiverType) MethodName(...) ...`. Called with dot notation on a value of the receiver type.

**Method set** — The set of methods associated with a type. `T` has only value-receiver methods in its method set. `*T` has both value-receiver and pointer-receiver methods. Relevant to interface satisfaction (L04).

**Multiple return values** — Go functions can return more than one value, conventionally used to return a result and an error together.

**Named return values** — Return variables given names in the function signature. Enables bare `return` and can serve as documentation. Use sparingly.

**Pointer receiver** — A method receiver declared as `*T`. The method operates on the original value and can mutate it.

**Receiver** — The special first parameter of a method, appearing between `func` and the method name. Determines which type "owns" the method.

**Struct** — A composite data type with named fields, each with its own type. A value type: assignment copies all fields.

**Struct embedding** — Placing one struct type inside another without a field name. The embedded type's fields and methods are promoted to the outer type.

**Unexported identifier** — Any name whose first character is lowercase. Accessible only within the defining package.

**Value receiver** — A method receiver declared as `T` (not a pointer). The method operates on a copy of the value and cannot affect the original.

**Comma-ok idiom** — The two-value assignment form for map lookups (`v, ok := m[k]`) and type assertions (`v, ok := x.(T)`). The boolean `ok` signals whether the operation succeeded. Never panics.

**Zero value** — The value a variable holds before it is explicitly initialized. For structs, every field is set to its own zero value (`0`, `""`, `nil`, `false` depending on type). For maps, the zero value is `nil`.

---

## Going deeper

**Practice variations to try:**
- Add a `Statement() string` method to `Account` that formats a mini-statement (owner, balance, account age using `time.Since(a.CreatedAt)`).
- Add a `List() []*Account` method to `AccountStore` that returns all accounts sorted by ID.
- Change `Withdraw` to prevent the balance from going negative, and update `Transfer` to roll back the withdrawal if the deposit fails.
- Add a second embedded type — say `AuditLog` that records the last five operations — and see how promotion interacts with the outer type's own methods.

**What to read:**
- The official Go tour section on methods and interfaces (tour.golang.org) covers this ground interactively.
- Effective Go ("Methods", "Pointers vs. Values") gives the authoritative rationale from the language authors.
- The Go specification section "Method sets" is dense but worth reading once you feel comfortable with the basics.

**Bridge to L03:** You have seen `error` values returned from `Deposit`, `Withdraw`, and `Get`. So far they're created fresh with `fmt.Errorf`. The next rung — *Errors as Values* — shows you how to wrap errors to preserve their chain of causes, how to inspect that chain with `errors.Is` and `errors.As`, and why `panic` is reserved for programmer mistakes rather than routine failures. Everything you built here — especially the `Transfer` partial-failure question — will click into place once you understand wrapping.
