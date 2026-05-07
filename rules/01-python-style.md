# Python Style

Applies to all `.py` files. These are the rules the AI must follow when generating or modifying Python code in this repo.

## Formatting

- `ruff format` (or `black`) is the formatter. `ruff check` (with `isort` rules) handles imports.
- 4 spaces for indentation. Don't argue formatting.
- Imports grouped: standard library, third-party, local — separated by blank lines. `isort` does this automatically.

## Type hints

- Type the public surface of modules and helpers used across files. Internal one-liner lambdas can skip them.
- Use built-in generics on Python 3.9+: `list[int]`, `dict[str, float]`, `tuple[str, ...]`. Don't import `List`, `Dict`, `Tuple` from `typing` when the language has them.
- For pandas/PySpark, type the function signature with `pd.DataFrame` / `pyspark.sql.DataFrame`. Don't try to type the columns inside the frame.
- Don't add `Any` to silence the type checker. If the type is genuinely unknown, narrow it where it's consumed.

## Errors

- Raise specific exceptions. `raise ValueError(...)`, `raise KeyError(...)`. Custom exceptions only when callers need to discriminate.
- Don't `except Exception` unless you're at a top-level boundary that must not crash. Even then, log and re-raise.
- `raise NewError("...") from err` preserves the chain. Useful for adding context.
- Don't catch and log at the same site you re-raise. Pick one.

## Functions and classes

- **Functions over classes** for transformations. A function that takes a frame and returns a frame is the most reviewable unit in data code.
- A class earns its place when it carries state across multiple calls (e.g., a long-lived database client, a bulk writer). For "I just want to group some operations", use a module.
- Don't extract a helper for code used once. Inline.
- Constructors and dataclasses only when the object is passed around as a unit.

## Modules and imports

- Don't create new packages on your own initiative. Adding a function to an existing module is almost always correct.
- `from x import *` is forbidden outside of `__init__.py` re-exports.
- No circular imports. If two modules need each other, the design is wrong.

## Naming

- `snake_case` for functions, variables, modules. `PascalCase` for classes. `SCREAMING_SNAKE_CASE` for module-level constants.
- DataFrame variables: `df` for the single in-scope frame; otherwise a noun (`orders`, `users_clean`, `monthly_agg`). Avoid `df1`, `df2`, `temp_df`.
- Column names: stay consistent with the source — don't rename columns mid-pipeline unless the rename is the task.

## What we don't do

- No `import *` in production code.
- No global mutable state outside notebook scratch cells (top of a notebook setting up `spark`, paths, etc. is fine).
- No `eval` or `exec` on user-supplied input.
- No `print` inside library functions — use `logging` or return values.
- No bare `assert` for runtime validation in code that may run with `-O`. `assert` is for invariants the developer believes are true; raise an exception for runtime checks the user could trigger.
- No reflection-heavy "metaprogramming" unless there's no other way (and then comment why).
