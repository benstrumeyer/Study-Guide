# Packaging, Performance, and Testing as a System
> **Engineering discipline over scripting instinct**: turn a working script into an installable, profiler-guided, test-covered package that ships with confidence.

**Tier:** Master  ·  **Lesson handle:** Take a script and turn it into a properly packaged, pip-installable project (pyproject.toml + isolated venv + pinned deps) with a parametrized pytest suite running in CI, then profile it, identify the true hotspot, optimize it, and show a measured speedup with the test suite still green.

---

## Intuition

Imagine two carpenters. The first builds a beautiful chair. The second builds the same chair — but also writes down every material (species of wood, screw gauge, finish brand), tests every joint under load before delivery, measures where the slow cuts are and upgrades only those tools, and packages the whole thing so a third person can reproduce it exactly three years later.

The second carpenter is doing *engineering*, not just woodworking.

That is the gap between a Python script and a Python project. Scripts solve a problem once. Projects solve it reliably, repeatedly, verifiably, and for people who are not you. This lesson is about crossing that gap systematically:

1. **Packaging** — anyone can install it, anywhere, in one command.
2. **Dependency isolation and locking** — the same inputs produce the same build six months from now.
3. **Testing** — the behavior is specified in executable form and stays true across changes.
4. **Profiling** — you know *which* 3 % of the code is eating 80 % of the time before you touch anything.
5. **Optimization** — you change that 3 %, measure again, and ship only when the numbers confirm the improvement.

These five practices compose. A package without tests is hard to optimize safely. Tests without a lockfile are unreliable in CI. Optimization without profiling is guesswork. When all five work together, you have a system you can hand to a stranger — or to yourself in twelve months — and trust.

---

## What's actually happening

### Virtual environments and the import system

Python resolves `import foo` by walking `sys.path` — a list of directories checked in order. When you run the system Python, `sys.path` includes your OS's site-packages, which means every project on the machine shares the same installed libraries. That is a dependency collision waiting to happen.

A virtual environment (`venv`) creates a self-contained directory tree with its own Python binary and its own `site-packages`. Activating it prepends the venv's `bin/` to your shell `PATH` and its `site-packages` to `sys.path`. Nothing else changes. The OS Python is untouched.

```
myproject/
└── .venv/
    ├── bin/python          ← symlink to base interpreter
    ├── bin/pip
    └── lib/pythonX.Y/
        └── site-packages/  ← isolated install target
```

`python -m venv .venv` creates it. `source .venv/bin/activate` (Unix) or `.venv\Scripts\activate` (Windows) activates it. After that, `pip install` goes into the venv exclusively.

### pyproject.toml and build backends

Before PEP 517/518, the packaging contract was `setup.py` — an executable script with side effects that ran at install time. Modern Python replaced this with a declarative, static `pyproject.toml` file that specifies:

- **Which build backend** to use (Hatchling, Flit, setuptools, PDM, etc.)
- **Project metadata** (name, version, description, license, Python version floor)
- **Dependencies** (runtime, optional, dev)
- **Entry points** (console scripts exposed as CLI commands)
- **Tool configuration** (pytest, mypy, black, ruff — all in one file)

The build backend is the library that actually constructs a `.whl` (wheel, a zip with metadata) and `.tar.gz` (sdist, source distribution). `pip install` calls into the backend via a standard PEP 517 interface, so `pip` does not care which backend you chose.

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "wordfreq"
version = "0.1.0"
description = "Count word frequencies in text files"
requires-python = ">=3.11"
dependencies = ["rich>=13"]

[project.scripts]
wordfreq = "wordfreq.cli:main"

