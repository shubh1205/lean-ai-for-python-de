---
applyTo: "**/*.py,**/*.ipynb"
---

# PySpark Style

Use PySpark when the dataset doesn't fit on one machine, when input is partitioned across many files, or when the job already runs on a cluster.

## Lazy evaluation — know when actions trigger work

- Spark transformations (`select`, `filter`, `withColumn`, `join`) are lazy. Actions (`collect`, `count`, `show`, `write`, `toPandas`) trigger execution.
- Don't trigger an action you don't need. `df.count()` for a sanity check on a 10TB frame is a full scan.
- Cache (`.cache()` / `.persist()`) only when a frame is reused across multiple actions in the same job. Always `.unpersist()` when done.

## DataFrame API over RDD; SQL functions over UDFs

- Use the DataFrame API (`pyspark.sql.functions as F`). Don't drop into RDDs unless there's a specific reason and you've named it.
- Prefer built-in SQL functions (`F.when`, `F.coalesce`, `F.regexp_extract`) over Python UDFs. UDFs cross the JVM↔Python boundary per row and are slow.
- If a UDF is unavoidable, use `pandas_udf` (vectorized) over plain `udf`.

## Joins

- Specify the join type explicitly (`how="inner"`, `"left"`, `"left_anti"`, etc.). Don't rely on the default.
- For a small-vs-large join, broadcast the small side: `F.broadcast(small_df)`. Don't broadcast frames > ~200MB.
- Watch for skew on the join key. If one key has billions of rows, salt it or use a skew hint.

## Partitioning and shuffles

- Repartition deliberately. `repartition(n, "key")` before a heavy groupby on `"key"` if data is unbalanced. Don't repartition "just in case".
- Be aware which operations cause shuffles: `groupBy`, `join`, `distinct`, `repartition`, `orderBy`. Minimize them.
- `coalesce(n)` to *reduce* partitions (no shuffle). `repartition(n)` to *redistribute* (shuffle). Use the right one.

## Schemas

- Always specify a schema when reading CSV or JSON. Schema inference is a full extra read on large files and is unsafe on dirty data.
- Use Parquet/Delta over CSV/JSON for any data that is read more than once.

## Aggregations and window functions

- Group-bys: prefer multiple aggregations in one `agg(...)` call to one-at-a-time chains.
- Window functions (`F.row_number()`, `F.lag()`, etc.) require an explicit `Window` spec — partition and ordering. Don't use unbounded windows on big partitions; they collect to one executor.

## Resources and runtime

- Don't `collect()` a frame larger than driver memory. Use `take(n)` for sampling, `write.parquet(...)` for persistence.
- Don't `toPandas()` on big frames. If you must convert, filter to a small slice first.
- For one-off interactive analysis on small slices, `df.limit(n).toPandas()` is fine. Production code should not.

## What we don't do

- No `df.toPandas()` followed by re-uploading via `spark.createDataFrame` — round-tripping defeats the point.
- No mutating `df` in place; every transformation returns a new DataFrame. Reassign explicitly.
- No `print` inside transformations — they execute on executors and the output goes nowhere useful.
- No global SparkSession state carried in module-level variables — pass `spark` explicitly.
