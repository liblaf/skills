---
name: python
description: Write, refactor, and configure Python code following readable typing, structured data modeling, and minimal tooling conventions beyond ruff and ty. Use when authoring non-trivial Python modules, reviewing Python code, or updating pyproject.toml and linter settings.
---

# Python

Inspect `pyproject.toml` first for the target Python version, `uv`, and active `ruff` / `ty` rules. Focus on readability and design gaps the linter does not enforce.

- **Structured types over `dict`**: Prefer structured models for known-field records—`pydantic` at external I/O boundaries, stdlib `dataclass` for simple internal records, and `attrs` when richer validators or repo conventions call for it. Reserve `dict` for genuinely dynamic keys, and keep validated models typed internally rather than converting back to raw dicts.
- **Readable inline annotations**: Type checkers infer locals, but inline annotations (including simple assignments, empty containers, and `None` defaults) make types scannable on sight. Keep variable types stable on reassignment and use modern syntax supported by `requires-python` (such as PEP 695 on 3.12+).
- **Transparent wrappers**: Forward a wrapped callable's return type and value (for example, `def run[T](fn: Callable[..., T]) -> T`) instead of silently replacing it with metadata.
- **Minimal tooling and suppressions**: Keep `ruff` and `ty` overrides minimal in `pyproject.toml` (or shared `.config/`), preview hit counts before tightening rules on an existing repo, prefer targeted inline ignores over blanket excludes, and verify optional-dependency ignores both with and without the package installed.
- **Dependencies and tests**: Justify heavy native dependencies, and test real behavior, invariants, and regressions rather than asserting mock calls.