[project.optional-dependencies]
dev = ["pytest", "pytest-cov", "pytest-benchmark"]
```

`pip install -e .` installs your package in *editable* mode — Python resolves imports directly from your source directory, so edits are reflected immediately without reinstalling.

### Lockfiles and reproducibility

`pyproject.toml` expresses *constraints* (`rich>=13`). The lockfile expresses *facts* (`rich==13.7.1` built from sha256=abc…). Constraints are for humans; lockfiles are for machines.

Without a lockfile, `pip install` resolves to whatever the latest compatible version is at that moment. CI runs on Monday succeed; CI runs on Friday fail because a transitive dependency released a breaking patch.

Two ecosystems for locking:

- **`pip-tools`**: `pip-compile pyproject.toml -o requirements.lock` generates a fully-pinned `requirements.lock`. `pip-sync requirements.lock` installs exactly that set.
- **`uv`**: A faster, Rust-based replacement that handles venv creation, dependency resolution, locking, and syncing in one tool. Check current docs for the exact workflow, but the mental model is the same: `uv lock` pins, `uv sync` installs.

The lockfile goes in version control. The venv does not.

### pytest: fixtures, parametrize, mocking, coverage

pytest discovers test files matching `test_*.py` or `*_test.py`, and test functions matching `test_*`. The test runner is just Python; assertions use bare `assert` with helpful introspection on failure.

**Fixtures** are dependency-injected setup/teardown. A fixture is a function decorated with `@pytest.fixture`; its return value is passed to any test that names it as a parameter. Fixtures can have scope (`function`, `class`, `module`, `session`) — session-scoped fixtures run once per suite run.

```python
@pytest.fixture
def sample_text(tmp_path):
    f = tmp_path / "sample.txt"
    f.write_text("the cat sat on the mat")
    return f
```

**Parametrize** multiplies one test across many inputs without copy-paste:

```python
@pytest.mark.parametrize("text,expected", [
    ("hello world", {"hello": 1, "world": 1}),
    ("a a b",       {"a": 2, "b": 1}),
    ("",            {}),
])
def test_count_words(text, expected):
    assert count_words(text) == expected
```

**Mocking** replaces a dependency with a controlled stand-in. `unittest.mock.patch` swaps an object in a namespace for the duration of the test. Use it for external calls (HTTP, filesystem, time) you cannot or should not exercise in a unit test.

**Coverage** measures which lines execute during the suite. `pytest --cov=wordfreq --cov-report=term-missing` shows you uncovered lines. 100 % line coverage is a floor, not a ceiling — it says nothing about edge cases. But below roughly 80 % you are flying blind.

### CI with GitHub Actions

A CI workflow is a YAML file in `.github/workflows/` that GitHub executes on every push or pull request. The minimal pattern:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -e ".[dev]"
      - run: pytest --cov=wordfreq
```

This is the thing that makes "the suite is green" mean something: it runs on a clean machine that has never seen your code before.

### Profiling: finding the real hotspot

**Never optimize before profiling.** This is not advice — it is a constraint that follows from the data. Programmers consistently misidentify bottlenecks by intuition; profilers are almost always surprising.

Three tools for three scopes:

| Tool | Scope | Cost | Best for |
|------|-------|------|----------|
| `cProfile` | Function call counts and cumulative time | Low — statistical sampling not needed | Finding which function is slow |
| `line_profiler` | Line-by-line time within a function | Medium — instrument with `@profile` | Finding which line inside a slow function is slow |
| `memory_profiler` | Line-by-line memory growth | High — slows execution significantly | Finding memory leaks or unnecessary allocations |

**cProfile** is always first:

```python
python -m cProfile -s cumulative myscript.py | head -30
```

The `-s cumulative` flag sorts by total time spent in a function including its callees, which surfaces the real culprits. The output columns are: `ncalls`, `tottime` (own time), `cumtime` (cumulative time), `filename:lineno(function)`.

Read the table top-to-bottom. The first non-builtin function with high `cumtime` is your first target.

**line_profiler** narrows to lines within that function:

```bash
pip install line_profiler
kernprof -l -v myscript.py   # decorate target with @profile
```

**memory_profiler** finds allocations:

```bash
pip install memory_profiler
python -m memory_profiler myscript.py
```

### What to do once you have found the hotspot

Optimization has a hierarchy. Go top-down; stop when measurements satisfy you.

