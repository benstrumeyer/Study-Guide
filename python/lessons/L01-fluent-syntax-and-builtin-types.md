# Fluent Syntax and the Built-in Types
> **Read the language, pick the right box**: Python gives you four workhorse containers and a clear syntax — learn to reach for the right one instantly.

**Tier:** Beginner  ·  **Lesson handle:** Write a single-file script that reads a text file, tallies word frequencies into a dict, and prints the top N — using a for-loop, str methods, and dict access, with no crashes on a missing file.

---

## Intuition

Imagine you're sorting a pile of receipts by category into labeled folders on your desk. You grab each receipt, read the category written on it, find the matching folder, and drop it in. If the folder doesn't exist yet, you make one. At the end, you sort the folders by thickness and announce the top three.

That's the word-frequency script you're about to write. The receipts are words. The folders are entries in a Python `dict`. The act of counting is incrementing a number. The only thing that makes it Python-specific is *which container you pick for the job* and *how you express the loop that drives it*.

Python's built-in types aren't just a feature list — they're a vocabulary. When you know what each one is for, you stop fighting the language and start using it. That fluency is what this lesson buys you.

---

## What's Actually Happening

### The interpreter reads your file top to bottom

When you run `python word_freq.py`, the CPython interpreter loads your source file, compiles it to bytecode in memory, and executes that bytecode one statement at a time, top to bottom, left to right. There is no separate compilation step you invoke manually. This is why mistakes on line 40 don't surface until the interpreter reaches line 40.

### Variables are names, not boxes

In most beginner mental models, a variable "contains" a value. Python is different: a variable is a *name tag* that points to an object. When you write:

```python
words = ["apple", "banana", "apple"]
```

you create a list object in memory and attach the name `words` to it. When you write:

```python
copy = words
```

you attach a second name to the *same* list — you haven't duplicated the data. This matters enormously once you start passing lists into functions.

### The four workhorses and when to use each

| Type | Mutable? | Ordered? | Duplicate values? | Typical job |
|------|----------|----------|-------------------|-------------|
| `list` | Yes | Yes | Yes | Sequences you'll add to or sort |
| `tuple` | No | Yes | Yes | Immutable records; function return bundles |
| `dict` | Yes | Yes (insertion order, Python 3.7+) | Keys: no; Values: yes | Key → value lookup |
| `set` | Yes | No | No | Membership tests; deduplication |

**Mutability** is the big dividing line. A `list` can be changed after creation — you can append, remove, or sort it. A `tuple` cannot — once made, it stays that shape. A `dict` maps unique keys to values; looking up a key is fast (roughly constant time) because dicts are implemented as hash tables. A `set` is like a dict with no values, just keys — great for "have I seen this before?" questions.

For this lesson's word-frequency problem, `dict` is the clear choice: you need to map each unique word (key) to its count (value), and you'll keep updating the count as you scan.

### Strings are sequences of characters — and immutable

`str` is its own type, separate from the containers above, but it behaves *like* a sequence. You can iterate over its characters, slice it, and check membership (`"py" in "python"` → `True`). Because strings are immutable, every operation that looks like it modifies a string actually produces a new one:

```python
s = "hello"
s.upper()   # produces "HELLO" — s is unchanged
print(s)    # still "hello"
```

The methods you'll use constantly: `.split()`, `.strip()`, `.lower()`, `.replace()`. Each returns a new string.

### `for` loops iterate over any iterable

Python's `for` loop doesn't require an index. It asks an object: "give me your next item", repeatedly, until the object says it's done. Any object that supports this protocol is an *iterable*: lists, tuples, strings, dicts (which yield their keys), files (which yield their lines), and many more.

```python
for line in open("myfile.txt"):
    # line is a string, one line at a time
    ...
```

This is why you almost never write `for i in range(len(items))` in Python — you just write `for item in items`.

### Truthiness: Python evaluates almost anything as a bool

Python containers have built-in truth values: an empty list `[]`, empty dict `{}`, empty string `""`, and `0` and `None` are all **falsy**. Everything else is truthy. This lets you write:

```python
if words:          # True when words is non-empty
    ...
```

instead of `if len(words) > 0`. This is idiomatic Python. Learn to trust it.

### Exceptions are the normal error path

When something goes wrong — a file doesn't exist, a key isn't in a dict, a string can't convert to int — Python raises an *exception*. If you don't handle it, the interpreter prints a *traceback* (the stack of calls that led to the error) and exits. Tracebacks are not failure messages to hide; they are precise diagnostic tools. Read them bottom-up: the last line tells you the exception type and message; the lines above trace back through your code to where it happened.

You handle exceptions with `try / except`:

```python
try:
    f = open("data.txt")
except FileNotFoundError:
    print("File not found — please check the path.")
```

