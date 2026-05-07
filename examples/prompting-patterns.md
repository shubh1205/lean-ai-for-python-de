# Prompting Patterns: Before / After

Three real Python data tasks. The "before" prompts are what most developers type. The "after" prompts produce code you'll actually want to merge. Both prompts are aimed at Cursor or Claude Code on a Python data project.

---

## Example 1 — Dedupe a frame

**Task:** Drop duplicate rows from `orders_df` keyed on `(order_id, customer_id)`, keeping the row with the latest `updated_at`.

### Before (produces bloat)

> "Add a deduplication step to the orders pipeline."

What you'll get:

- A new `src/transforms/dedup/` module.
- A `Deduplicator` class with a `strategy` parameter and three subclasses.
- A YAML config block driving "dedup rules" registered through a factory.
- A 200-line diff for what should be one line.

### After (produces a clean diff)

> "In `src/transforms/orders.py`, in `clean_orders`, after the rename step, add: `orders_df = orders_df.sort_values('updated_at').drop_duplicates(['order_id', 'customer_id'], keep='last')`. Frame is ~5M rows, pandas. Edit in place — no new module, no helper, no new test file. Add one test case to the existing `test_orders.py` covering a duplicate `(order_id, customer_id)` with two `updated_at` values."

What you'll get:

- 1-line change in one function.
- One test case added to the existing `test_*.py`.
- Done.

**The fix in the prompt:** "edit in place", "no new module", named the data scale, said where the test goes.

---

## Example 2 — Big join with skew

**Task:** Join `events` (5TB partitioned by date) to `users` (small dimension table, ~2M rows). Output an aggregation by `country` and `day`.

### Before (produces a slow job)

> "Join events with users and aggregate by country and day."

What you'll get:

- A naive `events.join(users, "user_id")` that triggers a full shuffle on 5TB.
- A `groupBy("country", "day").count()` triggering a second shuffle.
- No broadcast, no schema, no skew handling.
- It runs. It takes 4 hours.

### After

> "In `src/jobs/daily_country_agg.py`, build the daily aggregation. `events` is ~5TB partitioned by `event_date` — read with the explicit schema in `schemas.events_schema`. `users` is ~150MB — broadcast it. Inner join on `user_id`. Group by `country, event_date`, count + sum(amount). Write parquet to the standard output path. PySpark. No UDFs — use `F.col`, `F.sum`, `F.count`. Mention any skew concerns under a one-line concept note."

What you'll get:

- A ~30-line job using the schema, broadcast hint, explicit join type, single `agg` call.
- A concept note flagging that if `country` is skewed, the groupBy may need salting — and naming the salting pattern as the alternative.

**The fix:** named scales, named the engine, banned UDFs, named the broadcast, asked for the concept note up front.

---

## Example 3 — A "fix this slow notebook" task

**Task:** A notebook iterates over rows of a 200k-row pandas frame and applies a regex per row. Takes 8 minutes. Make it fast.

### Before (produces a "framework")

> "Make this notebook faster."

What you'll get: a refactored notebook with a `Pipeline` class, a `RegexTransformer` subclass of `BaseTransformer`, a config dict, and somewhere in the middle, an `apply(axis=1)` that's only marginally faster than the original.

### After

> "In the notebook cell at line 42, the `for idx, row in df.iterrows()` loop applies `re.match(PATTERN, row['raw'])` and assigns to `row['parsed']`. Replace it with a single vectorized call: `df['parsed'] = df['raw'].str.extract(PATTERN, expand=False)`. No class, no helper, just rewrite the cell. Frame is 200k rows, pandas. If `str.extract` doesn't fit the pattern (e.g., multiple capture groups), tell me and stop — don't fall back to `apply`."

What you'll get: a one-line replacement that runs in <1s instead of 8 minutes — or, if the pattern truly needs multiple groups, the AI stops and asks instead of silently producing slow code.

**The fix:** named the line, named the replacement API, banned the fallback, asked the AI to stop and ask if its plan didn't fit.

---

## Pattern summary

Four things show up in every good data prompt:

1. **A specific location** — file, function, line range.
2. **The data scale and engine** — "5M rows pandas" or "5TB PySpark, broadcast the dim".
3. **An explicit ceiling on scope** — "edit in place", "no new module", "no UDFs".
4. **An anchor to existing code** — "match the style of X" or "this should look like Y".

When you skip any of these, the AI has to guess. It guesses wrong in the direction of more code, more abstraction, more "production-readiness". The prompt patterns above remove the guessing.