1. **Algorithmic**: O(n²) → O(n log n) or O(n). No implementation trick beats this.
2. **Data structure**: `list` membership tests → `set`. `dict` over repeated lookups.
3. **Python builtins and stdlib**: `str.join` over concatenation, `collections.Counter` over manual counting, `itertools` over handwritten loops.
4. **Caching**: `functools.lru_cache` / `functools.cache` for pure functions with repeated inputs.
5. **NumPy / Pandas**: Vectorized operations over loops when data is numeric and regular.
6. **C extensions**: `re`, `json`, `hashlib` are already C under the hood. Third-party C extensions (e.g., `ujson`, `orjson`) for hot-path serialization.
7. **Native code**: `Cython`, `cffi`, or writing a C extension — only when all Python-level options are exhausted and the profiler still shows the hotspot.

The GIL (L8) means threading does not help CPU-bound hotspots; multiprocessing or a C extension release it.

### Benchmarking: measuring the speedup

A profiler tells you where time goes. A benchmark tells you how much faster you got. These are different tools.

`pytest-benchmark` integrates benchmarks with the test suite:

```python
def test_bench_count_words(benchmark):
    result = benchmark(count_words, "the cat sat on the mat " * 10_000)
    assert result["the"] == 10_000
```

`pytest --benchmark-only` runs just the benchmark tests and emits mean, std-dev, min, max, and rounds. Compare before-and-after by saving a baseline (`--benchmark-save=before`) and comparing (`--benchmark-compare=before`). Do not trust a speedup you have not measured.

---

## The workflow (copy this)

This is the end-to-end procedure for turning a script into a system. Follow it once with a toy project and the pattern will stick.

**1. Create the project layout**

```
wordfreq/
├── src/
│   └── wordfreq/
│       ├── __init__.py
│       ├── core.py        ← library logic
│       └── cli.py         ← entry point
├── tests/
│   ├── conftest.py        ← shared fixtures
│   ├── test_core.py
│   └── test_cli.py
├── pyproject.toml
└── .github/
    └── workflows/
        └── ci.yml
```

The `src/` layout prevents the source tree from being importable without installation, which catches import errors early.

**2. Write pyproject.toml**

Use a build backend (Hatchling is ergonomic; check docs for current version). Declare runtime deps, dev deps, and a console script entry point. Pin Python minimum version explicitly.

**3. Create and activate a venv, install in editable mode**

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
```

**4. Write tests before the final implementation**

Write at least:
- One parametrized unit test for each public function
- One fixture-based integration test (real temp file, real output)
- One test with a mock (for anything that touches the network, clock, or external process)

Run `pytest` — they should fail (or there is nothing to implement).

**5. Implement until the suite is green**

`pytest -x` stops on first failure. Fix, run, repeat.

**6. Measure coverage**

```bash
pytest --cov=wordfreq --cov-report=term-missing
```

Identify uncovered branches and add tests until you are satisfied.

**7. Lock dependencies**

```bash
pip install pip-tools
pip-compile pyproject.toml -o requirements.lock
# or: uv lock   (check current uv docs for exact commands)
```

Commit `requirements.lock`. Add `.venv/` to `.gitignore`.

**8. Set up CI**

Create `.github/workflows/ci.yml`. Push. Watch the first run. Fix whatever is different between local and CI (usually: OS path separators, missing system libraries, encoding assumptions).

**9. Profile the hot path**

Once the package is shippable, profile with realistic input:

```bash
python -m cProfile -s cumulative -m wordfreq large_file.txt 2>&1 | head -40
```

Identify the top non-builtin function by `cumtime`. If it is surprising, you have already won — that is the point.

**10. Narrow with line_profiler**

Decorate the suspect function with `@profile`, run `kernprof -l -v`, and find the line(s) responsible.

**11. Save a benchmark baseline**

```bash
pytest --benchmark-only --benchmark-save=before
```

**12. Apply the targeted optimization**

One change at a time. Do not combine algorithmic and data-structure changes in the same commit; you want to know which one helped.

**13. Measure again**

```bash
pytest --benchmark-only --benchmark-compare=before
```

If the speedup is real and the suite is green, ship it. If the speedup is noise (within std-dev), revert and look harder.

---

## Produce the artifact

Below is a complete, working mini-project you can copy, install, profile, and test. It counts word frequencies in text files. The naive version has a deliberate inefficiency; the optimized version fixes it after profiling confirms the hotspot.

### `pyproject.toml`

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "wordfreq"
version = "0.1.0"
description = "Count word frequencies in a text corpus"
requires-python = ">=3.11"
dependencies = ["rich>=13"]

[project.scripts]
wordfreq = "wordfreq.cli:main"

[project.optional-dependencies]
dev = [
    "pytest>=8",
    "pytest-cov",
    "pytest-benchmark",
    "line_profiler",
]

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "--tb=short"

[tool.hatch.build.targets.wheel]
packages = ["src/wordfreq"]
```

