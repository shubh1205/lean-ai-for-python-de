---
applyTo: "**/*.py,**/*.ipynb,**/pyproject.toml"
---

# Python Style

## Formatting

- `ruff format` (or `black`) and `ruff check` (or `isort`) are mandatory.
- 4 spaces for indentation. Imports grouped: stdlib, third-party, local — separated by blank lines.

## Type hints

- Type the public surface of modules and notebook helpers. Internal one-liners can skip them.
- Use built-in generics (`list[int]`, `dict[str, float]`) on Python 3.9+. Don't import from `typing` what the language already provides.
- Don't add `Any` to satisfy the type checker. If the type is genuinely unknown, narrow it where the value is consumed.

## Errors

- Raise specific exceptions; don't `except Exception` unless you're at a top-level boundary that must not crash.
- Don't catch-and-reraise without adding context. `raise` alone is fine; `raise FooError("...") from err` adds value.
- Don't catch-and-log at the same site you re-raise. Pick one.

## Functions and classes

- Functions over classes for transformations. A class earns its place when it carries state across calls.
- Constructors and dataclasses only when initialization is non-trivial or the object is passed around as a unit.
- Don't create a class hierarchy for one type. Three similar functions beat one base class with three subclasses.

## Modules and imports

- Don't create new packages on your own initiative. Adding to an existing module is almost always correct.
- No wildcard imports (`from x import *`) outside of `__init__.py` re-exports.
- No circular imports — surface the design problem, don't bandage it.

## Naming

- `snake_case` for functions, variables, modules. `PascalCase` for classes. `SCREAMING_SNAKE_CASE` for module-level constants.
- DataFrame variables: `df` for a single in-scope frame; otherwise a noun (`orders`, `users_clean`). Avoid `df1`, `df2`, `temp_df`.
- Column names: stay consistent with the source — don't rename columns mid-pipeline unless the rename is the task.

## What we don't do

- No `import *` in production code.
- No global mutable state outside notebook scratch cells.
- No `eval` or `exec` on user-supplied input.
- No printing inside library functions — use `logging` or return values the caller can inspect.
- No bare `assert` for runtime validation in code that may run with `-O`. Raise instead.
