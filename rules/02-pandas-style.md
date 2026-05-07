# Pandas Style

Applies to pandas code. Rules exist because the AI's pandas defaults are loops, chained indexing, and `inplace=True` — all of which slow code down and hide bugs.

## When to use pandas at all

- Use pandas when the data fits comfortably in memory on one machine.
- Reach for PySpark when it doesn't, or when the input is partitioned across many files.
- For mid-size data on a single machine that's still slow in pandas, `polars` and DuckDB are the team's escape hatches — but only adopt them if the codebase already uses them.

## Vectorize, don't loop

- No `for` loops over rows. Use vectorized operations (`df["x"] + df["y"]`), `.map`, `.apply` (last resort), `np.where`, `np.select`.
- No `iterrows` / `itertuples` in production code. They are 10–100× slower than vectorized equivalents.
- `.apply(axis=1)` is a Python-level loop in disguise. Use it only when no vectorized alternative exists, and call it out in a comment.
- For element-wise transforms on a Series, `.map(func)` is the right tool. For aggregations, use `.agg`.

## Selection and assignment

- Use `.loc[]` / `.iloc[]` for explicit selection. Avoid chained indexing:

  ```python
  df[df.x > 0]["y"] = ...   # may silently fail. Bad.
  df.loc[df.x > 0, "y"] = ... # explicit. Good.
  ```

- Make the copy/view intent explicit: `df = df.copy()` after a slice you intend to mutate.
- Don't mutate function arguments. Return a new frame.

## Joins and merges

- Always specify `how=` and `on=` (or `left_on=` / `right_on=`) explicitly. Never rely on column-name inference.
- Set `validate=` (`"one_to_one"`, `"one_to_many"`, `"many_to_one"`) when you have a key cardinality assumption. It catches dirty joins before they corrupt downstream data.
- For large merges, sort on the key first or use `merge_asof` / `merge_ordered` when the operation calls for it.
- After every merge, sanity-check the row count if there's a chance of fan-out.

## Memory

- Read only the columns you need: `pd.read_parquet(path, columns=[...])`, `pd.read_csv(path, usecols=[...])`. Free wins on big files.
- Downcast numeric dtypes (`int64` → `int32`, `float64` → `float32`) only when the range allows and memory is the constraint. Don't downcast prophylactically.
- Use categorical dtype for low-cardinality string columns that participate in groupbys — significant speedup and memory reduction.
- Chunk huge CSVs with `chunksize=` rather than loading whole-file. Aggregate per chunk.

## Dates and timezones

- Parse dates at read time with `parse_dates=` — don't string-manipulate later.
- Be explicit about timezones: `tz_localize` once at the boundary, then operate in UTC. Don't mix naive and tz-aware datetimes — pandas raises but the error is hard to track to its cause.
- For date arithmetic, prefer `pd.Timedelta` and `pd.DateOffset` over manual day-counting.

## Group-by and aggregation

- Prefer named aggregations:

  ```python
  df.groupby("k").agg(
      total=("x", "sum"),
      n=("x", "size"),
  )
  ```

  Clearer column names, single pass.

- `as_index=False` when you want the group key as a regular column rather than the index.
- Don't `groupby(...).apply(...)` when `groupby(...).agg(...)` or `.transform(...)` will do. `apply` is slow and has surprising semantics around dimensionality.

## Indexes

- The default integer index is fine for most analytical work. A meaningful index (datetime, multi-key) is worth setting only when the rest of the code uses index-based ops (`.loc[date]`, `.resample`, `.merge` on index).
- MultiIndex is powerful but punishing on the reader. If you set one, mention it in a one-line comment or add it to the function's docstring.

## What we don't do

- No `pd.eval` / `df.query` unless profiling shows it matters — they fragment the team's mental model.
- No `inplace=True` — chains worse, returns nothing useful, and is being deprecated for many ops.
- No silent dtype coercion. If a column should be int, assert it after read.
- No `df.append` — it's removed in pandas 2.x. Use `pd.concat`.
- No mixing index-based and label-based logic without saying so.

## Common AI mistakes to reject on sight

- A function that takes a DataFrame, sets `inplace=True`, and returns nothing.
- A `for idx, row in df.iterrows()` loop building a list of dicts then converting back to a frame.
- A merge without `how=` and `on=` — the AI got lucky on the column names, but the next data drift will break it.
- A new "DataFrameTransformer" class wrapping one `df.assign(...)` call.