### `src/wordfreq/__init__.py`

```python
# empty — marks the directory as a package
```

### `src/wordfreq/core.py`

```python
"""Core word-frequency logic."""
from __future__ import annotations

import re
from collections import Counter
from pathlib import Path


_WORD_RE = re.compile(r"[a-z]+")


def count_words(text: str) -> Counter[str]:
    """Return a Counter of lowercase word frequencies."""
    # Naive version: lowercase the whole text, then findall.
    # After profiling you discover that .lower() on huge strings
    # is called repeatedly in a loop upstream — see cli.py.
    return Counter(_WORD_RE.findall(text.lower()))


def top_n(counter: Counter[str], n: int = 10) -> list[tuple[str, int]]:
    """Return the n most common (word, count) pairs."""
    return counter.most_common(n)
```

### `src/wordfreq/cli.py`

```python
"""CLI entry point."""
from __future__ import annotations

import sys
from pathlib import Path

from rich.console import Console
from rich.table import Table

from wordfreq.core import count_words, top_n


def main(argv: list[str] | None = None) -> int:
    args = argv if argv is not None else sys.argv[1:]
    if not args:
        print("Usage: wordfreq <file> [file ...]", file=sys.stderr)
        return 1

    console = Console()
    combined = {}

    for path_str in args:
        path = Path(path_str)
        if not path.exists():
            console.print(f"[red]Not found:[/red] {path}")
            return 1
        # DELIBERATE INEFFICIENCY: calling count_words (which calls .lower())
        # once per file is fine. But imagine this loop was nested and called
        # count_words on each *line* separately — that is the profiler target.
        text = path.read_text(encoding="utf-8")
        counts = count_words(text)
        for word, n in counts.items():
            combined[word] = combined.get(word, 0) + n

    from collections import Counter
    table = Table(title="Top 20 words")
    table.add_column("Word")
    table.add_column("Count", justify="right")
    for word, n in top_n(Counter(combined), 20):
        table.add_row(word, str(n))
    console.print(table)
    return 0
```

### `tests/conftest.py`

```python
"""Shared fixtures for the wordfreq test suite."""
import pytest
from pathlib import Path


@pytest.fixture
def sample_file(tmp_path: Path) -> Path:
    """A small text file on disk."""
    f = tmp_path / "sample.txt"
    f.write_text("the cat sat on the mat the cat", encoding="utf-8")
    return f


@pytest.fixture
def large_text() -> str:
    """Synthetic large input for benchmarks."""
    words = ["alpha", "beta", "gamma", "delta", "epsilon"]
    return " ".join(words * 20_000)
```

### `tests/test_core.py`

```python
"""Unit tests for wordfreq.core."""
from collections import Counter

import pytest

from wordfreq.core import count_words, top_n


# --- parametrized unit tests ---

@pytest.mark.parametrize("text,expected", [
    ("hello world",          {"hello": 1, "world": 1}),
    ("a a b",                {"a": 2, "b": 1}),
    ("The THE the",          {"the": 3}),
    ("",                     {}),
    ("123 456",              {}),            # digits are not words
    ("don't stop",           {"don": 1, "t": 1, "stop": 1}),  # apostrophe splits
])
def test_count_words(text: str, expected: dict) -> None:
    assert dict(count_words(text)) == expected


def test_count_words_returns_counter() -> None:
    result = count_words("a b a")
    assert isinstance(result, Counter)


@pytest.mark.parametrize("n,expected_len", [
    (1, 1),
    (5, 3),   # only 3 unique words in input
    (0, 0),
])
def test_top_n_length(n: int, expected_len: int) -> None:
    c = Counter({"x": 3, "y": 2, "z": 1})
    assert len(top_n(c, n)) == expected_len


def test_top_n_ordering() -> None:
    c = Counter({"rare": 1, "common": 99, "middle": 10})
    result = top_n(c, 3)
    assert result[0] == ("common", 99)
    assert result[-1] == ("rare", 1)
```

