---
name: python
description: Write, refactor, and configure Python code following readable typing, structured data modeling, and minimal tooling conventions not enforced by ruff or ty. Use when authoring non-trivial Python modules, reviewing Python code, or updating pyproject.toml and linter settings.
---

# Python

Inspect `pyproject.toml` first for the repository's target Python version, package manager (`uv`), and active `ruff` / `ty` rules. Do not repeat checks the linter already enforces; focus on the readability and design gaps it misses.

## Data Modeling and Typing

- **Structured types over `dict`**: For records with known fields, use a structured type instead of an ad-hoc `dict`. Follow the repository's existing choice first; when starting fresh or when multiple options are available, use `pydantic` for external I/O and validation boundaries (JSON, TOML, YAML, APIs), standard-library `dataclass` for pure internal records when avoiding extra dependencies, and `attrs` when the repository already uses it or needs richer validators and hooks. Reserve `dict` for genuinely dynamic keys (such as `dict[str, ArtifactEntry]`). Validate and deserialize at the I/O boundary, and keep the typed model internally—do not validate with a model and discard it back to a raw dictionary.
- **Annotate local variables for humans**: Type checkers infer most locals, but readers benefit from seeing every variable's type inline. Annotate **every** variable assignment—including obvious ones (such as `count: int = 0` or `user: User = User()`), subsequent reassignments, empty containers, and `None` defaults. Keep the annotation consistent with the variable's intended type on reassignment rather than silently changing its type. Omit inline annotations only where Python syntax disallows them (such as `+=` augmented assignments, `for` targets, `with ... as`, or tuple unpacking). Use modern syntax supported by `requires-python` (for example, PEP 695 type parameters when on Python 3.12+).
- **Transparent wrappers and APIs**: Forward a wrapped callable's return value (for example, `def run[T](fn: Callable[..., T]) -> T`) instead of silently replacing it with a path or metadata object.

## Tooling, Dependencies, and Tests

- **Config hygiene**: Keep `ruff` and `ty` settings in `pyproject.toml` (unless the repo shares them under `.config/`). Keep only overrides that differ from omitted-key runtime defaults, and enable only stable rules (no preview features unless asked). Start from official strict presets; before adopting stricter rules, report per-rule hit counts and representative examples on the real codebase.
- **Suppressions**: Prefer a targeted inline ignore (never a blanket ignore) over creating a new config file—unless inline suppression requires a fragile workaround. For optional dependencies, verify the suppression in **both** environments (dependency installed and absent).
- **Dependencies**: Prefer mature Python-ecosystem libraries (and their built-in defaults first) over custom algorithms or heavy native dependencies; justify any new native dependency.
- **Tests**: Test real behavior, invariants, and bug regressions—never assert that a mock was called.