Catch the *specific* exception you expect, not bare `except`. Catching everything silently is a common beginner trap that turns loud obvious errors into quiet mysterious bugs.

---

## The Workflow (copy this)

Follow these steps in order. Each step has a clear verification.

**Step 1 — Open a terminal, confirm your Python version**

```
python --version
```

You want Python 3.8 or newer. The exact minor version doesn't matter for this lesson; check the official docs for the current supported releases.

**Step 2 — Create a working directory and a sample text file**

Make a folder called `word_freq/`. Inside it, create `sample.txt` — paste in any paragraph of text. A few sentences is enough; a page is better.

```
mkdir word_freq
cd word_freq
```

Create `sample.txt` with any text editor. Something like:

```
the quick brown fox jumps over the lazy dog
the dog barked at the fox and the fox ran away
```

**Step 3 — Create `word_freq.py` with the skeleton from the next section**

Open the file in your editor. Type — do not copy-paste — the skeleton. Typing is slower but builds muscle memory for the syntax.

**Step 4 — Run it against the sample file**

```
python word_freq.py sample.txt 5
```

Verify: you see five words and their counts, sorted highest-first, with no traceback.

**Step 5 — Test the missing-file path**

```
python word_freq.py ghost.txt 5
```

Verify: you see a friendly error message ("File not found…"), not a raw traceback.

**Step 6 — Test edge cases by hand**

- What happens when N is larger than the number of unique words? The script should just print all of them.
- What happens when the file is empty? You should get an empty result, not a crash.

---

## Produce the Artifact

Here is a fully worked implementation. Read it top to bottom before running it; the inline comments are part of the lesson.

```python
"""
word_freq.py — tally word frequencies in a text file and print the top N.

Usage:
    python word_freq.py <filename> <top_n>

Example:
    python word_freq.py sample.txt 10
"""

import sys


def count_words(filepath: str) -> dict:
    """
    Read the file at filepath and return a dict mapping
    each lowercase word to the number of times it appears.

    Raises FileNotFoundError if the file does not exist.
    """
    counts = {}  # start with an empty dict

    # open() returns a file object; iterating it yields one line at a time.
    # We open in text mode (the default). No explicit close needed here because
    # we're using a with-block — more on that in L06.
    with open(filepath, encoding="utf-8") as f:
        for line in f:
            # .strip() removes leading/trailing whitespace including the newline.
            # .lower() normalises case so "The" and "the" count as one word.
            # .split() splits on any run of whitespace; returns a list of strings.
            words = line.strip().lower().split()

            for word in words:
                # Remove punctuation by keeping only alphabetic characters.
                # This is not the most robust approach — see Pitfalls — but it's
                # good enough for this lesson.
                clean = "".join(ch for ch in word if ch.isalpha())

                # Skip empty strings that result from punctuation-only tokens.
                if not clean:
                    continue

                # dict.get(key, default) returns the value for key if it exists,
                # or default if it doesn't — no KeyError.
                counts[clean] = counts.get(clean, 0) + 1

    return counts


def top_n_words(counts: dict, n: int) -> list:
    """
    Return a list of (word, count) tuples, sorted by count descending,
    limited to the top n entries.
    """
    # dict.items() yields (key, value) pairs.
    # sorted() returns a new list; it doesn't sort in place.
    # key=lambda item: item[1] tells sorted to rank by the count (index 1).
    # reverse=True means highest count first.
    sorted_pairs = sorted(counts.items(), key=lambda item: item[1], reverse=True)

    # Slicing a list with [:n] gives the first n elements.
    # If n > len(sorted_pairs), you just get the whole list — no IndexError.
    return sorted_pairs[:n]


def main():
    # sys.argv is a list of strings: [script_name, arg1, arg2, ...]
    # We expect exactly two arguments after the script name.
    if len(sys.argv) != 3:
        print("Usage: python word_freq.py <filename> <top_n>")
        sys.exit(1)  # exit with a non-zero code to signal failure

    filepath = sys.argv[1]

    # int() raises ValueError if the string isn't a valid integer.
    # We could handle that too, but keep it simple for now.
    n = int(sys.argv[2])

    # Handle the missing-file case gracefully — no raw traceback.
    try:
        counts = count_words(filepath)
    except FileNotFoundError:
        print(f"Error: file '{filepath}' not found. Check the path and try again.")
        sys.exit(1)

    results = top_n_words(counts, n)

    if not results:
        print("The file contained no recognisable words.")
        return

    # f-strings let you embed expressions directly in string literals.
    print(f"\nTop {n} words in '{filepath}':\n")

    # Enumerate gives us (index, value) pairs; we use it for a rank number.
    for rank, (word, count) in enumerate(results, start=1):
        # str.ljust(width) left-justifies into a field of that width —
        # keeps columns aligned.
        print(f"  {rank:>3}. {word:<20} {count}")


if __name__ == "__main__":
    # This guard means: only run main() when this file is executed directly,
    # not when it's imported as a module by another script.
    main()
```

