---
applyTo: "**/*.py,**/*.ipynb"
---

# Pandas Style

Use pandas when the data fits comfortably in memory on one machine. Reach for PySpark when it doesn't.

## Vectorize, don't loop

- No `for` loops over rows. Use vectorized operations, `.apply` (last resort), `.map`, `np.where`, or `.agg`.
- No `iterrows` / `itertuples` in production code. They are 10–100× slower than vectorized equivalents.
- `.apply(axis=1)` is a Python-level loop in disguise. Use it only when no vectorized alternative exists, and say so in a comment.

## Selection and assignment

- Use `.loc[]` / `.iloc[]` for explicit selection. Avoid chained indexing (`df[df.x > 0]["y"] = ...`) — it produces `SettingWithCopyWarning` and may silently fail to write.
- Make the copy/view intent explicit: `df = df.copy()` after a slice you intend to mutate.
- Don't mutate function arguments. Return a new frame.

## Joins and merges

- Always specify `how=` and `on=` (or `left_on=` / `right_on=`) explicitly — never rely on column-name inference.
- Set `validate=` (`"one_to_one"`, `"one_to_many"`, etc.) when you have a key cardinality assumption. It catches dirty joins early.
- For large merges, sort by the key first or use `merge_asof` / `merge_ordered` when the operation calls for it.

## Memory

- Read only the columns you need: `pd.read_parquet(..., columns=[...])`, `pd.read_csv(..., usecols=[...])`.
- Downcast numeric dtypes (`int64` → `int32`) only when the range allows and memory is the constraint.
- Use categorical dtype for low-cardinality string columns that participate in groupbys.
- Chunk huge CSVs with `chunksize=` rather than loading whole-file.

## Dates and timezones

- Parse dates at read time with `parse_dates=` — don't string-manipulate later.
- Be explicit about timezones: `tz_localize` once at the boundary, then operate in UTC. Don't mix naive and tz-aware datetimes.

## Group-by and aggregation

- Prefer named aggregations: `df.groupby("k").agg(total=("x", "sum"), n=("x", "size"))`. Clearer column names, single pass.
- `as_index=False` when you want the group key as a regular column.
- Don't groupby-apply when groupby-agg or groupby-transform will do.

## What we don't do

- No `pd.eval` / `df.query` unless profiling shows it matters — they fragment the team's mental model.
- No `inplace=True` — chains worse, returns nothing useful, and is being deprecated for many ops.
- No silent dtype coercion. If a column should be int, assert it after read.
- No mixing index-based and label-based logic without saying so.
