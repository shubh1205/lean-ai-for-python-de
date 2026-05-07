# PySpark Style

Applies to PySpark code. Rules exist because the AI's PySpark defaults are UDFs, `collect()`, and unjustified shuffles — all of which can turn a 5-minute job into a 5-hour one.

## When to use PySpark at all

- Use PySpark when the dataset doesn't fit on one machine, when input is partitioned across many files, or when the job already runs on a cluster.
- Don't use PySpark for 10k rows. The startup cost dominates and the code is harder to read than the pandas equivalent.
- For mid-size data, the team's choice between pandas, polars, DuckDB, or single-node Spark depends on the codebase. Match what's already there.

## Lazy evaluation — know when actions trigger work

- Spark transformations (`select`, `filter`, `withColumn`, `join`, `groupBy`) are lazy. They build a DAG; nothing runs.
- Actions (`collect`, `count`, `show`, `take`, `write`, `toPandas`, `foreach`) trigger execution.
- Don't trigger an action you don't need. `df.count()` for a sanity check on a 10TB frame is a full scan and may take longer than the rest of the job.
- Cache (`.cache()` / `.persist()`) only when a frame is reused across multiple actions in the same job. Always `.unpersist()` when done. Don't cache "just in case" — caching has a cost.

## DataFrame API over RDD; SQL functions over UDFs

- Use the DataFrame API and `pyspark.sql.functions as F`. Don't drop into RDDs unless there's a specific reason and you've named it.
- Prefer built-in SQL functions over Python UDFs:

  ```python
  # Good
  df = df.withColumn("status", F.when(F.col("amount") > 0, "credit").otherwise("debit"))

  # Bad — UDF crosses the JVM↔Python boundary per row
  status_udf = F.udf(lambda x: "credit" if x > 0 else "debit", StringType())
  df = df.withColumn("status", status_udf(F.col("amount")))
  ```

- If a UDF is genuinely unavoidable, use a `pandas_udf` (vectorized, batch-at-a-time) instead of a plain `udf`.

## Joins

- Specify the join type explicitly: `df1.join(df2, on="k", how="inner")`. Default is inner, but be explicit so the reader doesn't have to remember.
- For a small-vs-large join, broadcast the small side: `df.join(F.broadcast(small_df), on="k")`. Don't broadcast frames > ~200MB; the driver collects it.
- Watch for skew on the join key. If one key has billions of rows while others have hundreds, the executor handling that key is your job's bottleneck. Salt the key or use a skew hint.

## Partitioning and shuffles

- Repartition deliberately, not "just in case". `df.repartition(n, "key")` before a heavy groupby on `"key"` if data is skewed. Otherwise leave it alone.
- Be aware which operations cause shuffles: `groupBy`, `join`, `distinct`, `repartition`, `orderBy`, `dropDuplicates`. Minimize them; combine groupBys when possible.
- `coalesce(n)` *reduces* partitions without a shuffle (cheaper). `repartition(n)` *redistributes* with a shuffle (expensive). Use the right one.
- For writes, control output file count: `df.coalesce(8).write.parquet(...)` to avoid producing thousands of tiny files.

## Schemas

- Always specify a schema when reading CSV or JSON. Schema inference is a full extra read on large files and is unsafe on dirty data.

  ```python
  schema = StructType([
      StructField("id", LongType(), nullable=False),
      StructField("amount", DecimalType(18, 4), nullable=True),
      StructField("ts", TimestampType(), nullable=False),
  ])
  df = spark.read.schema(schema).csv(path, header=True)
  ```

- Use Parquet/Delta over CSV/JSON for any data that is read more than once. Schema is embedded; reads are columnar.

## Aggregations and window functions

- Group-bys: prefer multiple aggregations in one `agg(...)` call to one-at-a-time chains.
- Window functions (`F.row_number()`, `F.lag()`, `F.lead()`, `F.sum().over(...)`) require an explicit `Window` spec — partition and ordering. Don't use unbounded windows on big partitions; they collect the partition to one executor.

## Resources and runtime

- Don't `collect()` a frame larger than driver memory. Use `take(n)` for sampling, `write.parquet(...)` for persistence.
- Don't `toPandas()` on big frames. If you must convert, filter to a small slice first.
- For one-off interactive analysis on small slices, `df.limit(1000).toPandas()` is fine. Production code should not.
- Don't print inside `withColumn` or other transformations — they execute on executors and the output goes to executor logs, which you probably can't see.

## What we don't do

- No `df.toPandas()` followed by re-uploading via `spark.createDataFrame` — round-tripping defeats the point.
- No mutating `df` in place; every transformation returns a new DataFrame. Reassign explicitly.
- No global `SparkSession` smuggled through module-level variables. Pass `spark` explicitly to functions that need it.
- No reading the same source twice in a job. Cache the intermediate frame, or restructure the DAG.
- No `for` loop building a chain of `withColumn` calls inside Python. The DAG gets long and the Catalyst optimizer struggles. Build the columns in one `select(*cols)` instead.

## Common AI mistakes to reject on sight

- A UDF for something `F.when` / `F.coalesce` / `F.regexp_extract` already does.
- `collect()` followed by a Python list comprehension followed by `createDataFrame` — that's pandas, badly.
- A `repartition(200)` with no justification — guessing at parallelism.
- `df.cache()` with no `.unpersist()`. The frame stays in memory forever.
- `df.count()` used as a "did this work" check on a billion-row frame.