### Walking through the key moments

**`counts = {}`** — An empty dict literal. You could also write `dict()`, but `{}` is the idiomatic form.

**`counts.get(clean, 0) + 1`** — The canonical pattern for incrementing a counter in a plain dict. `counts[clean]` would raise `KeyError` on the first occurrence. `.get(key, default)` eliminates that by returning 0 when the key is missing, then you add 1 and write it back. Once you meet `collections.defaultdict` (L02) and `collections.Counter` (also L02), you'll see even shorter ways to do this — but understanding why `.get()` works here is the foundation.

**`sorted(counts.items(), key=lambda item: item[1], reverse=True)`** — `dict.items()` returns view object of `(key, value)` pairs. `sorted()` accepts any iterable and returns a sorted list. The `key` argument is a function applied to each element before comparison. A `lambda` is an anonymous function written inline: `lambda item: item[1]` takes a tuple `(word, count)` and returns `count`. `reverse=True` flips to descending. You'll see this pattern constantly.

**`for rank, (word, count) in enumerate(results, start=1)`** — Two Python idioms stacked. `enumerate()` wraps an iterable and yields `(index, item)` pairs. Because each item is itself a tuple `(word, count)`, we *unpack* it inline with `(word, count)`. This is a preview of L02's unpacking theme; notice how it eliminates index noise.

**`if __name__ == "__main__"`** — Every Python file has a `__name__` variable. When run directly, it equals `"__main__"`. When imported by another file, it equals the module's name. This guard is how you make a file both runnable and importable without the `main()` call firing on import.

---

## Pitfalls

### 1. Catching `Exception` or bare `except`

**Wrong:**
```python
try:
    counts = count_words(filepath)
except:
    print("Something went wrong.")
```

**Why it's wrong:** This catches *everything*, including `KeyboardInterrupt` (Ctrl-C) and `SystemExit`. You lose all diagnostic information and make it impossible to know what actually failed.

**Fix:** Catch the specific exception you expect.
```python
except FileNotFoundError:
    print(f"File '{filepath}' not found.")
```

If you genuinely don't know what might be raised and want a catch-all, use `except Exception as e:` and at minimum print `e` so you can debug.

---

### 2. Mutating a list while iterating over it

**Wrong:**
```python
items = [1, 2, 3, 4, 5]
for item in items:
    if item % 2 == 0:
        items.remove(item)  # modifying the list we're iterating!
```

**Why it's wrong:** Python's list iterator tracks an index. When you remove an element, everything shifts, and the iterator skips elements silently. You get unpredictable results with no error.

**Fix:** Iterate over a copy or build a new list.
```python
items = [x for x in items if x % 2 != 0]
```

---

### 3. Using a mutable default argument

**Wrong:**
```python
def append_to(element, to=[]):
    to.append(element)
    return to
```

**Why it's wrong:** Default argument values are evaluated *once* at function definition time, not each call. The list `[]` is created once and reused. Every call that omits `to` adds to the same list.

```python
append_to(1)  # [1]
append_to(2)  # [1, 2]  ← not [2]
```

**Fix:** Use `None` as the sentinel, create inside the function.
```python
def append_to(element, to=None):
    if to is None:
        to = []
    to.append(element)
    return to
```

---

### 4. Forgetting that `str.split()` strips but `str.strip()` alone doesn't split

**Wrong mental model:** Thinking `.split()` removes punctuation or handles edge cases you haven't told it about.

**What actually happens:** `.split()` with no argument splits on any run of whitespace and discards leading/trailing whitespace in the process. `"  hello world  ".split()` → `["hello", "world"]`. But `"hello, world".split()` → `["hello,", "world"]` — the comma stays attached.

**Fix:** After splitting, clean each token. The script above uses `"".join(ch for ch in word if ch.isalpha())`. This works but strips hyphens from words like "well-known". For a production tool you'd use `re.sub(r"[^\w]", "", word)` or `str.translate()` with a punctuation table. For this lesson, the `.isalpha()` approach is good enough — just know its limits.

---

### 5. `dict[key]` vs `dict.get(key)`

**Wrong:**
```python
counts["newword"] += 1  # KeyError on first occurrence
```

**Why it's wrong:** On the very first time you see a word, the key doesn't exist. `dict[key]` raises `KeyError`.

**Fix (plain dict):** Use `.get()` with a default.
```python
counts["newword"] = counts.get("newword", 0) + 1
```

**Fix (idiomatic):** Once you know `collections.Counter` (L02), you'll use that instead. But understanding why `KeyError` happens and how `.get()` solves it is knowledge you keep forever.

---

### 6. Reading the traceback wrong

