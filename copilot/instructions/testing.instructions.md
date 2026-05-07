---
applyTo: "**/test_*.py,**/*_test.py,**/tests/**/*.py"
---

# Testing

## Test the public surface

- Test transformation functions on representative input/output frames.
- Test edge cases that have actually caused real bugs: empty frames, nulls, duplicates, schema mismatches, timezone boundaries.
- Don't test pandas or PySpark itself. If `df.merge` works, don't write a test that proves it works.

## Layout

- `pytest` is the default. One `test_*.py` per source file.
- Use fixtures for repeated input frames; inline small one-off frames literally.
- Parametrize when cases share structure but differ in inputs — `@pytest.mark.parametrize` over copy-pasted test functions.

## Fixtures: real data first, fake second, mocked last

- **Real fixtures first.** Small parquet/csv files in `tests/fixtures/` that look like production. Easiest to read, easiest to debug.
- **In-memory frames second.** Construct a small frame literally in the test when the data is trivially synthesizable.
- **Mocks last.** Mock only genuinely external dependencies (S3 client, REST API). Don't mock pandas or Spark.

## PySpark tests

- Use a session-scoped SparkSession fixture in local mode (`spark = SparkSession.builder.master("local[2]").getOrCreate()`).
- Compare DataFrames by collecting both sides and comparing rows — order-insensitive unless ordering is the contract being tested.
- Don't test against a live cluster from CI. Local mode catches the schema/transformation bugs that matter.

## Comparing DataFrames

- Use `pandas.testing.assert_frame_equal` for pandas — it gives precise diffs.
- For PySpark, sort both sides on the key and compare collected rows, or use `chispa` if it's already in the project.
- Float columns: compare with tolerance (`check_exact=False`, `rtol=...`). Don't expect bit-exact equality after arithmetic.

## What the AI should never produce

- Tests that load a real production dataset over the network.
- Tests that just construct a frame and assert it's not None.
- Mock-heavy tests that exercise the mock more than the function.
- Test names like `test_func1`, `test_happy_path`. Name by behavior: `test_join_drops_unmatched_rows_on_left_anti`.
- A `conftest.py` full of helpers used in only one file. Move them next to the test, or inline them.