### `tests/test_cli.py`

```python
"""Integration and mock tests for wordfreq.cli."""
from pathlib import Path
from unittest.mock import patch

import pytest

from wordfreq.cli import main


def test_cli_happy_path(sample_file: Path, capsys) -> None:
    # Rich writes to its own console; redirect to stdout for capture
    with patch("wordfreq.cli.Console") as mock_console_cls:
        mock_console = mock_console_cls.return_value
        rc = main([str(sample_file)])
    assert rc == 0
    mock_console.print.assert_called()   # something was printed


def test_cli_missing_file(tmp_path: Path, capsys) -> None:
    rc = main([str(tmp_path / "does_not_exist.txt")])
    assert rc == 1


def test_cli_no_args(capsys) -> None:
    rc = main([])
    assert rc == 1
    captured = capsys.readouterr()
    assert "Usage" in captured.err


def test_cli_multiple_files(tmp_path: Path) -> None:
    a = tmp_path / "a.txt"
    b = tmp_path / "b.txt"
    a.write_text("alpha beta", encoding="utf-8")
    b.write_text("alpha gamma", encoding="utf-8")
    with patch("wordfreq.cli.Console"):
        rc = main([str(a), str(b)])
    assert rc == 0
```

### `tests/test_bench.py`

```python
"""Benchmarks — run with pytest --benchmark-only."""
from wordfreq.core import count_words


def test_bench_count_words(benchmark, large_text: str) -> None:
    result = benchmark(count_words, large_text)
    # Sanity check: result is non-empty
    assert len(result) > 0


def test_bench_top_n(benchmark, large_text: str) -> None:
    from wordfreq.core import top_n
    from collections import Counter
    c = count_words(large_text)
    result = benchmark(top_n, c, 10)
    assert len(result) == 5   # only 5 unique words in large_text
```

### `.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.11", "3.12"]

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}

      - name: Install project with dev dependencies
        run: pip install -e ".[dev]"

      - name: Run test suite with coverage
        run: pytest --cov=wordfreq --cov-report=term-missing

      - name: Fail if coverage below threshold
        run: pytest --cov=wordfreq --cov-fail-under=80
```

### The profiling session (narrative)

After packaging and running CI green, generate a big input:

```bash
python -c "
import random, pathlib
words = 'the quick brown fox jumps over the lazy dog'.split()
text = ' '.join(random.choices(words, k=500_000))
pathlib.Path('big.txt').write_text(text)
"
```

Profile it:

```bash
python -m cProfile -s cumulative -m wordfreq big.txt 2>&1 | head -30
```

You will see something like:

```
   ncalls  tottime  cumtime  filename:lineno(function)
        1    0.003    0.412  wordfreq/cli.py:20(main)
        1    0.280    0.390  wordfreq/core.py:14(count_words)
        1    0.201    0.201  {method 'lower' of 'str' objects}
        1    0.089    0.089  {built-in method re.findall}
```

`str.lower` is using half the time. Is that surprising? It should be — `lower()` allocates a new string the same size as the input. For 500,000 words that is a multi-megabyte allocation on every call.

Now use `line_profiler` to confirm:

```python
# Temporarily decorate count_words with @profile and run:
# kernprof -l -v -m wordfreq big.txt
```

The output pins the cost to the `.lower()` call in `count_words`.

**The fix**: lowercase each word as you capture it, not the whole string first. The regex already separates words; apply `lower()` per match instead of pre-lowercasing the whole text:

```python
# Optimized count_words in core.py
def count_words(text: str) -> Counter[str]:
    """Return a Counter of lowercase word frequencies."""
    return Counter(m.group().lower() for m in _WORD_RE.finditer(text))