Python tracebacks print innermost frame last. Beginners often read the first line and stop.

```
Traceback (most recent call last):
  File "word_freq.py", line 42, in main
    counts = count_words(filepath)
  File "word_freq.py", line 18, in count_words
    with open(filepath, encoding="utf-8") as f:
FileNotFoundError: [Errno 2] No such file or directory: 'ghost.txt'
```

**The actual error** is the last line: `FileNotFoundError`. The lines above show the call stack: `main` called `count_words` which called `open`. Read bottom-up for the cause; read top-down to understand the call path that got there.

---

### 7. Script runs in the REPL vs as a file — and why it matters

In the REPL (`python` with no arguments), you type one expression at a time and see results immediately. In a file, you need `print()` to see output; bare expressions are silently discarded.

The REPL is great for experiments. Files are for programs. Know which one you're in. The guard `if __name__ == "__main__"` exists precisely because of this distinction.

---

## Terms Used

**Bytecode** — The compact, lower-level instruction set CPython compiles your source to before executing it. You never write or read it directly.

**Container type** — A type whose primary job is to hold other objects. `list`, `tuple`, `dict`, and `set` are Python's built-in containers.

**Dict** (`dict`) — A mutable mapping from unique keys to values, implemented as a hash table. Key lookup is approximately constant time regardless of size.

**Exception** — An object that represents an error condition. When Python raises one, execution unwinds up the call stack until a matching `except` clause catches it, or the program exits.

**f-string** — A string literal prefixed with `f` that allows embedding Python expressions inside `{}`. `f"count is {n}"` evaluates `n` at runtime.

**Falsy** — A value that Python evaluates as `False` in a boolean context. Empty containers, `0`, `""`, and `None` are all falsy.

**Hash table** — The data structure underlying `dict` and `set`. It maps keys to positions in memory using a hash function, making lookup fast.

**Immutable** — Cannot be changed after creation. `str`, `int`, `float`, `tuple` are immutable. Modifying them produces a new object.

**Iterable** — Any object that can yield items one at a time. Lists, strings, files, dicts, and many more qualify.

**KeyError** — The exception raised when you access a dict with a key that doesn't exist.

**Lambda** — An anonymous function defined inline with the `lambda` keyword. `lambda x: x * 2` is a function that doubles its argument.

**List** (`list`) — A mutable, ordered sequence. Use when you need to grow, shrink, or sort a collection.

**Mutable** — Can be changed after creation. `list`, `dict`, `set` are mutable.

**`__name__`** — A built-in variable present in every Python module. Equals `"__main__"` when the file is run directly; equals the module name when imported.

**Set** (`set`) — A mutable, unordered collection of unique elements. Backed by a hash table; fast membership test.

**`sys.argv`** — A list of strings holding the command-line arguments. `sys.argv[0]` is the script name; subsequent entries are the arguments you typed.

**Traceback** — The formatted error report Python prints when an unhandled exception occurs. Read it bottom-up: last line is the exception type and message.

**Tuple** (`tuple`) — An immutable, ordered sequence. Use for fixed-shape records or when you want to signal "this should not change".

**Truthiness** — Python's rule for evaluating any object as a boolean. Non-empty containers and non-zero numbers are truthy; their empty/zero counterparts are falsy.

**Unpacking** — Binding multiple names to multiple values in one statement: `a, b = (1, 2)`. Works on any iterable of the right length.

---

## Going Deeper

You now have a complete mental model of Python's basic containers, the `for` loop, `dict` access patterns, exception handling, and the structure of a runnable script. Before moving to the next rung, experiment with these variations on your own:

1. **Sort alphabetically within a count tier.** If two words appear equally often, sort them A–Z. Hint: `sorted()` accepts a tuple as a key — `key=lambda item: (-item[1], item[0])`.

2. **Add a `--min-count` flag.** Filter out words that appear fewer than N times. `sys.argv` is just a list; add another condition before building `results`.

3. **Count lines and total words as well.** Return a second dict or a named tuple alongside `counts`. This will force you to think about what a function returns and how callers use it.

4. **Try it on a large file.** Download a public-domain book as plain text (Project Gutenberg is a good source). Notice that the script still runs in well under a second. The bottleneck at this scale is disk I/O, not your Python code.

**One thing to look up in the official docs:** `collections.Counter`. It's a dict subclass designed exactly for counting, and it has a `.most_common(n)` method that replaces the `sorted` call in this script. Reading its docs will preview the Standard Library idiom theme of L02.

---

**Bridge to L02:** The word-frequency script works, but it still has some loop scaffolding — the explicit `for word in words` loop with the manual `.get()` dance — that experienced Python programmers would collapse into a single tool from `collections`. Rung 2 is about exactly that: recognising the pattern, knowing which stdlib module solves it, and rewriting your own loops away.
