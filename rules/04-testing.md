# Testing

Applies to test files. The AI's default test output is bloated — too many fixtures, too much mocking, tests that exercise the mock more than the code. These rules cut it down.

## What to test

- Public transformation behavior. Given an input frame, the output frame is what the contract says.
- Edge cases that have actually caused real bugs: empty frames, all-null columns, duplicate keys, schema mismatch on read, timezone boundaries, leap days, the row that the last incident was about.
- Error paths callers will actually handle.

## What NOT to test

- pandas / PySpark itself. If `merge` works, don't test that it works.
- Trivial getters or pass-through wrappers.
- Code paths that "could happen" but have no real-world trigger.

## Test layout

- `pytest` is the default runner. One `test_*.py` per source file.
- Use fixtures for repeated input frames; inline small one-off frames literally inside the test.
- Parametrize when cases share structure but differ in inputs:

  ```python
  @pytest.mark.parametrize("input_val,expected", [
      ("usd", "USD"),
      ("Usd", "USD"),
      (None, None),
  ])
  def test_normalize_currency(input_val, expected):
      assert normalize_currency(input_val) == expected
  ```

- Don't add a test case unless it tests something distinct.

## Fixtures: real first, fake second, mocked last

- **Real fixtures first.** Small parquet/csv files in `tests/fixtures/` that look like production. Easiest to read, easiest to debug. A 50-row real-shape sample beats a 5-line synthetic frame for catching schema-related bugs.
- **In-memory frames second.** Construct a small frame literally in the test when the data is trivially synthesizable.
- **Mocks last.** Mock only genuinely external dependencies (S3 client, REST API, message broker). Don't mock pandas, PySpark, or your own modules.

## PySpark tests

- Use a session-scoped SparkSession fixture in local mode:

  ```python
  @pytest.fixture(scope="session")
  def spark():
      return (SparkSession.builder
              .master("local[2]")
              .appName("tests")
              .getOrCreate())
  ```

- Compare DataFrames by collecting both sides and comparing rows — order-insensitive unless ordering is the contract being tested.
- Don't test against a live cluster from CI. Local mode catches the schema/transformation bugs that matter.
- Some teams use `chispa` for DataFrame equality assertions — adopt it only if it's already in the project.

## Comparing DataFrames

- pandas: `pandas.testing.assert_frame_equal` gives precise diffs. Use `check_dtype=True` unless you have a specific reason to relax it.
- PySpark: collect both sides, sort on the primary key, compare rows. Or use `chispa.assert_df_equality(actual, expected, ignore_row_order=True)`.
- Float columns: compare with tolerance (`check_exact=False`, `rtol=1e-6`). Bit-exact equality breaks the moment any arithmetic reorders.

## Coverage

- Cover code that has consequences. A revenue calculation matters. A debug-print helper does not.
- 80% is a healthy ceiling, not a floor to chase.

## What the AI should never produce

- Tests that load a real production dataset over the network.
- Tests that just construct a frame and assert it's not None.
- Mock-heavy tests that verify what the mock was called with rather than what the function produced.
- Test names like `test_func1`, `test_happy_path`, `test_works`. Name by behavior: `test_join_drops_unmatched_rows_on_left_anti`, `test_aggregation_handles_all_null_partition`.
- A `conftest.py` full of helpers used in only one file. Move them next to the test, or inline them.