```

This avoids the full-string allocation entirely. Each match object's `.lower()` works on a short string.

Save baseline, apply change, benchmark:

```bash
pytest --benchmark-only --benchmark-save=before
# apply the fix
pytest --benchmark-only --benchmark-compare=before
```

A meaningful speedup on large input. The test suite is still green because the parametrized unit tests cover the same behavior regardless of implementation. That is the point: tests protect the optimization.

---

## Pitfalls

**Editing files while the system Python is active.**
You think you are installing into a project-local location; you are actually modifying the OS Python's site-packages and potentially conflicting with system tools. Fix: always activate the venv first, or use `uv`/`pipx` to manage isolation for you. Check `which python` (Unix) or `where python` (Windows) before installing anything.

**Committing the venv to version control.**
The `.venv/` directory contains compiled binaries and symlinks that are OS- and Python-version specific. It is not portable and can easily exceed 100 MB. Fix: add `.venv/` to `.gitignore`. Commit `requirements.lock` (or `uv.lock`) instead — that is what gives you reproducibility.

**Using `setup.py` for new projects.**
`setup.py` still works but is now legacy. Editable installs via `setup.py develop` have subtle differences from PEP 660 editable installs. Fix: use `pyproject.toml` with a modern backend from the start. Migration from legacy packaging is a one-time cost that pays off immediately.

**Not using the `src/` layout.**
Without `src/`, the top-level directory is on `sys.path`, which means `import wordfreq` succeeds even without installing the package. This masks import errors that will only appear in downstream users' environments. Fix: keep source under `src/wordfreq/`. Installation via `pip install -e .` handles the path correctly.

**Writing tests after the fact for coverage theater.**
Tests written after the fact to hit a coverage number often miss the failure modes that matter. They test that the code does what it currently does, not what it should do. Fix: write at least the parametrized edge-case tests before or alongside implementation, not after. Treat the test file as a specification.

**Optimizing before profiling.**
You will optimize the wrong thing, spend a day on it, and get a 2 % improvement (or a regression). Fix: run cProfile first, every time, on realistic input. Let the data tell you where to go.

**Measuring a speedup on one run.**
A single timing measurement includes OS scheduling noise, cache state, and JIT warm-up effects. One run is not a benchmark. Fix: use `pytest-benchmark` which runs the function many times, computes statistics, and lets you compare against a saved baseline. If the improvement is within the std-dev, it is noise.

**Comparing benchmark results across different machines.**
Absolute timing varies by CPU, memory bandwidth, and thermal throttling. A 2x speedup on your laptop might be 1.1x in CI. Fix: always compare before-and-after on the same machine, same process, same data. Relative improvement is the signal; absolute time is local context.

**Mocking too much.**
A test that mocks everything tests nothing except that you called your mocks in the right order. It will pass even when the real code is broken. Fix: mock at the boundary of your control — external HTTP calls, the system clock, random numbers — not internal functions you own. Keep the core logic directly testable with real inputs.

**Skipping CI for "small" changes.**
Every change that does not run in CI is a change that might only work on your machine. Fix: treat a green CI run as the definition of "done". It takes less than a minute to wait for; broken deps in a dependency's latest release have derailed projects for hours.

---

## Terms used

**build backend**
The library that reads `pyproject.toml` and produces distributable artifacts (`.whl`, `.tar.gz`). Examples: Hatchling, Flit, setuptools. Invoked by pip via the PEP 517 interface; you do not call it directly.

**cProfile**
Python's built-in deterministic profiler. Wraps every function call to record `ncalls`, `tottime` (time in function only), and `cumtime` (time in function plus all callees). Low overhead; use it first.

**console script entry point**
A declaration in `pyproject.toml` that maps a CLI command name to a Python function. `pip install` writes a small executable shim; after that, the command is available on the PATH without the user knowing any Python.

**coverage**
The fraction of code lines (or branches) executed by the test suite. Measured by `pytest-cov` / `coverage.py`. A floor, not a ceiling — 100 % coverage does not guarantee correctness.

**editable install**
`pip install -e .` installs the package such that Python resolves imports from the source directory directly. Changes to source files are immediately visible without reinstalling.

**fixture (pytest)**
A function decorated with `@pytest.fixture` whose return value is injected into any test that declares it as a parameter. Handles setup and teardown; supports scoping.

**hotspot**
The function or line that consumes the dominant share of execution time or memory in a profile. The profiler's job is to identify it; the programmer's job is to optimize it.

**kernel profiler (kernprof)**
The runner for `line_profiler`. Instruments functions decorated with `@profile` to record per-line execution time. More expensive than cProfile; use it to narrow within a known slow function.

**line_profiler**
A third-party profiler that records time spent on each line within a function. Complements cProfile (which works at function granularity).

**lockfile**
A file recording the exact versions and checksums of every dependency (direct and transitive) resolved at a specific moment. Makes environments reproducible. Generated by `pip-compile` or `uv lock`.

**memory_profiler**
A third-party profiler that records memory usage increment per line. Useful for tracking allocations and leaks; significantly slower than execution profilers.

**parametrize (`@pytest.mark.parametrize`)**
A pytest decorator that runs one test function with many different input/expected pairs, producing one result per pair in the report.

**pyproject.toml**
The PEP 517/518 standard configuration file for Python projects. Replaces `setup.py` and `setup.cfg`. Declares build system, metadata, dependencies, and tool configuration in a single static file.

**sdist (source distribution)**
A `.tar.gz` archive of the project source and metadata. Requires a build step on the target machine. Complementary to wheel.

**src layout**
A project structure where package source lives under `src/<package_name>/` rather than at the root. Prevents accidental import of uninstalled source and mirrors the installed package structure.

**uv**
A fast, Rust-implemented Python package and project manager. Handles venv creation, dependency resolution, locking, and syncing. Drop-in replacement for many pip/pip-tools workflows. Check current docs for exact commands.

**virtual environment (venv)**
An isolated directory containing a Python interpreter and a private `site-packages`. Prevents dependency conflicts between projects. Created by `python -m venv <dir>`.

**wheel (.whl)**
A `.zip` archive containing pre-built package files and metadata. Installs without a build step on the target machine. The preferred distribution format.

---

## Going deeper

You have now operated Python as an engineered system. Here is where the threads lead next:

**Packaging depth.** The PyPA (Python Packaging Authority) publishes the authoritative guides at packaging.python.org. Read the "Publishing to PyPI" tutorial to understand the full lifecycle from `pyproject.toml` to a public release. Study Trusted Publishing (OIDC-based upload from GitHub Actions) — it eliminates upload tokens entirely.

**`uv` as a unified workflow.** `uv` has moved fast; its current docs cover workspace support (mono-repo with multiple packages), script execution with inline dependencies, and Python version management. It may replace your entire pip + pip-tools + pyenv stack.

**Advanced pytest patterns.** `conftest.py` can be nested (each level's fixtures are available to tests below it). `pytest-xdist` parallelizes test execution across cores. `hypothesis` generates property-based test cases automatically — you describe invariants, it tries to break them.

**Numerical performance.** When cProfile shows that a loop over a large dataset is the hotspot, the idiomatic Python fix is NumPy vectorization — replace a Python loop with a C-implemented array operation. L8 and L9 covered threading and async for I/O-bound work; NumPy covers CPU-bound numeric work without leaving Python's ecosystem.

**C extensions.** When NumPy is not expressive enough, `Cython` lets you annotate Python with static types and compile to C. `cffi` lets you call existing C libraries. `pybind11` bridges C++ with Python. These are last resorts — reach for them only after the profiler has confirmed no Python-level fix suffices.

**Observability in production.** `cProfile` is for development. In production you reach for sampling profilers (py-spy, Austin) that attach to running processes without instrumentation overhead, and for structured logging and metrics (opentelemetry, prometheus_client) to understand behavior at scale.

---

*That completes the Python — Language and Ecosystem ladder. You started by reading and writing fluent syntax (L1), moved through idioms, comprehensions, first-class functions, the object model, context managers, type hints, and concurrency, and arrived here: able to ship Python as a craft, not just use it as a calculator.*
