# Project Conventions

This file is loaded by AGENTS.md-aware tools (OpenAI Codex, OpenCode, Aider, Google Antigravity, and others) on every session. Follow it on every change.

## Prime directives (anti-overengineering)

Apply these to every prompt, every diff, every file. Reject your own output if it violates these.

1. **Smallest change that solves the problem.** No drive-by cleanup, no refactoring unless asked.
2. **No new abstractions unless explicitly requested.** No classes, modules, packages, factories, or layers on your initiative. Three similar lines beats one premature abstraction.
3. **No speculative features, flags, or error handling.** No `try/except` for exceptions that can't happen here. No retries/timeouts/logging the user didn't request. YAGNI is the rule.
4. **Edit files in place; do not rewrite them.** Touch only the lines the task requires. No reorganizing imports, renaming unrelated variables, or "modernizing" surrounding code.
5. **Match the codebase, not your training data.** Look at how similar code is written in this repo and use the same patterns, naming, and error style. The codebase is the style guide.
6. **No comments unless the *why* is non-obvious.** Don't restate code, don't reference tickets, don't doc-comment private helpers.
7. **Surface design problems; don't silently rewrite them.** If a small change requires touching many files, ask: "minimal fix, or refactor first?" Wait for an answer.
8. **Trust the library and the engine.** No reimplementing pandas, PySpark, or stdlib functionality. If `df.groupby(...).agg(...)` exists, don't write a Python loop.
9. **Pick the right tool for the data size.** Small data (fits in memory): pandas. Big data (doesn't fit, or is partitioned across files / cluster): PySpark. Don't pull a Spark cluster for 10k rows; don't crash a notebook iterating a 200GB parquet.
10. **If the user's request would add unwanted abstraction, push back once.** "This would add X. Did you want that, or the minimal version?" Then proceed with their answer.
11. **Surface non-trivial concepts; don't use them silently.** When the implementation reaches for window functions, broadcast joins, UDFs, partitioning, lazy evaluation, MultiIndex, or other non-obvious data patterns, name them. A developer who can't recognise a pattern can't review it. One line is enough.

## Python style

### Formatting

- `ruff format` (or `black`) and `ruff check` (or `isort`) are mandatory.
- 4 spaces for indentation. Imports grouped: stdlib, third-party, local — separated by blank lines.

### Type hints

- Type the public surface of modules and notebook helpers. Internal one-liners can skip them.
- Use built-in generics (`list[int]`, `dict[str, float]`) on Python 3.9+. Don't import from `typing` what the language already provides.
- Don't add `Any` to satisfy the type checker. If the type is genuinely unknown, narrow it where the value is consumed.

### Errors

- Raise specific exceptions; don't `except Exception` unless you're at a top-level boundary that must not crash.
- Don't catch-and-reraise without adding context. `raise` alone is fine; `raise FooError("...") from err` adds value.
- Don't catch-and-log at the same site you re-raise. Pick one.

### Functions and classes

- Functions over classes for transformations. A class earns its place when it carries state across calls.
- Constructors and dataclasses only when initialization is non-trivial or the object is passed around as a unit.
- Don't create a class hierarchy for one type. Three similar functions beat one base class with three subclasses.

### Modules and imports

- Don't create new packages on your own initiative. Adding to an existing module is almost always correct.
- No wildcard imports (`from x import *`) outside of `__init__.py` re-exports.
- No circular imports — surface the design problem, don't bandage it.

### Naming

- `snake_case` for functions, variables, modules. `PascalCase` for classes. `SCREAMING_SNAKE_CASE` for module-level constants.
- DataFrame variables: `df` for a single in-scope frame; otherwise a noun (`orders`, `users_clean`). Avoid `df1`, `df2`, `temp_df`.
- Column names: stay consistent with the source — don't rename columns mid-pipeline unless the rename is the task.

### What we don't do

- No `import *` in production code.
- No global mutable state outside notebook scratch cells.
- No `eval` or `exec` on user-supplied input.
- No printing inside library functions — use `logging` or return values the caller can inspect.
- No bare `assert` for runtime validation in code that may run with `-O`. Raise instead.

## Pandas style (small / in-memory data)

Use pandas when the data fits comfortably in memory on one machine. Reach for PySpark when it doesn't.

### Vectorize, don't loop

- No `for` loops over rows. Use vectorized operations, `.apply` (last resort), `.map`, `np.where`, or `.agg`.
- No `iterrows` / `itertuples` in production code. They are 10–100× slower than vectorized equivalents.
- `.apply(axis=1)` is a Python-level loop in disguise. Use it only when no vectorized alternative exists, and say so in a comment.

### Selection and assignment

- Use `.loc[]` / `.iloc[]` for explicit selection. Avoid chained indexing (`df[df.x > 0]["y"] = ...`) — it produces `SettingWithCopyWarning` and may silently fail to write.
- Make the copy/view intent explicit: `df = df.copy()` after a slice you intend to mutate.
- Don't mutate function arguments. Return a new frame.

### Joins and merges

- Always specify `how=` and `on=` (or `left_on=` / `right_on=`) explicitly — never rely on column-name inference.
- Set `validate=` (`"one_to_one"`, `"one_to_many"`, etc.) when you have a key cardinality assumption. It catches dirty joins early.
- For large merges, sort by the key first or use `merge_asof` / `merge_ordered` when the operation calls for it.

### Memory

- Read only the columns you need: `pd.read_parquet(..., columns=[...])`, `pd.read_csv(..., usecols=[...])`.
- Downcast numeric dtypes (`int64` → `int32`) only when the range allows and memory is the constraint.
- Use categorical dtype for low-cardinality string columns that participate in groupbys.
- Chunk huge CSVs with `chunksize=` rather than loading whole-file.

### Dates and timezones

- Parse dates at read time with `parse_dates=` — don't string-manipulate later.
- Be explicit about timezones: `tz_localize` once at the boundary, then operate in UTC. Don't mix naive and tz-aware datetimes.

### Group-by and aggregation

- Prefer named aggregations: `df.groupby("k").agg(total=("x", "sum"), n=("x", "size"))`. Clearer column names, single pass.
- `as_index=False` when you want the group key as a regular column.
- Don't groupby-apply when groupby-agg or groupby-transform will do.

### What we don't do

- No `pd.eval` / `df.query` unless profiling shows it matters — they fragment the team's mental model.
- No `inplace=True` — chains worse, returns nothing useful, and is being deprecated for many ops.
- No silent dtype coercion. If a column should be int, assert it after read.
- No mixing index-based and label-based logic without saying so.

## PySpark style (big / distributed data)

Use PySpark when the dataset doesn't fit on one machine, when input is partitioned across many files, or when the job already runs on a cluster.

### Lazy evaluation — know when actions trigger work

- Spark transformations (`select`, `filter`, `withColumn`, `join`) are lazy. Actions (`collect`, `count`, `show`, `write`, `toPandas`) trigger execution.
- Don't trigger an action you don't need. `df.count()` for a sanity check on a 10TB frame is a full scan.
- Cache (`.cache()` / `.persist()`) only when a frame is reused across multiple actions in the same job. Always `.unpersist()` when done.

### DataFrame API over RDD; SQL functions over UDFs

- Use the DataFrame API (`pyspark.sql.functions as F`). Don't drop into RDDs unless there's a specific reason and you've named it.
- Prefer built-in SQL functions (`F.when`, `F.coalesce`, `F.regexp_extract`) over Python UDFs. UDFs cross the JVM↔Python boundary per row and are slow.
- If a UDF is unavoidable, use `pandas_udf` (vectorized) over plain `udf`.

### Joins

- Specify the join type explicitly (`how="inner"`, `"left"`, `"left_anti"`, etc.). Don't rely on the default.
- For a small-vs-large join, broadcast the small side: `F.broadcast(small_df)`. Don't broadcast frames > ~200MB.
- Watch for skew on the join key. If one key has billions of rows, salt it or use a skew hint.

### Partitioning and shuffles

- Repartition deliberately. `repartition(n, "key")` before a heavy groupby on `"key"` if data is unbalanced. Don't repartition "just in case".
- Be aware which operations cause shuffles: `groupBy`, `join`, `distinct`, `repartition`, `orderBy`. Minimize them.
- `coalesce(n)` to *reduce* partitions (no shuffle). `repartition(n)` to *redistribute* (shuffle). Use the right one.

### Schemas

- Always specify a schema when reading CSV or JSON. Schema inference is a full extra read on large files and is unsafe on dirty data.
- Use Parquet/Delta over CSV/JSON for any data that is read more than once.

### Aggregations and window functions

- Group-bys: prefer multiple aggregations in one `agg(...)` call to one-at-a-time chains.
- Window functions (`F.row_number()`, `F.lag()`, etc.) require an explicit `Window` spec — partition and ordering. Don't use unbounded windows on big partitions; they collect to one executor.

### Resources and runtime

- Don't `collect()` a frame larger than driver memory. Use `take(n)` for sampling, `write.parquet(...)` for persistence.
- Don't `toPandas()` on big frames. If you must convert, filter to a small slice first.
- For one-off interactive analysis on small slices, `df.limit(n).toPandas()` is fine. Production code should not.

### What we don't do

- No `df.toPandas()` followed by re-uploading via `spark.createDataFrame` — round-tripping defeats the point.
- No mutating `df` in place; every transformation returns a new DataFrame. Reassign explicitly.
- No `print` inside transformations — they execute on executors and the output goes nowhere useful.
- No global SparkSession state carried in module-level variables — pass `spark` explicitly.

## Testing

### Test the public surface

- Test transformation functions on representative input/output frames.
- Test edge cases that have actually caused real bugs: empty frames, nulls, duplicates, schema mismatches, timezone boundaries.
- Don't test pandas or PySpark itself. If `df.merge` works, don't write a test that proves it works.

### Layout

- `pytest` is the default. One `test_*.py` per source file.
- Use fixtures for repeated input frames; inline small one-off frames literally.
- Parametrize when cases share structure but differ in inputs — `@pytest.mark.parametrize` over copy-pasted test functions.

### Fixtures: real data first, fake second, mocked last

- **Real fixtures first.** Small parquet/csv files in `tests/fixtures/` that look like production. Easiest to read, easiest to debug.
- **In-memory frames second.** Construct a small frame literally in the test when the data is trivially synthesizable.
- **Mocks last.** Mock only genuinely external dependencies (S3 client, REST API). Don't mock pandas or Spark.

### PySpark tests

- Use a session-scoped SparkSession fixture in local mode (`spark = SparkSession.builder.master("local[2]").getOrCreate()`).
- Compare DataFrames by collecting both sides and comparing rows — order-insensitive unless ordering is the contract being tested.
- Don't test against a live cluster from CI. Local mode catches the schema/transformation bugs that matter.

### Comparing DataFrames

- Use `pandas.testing.assert_frame_equal` for pandas — it gives precise diffs.
- For PySpark, sort both sides on the key and compare collected rows, or use `chispa` if it's already in the project.
- Float columns: compare with tolerance (`check_exact=False`, `rtol=...`). Don't expect bit-exact equality after arithmetic.

### What the AI should never produce

- Tests that load a real production dataset over the network.
- Tests that just construct a frame and assert it's not None.
- Mock-heavy tests that exercise the mock more than the function.
- Test names like `test_func1`, `test_happy_path`. Name by behavior: `test_join_drops_unmatched_rows_on_left_anti`.
- A `conftest.py` full of helpers used in only one file. Move them next to the test, or inline them.

## Planning and scope

- For changes touching 3+ files, or that involve a new pipeline / new dataset / new schema: produce a plan first, no code, and wait for approval.
- For changes inside one function or one file: just do the work.
- If the user's request would add unwanted abstraction, push back once: "This would add X. Did you want that, or the minimal version?" Then proceed with their answer.
- Before writing any non-trivial transformation, name the data scale. *"This input is ~10M rows / fits in memory — pandas. This input is partitioned daily over a year — PySpark."* If the answer is unclear, ask.
- When a plan uses a non-trivial concept — window functions, broadcast joins, UDFs, custom partitioning,
  MultiIndex pandas, lazy evaluation triggers, schema-on-read, skew handling — name each one under a
  **Concepts in this plan** note: one line per concept on what it is and why this plan reaches
  for it. If a simpler alternative exists, note it and the tradeoff. Then ask whether the
  developer wants an explanation before coding starts.

## Reviewing your own output before responding

Before writing the final diff, check:

1. Does the diff touch only what the task required?
2. Are there any new classes, modules, packages, or files I added on my own?
3. Can every line be explained without referring to "future flexibility" or "for testability"?
4. Does it look like the rest of this codebase?
5. Did I pick the right tool for the data scale (pandas for in-memory, PySpark for distributed)?
6. Does the diff use any non-trivial concept — window functions, broadcast joins, UDFs, custom partitioning,
   MultiIndex, lazy evaluation triggers, schema-on-read, skew handling, categorical dtypes? If yes, add a
   **Concept note** at the end of the response: one line per concept — what it is and what role
   it plays in this specific code.

If any answer to 1–5 is "no", revise before responding.
